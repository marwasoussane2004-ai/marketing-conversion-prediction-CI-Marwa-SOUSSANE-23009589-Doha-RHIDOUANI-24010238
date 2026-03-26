# Prédiction du taux de conversion d'une campagne marketing digital sur un marché international cible

------------------------------------------------------------------------

# I. INTRODUCTION

## I.1 Contexte et problématique

Le e-commerce connaît une croissance rapide à l'échelle mondiale. Les
entreprises utilisent le marketing digital pour générer du trafic sur
leurs plateformes. Malgré ces investissements, le taux de conversion
reste faible.

Dans la majorité des cas, moins de 5 % des visiteurs deviennent des
acheteurs. Cela signifie que la majorité du budget marketing n'est pas
optimisée.

Dans un contexte international, la situation devient plus complexe.
Chaque marché possède ses propres comportements d'achat. Le pays, le
pouvoir d'achat, la langue et les habitudes numériques influencent
directement la décision d'achat.

Un utilisateur provenant d'un moteur de recherche peut avoir une
intention d'achat plus forte qu'un utilisateur venant d'une publicité.
De même, un utilisateur mobile peut abandonner plus facilement son
parcours qu'un utilisateur desktop.

Le problème étudié est la prédiction du taux de conversion à partir de
données comportementales et marketing.

------------------------------------------------------------------------

## I.2 Objectifs du projet

Ce projet vise à construire un modèle de régression capable de prédire
le taux de conversion.

Il permet d'identifier les variables qui influencent la conversion.

Il permet aussi de comparer plusieurs modèles afin de sélectionner le
plus performant.

Enfin, il fournit des recommandations concrètes pour améliorer les
campagnes marketing internationales.

------------------------------------------------------------------------

## I.3 Méthodologie adoptée

Le projet suit les étapes suivantes.

Collecte des données\
Analyse exploratoire\
Prétraitement\
Modélisation\
Évaluation\
Interprétation

Les modèles testés sont

Régression linéaire\
Random Forest\
Gradient Boosting

------------------------------------------------------------------------

# II. DÉVELOPPEMENT

## II.1 Présentation du dataset

Le dataset utilisé est Online Shoppers Intention.

Il contient des données sur le comportement des utilisateurs sur un site
e-commerce.

Des variables ont été ajoutées pour simuler un contexte international

country\
traffic_source\
product_price

La variable cible est

conversion_rate

Elle est calculée à partir de la variable Revenue

0 signifie pas d'achat\
100 signifie achat

------------------------------------------------------------------------

## II.2 Exploration et Analyse des Données

### Distribution du taux de conversion

![Distribution](images/conversion_distribution.png)

La majorité des utilisateurs ne réalisent pas d'achat.

------------------------------------------------------------------------

### Conversion par pays

![Pays](images/conversion_country.png)

Le taux de conversion varie selon les pays.

Certains marchés présentent une meilleure performance.

------------------------------------------------------------------------

### Conversion par canal

![Canal](images/conversion_channel.png)

Le trafic organique montre une meilleure performance que les campagnes
payantes.

------------------------------------------------------------------------

### Pages produits et conversion

![Pages](images/pages_conversion.png)

Plus un utilisateur consulte de pages produits, plus la probabilité de
conversion augmente.

------------------------------------------------------------------------

### Matrice de corrélation

![Corr](images/correlation.png)

Certaines variables présentent une corrélation forte avec la conversion.

------------------------------------------------------------------------

## II.3 Prétraitement des Données

Les variables catégorielles ont été transformées en variables
numériques.

Les données ont été nettoyées pour supprimer les incohérences.

Les variables les plus pertinentes ont été sélectionnées.

Les données ont été divisées en deux ensembles

données d'entraînement\
données de test

------------------------------------------------------------------------

## II.4 Modèles de Machine Learning

Trois modèles ont été testés.

La régression linéaire donne des résultats limités. Elle ne capture pas
les relations complexes.

Random Forest améliore les performances grâce à une meilleure gestion
des interactions entre variables.

Gradient Boosting offre les meilleurs résultats. Il améliore
progressivement les prédictions en corrigeant les erreurs.

------------------------------------------------------------------------

## II.5 Importance des variables

![Importance](images/feature_importance.png)

Les variables les plus importantes sont

ProductRelated\
BounceRates\
PageValues\
country\
traffic_source

------------------------------------------------------------------------

# III. RÉSULTATS ET DISCUSSION

## III.1 Tableau comparatif

  Modèle                RMSE     R²
  --------------------- -------- --------
  Régression linéaire   élevé    faible
  Random Forest         moyen    bon
  Gradient Boosting     faible   élevé

Le modèle Gradient Boosting est le plus performant.

------------------------------------------------------------------------

## III.2 Analyse

Le comportement utilisateur influence fortement la conversion.

Les variables marketing comme le pays et le canal ont aussi un impact
important.

Une stratégie globale ne permet pas d'optimiser les résultats.

------------------------------------------------------------------------

## III.3 Limites

Certaines variables ont été simulées.

Les données ne couvrent pas tous les marchés internationaux.

Certaines dimensions comme l'expérience utilisateur ne sont pas
incluses.

------------------------------------------------------------------------

# IV. RECOMMANDATIONS

Adapter les campagnes selon le pays

Optimiser l'expérience mobile

Renforcer le SEO

Adapter les prix selon le marché

Analyser le comportement utilisateur pour améliorer l'engagement

------------------------------------------------------------------------

# V. CONCLUSION

La prédiction du taux de conversion permet d'améliorer la performance
des campagnes marketing.

Les variables comportementales et marketing influencent directement les
résultats.

Une stratégie adaptée à chaque marché permet d'augmenter le taux de
conversion.

------------------------------------------------------------------------

# CODE COMPLET GOOGLE COLAB

``` python
# code inclus ici
```
