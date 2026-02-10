# Projet Régression Linéaire – California Housing

## Description
Ce projet utilise un modèle de **régression linéaire** pour prédire le **prix médian des logements en Californie** à partir de caractéristiques géographiques et démographiques.  
Le projet suit un workflow complet d'analyse de données :  
- chargement et exploration des données,  
- préparation des données (train/test),  
- création et entraînement du modèle,  
- évaluation avec MSE et R²,  
- interprétation des coefficients.

## Données
Le dataset utilisé est **California Housing** disponible directement via la librairie `sklearn.datasets`.

## Technologies
- Python 3.x  
- Bibliothèques : `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`  
- Environnements recommandés : VS Code, Jupyter Notebook, Google Colab

## Structure du projet
regression_lineaire_california/
│
├── data/ # Informations ou données (dataset chargé via sklearn)
├── src/ # Scripts Python (.py)
│ └── regression_lineaire.py
├── notebook/ # Notebook Jupyter
│ └── projet_regression.ipynb
└── README.md # Description du projet


## Exécution
1. Cloner le projet :
```bash
git clone <URL_DU_REPO>
Installer les dépendances :

python -m pip install -r requirements.txt
Lancer le script :

python src/regression_lineaire.py
