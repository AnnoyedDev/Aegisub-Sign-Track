<div align="center">

<img src="docs/logo.png" width="96" alt="">

# AegiSignTrack

Tracking, cache et typeset d'un sign dans une seule fenêtre, pour Aegisub.

**Français** | [English](README.en.md)

[![Licence : CC BY-NC-SA 4.0](https://img.shields.io/badge/licence-CC%20BY--NC--SA%204.0-1689C6)](LICENSE)

</div>

AegiSignTrack suit un élément de la vidéo et écrit les lignes ASS correspondantes : un cache sur le sign
d'origine, un texte posé dessus, ou le mouvement seul appliqué à des lignes existantes. Il se compose
d'un exécutable Rust (Linux, Windows) et d'un plugin Lua pour Aegisub.

![La fenêtre d'AegiSignTrack pendant que le sign entre dans l'image](docs/demo.webp)

## Fonctions

- Suivi par points ou par zone : translation, échelle, rotation, cisaillement, perspective, mesh.
- Gère les fondus, les objets cachés, recouverts ou hors champ, et les aplats sans texture.
- Cache en aplat, en dégradés ou en image vectorisée (lourd pour le script).
- Texte stylé, ou mouvement appliqué aux lignes déjà écrites dans Aegisub.
- Export vers Aegisub, le presse-papiers, un `.ass`, ou en données de tracking (After Effects, Power Pin).
- Plusieurs objets dans le même plan.

## Installation

1. Télécharger la dernière [release](https://github.com/AnnoyedDev/Aegisub-Sign-Track/releases)
   (exécutable et plugin).
2. Installer `ffmpeg` et `ffprobe` (PATH, à côté de l'exécutable, ou dossier choisi dans les réglages).
3. Copier `aegisigntrack.lua` dans `automation/autoload` d'Aegisub
   (`~/.aegisub/automation/autoload/` ou `%APPDATA%\Aegisub\automation\autoload\`).
4. Si l'exécutable n'est pas dans le PATH : *Automatisme > AegiSignTrack > Chemin du tracker*.

Compiler soi-même : `cargo build --release`. Pour Windows depuis Linux (avec `mingw-w64-gcc`) :

```sh
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu
```

## Utilisation

Dans Aegisub, sélectionner les lignes du sign puis *Automatisme > AegiSignTrack > Tracker la sélection*.
Sans Aegisub, lancer l'exécutable et ouvrir (ou glisser) une vidéo.

1. **Tracking** : choisir *Points* ou *Zone*, dessiner la sélection, choisir un profil (*Sign fixe*,
   *Défilement*, *Fondu*...) puis *◀ Tout ▶*. Si le suivi dérape, replacer la sélection sur la frame
   fautive et relancer de là.
2. **Cache** : cocher *Exporter le cache*, régler couleur (pipette), flou (*Mesurer*), marge, dégradés
   ou image.
3. **Texte** : cocher *Exporter le texte* et cliquer pour le placer. Les lignes d'Aegisub peuvent être
   importées et trackées chacune sur sa durée. Le *Plan d'attache* pose le texte en perspective sur une
   surface, et *Corriger ici* le recale quand le dessin change en cours de plan.
4. **Export** : *Envoyer à Aegisub* (annulable par Ctrl+Z) ou *Copier pour Aegisub*. Un récapitulatif
   indique le nombre de lignes, les frames à vérifier et le poids ajouté. Sans cache ni texte, seul le
   mouvement est exporté sur les lignes sélectionnées.

Réglages et travail en cours sont retrouvés à la réouverture du même script ou de la même vidéo.

## Raccourcis

| Touche | Action |
|---|---|
| ← → ou Alt+Q / Alt+D | Frame précédente / suivante |
| Espace | Lecture, pause |
| Ctrl+Z, Ctrl+Maj+Z | Annuler, rétablir |
| H | Masquer les tracés |
| F ou Ctrl+0 | Vidéo entière |
| Molette | Zoom |
| Alt+molette / Maj+molette | Agrandir / tourner la sélection, le cache ou le texte |
| Clic droit maintenu | Déplacer la vue |

## Vérifier

Sur la timeline, chaque frame est verte (suivie), orange (estimée, à vérifier) ou grise (recouverte, non
exportée). *◀ estimée* et *estimée ▶* passent de l'une à l'autre. Le menu *Vue* propose la courbe de
confiance, une grille sur l'objet, la trajectoire du centre (déplaçable à la souris) et la *Vue
redressée*, qui montre l'objet de face : s'il bouge dedans, le tracking est faux.

![La vue redressée, en bas à gauche de la fenêtre](docs/verification.webp)

## Cas difficiles

| Situation | Solution |
|---|---|
| Mouvement très rapide | *Recherche* sur *Grand*, zone tracée là où l'objet est entier |
| Saut ou bascule brusque | Mode *Zone* avec *Recaler sur la frame de départ* |
| Le texte tremble | La zone est trop loin du texte : *Mettre la zone près du texte* |
| Objet déformé ou vu de biais | Cocher *Cisaillement* ou *Perspective* avant de tracker |
| Surface qui se plie | *Mesh* |
| Objet caché un moment | Mode *Zone* avec *Recaler* : la trajectoire est prolongée puis reprise |
| Page qui tourne, volet | *Recouvrement* sous *Autres suivis* |
| Fondu | Cocher *Opacité* avant de tracker |
| Objet uni, sans texture | Mode *Zone* sur ses bords, canal *Automatique* |
| Objet qui apparaît d'un coup | Partir d'une frame où il est visible et *◀ Tracker* |
| Le sign sort avant la fin | *Avancé > Extrapoler* |
| Données de Mocha ou Blender | *Avancé > Importer des données de tracking...* |

## Exemples

<table>
<tr>
<td align="center" width="25%"><img src="docs/exemples/1-01.webp" width="210" alt="Translation"><br><sub>Translation</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-04.webp" width="210" alt="Rotation"><br><sub>Rotation</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-07.webp" width="210" alt="Perspective"><br><sub>Perspective</sub></td>
<td align="center" width="25%"><img src="docs/exemples/1-08.webp" width="210" alt="Occultation et sortie de cadre"><br><sub>Occultation, sortie de cadre</sub></td>
</tr>
<tr>
<td align="center" width="25%"><img src="docs/exemples/1-05.webp" width="210" alt="Fondu"><br><sub>Fondu</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-03.webp" width="210" alt="Objet qui s'écrase"><br><sub>Cisaillement</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-08.webp" width="210" alt="Livre en perspective"><br><sub>Livre en perspective</sub></td>
<td align="center" width="25%"><img src="docs/exemples/2-09.webp" width="210" alt="Caméra à l'épaule"><br><sub>Caméra à l'épaule</sub></td>
</tr>
</table>

## Tests

`cargo test --release` (nécessite ffmpeg).

## Licence

CC BY-NC-SA 4.0, © 2026 AnnoyedDev. Pas d'usage commercial. Les versions modifiées diffusées gardent la
même licence. Voir `LICENSE`.
