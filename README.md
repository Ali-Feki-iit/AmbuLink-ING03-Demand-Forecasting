# AmbuLink ING-03 — Prévision de la demande de missions par zone

## 1. Présentation du projet

Dans le cadre du test technique **ING-03 – Analyse prédictive et positionnement de la flotte**, j’ai réalisé une petite étude de prévision de la demande de missions pour quatre zones.

L’objectif était de construire un jeu de données fictif couvrant trois mois, d’analyser son contenu, puis d’estimer le nombre de missions attendu pendant la semaine suivante pour chaque zone. Je voulais surtout suivre une démarche compréhensible, reproductible et cohérente avec le besoin présenté dans le sujet.

> **Important :** les données utilisées dans ce projet sont entièrement synthétiques. Elles ont été générées pour réaliser le test et ne représentent pas l’historique réel d’AmbuLink. Les prévisions sont donc des résultats expérimentaux sur ces données fictives, pas des prévisions opérationnelles.

## 2. Objectif et périmètre

Le sujet demande de :

- générer un fichier CSV contenant trois mois de missions fictives avec une date, une heure et une zone ;
- prédire le nombre de missions de la semaine suivante par zone ;
- présenter un graphique ;
- expliquer le choix de la méthode utilisée.

J’ai donc organisé le travail en plusieurs étapes : génération des données, vérification de leur qualité, analyse exploratoire, préparation des séries quotidiennes, création des variables, comparaison des modèles, puis production des prévisions et des graphiques.

## 3. Organisation du dépôt

Structure recommandée :

```text
AmbuLink-ING03/
├── data/
│   └── missions.csv
├── notebooks/
│   └── demand_forecasting.ipynb
├── outputs/
│   └── figures/
│       ├── weekly_forecast_by_zone.png
│       └── weekly_total_by_zone.png
├── README.md
└── requirements.txt
```

- `data/missions.csv` : données synthétiques générées pour l’étude.
- `notebooks/demand_forecasting.ipynb` : démarche complète, cellules de code, analyses et résultats.
- `outputs/figures/` : graphiques produits par le notebook.
- `README.md` : présentation et explication générale du projet.
- `requirements.txt` : bibliothèques nécessaires à l’exécution.

Les noms des fichiers d’images doivent être adaptés si les fichiers enregistrés dans le projet portent des noms différents.

## 4. Génération des données

### 4.1 Période et périmètre

J’ai choisi une période allant du **1er septembre 2026 au 30 novembre 2026**, soit 91 jours, correspondant à 13 semaines.

Le jeu de données contient quatre zones : `Z01`, `Z02`, `Z03` et `Z04`.

La semaine à prévoir est celle du **1er au 7 décembre 2026**.

### 4.2 Pourquoi des données synthétiques ?

Le sujet demande explicitement de générer des missions fictives. J’ai donc construit une simulation contrôlée plutôt que de présenter des données inventées comme des données réelles.

Cette approche permet de produire un jeu de données cohérent et de tester toute la chaîne de traitement. En revanche, les résultats dépendent nécessairement des hypothèses choisies pour générer les missions.

### 4.3 Hypothèses de génération

Pour construire les données, j’ai retenu les hypothèses suivantes :

- **Demande globalement stable :** je n’ai pas imposé de tendance générale à la hausse ou à la baisse sur les trois mois.
- **Répartition entre les zones :** j’ai défini des proportions cibles différentes afin de simuler des volumes de demande inégaux : environ 35 % pour Z01, 30 % pour Z02, 20 % pour Z03 et 15 % pour Z04.
- **Répartition horaire pondérée :** la demande est répartie entre quatre périodes de la journée : nuit (10 %), matin (25 %), après-midi (40 %) et soirée (25 %).
- **Variation selon le jour de la semaine :** des coefficients modulent légèrement la demande selon le jour, tout en conservant une moyenne globale égale à 1.
- **Génération par loi de Poisson :** j’ai utilisé une loi de Poisson pour simuler un nombre entier de missions par intervalle. Ce choix est adapté à une simulation de comptage, mais il ne prouve pas que la demande réelle suit cette loi.
- **Reproductibilité :** une graine aléatoire fixe (`random_state` / `seed = 42`) permet de reproduire la même génération.

Ces paramètres sont des hypothèses de simulation. Ils ne doivent pas être interprétés comme des statistiques observées chez AmbuLink.

### 4.4 Résultat de la génération

Le fichier généré contient :

- **1 225 missions** ;
- **91 jours** ;
- **4 zones** ;
- les colonnes `date`, `time` et `zone`.

