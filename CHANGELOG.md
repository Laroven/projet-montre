# CHANGELOG

Historique des évolutions importantes du projet (structure, décisions majeures, versions de livrables). Les détails de chaque modification sont dans l'historique Git et les Pull Requests.

Format : `## [AAAA-MM-JJ] Titre` puis la liste des changements (Ajouté / Modifié / Supprimé / Archivé).

---

## [2026-12-11] Équipe et branches personnelles

### Ajouté

- Identifiants GitHub de l'équipe : Laroven, Romain1180, HectorLavernhe.
- Branches personnelles `membre/laroven`, `membre/romain1180`, `membre/hectorlavernhe`, créées depuis `main`.
- Décision D007 (organisation des branches, à valider).

### Modifié

- `CONTRIBUTING.md`, `CLAUDE.md`, `README.md`, `EQUIPE.md`, guide Claude et message d'accueil : travail sur branche personnelle puis rassemblement dans `main` par Pull Request.

## [2026-12-11] Initialisation de l'environnement collaboratif

### Ajouté

- Dépôt privé `projet-montre` sur GitHub.
- Arborescence complète du projet (`00_GESTION_PROJET/` à `08_ARCHIVES/`) avec un `README.md` par dossier principal.
- Fichiers de référence : `CLAUDE.md`, `README.md`, `CONTEXTE.md`, `AVANCEMENT.md`, `DECISIONS.md`, `EQUIPE.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `RESSOURCES.md`.
- Modèles d'Issues (nouvelle tâche, problème, validation) et de Pull Request.
- Guide Claude (`00_GESTION_PROJET/GUIDE_CLAUDE.md`) avec prompt d'initialisation.
- Modèles de rapport de mission et de compte rendu de réunion.
- `.gitignore` (fichiers temporaires, caches et sauvegardes Blender, fichiers système, secrets) et `.gitattributes` (Git LFS pour `.blend`, `.psd`, `.ai`, textures lourdes).
- Labels, premières Issues et tableau GitHub Projects « Projet Montre — Pilotage ».
- Décisions D001 à D003 (validées) et D004 à D006 (à valider / propositions).
