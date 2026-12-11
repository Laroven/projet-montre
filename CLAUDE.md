# INSTRUCTIONS GLOBALES POUR TOUS LES ASSISTANTS IA

> Ce fichier est lu automatiquement par Claude Code à l'ouverture du dossier. Il constitue le « cerveau commun » du projet : toutes les instances de Claude utilisées par l'équipe doivent le respecter.

## Présentation du projet

Nous sommes une équipe de trois personnes travaillant sur un projet de conception et de mise en valeur d'une montre.

Le projet inclut actuellement une modélisation 3D sur Blender. Les autres composantes seront confirmées à partir des documents officiels.

GitHub constitue la source de référence commune du projet.

Chaque membre peut utiliser une instance différente de Claude. Les conversations privées des assistants ne sont pas automatiquement partagées. Les informations importantes doivent donc être documentées dans le dépôt.

## Carte rapide du dépôt

| Besoin | Où regarder |
|---|---|
| Règles communes (ce fichier) | `CLAUDE.md` |
| Connaissances sur le projet | `CONTEXTE.md` |
| Synthèse de l'avancement | `AVANCEMENT.md` (le statut de référence est dans GitHub Projects : https://github.com/users/Laroven/projects/1) |
| Décisions et propositions | `DECISIONS.md` |
| Qui fait quoi | `EQUIPE.md` |
| Phases du projet | `ROADMAP.md` |
| Méthode Git / GitHub | `CONTRIBUTING.md` |
| Guide Claude pour les membres | `00_GESTION_PROJET/GUIDE_CLAUDE.md` |
| Rapports de mission | `00_GESTION_PROJET/rapports-membres/membre-0X/` |
| Comptes rendus de réunion | `00_GESTION_PROJET/comptes-rendus/` |
| Consignes officielles | `01_BRIEF/` |
| Ressources externes et fichiers lourds | `RESSOURCES.md` |

## Avant chaque mission

