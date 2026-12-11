# REGISTRE DES DÉCISIONS

> Toute décision importante est consignée ici. Statuts possibles :
>
> - **Proposition** — idée formulée, non discutée par l'équipe.
> - **À valider** — discutée, en attente d'accord collectif.
> - **Validée** — acceptée par l'équipe. Ne se modifie pas unilatéralement : toute remise en cause passe par une nouvelle entrée.
>
> Une proposition ne doit jamais être présentée comme une décision validée.

## Comment ajouter une entrée

1. Prendre l'identifiant suivant (D008, D009…).
2. Remplir tous les champs ci-dessous.
3. Ajouter l'entrée via une branche `docs/decision-DXXX` et une Pull Request.
4. Passer au statut « Validée » uniquement après accord de l'équipe (en réunion consignée dans `00_GESTION_PROJET/comptes-rendus/` ou par approbation de la Pull Request par les membres concernés).

---

## Vue d'ensemble

| ID | Date | Sujet | Statut |
|---|---|---|---|
| D001 | 2026-12-11 | Espace collaboratif | Validée |
| D002 | 2026-12-11 | Assistant IA | Validée |
| D003 | 2026-12-11 | Outil de modélisation 3D | Validée |
| D004 | 2026-12-11 | Référence du suivi des tâches | À valider |
| D005 | 2026-12-11 | Gestion des fichiers volumineux | Proposition |
| D006 | 2026-12-11 | Répartition en trois pôles | Proposition |
| D007 | 2026-12-11 | Organisation des branches | À valider |

---

## D001 — Espace collaboratif

- **Identifiant** : D001
- **Date** : 2026-12-11
- **Sujet** : Espace collaboratif
- **Décision** : Utiliser GitHub comme espace collaboratif et source de référence commune du projet.
- **Justification** : Historique complet des modifications, suivi des tâches (Issues, Projects), accès partagé par toutes les instances de Claude via le dépôt.
- **Membres concernés** : Toute l'équipe
- **Statut** : Validée
- **Fichiers impactés** : Ensemble du dépôt

## D002 — Assistant IA

- **Identifiant** : D002
- **Date** : 2026-12-11
- **Sujet** : Assistant IA
- **Décision** : Utiliser Claude comme assistant de production et de gestion du contexte.
- **Justification** : Chaque membre dispose de sa propre instance ; le contexte commun est partagé via `CLAUDE.md` et les fichiers de référence.
- **Membres concernés** : Toute l'équipe
- **Statut** : Validée
- **Fichiers impactés** : `CLAUDE.md`, `00_GESTION_PROJET/GUIDE_CLAUDE.md`

## D003 — Outil de modélisation 3D

- **Identifiant** : D003
- **Date** : 2026-12-11
- **Sujet** : Outil de modélisation 3D
- **Décision** : Utiliser Blender pour la modélisation de la montre.
- **Justification** : La modélisation a déjà commencé sur Blender.
- **Membres concernés** : Pôle produit et modélisation 3D (et toute l'équipe pour les rendus)
- **Statut** : Validée
- **Fichiers impactés** : `04_PRODUIT_3D/`

## D004 — Référence du suivi des tâches

- **Identifiant** : D004
- **Date** : 2026-12-11
- **Sujet** : Référence du suivi des tâches
- **Proposition** : Le tableau GitHub Projects « Projet Montre — Pilotage » est la référence du statut des tâches ; `AVANCEMENT.md` n'en est qu'une synthèse pour les assistants IA.
- **Justification** : Éviter deux systèmes de suivi concurrents.
- **Membres concernés** : Toute l'équipe
- **Statut** : À valider (consigne de lancement, à confirmer par les deux autres membres)
- **Fichiers impactés** : `AVANCEMENT.md`, `CLAUDE.md`

## D005 — Gestion des fichiers volumineux

- **Identifiant** : D005
- **Date** : 2026-12-11
- **Sujet** : Gestion des fichiers volumineux
- **Proposition** : Suivre les fichiers de travail lourds mais modifiés régulièrement (`.blend`, `.psd`, `.ai`, textures `.exr`/`.hdr`/`.tif`) avec Git LFS ; stocker les vidéos, séquences d'images et rendus 4K sur un stockage externe référencé dans `RESSOURCES.md`.
- **Justification** : Le quota Git LFS gratuit du propriétaire du dépôt (10 Gio de stockage et 10 Gio de téléchargement par mois sur GitHub Free selon la documentation GitHub, à vérifier dans *Settings → Billing*) est partagé par toute l'équipe ; chaque téléchargement par un membre consomme la bande passante. Les vidéos et rendus l'épuiseraient rapidement.
- **Membres concernés** : Toute l'équipe
- **Statut** : Proposition
- **Fichiers impactés** : `.gitattributes`, `.gitignore`, `RESSOURCES.md`, `04_PRODUIT_3D/README.md`

## D006 — Répartition en trois pôles

- **Identifiant** : D006
- **Date** : 2026-12-11
- **Sujet** : Répartition en trois pôles
- **Proposition** : Organiser le travail en trois pôles : Produit et modélisation 3D ; Design et direction artistique ; Stratégie, communication et digital.
- **Justification** : Couvre les grandes composantes probables du projet ; à ajuster selon le brief et les compétences de chacun.
- **Membres concernés** : Toute l'équipe
- **Statut** : Proposition
- **Fichiers impactés** : `EQUIPE.md`, `ROADMAP.md`

## D007 — Organisation des branches

- **Identifiant** : D007
- **Date** : 2026-12-11
- **Sujet** : Organisation des branches
- **Décision** : Une branche personnelle par membre (`membre/laroven`, `membre/romain1180`, `membre/hectorlavernhe`), créée à partir de `main`. Chacun travaille sur sa branche ; le travail est rassemblé dans `main` par Pull Request relue. Les branches personnelles ne sont pas supprimées après fusion.
- **Justification** : Demande de Laroven ; isole le travail de chacun et limite les conflits, notamment sur les fichiers Blender.
- **Membres concernés** : Toute l'équipe
- **Statut** : À valider (décidée par Laroven, à confirmer par Romain1180 et HectorLavernhe)
- **Fichiers impactés** : `CONTRIBUTING.md`, `CLAUDE.md`, `EQUIPE.md`, `README.md`, `00_GESTION_PROJET/GUIDE_CLAUDE.md`

---

## Modèle d'entrée

```markdown
## DXXX — Sujet

- **Identifiant** : DXXX
- **Date** : AAAA-MM-JJ
- **Sujet** :
- **Décision** / **Proposition** :
- **Justification** :
- **Membres concernés** :
- **Statut** : Proposition | À valider | Validée
- **Fichiers impactés** :
```
