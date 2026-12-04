
## J11 — Introduction au Big Data avec DuckDB et SQL

**Date :** 04 décembre 2026

**Travaux :**
- Introduction de DuckDB et création d'une base analytique persistante.
- Configuration des ressources mémoire et des fichiers temporaires.
- Importation de la base consolidée CNAM–INSEE du J10.
- Révision des requêtes SQL : SELECT, WHERE, GROUP BY, ORDER BY.
- Extension du périmètre CNAM à toutes les pathologies disponibles en 2024.
- Acquisition des données par téléchargement streaming.
- Construction des tables brutes et nettoyées.
- Introduction de l'architecture Bronze / Silver / Gold.
- Analyse multidimensionnelle par pathologie, âge, sexe et territoire.
- Visualisations interactives Plotly et mesure des performances SQL.

**Résultat vérifié :**
- Nombre de lignes CNAM 2024 : 579600.
- Nombre de groupes et codes de pathologies : 18 groupes / 79 codes.
- Taille du fichier CSV : 94.52 Mio.
- Temps d'exécution SQL : 0.181 secondes.

**À valider :**
- Exhaustivité du téléchargement CNAM.
- Cohérence des types et des dimensions statistiques.
- Traitement des valeurs non diffusées.
- Correspondance des codes géographiques.
- Absence de double comptage dans les agrégations.
- Reproductibilité du pipeline.

**Preuve :**
- `notebooks/J11_introduction_bigdata_duckdb.ipynb`
- `database/healthpulse.duckdb`
- `data/bigdata/cnam_effectifs_2024.csv`
- `outputs/tables/j11_volumetrie_cnam.csv`


---
- `outputs/figures/j11_treemap_pathologies.html`
- `outputs/figures/j11_heatmap_diabete_age_sexe.html`