La répartition obtenue est légèrement différente des proportions cibles, ce qui est normal avec une génération aléatoire :

| Zone | Nombre de missions | Part observée |
|---|---:|---:|
| Z01 | 437 | 35,67 % |
| Z02 | 376 | 30,69 % |
| Z03 | 228 | 18,61 % |
| Z04 | 184 | 15,02 % |
| **Total** | **1 225** | **100 %** |

Je ne cherche pas à forcer exactement les proportions cibles : la variation observée fait partie de la simulation aléatoire.

## 5. Vérification de la qualité des données

Avant de faire une analyse ou d’entraîner un modèle, j’ai vérifié que le fichier était exploitable.

Les contrôles effectués portent notamment sur :

- l’absence de valeurs manquantes ;
- la validité des dates et leur présence dans la période définie ;
- le format des heures (`HH:MM`) ;
- l’appartenance de chaque mission à l’une des quatre zones attendues ;
- l’absence de doublons selon la règle d’unicité retenue (`date`, `time`, `zone`) ;
- la cohérence du nombre total de lignes.

Tous les contrôles qualité prévus ont été validés. Cette étape évite de construire les analyses et le modèle sur des données mal formées.

## 6. Analyse exploratoire (EDA)

J’ai ensuite étudié la répartition des missions pour mieux comprendre le jeu de données avant de choisir les variables du modèle.

Les analyses portent sur :

- le volume de missions par zone ;
- la distribution des missions selon l’heure ;
- la distribution selon le jour de la semaine ;
- l’évolution quotidienne du nombre de missions ;
- une moyenne mobile sur sept jours pour observer la tendance générale.

### Principales observations

- Z01 et Z02 représentent ensemble environ 66,36 % des missions générées.
- La période de l’après-midi est la plus représentée dans le jeu de données.
- Le vendredi présente le total le plus élevé dans l’échantillon observé, tandis que le dimanche présente le plus faible.
- La demande quotidienne varie d’un jour à l’autre, sans tendance générale nette à la hausse ou à la baisse.

Ces observations décrivent uniquement le jeu synthétique généré. Elles ne permettent pas de tirer des conclusions sur l’activité réelle d’AmbuLink.

### Pourquoi conserver l’heure si le modèle prédit par jour ?

L’heure fait partie du CSV demandé et elle est utile pour l’analyse exploratoire : elle permet de comprendre à quels moments de la journée les missions simulées sont les plus fréquentes.

Pour la prévision actuelle, j’ai choisi une cible quotidienne par zone. L’heure n’est donc pas directement utilisée comme variable du modèle. Une prévision horaire serait une autre formulation du problème, plus détaillée, qui pourrait être étudiée dans une évolution du projet.

## 7. Préparation des données pour la prévision

### 7.1 Passage des missions individuelles aux volumes quotidiens

Le CSV contient une ligne par mission. Or, la question métier porte sur le nombre de missions par zone et par jour.

J’ai donc regroupé les lignes par `date` et `zone` pour obtenir une variable cible appelée `mission_count`.

J’ai ensuite créé toutes les combinaisons possibles entre les 91 dates et les quatre zones. Lorsqu’une zone n’avait aucune mission un jour donné, son nombre de missions a été fixé à zéro. Cette étape est importante : une absence de ligne dans les données agrégées doit représenter zéro mission, et non une journée oubliée.

Le tableau agrégé contient donc **91 × 4 = 364 lignes** et la somme des comptages reste égale à 1 225.

### 7.2 Variables explicatives

Pour la version finale du modèle, les variables utilisées sont :

| Variable | Signification | Pourquoi l’utiliser ? |
|---|---|---|
| `day_of_week` | Jour de la semaine, de 0 à 6 | La demande peut varier selon le jour. |
| `month` | Mois de l’observation | Fournit une information calendaire. |
| `is_weekend` | Indique le week-end | Permet de distinguer les jours ouvrés du week-end. |
| `lag_7` | Nombre de missions observé sept jours auparavant dans la même zone | Capture une répétition hebdomadaire éventuelle. |
| `lag_14` | Nombre de missions observé quatorze jours auparavant dans la même zone | Apporte un deuxième repère historique hebdomadaire. |

La variable à prédire est `mission_count`.

Les variables de retard (`lag`) sont calculées séparément pour chaque zone. Il est essentiel de les décaler dans le temps afin que chaque observation utilise uniquement des informations qui auraient été connues au moment de la prévision.

