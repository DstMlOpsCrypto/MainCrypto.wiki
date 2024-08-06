
## Introduction
Le bitcoin est une monnaie électronique introduite en 2008 par [Nakamoto](https://bitcoin.org/bitcoin.pdf).

Elle est rendu possible par la technologie blockchain et permet d'effectuer des transactions de pair à pair sécurisées par la cryptographie.

Le **bitcoin (BTC)** est aujourd'hui la crypto-monnaies la plus importante et la plus utilisée. Il est utilisé dans de nombreuses activités financières et commerciales. 

La prévision des prix des crypto-monnaies sont cruciales pour les investisseurs et les universitaires dans ce secteur en raison de la volatilité fréquente du prix de cette monnaie.

La prédiction du prix des crypto-monnaies est un problème de prédiction de séries temporelles. Le pas de temps choisi pour le projet est un **intervalle régulier d'un jour pour une prédiction à court terme du prix**.

## Prédiction du prix des cryptomonnaies

Les algorithmes de Machine Learning (ML) ont été largement utilisés dans la littérature prédictive des séries temporelles. En raison de l'extrême volatilité et l'absence de saisonnalité du marché du bitcoin, les méthodes linéaires de prédiction du prix se sont avérées infructueuses.

Des études scientifiques ont montré que les modèles de Deep Learning (réseaux neuronaux récurrents (RNN), classificateurs à renforcement de gradient (GBC)) étaient particulièrement adaptés pour prédire le comportement du marché du bitcoin à court terme et que les variables techniques d'entrées telles que le prix passé, l’évolution des retours sur investissement du bitcoin dans le temps, les caractéristiques de sa blockchain (comme que le nombre de transactions BTC) étaient le plus impactants sur cette prédiction à court terme.

D'autres variables prédictive comme le cours de l'indice MSCI World, du SP500, du Nasdaq, le cours de l'or ou du baril de pétrole peuvent aussi être utilisées
Plusieurs études ont conclu que le modèle LSTM était le plus performant en terme de prédiction avec des métriques telles que Root Mean Squared Error (RMSE), Mean Absolute Error (MAE), Mean Squared Error (MSE) et R-squared score (R2). ([exemple](https://thesai.org/Downloads/Volume14No8/Paper_37-Prediction_of_Cryptocurrency_Price_using_Time_Series_Data.pdf))

D'autres études ont introduit en tant que variables prédictives les sentiments de sa communauté par le biais de l'analyse sentimentale (identification et à la classification des sentiments exprimés dans un texte en langage naturel.[Philippas et al.(2019)](https://www.sciencedirect.com/science/article/abs/pii/S1544612319300558), avec des outils comme VADER ou TextBlob, ou des modèles de machine learning pour analyser le sentiment des tweets) en soutenant l'idée que les prix du bitcoin sont déterminés par le sentiment de la communauté bitcoin dans les réseaux sociaux. Ces variables semblent prendre de l'importance pour la prédiction à moyen et long terme du bitcoin.


Des sources telles que Twitter (**API Twitter**: ex tweets contenant des mots-clés pertinents comme "Bitcoin", "BTC", "crypto", etc) ou Google Trends (**Google Trend API**) ont été utilisées (endances de recherche comme indicateur de l'intérêt et de l'engagement de la communauté).

Modèle et variables prédictives
Le modèle retenu en première intention dans le cadre de ce projet est un réseau neuronal récurrent de type LSTM. La variable prédictive utilisée sera le prix passé du bitcoin (valeur de clotûre journalière), auquel pourra être éventuellement associée d'autres varables techniques telle que le volume de transaction.
La temporalité et l'objectif du projet sont telles que l'analyse de sentiment et de tendance ne seront pas mise en oeuvre d'autant plus qu'il s'agit d'une prédiction à un jour.

## Conclusion

Le modèle retenu en première intention dans le cadre de ce projet est un réseau neuronal récurrent de type LSTM. La variable prédictive utilisée sera le prix passé du bitcoin (valeur de clotûre journalière), auquel pourra être éventuellement associée d'autres varables techniques telle que le volume de transaction.
La temporalité et l'objectif du projet sont telles que l'analyse de sentiment et de tendance ne seront pas mise en oeuvre d'autant plus qu'il s'agit d'une prédiction à un jour.


## Exemples de projets similaires et d'articles scientifiques

![Tableau1](pictures/exemples_modeles.png)

[Lien n°1](https://github.com/Ali619/Bitcoin-Price-Prediction-LSTM/blob/master/Bitcoin_Price_Prediction.ipyn)
[Lien n°2](https://colab.research.google.com/drive/1wWvtA5RC6-is6J8W86wzK52Knr3N1Xbm#scrollTo=mU4B3eNtLpgH)
[Lien n°3](https://towardsdatascience.com/cryptocurrency-price-prediction-using-lstms-tensorflow-for-hackers-part-iii-264fcdbccd3f)
[Lien n°4](https://github.com/Marco75116/-Cryptocurrency_Price_Prediction/blob/main/LSTM.ipynb)
[Lien n°5](https://www.kaggle.com/code/meetnagadia/bitcoin-price-prediction-using-lstm)
[Lien n°6](https://thesai.org/Downloads/Volume14No8/Paper_37-Prediction_of_Cryptocurrency_Price_using_Time_Series_Data.pdf)
[Lien n°7](https://management-datascience.org/articles/20456/)
[Lien n°8](https://www.sciencedirect.com/science/article/pii/S2405918821000027)

![Tableau2](pictures/tableau_variables.png)