# UCL Standings Pipeline

**Pipeline ELT de bout en bout qui reconstruit, journée par journée, le classement de la phase de ligue de la Ligue des Champions 2024-25.**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![BigQuery](https://img.shields.io/badge/Google_BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-1.12-FF694B?logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-3-017CEE?logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)

![Architecture du pipeline](docs/architecture.png)

---

## Le problème

L'API de référence ([API-Football](https://www.api-football.com/)) fournit les résultats de chaque match, mais **uniquement le classement final** de la phase de ligue. L'évolution du classement après chacune des 8 journées n'existe nulle part sous forme exploitable.

Ce projet la reconstruit à partir des résultats bruts, la valide contre le classement officiel de l'UEFA, et l'expose dans une application d'analyse. Il met en œuvre une chaîne de data engineering complète : ingestion, entrepôt cloud, transformation, tests de qualité et orchestration.

## En chiffres

| | |
|---|---|
| Matchs ingérés | **144** (8 journées × 18 matchs, 36 équipes) |
| Table finale | **288 lignes** : une par équipe et par journée |
| Tests de qualité | **19 tests dbt**, dont une comparaison avec le classement officiel UEFA |
| Orchestration | **20 exécutions hebdomadaires** rejouées par backfill Airflow |
| Résultat | points et différence de buts **identiques au classement officiel** pour les 36 équipes |

---

## Architecture

| Étape | Outil | Rôle |
|---|---|---|
| Source | API-Football (`/fixtures`) | résultats des matchs, une requête par semaine |
| Extraction et chargement | Python (`requests`, `google-cloud-bigquery`) | récupère une semaine de matchs et la charge brute dans BigQuery |
| Stockage brut | BigQuery, dataset `ucl_raw` | une table par semaine (`fixtures_AAAAMMJJ`), JSON brut conservé |
| Transformation | dbt Core + adaptateur BigQuery | 3 modèles en couches : staging → intermediate → marts |
| Qualité | tests dbt | 19 tests exécutés à chaque construction |
| Orchestration | Apache Airflow 3 (Astro CLI, Docker) | DAG hebdomadaire `ucl_weekly` : chargement, puis `dbt build` |
| Visualisation | Streamlit + Altair | application d'analyse du classement |

### 1. Extraction et chargement (`ingestion/`)

- `fetch_fixtures(date_from, date_to)` interroge l'API pour une fenêtre d'une semaine et contrôle les erreurs HTTP et applicatives.
- `load_week(fixtures, date_from)` charge les matchs dans la table de la semaine, en mode **`WRITE_TRUNCATE`** : la table est remplacée à chaque chargement.
- Chaque ligne conserve le JSON complet du match (`payload`), le lundi de la semaine chargée (`window_start`) et l'horodatage du chargement (`ingested_at`).

### 2. Transformation (`dbt_ucl/`)

| Modèle | Couche | Grain | Lignes | Rôle |
|---|---|---|---|---|
| `stg_matches` | staging | un match | 144 | lit `fixtures_*`, extrait et type les champs du JSON, calcule la journée, filtre la phase de ligue et les matchs terminés |
| `int_match_results` | intermediate | un match vu par une équipe | 288 | dédouble chaque match (domicile / extérieur), calcule buts pour, buts contre et points (3 / 1 / 0) |
| `fct_standings_by_matchday` | marts | une équipe après une journée | 288 | cumule points, différence de buts et buts marqués (fonctions de fenêtre), puis calcule le rang de chaque journée |

### 3. Orchestration (`airflow/`)

Le DAG `ucl_weekly` s'exécute chaque lundi sur la fenêtre de la semaine (`{{ ds }}`) :

```
charger_la_semaine  ──►  dbt_build
```

- `charger_la_semaine` réutilise les fonctions d'ingestion, sans aucune logique propre à Airflow dans le code métier.
- `dbt_build` lance `dbt build` : seed, modèles et tests, dans l'ordre des dépendances.
- La saison 2024-25 étant terminée, elle est rejouée par **backfill**, une semaine à la fois. Le même DAG peut tourner en continu sur une saison en cours.

![Grille Airflow : 20 semaines rejouées par backfill](docs/airflow_grid.png)

### 4. Application (`app/`)

Une application Streamlit lit les tables produites par dbt et propose :

- le classement après n'importe quelle journée, avec les zones de qualification (huitièmes, barrages, élimination) ;
- l'évolution du rang de plusieurs équipes et le leader après chaque journée ;
- les plus fortes remontées et chutes entre deux journées ;
- l'avantage du terrain (victoires à domicile, nuls, victoires à l'extérieur) ;
- les buts par journée et les matchs les plus prolifiques.

