# Message d'accueil — à transmettre aux membres

> Texte prêt à envoyer (e-mail, messagerie) aux deux autres membres après l'envoi des invitations.

---

Salut !

Notre espace de travail commun pour le projet montre est prêt sur GitHub. C'est désormais notre **source de référence** : tout ce qui compte (décisions, avancement, fichiers) doit y être.

**Liens**

- Dépôt (privé) : https://github.com/Laroven/projet-montre
- Tableau de suivi « Projet Montre — Pilotage » : https://github.com/users/Laroven/projects/1

**Se connecter**

1. Accepte l'invitation reçue par e-mail (ou via https://github.com/notifications). Sans compte GitHub, crée-en un gratuitement et envoie-moi ton identifiant.
2. Ouvre le lien du dépôt : tu dois voir le README.

**Logiciels à installer**

- GitHub Desktop : https://desktop.github.com (inclut Git LFS pour les fichiers lourds)
- Blender (même version pour toute l'équipe — à confirmer ensemble)
- L'application Claude (https://claude.ai/download) pour utiliser Claude Code dans le dossier du projet
- Les autres outils (Figma, Adobe…) selon ton rôle

**Méthode de travail**

1. Clone le dépôt avec GitHub Desktop, hors d'un dossier iCloud/OneDrive/Google Drive, puis place-toi sur **ta branche** : `membre/romain1180` ou `membre/hectorlavernhe` (menu *Current branch*).
2. Lis dans l'ordre : `CLAUDE.md`, `README.md`, `CONTEXTE.md`, `EQUIPE.md`, `CONTRIBUTING.md`.
3. Complète ta fiche dans `EQUIPE.md`.
4. Tu travailles uniquement sur ta branche ; quand un travail est prêt, tu ouvres une Pull Request de ta branche vers `main`, relue par un autre membre. Pense à récupérer `main` dans ta branche avant chaque séance (*Branch → Update from main*).

**Prompt d'initialisation à donner à ton Claude** (dans Claude Code, dossier `projet-montre` ouvert)

```text
Tu rejoins un projet collaboratif partagé sur GitHub entre trois personnes. Analyse le dépôt en commençant par CLAUDE.md, README.md, CONTEXTE.md, EQUIPE.md, AVANCEMENT.md, DECISIONS.md et ROADMAP.md. Identifie mon rôle, les décisions validées, les tâches en cours et les règles de collaboration. Tu dois travailler en cohérence avec les autres assistants IA du projet. Avant chaque mission, vérifie le contexte actualisé. Après chaque mission, documente ton travail et prépare sa synchronisation sur GitHub. Ne modifie pas les travaux des autres membres sans autorisation.
```

Le guide complet est dans `00_GESTION_PROJET/GUIDE_CLAUDE.md`.

**Règles principales**

- On ne travaille jamais directement sur `main`, ni sur la branche d'un autre ; pas de force push.
- On ne modifie pas le travail d'un autre sans son accord.
- Un fichier Blender = une seule personne à la fois ; on crée une nouvelle version au lieu d'écraser.
- Vidéos et rendus 4K : sur le stockage externe, avec le lien dans `RESSOURCES.md`.
- Les décisions vont dans `DECISIONS.md` ; une proposition n'est pas une décision validée.
- Chaque mission se termine par un rapport dans `00_GESTION_PROJET/rapports-membres/membre-0X/`.
- Jamais de mot de passe, clé API ou donnée personnelle dans le dépôt.

À très vite !
