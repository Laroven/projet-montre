# Projet Montre

Espace collaboratif de conception, modélisation 3D, direction artistique, stratégie et communication autour de notre projet de montre.

> Ce dépôt est **privé**. Il est la source de référence commune de l'équipe et de ses assistants Claude.
>
> Suivi des tâches : [Projet Montre — Pilotage](https://github.com/users/Laroven/projects/1) (GitHub Projects).

---

## Présentation du projet

Nous concevons une montre et préparons sa mise en valeur. La modélisation 3D a déjà commencé sur Blender. Le concept, la cible, les livrables et les échéances seront précisés à partir des documents officiels du projet (à déposer dans `01_BRIEF/documents-originaux/`).

## Composition de l'équipe

| Membre | Identifiant GitHub | Branche personnelle | Rôle |
|---|---|---|---|
| Membre 1 | `Laroven` | `membre/laroven` | à confirmer |
| Membre 2 | `Romain1180` | `membre/romain1180` | à confirmer |
| Membre 3 | `HectorLavernhe` | `membre/hectorlavernhe` | à confirmer |

Trois pôles sont proposés (produit et modélisation 3D ; design et direction artistique ; stratégie, communication et digital). Leur attribution reste à décider : voir [EQUIPE.md](EQUIPE.md).

## Objectifs

- Concevoir et modéliser une montre cohérente et qualitative.
- Définir une direction artistique commune à tous les supports.
- Produire les supports de mise en valeur demandés par le brief.
- Livrer un projet professionnel dans les délais.

Les objectifs détaillés seront fixés après analyse du brief ([CONTEXTE.md](CONTEXTE.md), [01_BRIEF/objectifs.md](01_BRIEF/objectifs.md)).

## Architecture des dossiers

```text
projet-montre/
├── CLAUDE.md               Instructions communes à tous les assistants IA
├── README.md               Ce fichier
├── CONTEXTE.md             Connaissances communes sur le projet
├── AVANCEMENT.md           Synthèse de l'avancement (référence : GitHub Projects)
├── DECISIONS.md            Registre des décisions et propositions
├── EQUIPE.md               Membres, rôles, responsabilités
├── ROADMAP.md              Phases du projet
├── CONTRIBUTING.md         Guide de collaboration Git / GitHub
├── CHANGELOG.md            Historique des évolutions importantes
├── RESSOURCES.md           Ressources externes et fichiers lourds
├── .github/                Modèles d'Issues et de Pull Request
├── 00_GESTION_PROJET/      Planning, comptes rendus, rapports des membres, suivi
├── 01_BRIEF/               Consignes officielles et cahier des charges
├── 02_STRATEGIE/           Benchmark, marché, positionnement, personas, concept
├── 03_DIRECTION_ARTISTIQUE/ Moodboards, logos, couleurs, typographies, charte
├── 04_PRODUIT_3D/          Blender, scripts, textures, matériaux, rendus
├── 05_DIGITAL/             UX/UI, maquettes, prototypes, site, application
├── 06_COMMUNICATION/       Stratégie, storytelling, réseaux sociaux, vidéo
├── 07_LIVRABLES/           Documents, présentation, exports finaux, soutenance
└── 08_ARCHIVES/            Versions abandonnées ou remplacées
```

Chaque dossier principal contient un `README.md` qui explique son usage et ses règles.

## Outils utilisés

| Outil | Usage |
|---|---|
| GitHub (dépôt, Issues, Projects) | Source de référence, suivi des tâches |
| GitHub Desktop | Synchronisation simple pour les membres peu familiers de Git |
| Git LFS | Suivi des fichiers lourds (`.blend`, `.psd`, `.ai`, textures) — inclus dans GitHub Desktop |
| Blender | Modélisation 3D, matériaux, éclairage, rendus |
| Claude / Claude Code | Assistant de production et de gestion du contexte |
| Stockage externe (Google Drive ou équivalent, à confirmer) | Vidéos, rendus 4K, séquences d'images |
| Autres outils (Figma, Adobe…) | À confirmer selon le brief |

## Méthode de collaboration

1. Chaque tâche est une **Issue** GitHub, suivie dans le tableau **[Projet Montre — Pilotage](https://github.com/users/Laroven/projects/1)** (vues : Kanban général, Par priorité, Par membre, Roadmap chronologique, Tâches à valider).
2. Chacun travaille sur **sa branche personnelle** (`membre/<identifiant>`), jamais directement sur `main`.
3. On rassemble le travail dans `main` via une **Pull Request** depuis sa branche, relue par au moins un autre membre.
4. Les décisions sont consignées dans [DECISIONS.md](DECISIONS.md) (Proposition → À valider → Validée).
5. À la fin de chaque mission, un **rapport** est déposé dans `00_GESTION_PROJET/rapports-membres/membre-0X/`.

Le pas-à-pas est dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Rejoindre le projet

1. Accepter l'invitation reçue par e-mail (ou sur github.com → notifications).
2. Installer **GitHub Desktop** (https://desktop.github.com) et s'y connecter avec son compte GitHub.
3. Cloner le dépôt : *File → Clone repository → projet-montre*.
4. Lire, dans l'ordre : `CLAUDE.md`, ce README, `CONTEXTE.md`, `EQUIPE.md`, `CONTRIBUTING.md`.
5. Compléter sa fiche dans `EQUIPE.md` (via une branche et une Pull Request).

## Fichiers de référence

- [CLAUDE.md](CLAUDE.md) — règles communes aux assistants IA
- [CONTEXTE.md](CONTEXTE.md) — connaissances sur le projet
- [AVANCEMENT.md](AVANCEMENT.md) — synthèse de l'avancement
- [DECISIONS.md](DECISIONS.md) — registre des décisions
- [EQUIPE.md](EQUIPE.md) — équipe et responsabilités
- [ROADMAP.md](ROADMAP.md) — phases du projet
- [CONTRIBUTING.md](CONTRIBUTING.md) — guide de collaboration
- [CHANGELOG.md](CHANGELOG.md) — historique
- [RESSOURCES.md](RESSOURCES.md) — ressources externes
- [00_GESTION_PROJET/GUIDE_CLAUDE.md](00_GESTION_PROJET/GUIDE_CLAUDE.md) — utiliser Claude avec le projet

## Utiliser Claude Code avec le projet

1. Cloner le dépôt sur son ordinateur (voir ci-dessus).
2. Ouvrir le dossier local `projet-montre` dans Claude Code (application de bureau Claude ou terminal : `cd projet-montre` puis `claude`).
3. Claude Code lit automatiquement `CLAUDE.md`. Coller ensuite le **prompt d'initialisation** fourni dans [00_GESTION_PROJET/GUIDE_CLAUDE.md](00_GESTION_PROJET/GUIDE_CLAUDE.md).
4. Avant chaque mission, demander à Claude de récupérer les dernières modifications et de relire le contexte ; après chaque mission, lui demander de rédiger le rapport et de préparer le commit sur une branche.
