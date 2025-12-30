# Guide Avancé : 100 Algorithmes Console Node.js / TypeScript

## Table des matières

1. [Jeux & Raisonnement](#jeux--raisonnement)
2. [Graphes & Navigation](#graphes--navigation)
3. [Programmation Dynamique Avancée](#programmation-dynamique-avancée)

---

## Jeux & Raisonnement

### 1. Minimax pour Jeux à Deux Joueurs

**Type :** IA / Jeux

**Description :**
L’algorithme Minimax explore toutes les possibilités de coups dans un jeu à deux joueurs et choisit le coup optimal en supposant que l’adversaire joue parfaitement. Idéal pour les jeux comme Tic-Tac-Toe, Échecs ou Puissance 4.

**Entrées (stdin) :**

- Plateau du jeu sous forme de tableau 2D
- Symbole du joueur actuel (ex: `'X'` ou `'O'`)

Exemple de format :

```
3
X,O,_
_,X,_
O,_,_
X
```

**Sorties (stdout) :**

- Coup optimal sous forme de coordonnées `[ligne, colonne]`

Exemple :

```
[1,2]
```

**Résultat attendu :**
Le meilleur coup pour maximiser les chances de gagner ou d’éviter la défaite.

**Contraintes :**

- Complexité exponentielle : utiliser un **élagage alpha-beta** pour optimiser
- Adapter à la taille du plateau pour limiter le temps d’exécution

---

### 2. Résolution de Sudoku par Backtracking

**Type :** Jeux / Raisonnement

**Description :**
Utilise un backtracking pour remplir une grille de Sudoku valide. Chaque case est testée avec des chiffres 1-9, et l’algorithme recule dès qu’une contradiction est trouvée.

**Entrées (stdin) :**

- Grille 9x9 avec `0` pour les cases vides

```
5 3 0 0 7 0 0 0 0
6 0 0 1 9 5 0 0 0
0 9 8 0 0 0 0 6 0
...
```

**Sorties (stdout) :**

- Grille complète résolue

Exemple :

```
5 3 4 6 7 8 9 1 2
6 7 2 1 9 5 3 4 8
...
```

**Résultat attendu :**
Grille Sudoku résolue validée

**Contraintes :**

- Vérifier chaque ligne, colonne et bloc 3x3
- Optimisation possible : choisir d’abord la case avec le moins de possibilités

---

## Graphes & Navigation

### 3. Dijkstra pour Plus Court Chemin

**Type :** Graphes / Optimisation

**Description :**
Algorithme de Dijkstra pour calculer le chemin le plus court depuis un sommet source vers tous les autres sommets dans un graphe pondéré avec poids positifs.

**Entrées (stdin) :**

- Nombre de sommets `n`
- Liste d’arêtes `source destination poids`

```
5
0 1 10
0 3 5
1 2 1
3 1 3
3 2 9
3 4 2
4 0 7
4 2 6
```

**Sorties (stdout) :**

- Distance minimale depuis le sommet source (0)

```
0:0
1:8
2:9
3:5
4:7
```

**Résultat attendu :**
Distances minimales pour chaque sommet

**Contraintes :**

- Utiliser un **priority queue** pour efficacité
- Vérifier que tous les poids sont positifs

---

### 4. Algorithme de Floyd-Warshall

**Type :** Graphes / Optimisation

**Description :**
Calcule les plus courts chemins entre tous les couples de sommets d’un graphe pondéré (peut contenir des poids négatifs mais pas de cycles négatifs).

**Entrées (stdin) :**

- Nombre de sommets `n`
- Matrice d’adjacence avec `INF` pour pas de lien

```
4
0 5 INF 10
INF 0 3 INF
INF INF 0 1
INF INF INF 0
```

**Sorties (stdout) :**

- Matrice des distances minimales

```
0 5 8 9
INF 0 3 4
INF INF 0 1
INF INF INF 0
```

**Résultat attendu :**
Distance minimale entre tous les couples de sommets

**Contraintes :**

- Complexité `O(n^3)`
- Attention aux cycles négatifs

---

## Programmation Dynamique Avancée

### 5. Knapsack 0/1

**Type :** Programmation Dynamique / Optimisation

**Description :**
Problème classique : maximiser la valeur dans un sac à dos de capacité limitée. Chaque objet peut être pris ou non.

**Entrées (stdin) :**

- Nombre d’objets `n`
- Poids et valeur de chaque objet
- Capacité du sac

```
4
2 3
3 4
4 5
5 8
5
```

**Sorties (stdout) :**

- Valeur maximale

```
7
```

**Résultat attendu :**
Valeur maximale pouvant tenir dans le sac

**Contraintes :**

- Utiliser DP `dp[i][w]` pour poids `w` et objets `i`
- Attention à la gestion mémoire pour grandes capacités

---

Parfait ! Je vais continuer et te fournir **une suite d’algorithmes avancés**, toujours dans le même format Markdown, prêts à coder en TypeScript pour console. Voici la continuation avec plus d’algorithmes dans chaque catégorie.

---

## Jeux & Raisonnement (suite)

### 3. Alpha-Beta Pruning

**Type :** IA / Jeux

**Description :**
Amélioration du Minimax : l’élagage alpha-beta permet de ne pas explorer certaines branches qui ne peuvent pas influencer la décision finale.

- `alpha` : meilleur score pour le joueur maximisant
- `beta` : meilleur score pour le joueur minimisant

**Entrées (stdin) :**

- Plateau du jeu (tableau 2D)
- Profondeur maximale à explorer
- Joueur courant

**Sorties (stdout) :**

- Meilleur coup `[ligne, colonne]`

**Exemple :**

```
Plateau: [['X','O','_'],['_','X','_'],['O','_','_']]
Profondeur: 3
Joueur: X
```

```
[2,2]
```

**Résultat attendu :**
Choix optimal avec exploration limitée, évitant l’exploration inutile.

**Contraintes :**

- Complexité exponentielle sans élagage
- Ordre des coups affecte l’efficacité de l’élagage

---

### 4. A\* pour Puzzle 8 (Jeux de Taquin)

**Type :** IA / Jeux

**Description :**
A\* trouve le chemin le plus court pour résoudre le puzzle 8 en utilisant une fonction heuristique (`Manhattan distance`) pour guider la recherche.

**Entrées (stdin) :**

- Grille initiale 3x3
- Grille finale souhaitée

```
1 2 3
4 0 6
7 5 8

Objectif:
1 2 3
4 5 6
7 8 0
```

**Sorties (stdout) :**

- Liste de mouvements `[haut, bas, gauche, droite]`

```
['droite', 'bas', 'gauche', 'haut']
```

**Résultat attendu :**
Séquence de mouvements minimal pour résoudre le puzzle.

**Contraintes :**

- Gestion des états visités pour éviter cycles
- Heuristique admissible pour garantir optimalité

---

## Graphes & Navigation (suite)

### 5. Bellman-Ford pour Graphes avec Poids Négatifs

**Type :** Graphes / Optimisation

**Description :**
Calcule le plus court chemin depuis un sommet source, même avec des arêtes à poids négatifs, mais détecte les cycles négatifs.

**Entrées (stdin) :**

- Nombre de sommets `n`
- Liste d’arêtes `source destination poids`

```
5
0 1 -1
0 2 4
1 2 3
1 3 2
1 4 2
3 2 5
3 1 1
4 3 -3
```

**Sorties (stdout) :**

- Distances minimales ou message de cycle négatif

```
0:0
1:-1
2:2
3:-2
4:1
```

**Résultat attendu :**
Plus courts chemins depuis le sommet source.

**Contraintes :**

- Complexité `O(V*E)`
- Détection cycles négatifs essentielle pour fiabilité

---

### 6. Tarjan pour Composantes Fortement Connexes

**Type :** Graphes / Navigation

**Description :**
Identifie toutes les composantes fortement connexes dans un graphe dirigé en utilisant un DFS et une stack.

**Entrées (stdin) :**

- Nombre de sommets `n`
- Liste d’arêtes dirigées

```
5
0 1
1 2
2 0
1 3
3 4
```

**Sorties (stdout) :**

- Liste des composantes fortement connexes

```
[[0,1,2],[3],[4]]
```

**Résultat attendu :**
Compréhension des cycles et structures du graphe.

**Contraintes :**

- Gestion correcte des indices et lowlink
- Stack DFS pour conserver l’ordre

---

## Programmation Dynamique Avancée (suite)

### 6. Longest Increasing Subsequence (LIS)

**Type :** Programmation Dynamique / Optimisation

**Description :**
Trouve la plus longue sous-séquence strictement croissante d’un tableau d’entiers.

**Entrées (stdin) :**

- Tableau d’entiers séparés par des espaces

```
10 22 9 33 21 50 41 60
```

**Sorties (stdout) :**

- Longueur de la LIS

```
5
```

**Résultat attendu :**
Identifier la sous-séquence croissante maximale (ici `[10,22,33,50,60]`).

**Contraintes :**

- Complexité `O(n^2)` classique ou `O(n log n)` avec patience sorting
- Stocker uniquement la longueur ou reconstruire la séquence complète

---

### 7. Edit Distance (Distance de Levenshtein)

**Type :** Programmation Dynamique / Texte

**Description :**
Calcule le nombre minimal d’opérations (insertion, suppression, substitution) pour transformer une chaîne en une autre.

**Entrées (stdin) :**

- Deux chaînes séparées par un espace

```
kitten sitting
```

**Sorties (stdout) :**

- Distance minimale

```
3
```

**Résultat attendu :**
Nombre minimal de modifications pour transformer la première chaîne en la seconde.

**Contraintes :**

- Complexité `O(m*n)` pour deux chaînes de longueur `m` et `n`
- DP 2D ou optimisation mémoire avec 2 lignes

Parfait ! On va continuer à enrichir le guide pour atteindre progressivement les **100 algorithmes avancés**, toujours prêts pour Node.js/TypeScript en console. Je vais maintenant compléter plusieurs algorithmes **Graphes, IA, Optimisation et DP avancée**.

---

## Jeux & Raisonnement (suite)

### 5. Monte Carlo Tree Search (MCTS)

**Type :** IA / Jeux

**Description :**
MCTS est utilisé pour prendre des décisions dans des jeux complexes avec des arborescences trop grandes pour Minimax. Il simule des parties aléatoires et sélectionne le coup qui maximise la victoire statistique.

**Entrées (stdin) :**

- Plateau du jeu (tableau 2D)
- Joueur courant
- Nombre de simulations

```
[['X','O','_'],['_','X','_'],['O','_','_']]
X
1000
```

**Sorties (stdout) :**

- Meilleur coup `[ligne, colonne]`

```
[2,2]
```

**Résultat attendu :**
Coup ayant le plus de chances de gagner après simulations.

**Contraintes :**

- Gestion correcte de l’expansion des noeuds et simulation aléatoire
- Nombre de simulations affecte la précision et le temps de calcul

---

## Graphes & Navigation (suite)

### 7. Edmonds-Karp (Maximum Flow)

**Type :** Graphes / Optimisation

**Description :**
Algorithme pour calculer le flot maximal entre source et puits dans un graphe avec capacités sur les arêtes, en utilisant BFS pour trouver des chemins augmentants.

**Entrées (stdin) :**

- Nombre de sommets `n`
- Liste d’arêtes `source destination capacité`

```
6
0 1 16
0 2 13
1 2 10
2 1 4
1 3 12
2 4 14
3 2 9
4 3 7
3 5 20
4 5 4
```

**Sorties (stdout) :**

- Flux maximum

```
23
```

**Résultat attendu :**
Valeur maximale de flot possible entre source (0) et puits (5).

**Contraintes :**

- Utiliser BFS pour trouver chemins augmentants
- Mettre à jour capacities et flot résiduel correctement

---

### 8. Kosaraju (Composantes Fortement Connexes)

**Type :** Graphes / Navigation

**Description :**
Trouve toutes les composantes fortement connexes via deux DFS : un sur le graphe original pour l’ordre de sortie, puis un sur le graphe transposé.

**Entrées (stdin) :**

- Nombre de sommets `n`
- Liste d’arêtes dirigées

```
5
0 2
2 1
1 0
0 3
3 4
```

**Sorties (stdout) :**

- Liste des composantes

```
[[0,2,1],[3],[4]]
```

**Résultat attendu :**
Identifier les cycles et groupes fortement liés.

**Contraintes :**

- Gestion de la pile DFS pour l’ordre des sommets
- Graphe transposé correct pour la deuxième DFS

---

## Programmation Dynamique Avancée (suite)

### 8. Travelling Salesman Problem (TSP) avec DP + Bitmask

**Type :** Programmation Dynamique / Optimisation

**Description :**
Trouve le chemin minimal passant par tous les points exactement une fois et revenant au départ. Utilisation d’une DP avec bitmask pour les sous-ensembles visités.

**Entrées (stdin) :**

- Nombre de villes `n`
- Matrice de distances `n x n`

```
4
0 10 15 20
10 0 35 25
15 35 0 30
20 25 30 0
```

**Sorties (stdout) :**

- Distance minimale

```
80
```

**Résultat attendu :**
Longueur minimale d’un tour complet.

**Contraintes :**

- Complexité `O(n^2 * 2^n)`
- Stockage efficace des sous-ensembles avec bitmask

---

### 9. Matrix Chain Multiplication

**Type :** Programmation Dynamique / Optimisation

**Description :**
Détermine l’ordre optimal pour multiplier une série de matrices afin de minimiser le nombre total de multiplications scalaires.

**Entrées (stdin) :**

- Dimensions des matrices séparées par espaces `[p0, p1, ..., pn]`

```
5 4 6 2 7
```

**Sorties (stdout) :**

- Nombre minimal de multiplications

```
124
```

**Résultat attendu :**
Ordre optimal de multiplication pour efficacité maximale.

**Contraintes :**

- DP `dp[i][j]` pour sous-chaînes de matrices
- Attention à l’indexation des dimensions
