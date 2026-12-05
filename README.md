# MekaSim

**MekaSim** est un projet de jeu bac à sable fantasy-futuriste centré sur la conception, la fabrication et la programmation de mekas. Le joueur explore et transforme des mondes, développe des chaînes de production et assemble ses propres machines pour progresser.

> Le projet est au début de son développement. Les systèmes décrits ci-dessous représentent la vision de conception ; ils ne sont pas encore tous implémentés.

## Vision du jeu

MekaSim mêle plusieurs gameplays complémentaires : exploration et extraction, industrie, agriculture et biologie, construction de base, terraformation, découverte de structures et affrontement de boss. Les ressources, connaissances et plans obtenus alimentent la création de mekas toujours plus ambitieux.

Le meka est conçu par le joueur, pièce par pièce. Sa mécanique, sa carrosserie, son énergie et son comportement programmable influencent ses capacités. Dans cet univers fantasy-futuriste, des armes magiques pourront aussi équiper un meka alimenté en mana.

Les grands principes du projet :

- Un bac à sable avec plusieurs voies de progression.
- Des chaînes de fabrication construites par le joueur.
- Des systèmes cohérents, compréhensibles par l’expérimentation et les informations en jeu.
- Des paliers qui ouvrent de nouveaux gameplays, plutôt que de simplement demander davantage de ressources.
- Un meka qui exprime les choix de conception et de programmation du joueur.

## Caractéristiques envisagées

- Monde voxel modifiable, avec des blocs taillables en sous-voxels `16 × 16 × 16`.
- Pièces de meka sous forme de volumes voxel indépendants, de résolution variable.
- Gestion des contraintes de masse, d’énergie, de chaleur et de compatibilité des pièces.
- Programmation du meka par blocs visuels, puis par script.
- Progression reliant exploration, production, construction, biologie et combat.

Ces éléments sont issus du document de conception V0.2 et restent sujets à évolution au fil des prototypes.

## État du projet

La première étape prévue est le **voxel fin** : poser, tailler et afficher des blocs et sous-blocs, puis évaluer les performances. Le dépôt contient actuellement les documents de conception et de coordination ; le prototype jouable reste à réaliser.

Consultez [l’état du projet](docs/ai/STATE.md) pour connaître l’avancement et la prochaine action.

## Technologie et plateforme

- **Plateforme visée :** PC Windows.
- **Prototype actuel :** Unity et C#.
- **Joueur :** solo d’abord, avec une architecture gardée compatible avec un éventuel multijoueur.
- **Moteur définitif :** à confirmer après les tests de performances.

Le détail de l’architecture et des conventions de code se trouve dans [AGENTS.md](AGENTS.md).

## Documents

- [Document de conception V0.2](docs/conception/MekaSim%20%E2%80%94%20Document%20de%20conception-V0.2.pdf)
- [Installation et mise en place](docs/SETUP.md)
- [État et feuille de route](docs/ai/STATE.md)
- [Questions et réponses de conception](docs/conception/Questions-Reponses.txt)

## Démarrage

Pour préparer l’environnement et le projet Unity, suivez le guide [Installation](docs/SETUP.md). Le dépôt ne contient pas encore de projet Unity prêt à ouvrir.
