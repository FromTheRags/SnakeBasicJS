# Snake Basic JS

Un snake minimaliste en HTML5 / JavaScript pur : un seul fichier, un `<canvas>`, quelques sprites, aucune dépendance.

## ▶ Jouer

**En ligne :** https://fromtherags.github.io/SnakeBasicJS/

**En local :** clonez le dépôt et ouvrez `snake.html` (ou `index.html`) dans un navigateur. Aucun serveur ni installation n'est nécessaire.

```powershell
git clone https://github.com/FromTheRags/SnakeBasicJS.git
```

## Commandes

| Action | Touches |
|---|---|
| Haut | `↑` ou `Z` |
| Bas | `↓` ou `S` |
| Gauche | `←` ou `Q` |
| Droite | `→` ou `D` |
| Tourner à la souris | clic sur le plateau : le serpent tourne vers le côté cliqué |

- **Play !** lance la partie.
- **Reset !** recharge la page pour recommencer.
- **Choose your speed !** règle l'intervalle entre deux déplacements (de 150 ms à 50 ms). À régler *avant* de lancer la partie.

## Règles

- Mangez les cerises pour grandir et marquer des points.
- Vous perdez si vous :
  - sortez du plateau ;
  - vous mordez la queue ;
  - faites demi-tour (aller dans la direction opposée d'un coup).
- Si une cerise apparaît sous votre corps, elle est « enfouie » : un message vous indique dans quel quart du plateau elle se trouve.

## Score

Chaque cerise rapporte 20 points. Un bonus de vitesse s'y ajoute :

```
bonus = fruits × 300 / intervalle (ms)
total = fruits + bonus
```

Plus le serpent est rapide, plus le bonus est élevé.

## Structure

```
.
├── index.html     # point d'entrée (redirige vers snake.html)
├── snake.html     # le jeu : HTML, styles et JavaScript
└── images/        # sprites (tête dans les 4 directions, corps, cerises, tombe…)
```

## Publication avec GitHub Pages

Le jeu étant entièrement statique, il suffit d'activer GitHub Pages :
*Settings → Pages → Source : Deploy from a branch → `main` / `(root)`*.
Le jeu est ensuite disponible à l'adresse `https://<utilisateur>.github.io/SnakeBasicJS/`.
