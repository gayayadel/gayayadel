# Gaya Yadel · Data Engineer

Je conçois des **pipelines de données fiables** : ingestion, modélisation, tests de qualité et
mise à disposition pour l'analyse et le machine learning. Ma formation en **optimisation et
recherche opérationnelle** me donne aussi une base solide en modélisation mathématique et en
algorithmique.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gaya%20Yadel-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gaya-yadel-417722244)

## Projets phares

| Projet | Ce qu'il montre | Stack |
|---|---|---|
| [**pipeline-prix-carburants**](https://github.com/gayayadel/pipeline-prix-carburants) | Pipeline ELT de bout en bout : 15 M de relevés XML → Parquet → entrepôt DuckDB modélisé avec dbt (staging / intermediate / marts), 37 tests de qualité des données, CI | Python · SQL · dbt · DuckDB · Parquet · GitHub Actions |
| [**prevision-consommation-electrique**](https://github.com/gayayadel/prevision-consommation-electrique) | Ingestion d'API publiques (RTE, Open-Meteo), contrôle des données manquantes, prévision J-1 heure par heure évaluée sur 3 ans face à la prévision officielle de RTE | Python · pandas · LightGBM · séries temporelles |
| [**prix-immobilier-paris-dvf**](https://github.com/gayayadel/prix-immobilier-paris-dvf) | Nettoyage de données foncières complexes (DVF), features géospatiales sans fuite, modèle servi par une API conteneurisée | Python · scikit-learn · LightGBM · FastAPI · Docker |

## Stack

**Data engineering** : Python, SQL, dbt, DuckDB, Parquet / Arrow, pandas, API REST, Docker, Git, GitHub Actions (CI)

**Data science** : scikit-learn, LightGBM, séries temporelles, validation temporelle, analyse de données (ACP, classification)

**Optimisation** : programmation linéaire en nombres entiers, métaheuristiques, optimisation sous incertitude (Julia / JuMP, Gurobi, C++, Java)

## Ce qui guide mon travail

- **Des données testées, pas supposées** : chaque règle de qualité devient un test automatisé.
- **Des pipelines idempotents** : relancer un traitement ne casse rien et ne duplique rien.
- **Des résultats honnêtes** : toujours comparer à une référence simple et documenter les limites.
