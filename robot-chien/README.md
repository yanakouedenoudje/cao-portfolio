# Robot chien à 4 roues

![Rendu 3D du robot chien](images/robot_chien.png)

Robot chien à quatre roues modélisé sous Autodesk Fusion : corps allongé avec visage, quatre jambes articulées à segments terminées par des roues à crampons, et capteur LiDAR RPLIDAR C1 sur le dessus.

## Contexte

[À COMPLÉTER : origine du modèle (conception personnelle ou modèle de référence, avec la source).]

Le capteur LiDAR RPLIDAR C1 est un composant commercial (Slamtec). [À COMPLÉTER : source du modèle 3D du RPLIDAR C1, réalisé par moi ou téléchargé, avec le lien.]

## Caractéristiques

| Élément | Valeur |
|---|---|
| Encombrement de l'assemblage | environ 200 × 338 × 237 mm |
| Jambe | environ 90 × 50 × 22 mm |
| Jambe 2 | environ 86 × 37 × 21 mm |
| Roue | Ø environ 64 mm, largeur 24 mm |
| Matériau prévu | PLA (corps, jambes), TPU ou caoutchouc (pneus) : suggestion |

## Ma contribution

- Assemblage complet des pièces avec liaisons (joints) sous Fusion.
- [À COMPLÉTER : pièces modélisées par moi.]

## Fichiers

| Fichier | Contenu |
|---|---|
| `robot_chien_assemblage.f3z` | Archive Fusion de l'assemblage complet |
| `robot_chien_assemblage.step` | Assemblage complet, format universel |
| `robot_chien_assemblage.stl` | Maillage de l'assemblage, visualisable en 3D sur GitHub |
| `pieces/` | Jambes et roue séparées (.f3d, .step, .stl) |
| `images/` | Rendus et captures |

Certaines pièces (jambes, roues) sont communes avec les projets robot à 2 roues et robot désherbeur.

## Outils

- Autodesk Fusion (licence personnelle, usage non commercial)

## Pistes d'amélioration

- Étudier la marche ou le mouvement des jambes (limites des articulations) et réaliser une animation.
- Dimensionner la motorisation et intégrer l'électronique de commande.
- Exploiter le LiDAR pour la navigation.

## Auteur

Yan AKOUEDENOUDJE — [Portfolio](https://yanakouedenoudje.github.io) · [GitHub](https://github.com/yanakouedenoudje)
