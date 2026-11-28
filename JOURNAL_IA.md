# Journal d’utilisation de l’IA

On a utilisé ChatGPT pour proposer du code et des tests, comprendre des erreurs et revoir la documentation.

## Étape 1 — Sujet et données

**Choisir le sujet.** On a demandé comment construire un projet à partir de données sur les jeux vidéo. L’IA a proposé d’estimer la note des joueurs. On a examiné la fiche du jeu de données et lu le CSV pour vérifier que les notes et les caractéristiques nécessaires étaient présentes. On a retenu ce sujet.

**Nettoyer les données.** On a demandé de l’aide pour sélectionner les colonnes et traiter les valeurs manquantes avec pandas. Le nettoyage proposé conserve 6 826 observations. Les tests sur les bornes et les valeurs manquantes ont permis de garder cette méthode. L’histogramme a aussi montré que les notes entre 6 et 9 étaient les plus fréquentes.

## Étape 2 — Entraînement et évaluation

**Séparer les titres.** On a demandé pourquoi trois tests de séparation échouaient sur le poste de l’équipe. L’erreur a été reproduite avec PyArrow. Après conversion des titres uniques en liste Python, les tests sont passés. On a corrigé la première version en conséquence.

**Comparer le modèle à une référence.** L’IA a proposé un arbre de régression et une référence qui prédit la moyenne d’entraînement. On a vérifié le calcul de la MAE à la main sur un exemple, puis avec scikit-learn. On a retenu la MAE pour exprimer l’erreur en points sur 10.

## Étape 3 — Interface et historique

**Ouvrir l’application sans réentraîner.** On a demandé comment séparer la préparation du modèle et le lancement de la fenêtre. L’IA a proposé deux scripts et une sauvegarde du modèle. Une prédiction après rechargement a donné le même résultat. On a gardé les deux commandes.

**Valider les saisies et conserver l’historique.** L’IA a proposé des contrôles pour les champs numériques et les listes, puis un fichier JSON pour retrouver les estimations. Deux prédictions ont été retrouvées après réouverture. On a renforcé la première version pour qu’une tentative d’ajout préserve aussi un historique déjà endommagé.

## Étape 4 — Vérification du projet

**Tester le parcours complet.** On a demandé une relecture avec les consignes et un essai dans une installation neuve. Les tests proposés suivent une observation depuis le CSV jusqu’à l’historique. L’installation a reproduit les erreurs moyennes annoncées et permis d’ouvrir la fenêtre. On a gardé ces tests.

**Essayer sans la note de presse.** Après la discussion avec la chargée de laboratoire, on a demandé de comparer l’arbre avec et sans cette entrée. Le second arbre a été réentraîné sur les mêmes jeux. Sur le même test, l’erreur est passée de 0,763 à 0,978 point sur 10. On a donc gardé la variable et ajouté cette comparaison à la fiche de décisions.
