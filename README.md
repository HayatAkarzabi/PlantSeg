# PlantSeg — Plant Disease Classification and Detection

## Project Overview

PlantSeg est un projet de Machine Learning et de Deep Learning visant à identifier les maladies des plantes et à localiser les lésions présentes sur les images.

Le projet repose sur deux tâches principales :

- Classification des maladies des plantes.
- Détection des lésions à l'aide de bounding boxes.

## Dataset

Le dataset PlantSeg contient :

- 7 774 images.
- 34 types de plantes.
- 115 classes plante-maladie.
- Trois partitions : Train, Validation et Test.

## Data Preparation and EDA

La préparation des données a inclus :

- L'analyse et la validation des métadonnées.
- La vérification des images et des classes.
- L'analyse des masques PNG.
- La reconstruction des catégories COCO.
- Le nettoyage des annotations orphelines.
- L'audit des bounding boxes.
- L'analyse exploratoire des distributions.
- La création de manifestes pour la classification et la détection.

## Final Data Quality Results

| Indicateur | Résultat |
|---|---:|
| Images de classification | 7 774 |
| Images de détection validées structurellement | 7 709 |
| Images en revue | 65 |
| Annotations de détection conservées | 55 101 |
| Classes | 115 |
| Anomalies structurelles COCO restantes | 0 |

## Dataset Limitations

Deux classes sont particulièrement sous-représentées :

- Peach rust : absente de la partition Validation.
- Coffee black rot : absente de la partition Test.

Les partitions originales sont conservées. La validité structurelle des annotations ne garantit pas leur exactitude visuelle. Le contrôle global des doublons reste à confirmer.

## Project Structure

- `notebooks/` : notebooks d'analyse et d'entraînement.
- `src/` : code Python réutilisable.
- `reports/` : rapports, tableaux et figures.
- `configs/` : configurations des expériences.
- `models/` : documentation des modèles.
- `app/` : future application.

## Working Environment

- Python
- Google Colab
- Google Drive
- Git and GitHub

Les données originales sont conservées sur Google Drive. Leur redistribution est soumise à la vérification des licences applicables.

## Project Status

- [x] Dataset understanding
- [x] Data cleaning and quality audit
- [x] Exploratory data analysis
- [ ] Repository organization
- [ ] Disease classification
- [ ] Lesion detection
- [ ] Model evaluation
- [ ] Application development

## Contributors

À compléter avec les membres de l'équipe.