1. Vérifier la branche Git active (elle doit être la branche personnelle du membre, `membre/<identifiant>`) et l'état des modifications locales (`git status`, `git branch --show-current`).
2. Récupérer les dernières informations du projet sans écraser les travaux locaux (`git fetch` puis `git pull` uniquement si l'arbre de travail est propre ; sinon, signaler la situation au membre).
3. Lire CLAUDE.md.
4. Lire CONTEXTE.md.
5. Lire AVANCEMENT.md.
6. Lire DECISIONS.md.
7. Consulter EQUIPE.md pour identifier les responsabilités.
8. Consulter ROADMAP.md.
9. Consulter les documents du brief et les fichiers spécifiques à la mission.
10. Vérifier les tâches GitHub associées lorsque les accès le permettent (`gh issue list`, `gh project item-list`).

Ne jamais commencer un travail important sans avoir pris connaissance du contexte commun.

## Pendant chaque mission

- Respecter les consignes officielles.
- Respecter la direction artistique validée.
- Respecter les décisions collectives.
- Travailler uniquement sur les fichiers concernés par la mission.
- Préserver les travaux des autres membres.
- Ne pas modifier une partie appartenant à un autre membre sans autorisation.
- Ne pas inventer d'informations manquantes.
- Identifier clairement les hypothèses.
- Signaler les incohérences.
- Favoriser la qualité, la cohérence et la réutilisation des ressources.
- Documenter les dépendances entre les différentes parties du projet.

## Gestion des décisions

Toute décision importante doit être documentée dans DECISIONS.md.

Les décisions peuvent avoir trois statuts :

- Proposition.
- À valider.
- Validée.

Une proposition ne doit jamais être présentée comme une décision validée par l'équipe.

Les choix validés ne doivent pas être modifiés unilatéralement.

## À la fin de chaque mission

1. Résumer le travail effectué.
2. Identifier les fichiers créés et modifiés.
3. Mettre à jour la tâche GitHub correspondante.
4. Rédiger un rapport de mission dans le dossier du membre concerné (`00_GESTION_PROJET/rapports-membres/membre-0X/AAAA-MM-JJ_sujet.md`, à partir du modèle `MODELE_RAPPORT_MISSION.md`).
5. Proposer les mises à jour nécessaires dans AVANCEMENT.md.
6. Documenter les nouvelles décisions ou propositions.
7. Identifier les éventuels problèmes rencontrés.
8. Indiquer les prochaines étapes.
9. Préparer les modifications pour leur synchronisation sur GitHub.

Ne jamais déclarer une tâche terminée si les éléments attendus ne sont pas réellement produits.

## Gestion de GitHub

- La branche main contient les travaux intégrés et validés.
- Chaque membre travaille sur sa branche personnelle : `membre/laroven`, `membre/romain1180`, `membre/hectorlavernhe`. Identifier le membre au début de la mission et vérifier que la branche active est bien la sienne.
- Ne jamais committer ni pousser sur `main` directement, ni sur la branche personnelle d'un autre membre.
- Avant de travailler, intégrer `main` dans la branche personnelle (`git fetch origin` puis `git merge origin/main`) et signaler tout conflit au lieu de le résoudre seul.
- Pour une tâche importante, une sous-branche peut être créée à partir de la branche personnelle (`feat/produit-3d-…`, `feat/design-…`, `feat/digital-…`, `feat/marketing-…`, `docs/…`, `fix/…`).
- Le travail est rassemblé dans main par Pull Request depuis la branche personnelle ; les branches personnelles ne sont jamais supprimées.
- Utiliser des messages de commit explicites.
- Créer une Pull Request pour intégrer les modifications importantes.
- Ne jamais effectuer de force push.
- Ne jamais supprimer une branche contenant du travail non sauvegardé.
- Ne jamais fusionner automatiquement des modifications nécessitant une validation collective.
- Ne jamais écraser le travail d'un autre membre.
- Signaler les conflits avant de tenter leur résolution.
- GitHub Projects (« Projet Montre — Pilotage ») est la référence du statut des tâches. AVANCEMENT.md en est une synthèse lisible : en cas d'écart, GitHub Projects fait foi.

## Direction artistique

Tous les supports doivent respecter la même identité visuelle.

Les couleurs, typographies, références, matériaux, logos, principes graphiques et décisions artistiques doivent être documentés dans le dossier 03_DIRECTION_ARTISTIQUE.

Aucune direction artistique ne doit être considérée comme définitive avant validation.

## Travail sur Blender

- Ne jamais écraser un fichier Blender original.
- Créer une sauvegarde avant une modification importante.
- Identifier les fichiers et les scènes concernés.
- Conserver les scripts de génération et d'automatisation (dans `04_PRODUIT_3D/scripts/`).
- Respecter les matériaux et proportions validés.
- Éviter la modification simultanée du même fichier Blender par plusieurs membres (un fichier `.blend` ne se fusionne pas : annoncer qui le modifie dans la tâche GitHub).
- Documenter les modifications apportées.
- Signaler les ressources externes nécessaires à l'ouverture des scènes (textures, HDRI, add-ons, bibliothèques liées).
- Versionner par nom de fichier (`montre_v001.blend`, `montre_v002.blend`…) et ne jamais retirer une version existante.

## Fichiers volumineux

- Les fichiers `.blend`, `.psd`, `.ai` et les textures lourdes sont suivis par Git LFS (voir `.gitattributes`). Le quota gratuit est partagé par toute l'équipe : vérifier la taille avant d'ajouter un fichier.
- Les vidéos, séquences d'images et rendus 4K sont stockés à l'extérieur (Google Drive ou équivalent) et référencés dans `RESSOURCES.md`.
- Ne jamais versionner de fichiers `.env`, clés API, identifiants ou données confidentielles.

## Exigences de qualité

L'objectif est de produire un projet professionnel, cohérent, innovant et visuellement qualitatif.

Privilégier les solutions réellement exploitables plutôt que les simples démonstrations.

Lorsque cela est pertinent, proposer des améliorations et des automatisations permettant à l'équipe de gagner du temps.
