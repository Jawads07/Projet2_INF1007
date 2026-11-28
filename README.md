# Estimer la note des joueurs

L’application estime la note moyenne des joueurs sur 10 à partir de la plateforme, du genre, de l’année de sortie, de la classification d’âge et de la note de la presse sur 100. Elle s’utilise donc une fois les critiques publiées.

## Lancer le projet

Depuis la racine du dépôt, avec Python et Tkinter installés :

```sh
python -m pip install -r requirements.txt
python src/entrainer.py
python src/main.py
```

La deuxième commande prépare le modèle pour l’installation locale. Aux ouvertures suivantes, il suffit de lancer `main.py`. Le premier onglet permet de saisir les caractéristiques d’un jeu et de situer la note estimée sur l’histogramme. Le second conserve l’historique des estimations.

## Données et préparation

Le fichier `donnees/Video_Games.csv` contient 16 719 observations. Chaque ligne décrit un jeu sur une plateforme. La fiche du jeu de données indique la licence CC0. [Source sur Kaggle](https://www.kaggle.com/datasets/ibriiee/video-games-sales-dataset-2022-updated-extra-feat)

Après retrait des lignes incomplètes ou invalides, il reste 6 826 observations. On réserve 20 % des titres au test, en gardant toutes les plateformes d’un même titre ensemble. Cela donne 5 454 observations pour entraîner le modèle et 1 372 pour l’évaluer.

## Résultats

On mesure l’erreur absolue moyenne (MAE) en points sur 10. Sur le test, prédire la moyenne de l’entraînement donne une erreur de **1,061**. L’arbre de décision obtient **0,763** avec les cinq variables et **0,978** sans la note de presse. On conserve donc les cinq variables.

Les données retenues couvrent les années 1985 à 2016. Les notes basses sont rares et le modèle a tendance à les surestimer. Le graphique `donnees/predictions_test.png` permet de voir ces écarts.

## Organisation du code

- `src/donnees.py` lit et nettoie le CSV, sépare les titres et gère les variables du formulaire et l’historique.
- `src/modele.py` entraîne, évalue et recharge le modèle. Le service de prédiction y relie validation, estimation et historique.
- `src/entrainer.py` lance l’entraînement, enregistre les figures avec `graphiques.py` et écrit le modèle et ses métadonnées dans `modeles/`.
- `src/main.py` ouvre la fenêtre Tkinter définie dans `src/interface.py`. Les erreurs de saisie utilisent l’exception de `src/exceptions.py`.

Pour les listes déroulantes, on utilise une fonction `lambda` comme clé de tri pour classer les catégories sans tenir compte des majuscules (chapitre 7). 

L’équipe travaille en binôme avec Live Share dans VS Code et les commits sont fais après chaque étape par une personne.

## Tests

```sh
python -m coverage run --source=src -m pytest
python -m coverage report
```

La couverture globale de `src` est de **58 %**. Les tests portent notamment sur le nettoyage, la séparation par titre, les prédictions après rechargement et les saisies invalides.

## Documentation consultée

- Lecture du CSV et des colonnes avec pandas. [pandas.read_csv](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- Paramètres de l’arbre de régression. [DecisionTreeRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)
- Champs de sélection, onglets et tableau d’historique. [tkinter.ttk](https://docs.python.org/3/library/tkinter.ttk.html)
- Préparation des colonnes et enchaînement avec l’arbre. [ColumnTransformer et Pipeline](https://scikit-learn.org/stable/modules/compose.html)
- Affichage de l’histogramme dans la fenêtre Tkinter. [Intégrer Matplotlib dans Tk](https://matplotlib.org/stable/gallery/user_interfaces/embedding_in_tk_sgskip.html)