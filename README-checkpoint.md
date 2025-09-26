# Détection du diabète avec la Data Science
> Analyse de données médicales pour identifier les facteurs associés au diabète et tester des modèles prédictifs.

## Description
Ce projet a pour objectif d’analyser des données médicales afin d’identifier les principaux facteurs associés au diabète et de tester des modèles prédictifs pour aider au dépistage précoce.

## Jeu de données
Le jeu de données utilisé provient du **Pima Indians Diabetes Database**, une base publique de référence en recherche médicale.  
Il contient **768 observations**, chaque ligne représentant une patiente, avec les variables suivantes :

- Nombre de grossesses  
- Taux de glucose  
- Pression artérielle  
- Épaisseur du pli cutané  
- Taux d’insuline  
- Indice de masse corporelle (IMC)  
- Antécédents familiaux (Diabetes Pedigree Function)  
- Âge  
- Outcome (0 = non diabétique, 1 = diabétique)  

## Méthodologie
L’analyse a suivi plusieurs étapes :  

1. **Exploration des données** : histogrammes, boxplots et corrélations pour comprendre les tendances principales.  
2. **Prétraitement** : séparation en ensembles d’entraînement et de test, normalisation des variables.  
3. **Modélisation** : mise en place de deux modèles :
   - Régression logistique  
   - Forêt aléatoire (Random Forest)  
4. **Évaluation** : comparaison des modèles à l’aide de métriques comme l’accuracy, le rappel, le F1-score et l’AUC.  

## Résultats principaux
- Les patientes diabétiques présentent en moyenne un **taux de glucose plus élevé**, un **IMC plus important** et sont **plus âgées** que les non-diabétiques.  
- Les corrélations montrent que le **glucose, l’IMC et l’âge** sont les facteurs les plus liés au diabète.  
- Le modèle **Random Forest** obtient de meilleures performances que la régression logistique pour la prédiction.  

## Conclusion et recommandations
Ce projet illustre comment la **data science** peut contribuer au dépistage précoce du diabète et soutenir les professionnels de santé.  

- Les résultats suggèrent que la surveillance de la **glycémie, du poids et de l’âge** est essentielle dans la prévention.  
- Cependant, ce modèle ne remplace pas un **diagnostic médical** et doit être considéré comme un **outil complémentaire**.  

### Améliorations futures
- Enrichir le dataset avec d’autres variables (habitudes alimentaires, activité physique, antécédents médicaux).  
- Tester des modèles plus avancés pour affiner la prédiction.  

## Contact
Christie Feliza Maguelonne ANILUS – aniluschristie@gmail.com  
Lien vers le projet : [https://github.com/Christie-Anilus/diabetes_project](https://github.com/Christie-Anilus/diabetes_project)
