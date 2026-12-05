# Installation de l'environnement

Objectif : un dépôt Git unique qui sert de mémoire commune à toutes les IA, et un poste de travail prêt pour la phase 0.

## 1. Outils de base

1. Git pour Windows (il inclut Git LFS, utilisé pour les gros fichiers binaires).
2. Un compte GitHub, avec le GitHub Student Developer Pack activé (accès à Copilot).
3. Visual Studio Community avec la charge de travail « Développement de jeux avec Unity », ou Visual Studio Code. Les deux fonctionnent avec les fichiers de ce dépôt.
4. Unity Hub, puis l'éditeur Unity 6.3 LTS (ou la LTS la plus récente proposée par le Hub), avec le module Windows Build Support.

## 2. Créer le projet et le dépôt

1. Dans Unity Hub : nouveau projet, modèle « Universal 3D » (rendu URP) ou son équivalent dans votre Hub, nom `MekaSim`.
2. Dans Unity : Edit > Project Settings > Editor. Vérifier `Version Control Mode = Visible Meta Files` et `Asset Serialization Mode = Force Text`.
3. Copier à la racine du dossier du projet les fichiers de ce dépôt de départ (`AGENTS.md`, `.gitignore`, `.gitattributes`, `.github/`, `.clinerules/`, `docs/`).
4. Dans ce dossier, ouvrir un terminal :
   ```
   git init -b main
   git lfs install
   git add .
   git commit -m "Initialise le projet et les fichiers de coordination des IA"
   ```
5. Créer un dépôt privé vide sur GitHub, puis relier et pousser :
   ```
   git remote add origin <adresse du dépôt>
   git push -u origin main
   ```
6. Exporter le document de conception en Markdown dans `docs/DESIGN.md` et faire un commit.

## 3. Structure de code à créer dans Unity

- `Assets/Scripts/Core/` avec une Assembly Definition `MekaSim.Core` (option « No Engine References » cochée).
- `Assets/Scripts/Game/` avec une Assembly Definition `MekaSim.Game` qui référence `MekaSim.Core`.
- `Assets/Tests/` pour les tests EditMode.

## 4. Brancher les IA sur le même dépôt

Le principe : les IA lisent les mêmes fichiers dans le dépôt, donc tout le monde est à jour dès que les fichiers sont à jour. Plus rien à renvoyer à la main, sauf pour Claude (voir plus bas).

- **GitHub Copilot** : dans VS Code, il charge automatiquement `AGENTS.md` et `.github/copilot-instructions.md`. Dans Visual Studio, c'est `.github/copilot-instructions.md` qui sert (il renvoie vers `AGENTS.md`). Pour vérifier : poser une question à Copilot Chat et regarder dans la section des références de la réponse si le fichier d'instructions apparaît.
- **Qwen en local** : installer un serveur local (Ollama ou LM Studio), charger le modèle, puis le connecter à l'éditeur avec une extension qui accepte les modèles locaux (Cline ou Continue, par exemple). Au premier message, demander : « Lis AGENTS.md, docs/ai/STATE.md et docs/ai/ROLE_QWEN.md, puis résume ce que tu as compris. » Le dossier `.clinerules/` sert si vous choisissez Cline. Vérifier dans les réglages de l'extension choisie comment elle charge les fichiers de règles.
- **Claude** : il n'a pas accès automatique au dépôt. Ajouter `AGENTS.md` et `docs/ai/STATE.md` aux connaissances du Projet « MekaSim » et les remplacer quand ils changent de façon importante. Pour une question précise, coller le paquet d'escalade de `docs/ai/ROLE_CLAUDE.md`.

## 5. Routine de session

1. Début : `git pull`, lire `docs/ai/STATE.md`.
2. Travail : une tâche à la fois, avec Qwen ou Copilot.
3. Fin : demander à l'IA le texte de mise à jour de `STATE.md`, vérifier, puis commit et push.
4. Si bloqué après deux tentatives : paquet d'escalade vers Claude.
