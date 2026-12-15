# Ema Game Roulette

Application web **100 % standalone** (un seul fichier `index.html`, sans dépendances externes ni serveur requis).

## Utilisation

Ouvrez simplement [index.html](index.html) dans n'importe quel navigateur moderne (ordinateur, tablette ou smartphone).

## Fonctionnalités

- **Déclaration des joueurs** : ajout rapide, ordre de passage tour par tour, mélange de l'ordre et compteur de tours par joueur.
- **Grande roulette centrale** : cliquez sur la roue (ou appuyez sur `Espace`) pour la lancer ; animation fluide avec décélération réaliste, pointeur articulé, effets sonores synthétisés (désactivables) et confettis.
- **Secteurs configurables** : modifiez les libellés, le nombre d'occurrences de chaque secteur sur la roue (avec calcul des probabilités en temps réel et répartition équilibrée), la couleur, ou ajoutez/supprimez des secteurs.
- **Secteurs par défaut** : `SHOT`, `STRIP`, `KISS`, `TOUCH NIPPLE` (2 occurrences chacun, personnalisables à volonté).
- **Mode focus** : masque les panneaux latéraux pour mettre la roulette en plein écran pendant la partie.
- **Sauvegarde automatique** : joueurs et secteurs sont mémorisés localement dans le navigateur (`localStorage`).
