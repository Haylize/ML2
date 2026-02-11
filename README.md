# ML2
Project on Stock Price Prediction



**Glossaire des termes clés**
| Terme / Concept                              | Signification / Définition                                                      | Utilité pour le projet                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Open / High / Low / Close                    | Prix d’ouverture, plus haut, plus bas, et clôture d’une action pour une journée | Base pour visualisation, calcul de rendements et features pour le modèle   |
| Adjusted Close                               | Prix de clôture ajusté pour dividendes, splits et autres événements             | Permet de calculer des rendements cohérents dans le temps                  |
| Volume                                       | Nombre d’actions échangées                                                      | Indicateur de liquidité et d’activité du marché                            |
| Rendement quotidien                          | Variation relative du prix d’un jour à l’autre                                  | Plus stable que le prix brut, utilisé comme target ou feature pour modèles |
| Rendement cumulés                            | Somme ou produit des rendements sur plusieurs jours                             | Mesure de performance globale, utile pour backtesting                      |
| Volatilité                                   | Intensité des variations des prix, souvent annualisée                           | Évaluer risque et niveau de bruit pour le modèle                           |
| Drawdown                                     | Baisse maximale depuis le dernier sommet                                        | Évaluer le risque extrême et stabilité du stock                            |
| Moyenne mobile (MA30, MA100)                 | Moyenne des prix sur X jours                                                    | Lissage des fluctuations pour détecter tendances et cycles                 |
| Clustering de volatilité                     | Tendance des jours calmes ou agités à se regrouper                              | Permet de capturer des patterns de marché récurrents                       |
| Fat tails / queues épaisses                  | Fréquence plus élevée d’événements extrêmes que la normale                      | Aide à gérer des chocs dans le modèle (ex: crashs boursiers)               |
| Momentum / Force de tendance                 | Direction et vitesse du changement des prix                                     | Peut servir de feature pour prédire continuation de tendance               |
| RSI (Relative Strength Index)                | Indicateur technique mesurant surachat/survente                                 | Peut aider à détecter retournements potentiels                             |
| MACD (Moving Average Convergence Divergence) | Indicateur de tendance basé sur moyennes mobiles                                | Feature avancée pour capturer dynamique du marché                          |
| Non-stationarité                             | Série dont moyenne/variance changent dans le temps                              | Important à corriger (différenciation, log returns) pour la modélisation   |
| Overfitting / Surapprentissage               | Modèle qui mémorise le passé sans généraliser                                   | À éviter avec régularisation, validation croisée, et features robustes     |
| Exogenous factors / Variables externes       | Nouvelles, indicateurs économiques, taux d’intérêt                              | Permettent d’améliorer la précision au-delà des patterns historiques       |
| MultiIndex (yfinance)                        | Structure pandas pour gérer plusieurs tickers ou types de prix                  | Facilite l’analyse multi-stock et l’extraction de données                  |
