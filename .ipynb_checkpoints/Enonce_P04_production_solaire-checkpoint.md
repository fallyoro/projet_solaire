# P04 — Prévoir la production journalière d’une installation photovoltaïque

## 1. Finalité du projet

Vous devez construire une **démarche complète de régression supervisée** permettant d'estimer **`energie_kwh_jour`**, exprimé en **kWh/jour**. L'objectif n'est pas seulement d'obtenir une faible erreur : vous devez montrer que vous comprenez le contrat de prédiction, la préparation des données, la séparation apprentissage/validation/test, le rôle des résidus, les métriques et les limites de l'interprétation.

Le fichier fourni est **entièrement synthétique et volontairement sale**. Il contient 1,910 lignes et 12 colonnes. Aucune ligne ne décrit une personne, une entreprise ou une installation réelle.

## 2. Question de prédiction

**Question :** quelle valeur de `energie_kwh_jour` peut-on estimer pour une nouvelle observation ?

- **Unité d'observation :** une installation × un jour.
- **Cible y :** `energie_kwh_jour`.
- **Unité de la cible :** kWh/jour.
- **Moment exact de prédiction :** le matin, avec la configuration du site et les variables météorologiques prévues/mesurées autorisées.

Avant tout code, rédigez une phrase complète définissant `y`, l'unité d'une ligne et le moment où les variables doivent être disponibles. Toute colonne connue seulement après ce moment doit être considérée comme une fuite potentielle.

## 3. Dictionnaire du fichier

| Colonne | Type / unité | Sens pédagogique | Rôle à examiner |
|---|---|---|---|
| `date` | date | jour | temps |
| `site_id` | groupe | installation | groupe |
| `region` | catégorie | région | X |
| `puissance_kwc` | kWc | puissance installée | X |
| `irradiation_kwh_m2` | kWh/m² | irradiation journalière | X |
| `temperature_c` | °C | température moyenne | X |
| `nebulosite_pct` | % | couverture nuageuse | X |
| `age_installation_ans` | ans | âge du système | X |
| `orientation` | catégorie | orientation panneaux | X |
| `inclinaison_deg` | degrés | inclinaison | X |
| `indice_poussiere` | indice | niveau de salissure | X |
| `energie_kwh_jour` | kWh/jour | énergie produite | y |

Le dictionnaire décrit l'intention du jeu. Vous devez vérifier que les valeurs du CSV respectent réellement ces conventions.

## 4. Pourquoi le fichier est volontairement « sale »

Le jeu oblige à effectuer un véritable prétraitement. Vous devez notamment rechercher :
- dates hétérogènes
- kWh/kWc dans les cellules
- pourcentages texte
- irradiation ou température impossible
- doublons site-date
- valeurs manquantes

Ne supprimez pas une ligne uniquement parce qu'elle paraît surprenante. Distinguez : erreur impossible, valeur rare mais plausible, valeur manquante, doublon, conflit d'identifiant et observation extrême.

## 5. Travail demandé — étape 1 : audit et contrat de données

1. Charger le CSV sans corriger silencieusement les types.
2. Afficher dimensions, noms de colonnes, types détectés et premières lignes.
3. Vérifier les identifiants, doublons exacts et doublons conflictuels.
4. Quantifier les valeurs manquantes par colonne.
5. Détecter les représentations incohérentes des catégories.
6. Convertir les dates, unités et nombres écrits en texte.
7. Définir des règles de plausibilité avant de modifier les valeurs impossibles.
8. Vérifier la cible : type, unité, valeurs manquantes, asymétrie et valeurs extrêmes.
9. Rédiger une table « variable — sens — unité — disponibilité — rôle X/y/id/groupe/temps ».
10. Identifier explicitement les colonnes qui ne doivent pas entrer dans `X`.

**Livrable intermédiaire :** un rapport de qualité des données avec, pour chaque correction, le problème observé, la règle appliquée et le nombre de lignes concernées.

## 6. Travail demandé — étape 2 : exploration avant modélisation

- Produire des statistiques descriptives dans les unités métier.
- Tracer au moins deux nuages de points entre variables quantitatives et la cible.
- Comparer la distribution de la cible par au moins une catégorie.
- Examiner les corrélations entre variables numériques sans les confondre avec une relation causale.
- Vérifier les échelles et expliquer pourquoi une corrélation forte n'est pas automatiquement une preuve qu'une variable doit être conservée.
- Repérer les situations de non-linéarité, multicolinéarité, hétéroscédasticité ou groupes dépendants si elles apparaissent.

## 7. Travail demandé — étape 3 : séparation des données

Le protocole retenu pour ce projet est : **TimeSeriesSplit ou découpage chronologique strict**.

Vous devez justifier ce choix en répondant à la question : « quel futur usage voulons-nous simuler ? ». Le test final doit être réservé avant toute sélection de modèle. Si un prétraitement apprend une médiane, une moyenne, un écart-type, des catégories ou des paramètres, il doit être appris uniquement dans l'entraînement du pli correspondant.

