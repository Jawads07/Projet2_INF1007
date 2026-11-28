# Fiche de décisions

## Essai sans la note de presse

La chargée de laboratoire nous a suggéré de refaire l’entraînement sans `Critic_Score`. Cette variable représentait **76,5 %** de l’importance totale calculée par l’arbre. On voulait savoir si les quatre autres caractéristiques suffisaient pour estimer la note des joueurs.

On a entraîné les deux arbres sur les mêmes 5 454 observations, avec les mêmes réglages, puis comparé leurs prédictions sur les mêmes 1 372 observations de test. L’erreur absolue moyenne passe de **0,763 à 0,978 point sur 10** quand on retire la note de presse. **On garde donc la note de presse.** En échange, il faut attendre que cette note soit disponible pour utiliser l’application. La comparaison porte sur les jeux pour lesquels on dispose des deux notes.

## Domaine et données

Options envisagées — Jeux vidéo, sport ou transport.

On connaît mieux les jeux vidéo. Le CSV choisi contient les caractéristiques des jeux et les notes des joueurs, avec une licence CC0 annoncée.

## Cible et entrées

Options envisagées — Prédire les ventes ou la note des joueurs.

On estime `User_Score` sur 10 avec la plateforme, le genre, l’année, la classification d’âge et la note de presse. Les ventes sont exclues. Le titre sert à répartir les jeux.

## Nettoyage

Options envisagées — Remplacer les valeurs manquantes ou retirer les lignes.

On retire une ligne si un champ utile manque ou est invalide. L’année doit être entière et positive, la note de presse entre 0 et 100 et la note des joueurs entre 0 et 10, bornes incluses. On perd 9 893 lignes, ce qui peut rendre les jeux retenus moins représentatifs.

## Séparation

Options envisagées — Tirer des lignes ou des titres.

On réserve 20 % des titres au test (graine 42) pour éviter de tester sur un jeu déjà vu sur une autre plateforme. Deux jeux d’une même série peuvent toutefois être répartis entre les deux ensembles.

## Référence et métrique

Options envisagées — Moyenne ou médiane des notes. MAE ou erreur quadratique.

On compare l’arbre à la moyenne des notes d’entraînement. Avec la MAE, une erreur d’un point a le même poids vers le haut ou vers le bas, et le résultat se lit sur l’échelle du jeu.

## Modèle

Options envisagées — Régression linéaire ou arbre de décision.

Un arbre peut faire varier l’effet d’une caractéristique selon les autres. On limite sa profondeur à 5 et on exige 10 observations par feuille. Les catégories sont encodées en indicateurs, appris sur l’entraînement.

## Interface et limites

Options envisagées — Tkinter ou Streamlit. Saisie libre ou valeurs observées.

On a choisi Tkinter pour ouvrir une fenêtre locale. Les listes et les bornes viennent de l’entraînement : années 1985–2016 et notes de presse 13–98. L’histogramme situe l’estimation parmi les notes observées. La MAE décrit l’erreur moyenne sur le test.

## Sauvegarde et historique

Options envisagées — Réentraîner à chaque ouverture ou recharger. Garder les estimations en mémoire ou sur disque.

On sauvegarde le prétraitement et l’arbre ensemble pour retrouver les mêmes prédictions à la réouverture. Un fichier JSON local conserve les estimations datées entre deux séances.