Des variables supplémentaires, comme `lag_1` ou une moyenne mobile, ont été examinées pendant la préparation. La version finale décrite ici repose sur les cinq variables listées dans le tableau.

### 7.3 Pourquoi ne pas encoder toutes les colonnes ?

Les variables `day_of_week`, `month`, `is_weekend`, `lag_7` et `lag_14` sont déjà numériques. Elles n’ont donc pas besoin d’un encodage catégoriel pour être acceptées par Random Forest.

La colonne `zone`, en revanche, est catégorielle. J’ai étudié deux possibilités : ne pas l’ajouter comme variable et l’ajouter avec un encodage One-Hot. La comparaison est détaillée dans la section consacrée aux expérimentations.

## 8. Découpage chronologique : éviter de mélanger passé et futur

Pour une prévision temporelle, un découpage aléatoire classique n’est pas adapté : il pourrait placer des dates futures dans l’entraînement et des dates passées dans la validation.

J’ai donc choisi un découpage chronologique :

| Ensemble | Période | Nombre de lignes après préparation |
|---|---|---:|
| Entraînement | Jusqu’au 16 novembre 2026 | 252 |
| Validation | Du 17 au 23 novembre 2026 | 28 |
| Test | Du 24 au 30 novembre 2026 | 28 |
| **Total** | | **308** |

Les 14 premiers jours de chaque zone servent à construire les variables historiques nécessaires, notamment `lag_14`. Les 56 lignes correspondantes sont donc retirées du jeu prêt pour l’apprentissage : 14 jours × 4 zones.

- **Train** sert à ajuster le modèle.
- **Validation** sert à comparer les approches et à prendre les décisions de modélisation.
- **Test** sert à évaluer la solution retenue sur une période chronologiquement postérieure, sans l’utiliser pour choisir le modèle.

Ce découpage reproduit mieux la logique réelle d’une prévision : apprendre sur le passé et évaluer sur une période ultérieure.

## 9. Modèles étudiés

### 9.1 Baseline : Seasonal Naive

Avant d’utiliser un modèle de Machine Learning, j’ai défini une méthode de référence simple :

\[
\widehat{y}_{z,t} = y_{z,t-7}
\]

Autrement dit, pour une zone donnée, la prévision d’un jour est égale au nombre de missions observé sept jours auparavant dans cette même zone.

**Pourquoi commencer par une baseline ?**

Un modèle complexe n’est utile que s’il apporte un gain par rapport à une méthode simple. La baseline donne donc un point de comparaison concret. Elle est également facile à expliquer et à reproduire.

### 9.2 Random Forest Regressor

J’ai ensuite utilisé `RandomForestRegressor`.

Random Forest construit plusieurs arbres de décision et combine leurs prédictions. Cette méthode permet de modéliser des relations non linéaires entre les variables calendaires, les observations historiques et le nombre de missions.

Je l’ai retenue comme candidat parce qu’elle :

- peut modéliser des relations qui ne sont pas strictement linéaires ;
- demande peu de prétraitement pour les variables numériques ;
- constitue une approche de Machine Learning classique et relativement simple à mettre en œuvre ;
- permet une comparaison directe avec la baseline.

Je ne présente pas Random Forest comme le meilleur modèle possible pour toutes les séries temporelles. Le choix est fondé sur les résultats obtenus dans cette expérimentation et sur le périmètre du test.

## 10. Expérimentation sur l'encodage de la zone

J’ai voulu vérifier si le modèle pouvait améliorer ses résultats en recevant explicitement l’identité de la zone.

Pour cela, j’ai testé une deuxième version avec `OneHotEncoder` sur `zone`. Les quatre catégories sont transformées en indicateurs binaires : une colonne pour Z01, une pour Z02, une pour Z03 et une pour Z04.

L’encodeur est intégré dans un pipeline Scikit-learn et ajusté uniquement sur les données d’entraînement. La transformation appliquée à la validation et au test est ainsi cohérente avec celle apprise sur le train.

### Résultats globaux

| Modèle | MAE validation | MAE test |
|---|---:|---:|
| Random Forest sans encodage de zone | **1,6500** | **1,5897** |
| Random Forest avec One-Hot Encoding | 1,7289 | 1,7356 |

La MAE est l’erreur absolue moyenne. Elle mesure l’écart moyen entre les valeurs prédites et les valeurs réelles, dans la même unité que la cible, ici le nombre de missions par zone et par jour. Plus elle est faible, mieux c’est.

### Résultats par zone sur le jeu de test