Un instantané CSV est enregistré à chaque lecture réussie : l'application reste utilisable hors connexion.

![Application Streamlit](docs/streamlit_app.png)

---

## Qualité des données

Les tests sont exécutés à chaque `dbt build`. Un test renvoie les lignes en erreur : **zéro ligne = test réussi**. Si un test échoue, les modèles qui en dépendent ne sont pas construits.

| Type | Tests |
|---|---|
| Génériques | unicité et non-nullité des identifiants, des équipes et des buts ; points limités à {0, 1, 3} |
| Complétude | 18 matchs par journée chargée ; aucune journée manquante entre la première et la dernière |
| Cohérence | une seule ligne par équipe et par journée ; autant de matchs par équipe que de journées chargées |
| Validation externe | points et différence de buts de la journée 8 comparés au classement officiel UEFA (seed `official_standings_md8`) |

Les tests sont conçus pour rester valides **pendant un chargement progressif** : lors d'un backfill, la comparaison avec le classement officiel ne s'active qu'une fois la dernière journée chargée, et les contrôles de complétude s'adaptent au nombre de journées présentes.

![Lineage dbt](docs/dbt_lineage.png)

---

## Choix techniques

**ELT plutôt qu'ETL.** Les données sont chargées brutes dans BigQuery, puis transformées dans l'entrepôt avec dbt. Le JSON d'origine reste disponible : toute transformation peut être corrigée et rejouée sans rappeler l'API.

**Une table par semaine pour garantir l'idempotence.** Le sandbox BigQuery interdit les instructions DML (`MERGE`, `DELETE`). Chaque semaine est donc chargée dans sa propre table, remplacée à chaque exécution : relancer une semaine ne crée aucun doublon et ne touche pas aux autres. dbt lit l'ensemble grâce au motif `fixtures_*`. En production, le même principe s'appliquerait avec une table partitionnée par date et un remplacement de partition.

**Le nom de la table dépend de la semaine demandée, pas des données reçues.** Un match reporté ou décalé ne peut donc pas créer une seconde table pour la même semaine.

**`dbt build` dans une seule tâche Airflow.** Chaque modèle est testé immédiatement après sa construction : un classement n'est jamais construit à partir de données en erreur.

**dbt isolé dans l'image Airflow.** dbt est installé dans son propre environnement virtuel (`dbt_venv`), avec des versions figées, pour éviter les conflits de dépendances avec Airflow. Le code d'ingestion et le projet dbt sont montés dans les conteneurs plutôt que copiés : une seule version du code.

**Backfill séquentiel.** Les semaines sont rejouées une par une (`--max-active-runs 1`), ce qui respecte la limite de l'API et évite des constructions dbt concurrentes sur les mêmes tables.

---

## Structure du dépôt

```
ucl-standings-pipeline/
├── ingestion/                  # extraction et chargement (Python)
│   ├── fetch_fixtures.py
│   ├── load_to_bigquery.py
│   ├── load_season.py          # chargement de toute la phase de ligue
│   ├── load_one_week.py        # rechargement d'une semaine
│   └── fetch_official_standings.py
├── dbt_ucl/                    # projet dbt
│   ├── models/
│   │   ├── staging/            # stg_matches + sources
│   │   ├── intermediate/       # int_match_results
│   │   └── marts/              # fct_standings_by_matchday
│   ├── seeds/                  # classement officiel UEFA
│   └── tests/                  # tests singuliers
├── airflow/                    # projet Astro CLI
│   ├── dags/ucl_weekly.py
│   ├── include/dbt/profiles.yml
│   ├── Dockerfile
│   └── docker-compose.override.yml
├── app/                        # application Streamlit
└── docs/                       # schémas et captures
```

