# GUIDE CLAUDE — Travailler avec Claude sur le projet

Chaque membre utilise sa propre instance de Claude. Les conversations ne sont **pas** partagées entre nous : seul le dépôt GitHub l'est. Tout ce qui compte (décisions, avancement, rapports) doit donc être écrit dans le dépôt.

---

## 1. Installer ou ouvrir Claude Code

Deux possibilités :

- **Application de bureau Claude** (macOS / Windows) : télécharger depuis https://claude.ai/download, se connecter, puis utiliser l'onglet *Code* pour travailler dans un dossier local.
- **Terminal** : suivre la documentation officielle https://docs.claude.com/fr/docs/claude-code/overview (installation, puis commande `claude` dans le dossier du projet).

Une offre Claude permettant l'usage de Claude Code est nécessaire ; vérifier son abonnement avant de commencer.

## 2. Cloner le dépôt GitHub

Voir `CONTRIBUTING.md`, section 1 (GitHub Desktop recommandé). Placer le clone hors d'un dossier synchronisé (iCloud, OneDrive, Google Drive).

## 3. Ouvrir le dossier local dans Claude Code

- Application de bureau : choisir le dossier `projet-montre` comme dossier de travail.
- Terminal : `cd chemin/vers/projet-montre` puis `claude`.

Claude Code lit automatiquement `CLAUDE.md` à la racine.

## 4. Charger le contexte partagé

Au début de chaque nouvelle conversation, coller le **prompt d'initialisation** ci-dessous, en précisant qui vous êtes :

```text
Tu rejoins un projet collaboratif partagé sur GitHub entre trois personnes. Analyse le dépôt en commençant par CLAUDE.md, README.md, CONTEXTE.md, EQUIPE.md, AVANCEMENT.md, DECISIONS.md et ROADMAP.md. Identifie mon rôle, les décisions validées, les tâches en cours et les règles de collaboration. Tu dois travailler en cohérence avec les autres assistants IA du projet. Avant chaque mission, vérifie le contexte actualisé. Après chaque mission, documente ton travail et prépare sa synchronisation sur GitHub. Ne modifie pas les travaux des autres membres sans autorisation.

Je suis : [Prénom] — membre-0X — identifiant GitHub : [identifiant] — ma branche : membre/[identifiant en minuscules].
```

## 5. Récupérer les dernières modifications

Avant chaque séance : dans GitHub Desktop, *Fetch origin* puis *Pull origin* sur `main`. Ou demander à Claude :

```text
Vérifie que je suis sur ma branche personnelle et l'état local, puis intègre les dernières modifications de main dans ma branche sans écraser mon travail en cours (signale-moi tout conflit). Résume ce qui a changé depuis ma dernière séance.
```

## 6. Commencer une nouvelle mission

```text
Nouvelle mission : [description]. Tâche GitHub : #[numéro].
Relis le contexte commun, vérifie que je suis sur ma branche personnelle à jour de main, puis travaille dessus (ou crée une sous-branche [feat/…-description] à partir d'elle si la tâche est importante).
Propose-moi un plan avant de modifier des fichiers. Travaille uniquement dans [dossier(s)].
```

Bonnes pratiques :

- Une mission = une Issue ; le travail se fait sur sa branche personnelle.
- Passer la carte à « En cours » dans GitHub Projects.
- Demander à Claude de signaler ses hypothèses et de ne rien inventer.

## 7. Enregistrer et synchroniser son travail

En fin de mission :

```text
Mission terminée. Rédige le rapport de mission dans 00_GESTION_PROJET/rapports-membres/membre-0X/ à partir du modèle, propose la mise à jour d'AVANCEMENT.md, ajoute les décisions ou propositions dans DECISIONS.md, puis fais un commit explicite sur ma branche personnelle et pousse-la. Prépare le texte de la Pull Request (de ma branche vers main) selon le modèle.
```

Ensuite : relire les changements, créer la Pull Request, demander une relecture, passer la carte à « À valider ».

## 8. Éviter les conflits avec les autres membres

- Toujours travailler sur sa branche personnelle, mise à jour depuis `main`.
- Ne modifier que les fichiers de sa mission ; les rapports vont dans son propre dossier `membre-0X/`.
- Fichiers Blender / Photoshop / Illustrator : une seule personne à la fois, nouvelle version plutôt que réécriture ; l'annoncer dans l'Issue.
- Modifications des fichiers communs (`AVANCEMENT.md`, `DECISIONS.md`) : courtes et vite fusionnées.
- Si Claude détecte un conflit, il doit le signaler et attendre votre accord avant de le résoudre.
- Jamais de force push, jamais de suppression de branche contenant du travail non fusionné.

---

## Ce que Claude ne doit jamais faire sur ce projet

- Présenter une proposition comme une décision validée.
- Modifier le travail d'un autre membre sans autorisation.
- Écraser un fichier `.blend` original.
- Fusionner une Pull Request qui nécessite une validation collective.
- Ajouter des secrets, mots de passe ou données personnelles dans le dépôt.
- Déclarer une tâche terminée si le livrable n'existe pas réellement.
