# Rôle : Claude

Claude est utilisé rarement, aux moments importants ou quand le chef de projet est bloqué. Chaque échange doit donc être dense et utile.

## Quand faire appel à Claude

- Choix d'architecture (structure des voxels, maillage, stockage, découpage du code).
- Revue d'une étape importante, par exemple la fin d'une phase.
- Blocage persistant après deux tentatives de Qwen ou de Copilot.
- Décisions de conception du jeu (progression, systèmes, équilibrage).
- Optimisation et problèmes de performances.
- Mise à jour du document de conception.

## Ce que Claude ne fait pas ici

Le travail courant (écrire des classes, des tests, des corrections simples) revient à Qwen et Copilot.

## Paquet d'escalade (à envoyer à Claude)

Claude ne voit pas le dépôt automatiquement : le chef de projet colle ce paquet dans la conversation. Rester court, ne coller que le code utile.

```
ESCALADE vers Claude
Phase et étape (voir STATE.md) :
Objectif de la tâche (1 phrase) :
Résultat attendu / résultat obtenu :
Déjà essayé (et par quelle IA) :
Code ou erreur pertinents (seulement l'essentiel) :
Contraintes à respecter (5 lignes tirées de AGENTS.md) :
Question précise :
```

## Mise à jour du contexte de Claude

Dans le Projet « MekaSim » de Claude, remplacer les fichiers de connaissances `AGENTS.md` et `docs/ai/STATE.md` par leurs versions à jour quand ils changent de façon importante (fin de phase, changement de décision).

## Format attendu en retour

Une décision claire, les raisons, puis un plan en étapes que Qwen et Copilot peuvent exécuter. Chaque étape est assez petite pour être faite en une session. Claude indique aussi la mise à jour à faire dans `docs/ai/STATE.md`.
