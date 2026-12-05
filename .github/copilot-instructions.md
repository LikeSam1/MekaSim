# Instructions pour GitHub Copilot

Le contexte complet du projet est dans `AGENTS.md` (racine du dépôt). Lis-le, puis `docs/ai/STATE.md` et `docs/ai/ROLE_COPILOT.md`.

Résumé des règles essentielles (au cas où les fichiers ne sont pas chargés automatiquement) :

- Projet : jeu voxel MekaSim, Unity 6.3 LTS, C#, PC Windows.
- `Assets/Scripts/Core/` ne doit jamais utiliser `UnityEngine`. Ce qui dépend d'Unity va dans `Assets/Scripts/Game/`.
- Identifiants en anglais, commentaires en français.
- Pas d'allocations dans les boucles chaudes (maillage, chunks).
- Aucune nouvelle dépendance sans accord. Ne jamais toucher aux fichiers `.meta` à la main.
- Ne pas affirmer qu'un code fonctionne sans l'avoir exécuté : écrire « à tester ».