## 8. Travail demandé — étape 4 : Pipeline de prétraitement

Construisez un `Pipeline`/`ColumnTransformer` qui, selon les colonnes :

- impute les variables numériques avec une règle apprise sur le train ;
- standardise les variables numériques lorsqu'un modèle régularisé le nécessite ;
- impute les catégories puis les transforme par `OneHotEncoder` ;
- tolère les catégories inconnues techniquement tout en signalant leur présence ;
- conserve exactement les mêmes transformations en validation et en test ;
- n'utilise jamais la cible ou une variable indisponible au moment de prédire.

Expliquez la différence entre **construire** le Pipeline, **fit** qui apprend des paramètres et **transform/predict** qui réutilisent ces paramètres.

## 9. Travail demandé — étape 5 : modèle de référence

Construisez une baseline qui prédit une valeur constante apprise à partir du train, par exemple la médiane. Calculez sa MAE en validation. Cette référence est obligatoire : un modèle complexe doit démontrer qu'il apporte un gain par rapport à une règle simple.

## 10. Travail demandé — étape 6 : modèles à comparer

Comparez au minimum : **Référence médiane, LinearRegression, Ridge, PolynomialFeatures+Ridge, RandomForestRegressor**.

Utilisez les mêmes plis et la même métrique de sélection. Pour Ridge/Lasso/ElasticNet, les paramètres de régularisation doivent être choisis par validation et les variables numériques doivent être mises sur des échelles cohérentes. Pour les modèles plus souples, contrôlez le risque de sur-apprentissage.

**Critère principal conseillé :** MAE moyenne en validation, car elle revient directement à l'unité métier de la cible. Conservez aussi RMSE et R² comme diagnostics complémentaires.

## 11. Travail demandé — étape 7 : comprendre les erreurs

Pour chaque candidat important :

- calculer les prédictions ;
- définir le résidu comme `y_observé - y_prédit` ;
- calculer MAE, MSE, RMSE et R² ;
- expliquer pourquoi MAE et RMSE n'accordent pas le même poids aux grandes erreurs ;
- tracer résidus vs prédictions ;
- vérifier si les résidus gardent une structure, une courbure ou un effet d'entonnoir ;
- analyser les plus grandes erreurs individuellement ;
- calculer au moins un diagnostic d'erreur par sous-groupe pertinent.

## 12. Travail demandé — étape 8 : sélection puis test final

1. Écrire la règle de choix **avant** d'ouvrir le test.
2. Retenir le modèle / réglage selon la validation.
3. Réapprendre la procédure retenue sur les données de développement autorisées.
4. Ouvrir le test une seule fois.
5. Rapporter MAE, RMSE et R² du test ainsi que la baseline.
6. Quantifier le gain en unité métier, pas seulement par un pourcentage abstrait.
7. Si le test déçoit, documenter le résultat sans retoucher le modèle sur le même test.

## 13. Analyse spécifique à ce projet

courbure température-rendement, interactions irradiation×puissance, dérive temporelle, résidus saisonniers.

**Exigence supplémentaire :** comparaison des erreurs par site et par saison; graphique chronologique test.

## 14. Interprétation

Si vous présentez des coefficients, indiquez leur unité et l'échelle des variables. La phrase « toutes choses égales par ailleurs » décrit une comparaison à l'intérieur du modèle ; elle ne transforme pas un coefficient en preuve causale. Pour les catégories, identifiez la catégorie de référence avant toute interprétation.

## 15. Prédiction d'un nouveau cas

Construisez un petit `DataFrame` contenant au moins trois nouveaux cas plausibles, appliquez le Pipeline final et présentez chaque prédiction dans l'unité métier. Signalez tout cas hors du domaine observé du train.

## 16. Livrables attendus

1. Notebook Jupyter exécutable de bout en bout.
2. Version nettoyée du jeu ou script reproductible de nettoyage.
3. Rapport de qualité des données.
4. Tableau de comparaison des modèles et plis de validation.
5. Métriques finales de test : MAE, RMSE, R² et baseline.
6. Graphiques : au minimum réel-prédit et résidus-prédictions.
7. Tableau des 10 plus grandes erreurs du test.
8. Analyse par sous-groupe.
9. Trois prédictions de nouveaux cas.
10. Conclusion rédigée : performance, limites, domaine d'utilisation et améliorations possibles.


## 17. Erreurs méthodologiques majeures

Seront fortement pénalisés : utilisation du test pour choisir le modèle, prétraitement appris sur tout le fichier, identifiant utilisé comme variable quantitative sans justification, fuite d'information, suppression arbitraire des outliers, présentation de R² comme « pourcentage de prédictions exactes », interprétation causale d'un coefficient prédictif, et absence de baseline.

---
**Données synthétiques à but exclusivement pédagogique.** Les montants, durées, rendements, consommations et localisations ne décrivent aucune situation réelle.
