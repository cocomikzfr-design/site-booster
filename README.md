# site-booster

Deux pages statiques autonomes (HTML, CSS et JS dans un seul fichier, sans build ni bibliothèque externe).

| Fichier | Contenu |
|---------|---------|
| `index.html` | **Planet Jumping** : expérience spatiale immersive. Préchargement vidéo vers Mars, portail en canvas avec faux 3D qui suit la souris, voyages Mars → Terre → Vénus. Le bouton « Menu » mène à BoosterVerse. |
| `booster.html` | **BoosterVerse** : prototype jouable du jeu de cartes à collectionner (100 000 créatures générées en SVG, ouverture de boosters, raretés, collection, booster gratuit toutes les heures). Il reprend la même base visuelle que Planet Jumping. |
| `kalapa.html` | **KALAPA Coconut Kaya** : page de vente plein écran pilotée par le défilement, pour une marque artisanale de confiture de coco (kaya). Quatre états : vidéo héros scrubbée (noix de coco qui s'ouvre, kaya versé dans le pot), pot 3D dont le couvercle tombe avec annotations manuscrites, carrousel 3D des six parfums, puis vidéo « story » avec texte éditorial. Transitions en dissolution de pixels. |
| `ciao.html` | **Ciao Kombucha (concept non officiel)** : même moteur de défilement que KALAPA, appliqué aux bouteilles en verre de 330 mL. Héros « ciel, logo et herbe » avec la bouteille Citron qui tourne au défilement, bouchon qui se dévisse (« pschitt »), orbite avec annotations, carrousel des huit parfums, puis page « histoire ». Logo, étiquettes et fruits redessinés en vectoriel d'après des photos du produit, bouteilles en three.js. |
| `images/ciao-gamme-8k.jpg` | Rendu 7680 × 4320 de la gamme complète, généré depuis `ciao.html?hd`. |
| `docs/BOOSTERVERSE.md` | Description complète du projet BoosterVerse : concept, raretés, boucle de jeu, feuille de route, modèle économique, risques. |

## Lancer en local

```bash
python3 -m http.server 8000
# puis ouvrir http://localhost:8000/, http://localhost:8000/booster.html, http://localhost:8000/kalapa.html ou http://localhost:8000/ciao.html
```

Les vidéos, l'image et le logo sont chargés depuis le CDN CloudFront indiqué dans le cahier des charges.

## Astuces BoosterVerse

- `booster.html?dev=1` : boosters illimités, pour tester sans attendre une heure.
- L'équilibrage (chances, délai, carte rare garantie, exemplaires) se règle dans l'objet `CONFIG` en haut du script.
- La collection est sauvegardée dans le navigateur (`localStorage`, clé `boosterverse:v1`).

## Notes KALAPA

- Fichier unique : les polices (Cormorant Garamond, Parisienne, Figtree) sont intégrées en base64 ; vidéos, images et pots 3D viennent du CDN CloudFront, du proxy `images.higgs.ai` et de jsDelivr, comme le prévoit le cahier des charges. three.js 0.170.0 est chargé par import map.
- Navigation : molette, pavé tactile, glissé au doigt, flèches haut/bas, Page haut/bas et Espace. Dans le carrousel, les flèches à l'écran changent de parfum.
- Vidéo héros : un Web Worker télécharge les clips 60 i/s par plages, les décode avec WebCodecs et met chaque image en cache en JPEG. Si le décodage échoue, la page bascule sur les clips 25 i/s.
- Le site doit être servi en HTTPS ou depuis `localhost` (WebCodecs n'existe que dans un contexte sécurisé).
- `KALAPA.state()` dans la console donne l'état courant ; `KALAPA.jump(n)` saute à l'état `n` (0 = fin du héros, 9 = story).

## Notes Ciao Kombucha

- Maquette non officielle, non affiliée à la marque : la mention figure dans le menu, au dos des étiquettes et en bas de la page « histoire », et la page est en `noindex`.
- Les étiquettes, le logo « CIAO » et les fruits sont redessinés en vectoriel d'après des photos du produit : ils restent nets à toutes les tailles. Ce sont des interprétations, pas les fichiers originaux de la marque.
- Rendu réaliste : verre transparent plus opaque sur les bords, liquide translucide avec bulles qui montent, condensation sur la bouteille, goulot fileté, fond épais. À l'ouverture, un jet de kombucha, une couronne de mousse et un peu de mousse qui coule le long du goulot, le tout lié au défilement (ça se rejoue à l'envers quand on remonte).
- Faits repris des étiquettes et de sources publiques : huit parfums (dont Mangue passion et Pastèque), bouteille en verre de 330 mL, brassé en Espagne, non pasteurisé, à garder au frais. Les descriptions de parfums sont des textes d'ambiance.
- `ciao.html?hd` : étiquettes en 4096 px et densité d'écran jusqu'à 4. Dans la console, `CIAO.lineup()` aligne les huit bouteilles pour une image fixe ; une capture en 1920 × 1080 avec un facteur d'échelle de 4 donne du 8K.
- Les boutons (panier, points de vente, menu) affichent seulement un message « maquette ». `CIAO.state()` et `CIAO.jump(n)` dans la console, comme pour KALAPA.
