# MekaSim — contexte commun à toutes les IA

> Ce fichier est lu en premier par toute IA qui travaille sur le dépôt (Copilot, Qwen local, Claude).
> Il décrit le projet, les décisions prises et les règles de travail.
> Le chef de projet (l'utilisateur) est le seul à le modifier ou à valider sa modification.

## Le projet en bref

MekaSim est un jeu voxel solo (code gardé compatible avec le multijoueur) pour PC Windows.
C'est un bac à sable d'automatisation et de progression multi-gameplay, dans l'esprit de Minecraft GT: New Horizons.
Le produit final du joueur est un meka conçu, fabriqué et programmé par lui-même.
Univers fantasy-futuriste (armes magiques via réservoir ou convertisseur de mana), style graphique stylisé et soigné, inspiré de l'anime Knight's & Magic.

La vision complète est dans `docs/DESIGN.md`.

## Décisions prises

| Sujet | Décision |
|---|---|
| Plateforme | PC Windows |
| Joueur | Solo d'abord, code compatible multijoueur |
| Vue | Première personne pour explorer, vue libre pour construire le meka |
| Monde | Voxels, blocs de 16×16×16 sous-voxels taillables |
| Pièces du meka | Volumes voxel indépendants, résolution variable (8³ à 32³), reliés par des articulations |
| Physique | Semi-physique, règles claires |
| Moteur | Unity (prototype), choix final après test de performances |
| Langage | C# |
| Première étape | Phase 0 : voxel fin (voir `docs/ai/STATE.md`) |

## Environnement de référence

- Unity 6.3 LTS (vérifier la version exacte dans `ProjectSettings/ProjectVersion.txt`).
- Machine de test : RX 7900 XTX, Ryzen 7 9800X3D, 32 Go de RAM, Windows.
- Dépôt Git, branche principale `main`.

## Architecture du code

- `Assets/Scripts/Core/` : logique pure (voxels, chunks, sous-voxels, données de maillage). Assembly `MekaSim.Core` avec l'option « No Engine References » : aucun `using UnityEngine`. Ainsi le cœur reste testable et réutilisable si le moteur change.
- `Assets/Scripts/Game/` : tout ce qui dépend d'Unity (rendu, entrées, caméra, interface).
- `Assets/Tests/` : tests EditMode, d'abord pour `Core`.
- `docs/` : conception, installation, fichiers de coordination des IA.

## Conventions de code

- C# ; identifiants en anglais, commentaires et documentation en français.
- Une classe = une responsabilité. Pas de gros fichiers fourre-tout.
- Pas d'allocations mémoire dans les boucles chaudes (maillage, mise à jour des chunks).
- Tests pour tout ce qui est dans `Core`.
- Ne jamais supprimer ni renommer à la main un fichier `.meta`.
- Ne pas éditer à la main les scènes et prefabs (YAML), sauf demande explicite.
- Aucune nouvelle dépendance ou package sans l'accord du chef de projet.
- Commits petits et ciblés, message en français à l'impératif (exemple : « Ajoute le découpage en chunks »).

## Règles de collaboration entre IA

1. Avant de travailler, lire dans l'ordre : `AGENTS.md`, `docs/ai/STATE.md`, puis son fichier de rôle dans `docs/ai/`.
2. Une tâche à la fois, sans déborder du périmètre demandé.
3. Ne jamais affirmer qu'un code fonctionne sans l'avoir exécuté. Unity est lancé par l'humain : écrire « à tester » et indiquer comment tester.
4. Si le blocage dure après deux tentatives, s'arrêter et écrire « BLOQUÉ » avec le paquet d'escalade décrit dans `docs/ai/ROLE_CLAUDE.md`.
5. En fin de session, proposer la mise à jour de `docs/ai/STATE.md` (journal et prochaine action).
6. Ne pas modifier `docs/DESIGN.md` : les décisions de conception appartiennent au chef de projet.
7. En cas de contradiction entre fichiers : `STATE.md` fait foi pour l'état du projet, `AGENTS.md` pour les règles, `DESIGN.md` pour la vision.

## Rôles des IA

| IA | Rôle | Fichier |
|---|---|---|
| Qwen 3.6 27B (local) | Travail quotidien : écrire, tester, corriger, documenter | `docs/ai/ROLE_QWEN.md` |
| GitHub Copilot | Co-pilote dans l'éditeur, en direct avec le chef de projet | `docs/ai/ROLE_COPILOT.md` |
| Claude | Moments importants et déblocages : architecture, revue, décisions | `docs/ai/ROLE_CLAUDE.md` |