| Zone | MAE sans encodage | MAE avec encodage |
|---|---:|---:|
| Z01 | **2,0738** | 2,3249 |
| Z02 | **1,3620** | 1,6020 |
| Z03 | 1,9287 | **1,5844** |
| Z04 | **0,9943** | 1,4310 |

L’encodage améliore le résultat de Z03, mais dégrade celui des trois autres zones. La MAE globale est également plus élevée avec l’encodage.

### Décision

J’ai retenu le Random Forest **sans One-Hot Encoding de `zone`**, car il obtient les meilleures MAE globales sur la validation et le test.

Cela ne signifie pas que l’encodage est inutile en général. Cela signifie simplement que, dans cette expérience et avec ces données, son ajout n’a pas amélioré la performance globale.

Les variables `lag_7` et `lag_14` étant calculées séparément pour chaque zone, elles contiennent déjà une partie de l’information historique propre à chaque zone. Cela peut contribuer à expliquer pourquoi l’ajout de la variable `zone` n’a pas apporté de gain global. Cette explication reste une interprétation plausible, et non une causalité démontrée par l’expérience.

## 11. Évaluation du modèle retenu

Les résultats obtenus sont :

| Jeu | Seasonal Naive MAE | Random Forest MAE |
|---|---:|---:|
| Validation | 1,7500 | **1,6500** |
| Test | 1,7857 | **1,5897** |

Sur le jeu de test, le Random Forest obtient une MAE plus faible que la baseline. C’est un résultat encourageant : il montre que, sur la période test synthétique, le modèle fait mieux que la règle consistant à reprendre la valeur de la semaine précédente.

Il faut toutefois interpréter ce résultat avec prudence :

- le jeu de test ne contient que 28 observations (7 jours × 4 zones) ;
- les données sont synthétiques et dépendent des hypothèses de génération ;
- une seule période de test hebdomadaire ne suffit pas à démontrer une performance stable dans le temps ;
- ces résultats ne garantissent pas les performances sur des données réelles.

### Overfitting et underfitting

Les MAE de validation et de test sont proches, ce qui ne montre pas de dégradation évidente entre ces deux périodes. Cependant, cela ne suffit pas à conclure définitivement que le modèle ne fait pas d’overfitting.

Pour étudier ce point de manière plus complète, il faut également calculer la MAE sur l’entraînement avec le modèle correspondant au même protocole d’évaluation, puis examiner l’écart entre train et validation. Il faut éviter de comparer la validation à un modèle final qui aurait déjà été réentraîné sur train + validation.

## 12. Prévision de la semaine du 1er au 7 décembre 2026

Après la comparaison des approches, j’ai utilisé la version retenue du Random Forest pour produire les prévisions quotidiennes par zone.

### Prévisions quotidiennes

| Date | Z01 | Z02 | Z03 | Z04 |
|---|---:|---:|---:|---:|
| 01/12/2026 | 4 | 3 | 3 | 2 |
| 02/12/2026 | 5 | 4 | 3 | 2 |
| 03/12/2026 | 5 | 5 | 4 | 3 |
| 04/12/2026 | 5 | 5 | 2 | 2 |
| 05/12/2026 | 3 | 2 | 2 | 4 |
| 06/12/2026 | 3 | 3 | 2 | 3 |
| 07/12/2026 | 3 | 4 | 2 | 2 |
| **Total** | **28** | **26** | **18** | **18** |

Le total estimé pour la semaine est de **90 missions**.

Ce nombre est une estimation issue des prédictions quotidiennes arrondies, pas une quantité garantie ni une règle fixe de 90 missions par semaine. La demande réelle pourrait être différente.

### Graphiques à fournir

Deux visualisations complémentaires sont prévues :

1. `weekly_forecast_by_zone.png` : évolution quotidienne des missions prédites pour les quatre zones. Ce graphique répond directement à la demande de visualisation des prévisions par zone.
2. `weekly_total_by_zone.png` : total hebdomadaire estimé pour chaque zone. Il facilite la comparaison des volumes entre zones.

Les graphiques doivent être générés à partir de `final_forecast`, qui contient les colonnes `date`, `zone` et `predicted_demand`.

## 13. Comment défendre les principaux choix

**Pourquoi avoir généré des données synthétiques ?**  
Parce que le sujet demande un fichier fictif de trois mois. J’ai défini des hypothèses explicites pour pouvoir construire un jeu de données reproductible, tout en précisant que ces hypothèses ne proviennent pas des données réelles d’AmbuLink.

