# Brain Tumor Classification with CNN (PyTorch)

Classification binaire (tumeur / non tumeur) d'images IRM par un réseau de neurones convolutif (CNN) personnalisé, implémenté en PyTorch.

## Contenu de ce dépôt

- `brain_tumor_cnn_classification.ipynb` — Notebook complet : chargement et prétraitement du dataset, split train/validation (80/20), architecture du CNN, entraînement, évaluation.

## Données

Dataset public *Brain Tumor Dataset* (Kaggle), ~4 600 images IRM réparties en deux classes (tumeur / non tumeur).

## Méthode

- Pipeline de prétraitement et de répartition train/validation (80/20).
- CNN personnalisé (PyTorch) : quatre couches convolutionnelles suivies de couches entièrement connectées.
- Suivi de la perte et de la métrique à chaque époque d'entraînement.

## Résultats

- Exactitude globale : **86 %**
- F1-score (moyenne des deux classes) : **≈ 0,85–0,88**
- Évaluation complète par rapport de classification et matrice de confusion.

## Auteur

Mokhtar Chnitir — chnitirmokhtar2019@gmail.com
