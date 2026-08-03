# 🧪 Prédiction de la Solubilité Moléculaire avec le Machine Learning

## 📖 Description

Ce projet a pour objectif de prédire la solubilité aqueuse (LogS) des molécules à l'aide de techniques de Machine Learning.

Il met en œuvre un pipeline complet comprenant le prétraitement des données, l'extraction de descripteurs moléculaires, la sélection de variables, l'entraînement de plusieurs modèles de Machine Learning, leur comparaison et le déploiement d'une application interactive avec Streamlit.

---

## 🎯 Objectifs

- Prédire la solubilité aqueuse (LogS) des molécules.
- Comparer plusieurs algorithmes de Machine Learning.
- Identifier le modèle offrant les meilleures performances.
- Déployer une application permettant de prédire la solubilité d'une nouvelle molécule.

---

## 📂 Jeu de données

Le projet utilise le jeu de données **AqSolDB**, qui contient environ **9 982 molécules**.

La variable cible est :

- **LogS** : logarithme de la solubilité aqueuse.

---

## ⚙️ Technologies utilisées

- Python
- Pandas
- NumPy
- RDKit
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Streamlit
- Joblib

---

## 🤖 Modèles étudiés

- Régression Linéaire
- Random Forest
- Support Vector Regression (SVR)
- XGBoost

---

## 📊 Résultats

| Modèle | R² Test | RMSE Test | MAE Test |
|---------|---------|-----------|----------|
| Régression Linéaire | 0.570 | 1.527 | 1.160 |
| Random Forest | 0.783 | 1.086 | 0.746 |
| **XGBoost** | **0.795** | **1.055** | **0.732** |
| SVR | 0.744 | 1.179 | 0.833 |

Le modèle **XGBoost** obtient les meilleures performances avec un bon compromis entre précision et capacité de généralisation.

---

## 📈 Visualisations

Le projet contient plusieurs visualisations :

- Distribution de la solubilité
- Corrélation entre les variables
- Comparaison des modèles
- Validation croisée
- Importance des variables
- Valeurs réelles vs prédictions
- Analyse des résidus

---

## 🚀 Lancer le projet

### Installer les dépendances

```bash
pip install -r requirements.txt
```

### Lancer l'application Streamlit

```bash
streamlit run app.py
```

---

## 📁 Structure du projet

```
molecular-solubility-prediction/
│
├── app.py
├── README.md
├── requirements.txt
├── data/
├── images/
├── models/
└── notebooks/
```

---

## 👨‍💻 Auteur

**Souhail El Karem**

