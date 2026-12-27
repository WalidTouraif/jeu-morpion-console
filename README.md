# Morpion en console (C++)

Un jeu de morpion (tic-tac-toe) à deux joueurs, qui se joue directement dans la console Windows. Projet réalisé en C++ avec Visual Studio.

## Démonstration

![Démonstration d’une partie](demo.gif)

## Fonctionnalités

- Deux joueurs sur le même clavier, avec leurs propres noms
- Déplacement d’un curseur `[ ]` sur la grille
- Détection de la victoire (lignes, colonnes, diagonales) et du match nul
- Scores conservés d’une partie à l’autre
- Possibilité de rejouer sans relancer le programme

## Commandes

| Touche | Action |
|---|---|
| Flèches ou `Z` `Q` `S` `D` | Déplacer le curseur |
| `Entrée` | Placer son symbole |
| `R` | Rejouer (en fin de partie) |
| `Échap` | Quitter |

## Règles

Le joueur 1 joue les **X**, le joueur 2 les **O**. Le joueur 1 commence chaque partie. Le premier qui aligne trois symboles gagne un point. Si la grille est pleine sans alignement, c’est un match nul.

## Lancer le jeu

**Prérequis :** Windows et Visual Studio avec le module « Développement Desktop en C++ ».

1. Créer un projet **Application console C++** dans Visual Studio.
2. Remplacer le contenu du fichier `.cpp` par le code du jeu.
3. Appuyer sur `Ctrl` + `F5` pour compiler et lancer.

> Le programme utilise `windows.h` et `conio.h` : il fonctionne uniquement sous Windows.

## Organisation du code

| Élément | Rôle |
|---|---|
| `Player` | Nom et score d’un joueur |
| `clearScreen()` | Efface la console |
| `resetBoard()` | Vide la grille |
| `drawBoard()` | Affiche les scores, la grille et le curseur |
| `hasWon()` | Vérifie si un joueur a gagné |
| `isFull()` | Vérifie si la grille est pleine |
| `main()` | Gère la saisie des noms et la boucle de jeu |

## Notions utilisées

Structures, fonctions, tableaux à deux dimensions, boucles, conditions, lecture du clavier et API console de Windows.

## Auteur

**WalidTouraif**