**Pourquoi avoir utilisé une loi de Poisson ?**  
Parce que je voulais simuler un nombre entier de missions par intervalle. La loi de Poisson est un choix classique pour simuler des comptages. Elle constitue ici une hypothèse pratique, pas une loi statistique vérifiée sur des données réelles.

**Pourquoi agréger les missions par jour et par zone ?**  
Parce que la cible demandée est le nombre de missions de la semaine suivante par zone. L’agrégation transforme donc les événements individuels en une série quotidienne adaptée à cette question.

**Pourquoi utiliser `lag_7` et `lag_14` ?**  
Parce que les observations de la même zone une et deux semaines auparavant peuvent apporter une information sur une éventuelle répétition hebdomadaire de la demande.

**Pourquoi un découpage chronologique ?**  
Parce qu’en prévision, le modèle doit apprendre sur le passé et être évalué sur le futur. Un découpage aléatoire ne respecterait pas cette logique.

**Pourquoi comparer à Seasonal Naive ?**  
Pour vérifier que Random Forest apporte un gain par rapport à une règle simple. Sans baseline, il serait difficile de savoir si la complexité supplémentaire du modèle est réellement utile.

**Pourquoi retenir Random Forest sans encodage ?**  
Parce que cette version obtient les meilleures MAE globales sur validation et test parmi les deux variantes comparées. L’encodage aide Z03, mais dégrade les résultats globaux.

**Pourquoi annoncer 90 missions ?**  
Parce que la somme des prévisions quotidiennes arrondies pour les quatre zones et les sept jours est de 90. C’est le résultat du modèle pour la période étudiée, pas une certitude sur la demande réelle.

## 14. Limites et améliorations possibles

Cette étude constitue une première expérimentation. Pour passer à une solution opérationnelle, plusieurs éléments seraient nécessaires :

- utiliser un historique réel, suffisamment long et validé ;
- intégrer les jours fériés, événements particuliers, saisons et autres facteurs disponibles ;
- tester le modèle sur plusieurs fenêtres temporelles successives (*walk-forward validation*) ;
- comparer d’autres approches adaptées aux séries temporelles et aux données de comptage ;
- mesurer l’incertitude des prévisions, pas seulement produire une valeur ponctuelle ;
- vérifier les besoins opérationnels avant de transformer les prévisions de demande en décisions de positionnement des ambulances.

En particulier, prévoir le nombre de missions par zone ne suffit pas à déterminer automatiquement où positionner chaque ambulance. Cette décision nécessiterait aussi des informations sur les temps de trajet, la disponibilité des véhicules, les durées d’intervention, les capacités et les contraintes de couverture.

## 15. Reproduire le projet

Depuis la racine du dépôt, créer un environnement virtuel puis installer les dépendances :

```bash
python -m venv .venv
```

Sous Windows :

```bash
.venv\Scripts\activate
```

Installer les bibliothèques :

```bash
pip install -r requirements.txt
```

Ouvrir ensuite `notebooks/demand_forecasting.ipynb` et exécuter les cellules dans l’ordre, du début à la fin.

Exemple de `requirements.txt` à adapter aux versions réellement utilisées :

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
ipykernel
```

Pour assurer une reproduction complète, il est recommandé de conserver dans le dépôt le CSV généré, le notebook exécuté et les graphiques finaux. Il faut aussi vérifier que les chemins de sauvegarde du notebook sont relatifs à la structure du dépôt.

## 16. Conclusion

À travers ce test, j’ai suivi une démarche allant de la génération et de la vérification des données jusqu’à la prévision et à l’interprétation des résultats.

J’ai commencé par construire un jeu de données synthétique cohérent avec le périmètre demandé. J’ai ensuite vérifié sa qualité, étudié les répartitions temporelles et géographiques, puis transformé les missions individuelles en comptages quotidiens par zone.

J’ai comparé une baseline Seasonal Naive à un Random Forest, puis testé l’ajout de la variable `zone` avec One-Hot Encoding. Les résultats m’ont conduit à retenir le Random Forest sans encodage, qui présente la meilleure MAE globale sur les périodes de validation et de test utilisées.

Le modèle produit une estimation de 90 missions pour la semaine du 1er au 7 décembre 2026, réparties entre les quatre zones. Ce résultat est encourageant dans le cadre de cette simulation, mais il doit être validé sur des données réelles et sur plusieurs périodes avant toute utilisation opérationnelle.

L’objectif de ce travail n’était pas seulement d’obtenir une prédiction, mais de construire une démarche que je peux expliquer, justifier et faire évoluer.
