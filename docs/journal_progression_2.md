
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
- `outputs/figures/j11_treemap_pathologies.html`
- `outputs/figures/j11_heatmap_diabete_age_sexe.html`

---

## J12 — Parquet et optimisation du stockage Big Data

**Date :** 07 décembre 2026

**Travaux :**
- Conversion des données CNAM 2024 en fichiers Parquet avec compression ZSTD.
- Organisation des données selon une architecture Bronze / Silver / Gold.
- Contrôle de l'intégrité des observations, des types et des valeurs manquantes.
- Analyse des métadonnées et des groupes de lignes Parquet.
- Comparaison des tailles de stockage et des performances SQL entre CSV et Parquet.
- Création de visualisations interactives Plotly pour mesurer les gains techniques.

**Résultat vérifié :**
- Nombre d'observations traitées : 579 600.
- Taille CSV initiale : 94 Mio.
- Taille Parquet Bronze : 3,5 Mio.
- Taille Parquet Silver : 3,56 Mio.
- Taux de réduction du stockage : 96,29%.
- Facteur d'accélération SQL : 26,99.

**Tâches validées :**
- Conservation intégrale des observations après conversion.
- Cohérence des schémas et des valeurs manquantes.
- Reproductibilité des benchmarks.
- Optimisation future du partitionnement pluriannuel.

**Preuve :**
- `notebooks/J12_parquet_optimisation_bigdata.ipynb`
- `data/bigdata/bronze/cnam_raw_2024.parquet`
- `data/bigdata/silver/cnam_clean_2024.parquet`
- `outputs/tables/j12_controle_integrite.csv`
- `outputs/tables/j12_benchmark_csv_parquet.csv`
- `outputs/figures/j12_compression_stockage.html`
- `outputs/figures/j12_benchmark_performances.html`

---

### J13 — Data Warehouse et modélisation relationnelle en étoile

**Date** : 11 décembre 2026

**Travaux :**
- Construction d'un Data Warehouse sanitaire avec DuckDB, SQL et Parquet.
- Identification de la granularité et des clés métier des données CNAM.
- Création de cinq tables de dimensions et de deux tables de faits.
- Contrôle des cardinalités, de l'unicité et de l'intégrité référentielle.
- Enrichissement des données sanitaires avec les référentiels géographiques et démographiques INSEE.
- Création de vues analytiques Gold et introduction aux fonctions de fenêtrage SQL.
- Visualisation interactive des comparaisons sanitaires et de la couverture territoriale.

**Résultat vérifié :**
- Nombre d'observations dans le Data Warehouse : 579 600.
- Nombre de dimensions et tables de faits créées : 5 dimensions.
- Nombre de clés orphelines : 0.
- Corrélation Pearson reproduite avec SQL : 0,31.

**Tâches validées :**
- Unicité des clés métier et cohérence des dimensions.
- Absence de multiplication des observations lors des jointures.
- Couverture géographique et démographique.
- Extension du modèle aux données CNAM pluriannuelles.
- Compatibilité future avec Power BI.

**Preuve :**
- `notebooks/J13_datawarehouse_modele_etoile.ipynb`
- `outputs/tables/j13_audit_dimensions.csv`
- `outputs/tables/j13_integrite_referentielle.csv`
- `outputs/tables/j13_kpi_datawarehouse.csv`
- `outputs/figures/j13_comparaison_diabete_93_95.html`