---

## Lancer le projet

### Prérequis

- Python 3.11 ou plus
- un projet Google Cloud avec BigQuery, et un compte de service (rôles *BigQuery Data Editor* et *BigQuery Job User*) avec sa clé JSON
- une clé API-Football (plan gratuit)
- pour l'orchestration : Docker Desktop et [Astro CLI](https://www.astronomer.io/docs/astro/cli/install-cli)

### 1. Configuration

```bash
git clone https://github.com/ADAMKE1/ucl-standings-pipeline.git
cd ucl-standings-pipeline
python -m venv .venv
# Windows : .venv\Scripts\activate   |   Linux / macOS : source .venv/bin/activate
pip install requests python-dotenv google-cloud-bigquery dbt-core==1.12.5 dbt-bigquery==1.12.1
```

Créer un fichier `.env` à la racine :

```
API_FOOTBALL_KEY=<votre_cle>
GCP_PROJECT_ID=<votre_projet>
GOOGLE_APPLICATION_CREDENTIALS=<chemin/vers/cle-compte-de-service.json>
```

Créer le dataset `ucl_raw` (région EU) dans BigQuery, puis un profil dbt dans `~/.dbt/profiles.yml` :

```yaml
dbt_ucl:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: service-account
      keyfile: <chemin/vers/cle-compte-de-service.json>
      project: <votre_projet>
      dataset: ucl_dbt
      location: EU
      threads: 4
```

### 2. Exécution sans orchestrateur

```bash
python ingestion/load_season.py           # 20 requêtes API, environ 3 minutes
dbt build --project-dir dbt_ucl           # seed + modèles + tests
```

### 3. Exécution avec Airflow

Créer `airflow/.env` avec les mêmes variables, en remplaçant le chemin de la clé par `/usr/local/airflow/secrets/ucl-sa.json`, puis adapter le chemin du dossier de la clé dans `airflow/docker-compose.override.yml`.

```bash
cd airflow
astro dev start
astro dev run backfill create --dag-id ucl_weekly \
  --from-date 2024-09-16 --to-date 2025-01-27 \
  --reprocess-behavior completed --max-active-runs 1
```

Interface Airflow : http://localhost:8080 (activer le DAG `ucl_weekly` avant le backfill).

### 4. Application

```bash
pip install -r app/requirements.txt
streamlit run app/app.py
```

---

## Limites et pistes d'amélioration

- **Sandbox BigQuery** : les tables expirent après 60 jours et le DML est indisponible. Avec la facturation activée, le chargement passerait à une table unique partitionnée par date.
- **Zone d'atterrissage** : les réponses de l'API ne sont pas archivées. Les stocker dans Google Cloud Storage avant chargement permettrait de tout recharger sans rappeler l'API.
- **Critères de départage** : le rang utilise les points, la différence de buts et les buts marqués. Le règlement UEFA en compte davantage ; deux équipes à égalité parfaite peuvent être inversées. Les points et la différence de buts sont, eux, validés par test.
- **Analyses** : les indicateurs de l'application sont calculés en pandas. Les déplacer dans des modèles dbt dédiés, testés, centraliserait toute la logique dans l'entrepôt.
- **Saison en cours** : le plan gratuit de l'API limite l'accès aux saisons 2022 à 2024. Le DAG est prêt pour une exécution hebdomadaire en continu sur une saison en cours.
- **Intégration continue** : une CI (GitHub Actions) pourrait lancer `dbt build` sur chaque pull request.

---

## Auteur

**Adam Kerroum** — élève ingénieur en Génie Logiciel, FST Settat
GitHub : [ADAMKE1](https://github.com/ADAMKE1)
