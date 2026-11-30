# WEB — Poupée Parfaite · lecteur 3D

Site d'écoute interactif autour de l'album **Poupée Parfaite** du groupe WEB, réalisé avec **Three.js**.
Une pochette vinyle en 3D flotte à gauche, la tracklist et le lecteur sont à droite. On peut changer de morceau
avec un scratch de vinyle, et écouter chaque titre en version complète, instrumentale ou voix seule.

> Projet inspiré de la leçon *Scroll Based Animation* du cours [Three.js Journey](https://threejs-journey.com/) de Bruno Simon
> (caméra en parallaxe qui suit la souris).

## Fonctionnalités

- **Écran de chargement** : la silhouette de la poupée se remplit de rose au rythme du vrai chargement
  (police, textures, premier morceau), puis « Écouter » lance la musique dès l'entrée dans la scène.
- **Pochette vinyle 3D** : carton mat, poupée et titre en relief avec vernis sélectif, usure en anneau et coins abîmés.
  Une lampe suit la souris : son reflet glisse sur les parties vernies.
- **Disque** : il sort de la pochette pendant la lecture et tourne à 33 tours, avec démarrage et freinage progressifs.
- **Scratch au changement de morceau** : le disque freine, puis un scratch est fabriqué en direct à partir du vrai son
  du morceau, à l'endroit où on l'a coupé. Le disque fait les mêmes allers-retours à l'écran.
- **Original / Instru / Voix** : les deux pistes de chaque morceau jouent synchronisées à l'échantillon près,
  et on passe de l'une à l'autre sans coupure. Le halo et la couronne changent de couleur selon le mode.
- **Réactions au son** : couronne de 96 barres de fréquences autour du disque, halo rose qui pulse sur les basses.
- **Lecteur** : lecture / pause, barre de position, mute, enchaînement automatique, triangle 3D sur le morceau en cours.
- **Responsive** : le vinyle se cale toujours dans la place libre à gauche de la liste (au-dessus sur mobile).

### Raccourcis clavier

| Touche | Action |
|---|---|
| `Espace` | Lecture / pause |
| `M` | Couper / remettre le son |
| `1` / `2` / `3` | Original / Instru / Voix |

## Démarrer

Prérequis : [Node.js](https://nodejs.org/) (uniquement pour développer, le site final est statique).

```bash
npm install       # installe Three.js et Vite
npm run dev       # serveur local avec rechargement automatique (http://localhost:5173)
npm run build     # version finale dans dist/
npm run preview   # prévisualiser la version finale
```

Le dossier `dist/` est un site statique : il peut être hébergé tel quel (GitHub Pages, Netlify, Vercel, hébergement classique).

## Structure

```
src/
  index.html     structure de la page (loader, tracklist, modes, lecteur)
  style.css      apparence, mise en page, version mobile
  script.js      chef d'orchestre : tracklist, interface, scène 3D, animation
  player.js      audio : deux pistes synchronisées, modes, position, mute, scratch
  vinyl.js       pochette + disque : textures générées, rotation, couronne de fréquences
  loader.js      écran de chargement et calcul de la progression
  beats.js       détection des temps forts (désactivée : BEAT_REACTIONS = false dans script.js)
static/
  images/        poupée HD, titre, silhouette du loader
  music/stems/   <morceau>-instru.mp3 et <morceau>-voix.mp3
  models/        ancien modèle 3D de la poupée (plus utilisé)
tools/
  logo_to_glb.py script Blender qui avait généré le modèle 3D à partir du PNG
```

Le dossier `sources/` (WAV d'origine, anciens MP3) n'est pas versionné : il est trop lourd.

## Ajouter ou remplacer un morceau

1. Placer les deux pistes dans `static/music/stems/` : `mon-titre-instru.mp3` et `mon-titre-voix.mp3`
   (même durée exacte pour les deux).
2. Ajouter la ligne dans la liste `tracks` en haut de `src/script.js` :

   ```js
   { title: 'Mon titre', stem: 'mon-titre' },
   ```

Pour convertir des WAV en MP3 adaptés au web (192 kbps) avec [ffmpeg](https://ffmpeg.org/) :

```bash
ffmpeg -i "Mon titre (Instrumental).wav" -codec:a libmp3lame -b:a 192k static/music/stems/mon-titre-instru.mp3
```

## Technique

- **Three.js** pour la 3D : textures de la pochette dessinées dans des `<canvas>` (couleur, relief, brillance, vernis),
  `MeshPhysicalMaterial` avec *clearcoat*, `InstancedMesh` pour la couronne de fréquences.
- **Web Audio API** pour le son : pistes décodées en mémoire et démarrées au même instant de l'horloge audio,
  un gain par piste pour les modes, `AnalyserNode` pour le spectre, scratch calculé échantillon par échantillon.
- **Vite** pour le développement et le build.

## Droits

La musique, la pochette et les visuels appartiennent à **WEB**. Ce dépôt est privé et ne doit pas être rendu public
avec ces fichiers sans l'accord du groupe.
