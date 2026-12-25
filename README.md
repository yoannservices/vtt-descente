# VTT de descente

Version : 1.0.0 (2026-12-25)

Ancien nom : Downhill Riders.

VTT de descente freestyle façon Descenders : pistes générées à partir d'une graine, sauts, passerelles, rails, drops, tronçons techniques, lignes risquées, tricks, mode run à vies limitées, progression et boutique. Tout est généré par code : aucun modèle, aucune texture ni aucun son externe.

## Lancer

Aucune installation, aucun build : servir le dossier `public/web/` et ouvrir `loisirs/vtt-descente/`.

```bash
npx --yes http-server . -p 5180 -c-1 -o
```

puis http://localhost:5180/loisirs/vtt-descente/

## Commandes

### Touches de base

- Z S Q D / flèches : diriger
- C : caméra
- R : recommencer
- M : carte
- Échap : pause

### Touches du jeu

- Espace : sauter
- Maj : se baisser
- F : frein avant · E : revert
- J U : whips · K I : barspins · L : tabletop · T : no-hander
- B : livre des figures · H : aide
- Manette : RT pédaler · LT frein avant · A saut · en l'air stick gauche rotations et flips · stick droit barre et vélo de côté · B sans les mains · Y vue · X recommencer · Start pause

## Jeu

- **Descentes** : une graine = une descente. Biomes forêt, montagne, désert, neige, volcan. Niveaux vert, bleu, rouge, noir. Bifurcations : ligne sûre ou ligne risquée avec un gros saut.
- **Mode run** : vies limitées, un crash en coûte une, fin de run = résultats. **Mode libre** : sans pression.
- **Score** : points de réputation par figures, sauts, vitesse, rails, lignes risquées ; combos ; un crash fait perdre le combo en cours.
- **Progression** : la réputation débloque biomes et niveaux ; boutique de vélos (enduro, descente, freeride), cadres, roues, tenues, casques.
- **Objectifs** par descente : chrono, figure précise, saut le plus long.

## Structure

- `src/core` : graine, entrées (clavier, manette), sauvegarde `localStorage`, configuration
- `src/bike` : physique du vélo, modèle en primitives, catalogue
- `src/rider` : pilote, ragdoll, réception
- `src/world` : générateur de piste, éléments, terrain par segments, biomes, végétation, textures canvas
- `src/gameplay` : tricks, score, run, points de contrôle, objectifs, progression
- `src/camera`, `src/fx` (flou radial), `src/audio` (Web Audio), `src/ui` (HUD, menus, boutique, résultats)

Terrain généré par segments chargés et déchargés autour du pilote, végétation en `InstancedMesh`, géométries fusionnées.

## Technologies

JavaScript (modules ES) et [Three.js](https://threejs.org/) r186 chargé par import map depuis un CDN. Sans étape de build.

## Fiche technique

- **Menus (2026-12-22)** : pause = Continuer, Recommencer, Réglages, Écran titre ; « Écran titre » abandonne sans résultat, le petit lien « Terminer la descente » donne le résultat et la réputation. Titre = Jouer, Réglages, Quitter (retour à l'index du site, `data-quit` ou `window.quitterJeu()`) ; piste après « Jouer ». Règle commune : `Loisirs\prive\REGLES-WEB.md`, « Menus ».
- **Objets de décor** (2026-12-22) : kit commun `assets/props-kit.js`, plus de cube nu : poteaux ronds, garde-corps de pont à deux lisses, sac du pilote.

Résumé de ce que fait le code, tenu à jour à chaque modification : le lire suffit pour vérifier une information sans relire tout le jeu.

- **Vélo** : `assets/models/enduro-dh.glb` (`src/main.js`).
- **Caméras (C, `src/camera/CameraRig.js`)** : Troisième personne, Vue casque, Vue éloignée. En vue casque, `RiderModel.setFirstPerson` cache la tête, le cou, le sac, le buste, les bras et les mains du pilote.
- **DA** : feuille de piste et topographie (passe 2, 2026-12-02). Fond vert-noir avec courbes de niveau générées, profil altimétrique au trait fin, titre en Barlow Condensed, texte en Barlow. Losanges de difficulté : seul usage de couleur. Choix de piste, garage, réglages, commandes et pause en fiches sombres sur grille. HUD en petits blocs sobres. Fichiers : `style.css`, `index.html`, `src/ui/Menu.js`, `src/ui/Shop.js`, `src/ui/Results.js`, `src/ui/Hud.js`. Pause : bouton `#h-pause` ; carte et boussole communes masquées.
- **Sauvegarde** : `downhill-riders:v1`.

## Crédits des modèles 3D

Véhicules réels sous licence CC-BY (Sketchfab) : auteurs et licences dans `assets/models/CREDITS.md`.


## Interface (2026-12-11)
Thème sombre et calme (bloc daté à la fin de la feuille de style).
