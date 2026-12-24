# RobotFindsKitten

[![Build](https://github.com/Btadel/RobotFindsKitten1/actions/workflows/build.yml/badge.svg)](https://github.com/Btadel/RobotFindsKitten1/actions/workflows/build.yml)

Version en Java et en console du jeu classique *robotfindskitten*. Le robot R.O.B. explore un donjon de 10 pièces à la recherche du chaton, caché parmi des dizaines d'objets qui ne sont pas des chatons.

```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%#           %         `  %            %'           %           %
%            %G           %            %            %           %
%     V      ! '          ! I          !            !           %
%      '     %            %          M'%            %          '%
%            %  x         %  B         %        z   %    O      %
%%%%%%!%%%%%%%%%%%%!%%%%%%%%%%%%!%%%%%%%%%%%%!%%%%%%%%%%%%!%%%%%%
%            %      '     %            %            %           %
%            %            %            %       :'   %        '  %
%            !            !            !            !           %
%  '         %            %            %            %       :   %
%            %            %           '%            %           %
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
R.O.B[0]>
```

## Règles

| Symbole | Élément |
| --- | --- |
| `#` | Le robot |
| `%` | Mur |
| `!` | Porte fermée. Il faut une clé pour l'ouvrir. |
| `'` | Clé |
| autre caractère | Un objet, qui peut être le chaton, un téléporteur ou un « non-chaton » avec sa description |

Le robot ramasse les clés pour ouvrir les portes entre les pièces. Chaque objet inspecté affiche une petite description absurde, jusqu'à ce qu'on tombe sur le chaton. Le téléporteur donne une capacité qui permet de sauter vers une case vide au hasard. L'invite indique le nombre de clés, puis `T` si le téléporteur est disponible : `R.O.B[2]T>`.

## Commandes

| Touche + Entrée | Action |
| --- | --- |
| `w` `a` `s` `d` | Haut, gauche, bas, droite |
| `t` | Se téléporter (si le téléporteur a été trouvé) |

## Lancer le jeu

Prérequis : JDK 17 ou plus récent.

```bash
git clone https://github.com/Btadel/RobotFindsKitten1.git
cd RobotFindsKitten1
javac -encoding UTF-8 -d out src/*.java
java -cp out RobotFindsKitten
```

## Structure

Le jeu est orienté objet : chaque case de la grille est une sous-classe de `Case`, et chacune définit son symbole, si le robot peut interagir avec elle et ce qui se passe quand il le fait.

| Classe | Rôle |
| --- | --- |
| `RobotFindsKitten` | Point d'entrée, boucle de jeu et déplacements |
| `Grille` | Génération du donjon (pièces, murs, portes, objets) et affichage |
| `Robot`, `Point` | Robot (position, clés, téléporteur) et coordonnées |
| `Case` | Classe abstraite de base des éléments de la grille |
| `Mur`, `Porte`, `Cle`, `Teleporteur`, `Kitten`, `NonKitten` | Éléments du donjon |

Projet réalisé en équipe dans le cadre d'un cours à l'Université de Montréal.
