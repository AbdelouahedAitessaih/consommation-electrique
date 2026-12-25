# Prévision de la consommation électrique

## Présentation

Ce projet consiste à développer un système de prévision de la consommation électrique d'un foyer à partir de données historiques.

## Objectifs

- Analyser les données de consommation électrique.
- Préparer les séries temporelles.
- Comparer une baseline naïve, un LSTM et un GRU.
- Évaluer les modèles avec MAE, RMSE et MASE.
- Développer une interface interactive avec Streamlit.

## Dataset

UCI Individual Household Electric Power Consumption.

## Technologies

- Python
- TensorFlow / Keras
- Pandas et NumPy
- Scikit-learn
- Matplotlib
- Streamlit

## Installation

```bash
python -m venv .venv
```

Sous Windows :

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Exécution

```bash
streamlit run app/streamlit_app.py
```

## Organisation

- data/ : données
- notebooks/ : expérimentations
- src/ : modules Python
- app/ : interface
- models/ : modèles sauvegardés
- reports/ : résultats et graphiques
- docs/ : documentation

## Auteurs

BOUSSOUIFA Ikram  
AIT-ESSAIH Abdelouahed

## Encadrement

Pr. MOHTARAM Noureddine