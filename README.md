# EcoVolt : prévision de consommation électrique

Prévoir la consommation de la prochaine heure à partir des 24 heures précédentes, avec un réseau LSTM.

## Résultats

| Mesure, sur les 10 830 dernières heures | Valeur |
|---|---|
| R² | 0,965 |
| Erreur moyenne, sur l'échelle de 0 à 1 | 0,0192 |
| RMSE, sur l'échelle de 0 à 1 | 0,0281 |

Ramenée à l'étendue des données (de 2 922 à 9 615), l'erreur moyenne représente environ 129 unités de consommation.

## Méthode

- 54 170 heures, de janvier 2019 à mars 2025, avec la consommation, la production totale et sept sources d'énergie.
- Découpage dans l'ordre du temps : 80 % pour l'entraînement, 20 % pour le test, sans mélange.
- Une couche LSTM de 128 unités, une couche dense de 64, `Dropout` de 20 %, arrêt anticipé.

## Démarrage

```bash
git clone https://github.com/manalfarouq/EcoVolt-LoadForecast-LSTM.git
cd EcoVolt-LoadForecast-LSTM
pip install -r requirements.txt jupyter
jupyter notebook notebooks/ecovolt_prediction.ipynb
```

Le fichier `data/dataset.csv` n'est pas versionné. Colonnes attendues : `DateTime`, `Consumption`, `Production`, `Nuclear`, `Wind`, `Hydroelectric`, `Oil and Gas`, `Coal`, `Solar` et `Biomass`.

## Limites

- Pas de comparaison avec une règle simple (« même consommation que l'heure précédente ») : sur une heure, elle peut déjà donner un bon score.
- La normalisation est calculée sur toutes les données, test compris : le score est un peu optimiste.
