# 🏗️ Projet BI & Data Engineering — Al Omrane

Pipeline décisionnel complet (End-to-End) permettant d'ingérer, nettoyer, modéliser et analyser les opérations immobilières du Groupe **Al Omrane** au Maroc (Chiffre d'Affaires, Superficie, Coûts et Marges).

![Dashboard Power BI](assets/Dashboard_Omrane.png)

---

## 🎯 Objectifs du projet
* Mettre en place une **architecture Médaillon** (`Bronze → Silver → Gold`) sous **SQL Server**.
* Automatiser l'ensemble des flux ETL avec **Talend Open Studio**.
* Concevoir un **modèle dimensionnel en étoile** avec clés étrangères physiques et intégrité référentielle.
* Développer un **tableau de bord interactif Power BI** permettant l'exploration hiérarchique (*Drill-Down*) par temps, géographie et nature d'opération.

---

## 🛠️ Stack Technique
* **ETL / Intégration de données :** Talend Open Studio for Data Integration
* **Data Warehouse :** Microsoft SQL Server (SSMS)
* **Visualisation & BI :** Power BI Desktop & DAX
* **Source de données :** `input_Qualified.csv` (2 991 opérations)

---

## 🏛️ Architecture & Flux ETL (Talend)

Le pipeline est structuré autour de **4 jobs Talend** séquentiels :

1. **`load_bronze`** : Ingestion brute du fichier source `input_Qualified.csv` vers la table `bronze.omran` (2 991 lignes).
2. **`load_silver`** : Nettoyage, normalisation et chargement vers `silver.operations_clean`.
3. **`load_gold_dimensions`** : Alimentation des 4 tables de dimensions dédupliquées avec génération des clés de substitution (*Surrogate Keys*).
4. **`load_gold_fact`** : Alimentation de la table de faits `gold.fact_operations` via des jointures (`tMap`) sur les 4 dimensions.

