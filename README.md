# ZONE ZÉRO — Chapitre 1 : Le Réveil

**Jouer : https://valsane-studio.github.io/Zombies/**

Un jeu narratif point-and-click en vue fixe, dans un monde abandonné. Le joueur se réveille sur un lit, souffre d'amnésie et explore une première pièce délabrée.

## Première pièce

- **Introduction** : réveil, maux de tête, absence de souvenirs, description de la pièce abandonnée.
- **Bureau** : lettre manuscrite « Je ne sais pas quand tu trouveras ce message. Rejoins-nous au fort. » ; lettre récupérable.
- **Pistolet** : posé à côté de la lettre ; sensation de familiarité malgré l'amnésie ; récupération avec **2 balles**.
- **Tiroirs à droite** : dossiers anciens, nécessaire de crochetage et boîte d'allumettes récupérables séparément.
- **Porte** : librement ouvrable, mène à une deuxième pièce, avec possibilité de revenir dans la première.

La précédente énigme des disjoncteurs, l'alimentation électrique, les notes de maintenance, la clé et l'ancien écran de victoire ne font plus partie du gameplay. Une occultation visuelle masque l'ancien tableau électrique sur le décor embarqué ; un futur remplacement de l'illustration de fond permettra de le supprimer proprement à la source.

## Utilisation

Souris ou toucher pour examiner les zones, **Échap** pour fermer un détail, **M** pour couper ou rétablir le son. Inventaire de quatre objets, aide contextuelle, recommencer.

## Architecture

- `index.html` : jeu narratif courant, HTML autonome avec illustration WebP intégrée.
- `pointclick.html` : accès alternatif historique (peut nécessiter un alignement pour cette nouvelle version).
- `cour.html`, `salon.html`, `rue.html` : anciens prototypes.

© Valsane Studio.
