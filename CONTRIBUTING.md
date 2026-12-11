# GUIDE DE COLLABORATION

Ce guide s'adresse à des personnes qui ne connaissent pas forcément GitHub. Il utilise **GitHub Desktop** (application gratuite, sans ligne de commande). Les commandes équivalentes en terminal sont indiquées pour ceux qui préfèrent.

## Le principe en une phrase

`main` contient le travail validé et rassemblé. **Chaque membre a sa propre branche** ; il y enregistre ses modifications (**commits**), les envoie sur GitHub (**push**), puis demande leur intégration dans `main` (**Pull Request**), relue par un autre membre.

## Les branches de l'équipe

| Branche | Qui | Usage |
|---|---|---|
| `main` | Toute l'équipe (via Pull Request uniquement) | Travail commun validé et assemblé |
| `membre/laroven` | Laroven | Branche personnelle de travail |
| `membre/romain1180` | Romain1180 | Branche personnelle de travail |
| `membre/hectorlavernhe` | HectorLavernhe | Branche personnelle de travail |

- On ne travaille **que sur sa propre branche** ; on ne pousse jamais sur la branche d'un autre membre.
- On récupère régulièrement le contenu de `main` dans sa branche (section 2) pour rester à jour et limiter les conflits.
- Pour une tâche importante ou expérimentale, on peut créer une sous-branche à partir de sa branche personnelle (voir section 4), puis la fusionner dans sa branche personnelle.

---

## 1. Cloner le dépôt (une seule fois)

1. Installer GitHub Desktop : https://desktop.github.com puis se connecter avec son compte GitHub.
2. *File → Clone repository…* → onglet *GitHub.com* → choisir `projet-montre`.
3. Choisir un dossier local **hors** d'un dossier synchronisé (évitez iCloud Drive, OneDrive ou Google Drive, qui peuvent corrompre le dossier `.git`).
4. Cliquer sur *Clone*.

Terminal : `git clone https://github.com/Laroven/projet-montre.git`

> Git LFS (fichiers lourds) est intégré à GitHub Desktop. En terminal, installez-le une fois : `git lfs install`.

## 2. Se placer sur sa branche et récupérer les nouveautés

À faire **avant chaque séance de travail**.

1. Dans GitHub Desktop, menu *Current branch* → choisir **sa** branche (`membre/<identifiant>`). La première fois, elle apparaît dans l'onglet *Remote* ou après un *Fetch origin*.
2. Cliquer sur *Fetch origin*, puis *Pull origin* si le bouton apparaît.
3. Récupérer les travaux validés des autres : menu *Branch → Update from main* (ou *Merge into current branch…* → `main`).

Terminal :

```bash
git switch membre/<identifiant>
git pull
git fetch origin
git merge origin/main
```

## 3. Créer une sous-branche (facultatif)

Pour une tâche importante qu'on veut isoler :

1. Se placer sur sa branche personnelle.
2. *Current branch → New branch*, nommée selon la convention ci-dessous, **à partir de sa branche personnelle**.
3. Une fois la tâche terminée, la fusionner dans sa branche personnelle (*Branch → Merge into current branch*) ou ouvrir une Pull Request vers `main`.

Terminal : `git switch -c feat/produit-3d-bracelet membre/<identifiant>`

## 4. Nommer les branches

Branches personnelles : `membre/<identifiant-github-en-minuscules>`.

Sous-branches de tâche :

| Type de travail | Convention | Exemple |
|---|---|---|
| Produit / 3D | `feat/produit-3d-description` | `feat/produit-3d-boitier` |
| Design / DA | `feat/design-description` | `feat/design-palette-couleurs` |
| Digital | `feat/digital-description` | `feat/digital-wireframes-site` |
| Marketing / communication | `feat/marketing-description` | `feat/marketing-personas` |
| Documentation | `docs/description` | `docs/analyse-brief` |
| Correction | `fix/description` | `fix/liens-readme` |

Minuscules, mots séparés par des tirets, sans accents ni espaces.

## 5. Effectuer un commit

Un commit est un point de sauvegarde avec un message.

1. Dans GitHub Desktop, cocher les fichiers à inclure (colonne de gauche).
2. Écrire un résumé explicite en bas à gauche, par exemple : `Ajoute le moodboard matériaux v1` ou `Corrige les proportions du boîtier (montre_v004)`.
3. Cliquer sur *Commit to <nom-de-branche>*.

Terminal : `git add <fichiers>` puis `git commit -m "Ajoute le moodboard matériaux v1"`

Bonnes pratiques : un commit = une modification cohérente ; message au présent ; mentionner l'Issue (`#12`) si possible.

## 6. Effectuer un push

Envoie vos commits sur GitHub. Cliquer sur *Push origin*.

Terminal : `git push` (la première fois : `git push -u origin <nom-de-branche>`)

**Jamais de force push** (*Force push* / `git push --force`).

## 7. Créer une Pull Request

1. Après le push, cliquer sur *Create Pull Request* (ou sur github.com, bouton *Compare & pull request*). Vérifier : **base = `main`**, **compare = sa branche personnelle**.
2. Remplir le modèle proposé (objectif, tâche liée, fichiers, impacts, éléments à valider).
3. Écrire `Closes #<numéro>` pour lier l'Issue.
4. Désigner au moins un relecteur (*Reviewers*).

## 8. Valider les modifications

Procédure de l'équipe (appliquée même si GitHub ne peut pas l'imposer techniquement) :

1. Au moins **un autre membre** relit la Pull Request et laisse un commentaire ou une approbation (*Review changes → Approve*).
2. Les changements touchant une décision collective, la direction artistique validée ou le fichier Blender de référence nécessitent l'accord **des membres concernés**.
3. L'auteur de la Pull Request ne la fusionne pas seul sans relecture, sauf correction mineure (faute de frappe, lien cassé) signalée dans la Pull Request.
4. Fusion avec *Merge pull request*. **Les branches personnelles `membre/…` ne sont jamais supprimées** : on continue à y travailler après la fusion (les sous-branches de tâche peuvent l'être).
5. Mettre à jour la carte dans GitHub Projects (statut « Terminé »).

Le détail est dans `00_GESTION_PROJET/suivi/PROCEDURE_VALIDATION.md`.

## 9. Éviter les conflits

- Récupérer `main` dans sa branche avant de commencer (section 2).
- Travailler uniquement dans les dossiers de sa mission.
- Faire des Pull Requests petites et fréquentes.
- Ne pas modifier le même fichier qu'un autre membre en même temps : l'annoncer dans l'Issue.
- **Fichiers Blender, Photoshop, Illustrator** : ils ne peuvent pas être fusionnés. Une seule personne modifie un fichier donné à un moment donné ; on crée une nouvelle version (`montre_v005.blend`) plutôt que de modifier celle d'un autre.
- Fichiers communs (`AVANCEMENT.md`, `DECISIONS.md`) : modifications courtes, rapidement fusionnées.
- En cas de conflit : ne rien forcer, prévenir l'autre membre et résoudre ensemble.

## 10. Fichiers lourds

- `.blend`, `.psd`, `.ai`, textures `.exr`/`.hdr`/`.tif` : suivis automatiquement par Git LFS (`.gitattributes`). Vérifier la taille avant d'ajouter (au-delà de ~200 Mo, en parler à l'équipe).
- Vidéos, séquences d'images, rendus 4K : **pas dans Git**. Les déposer sur le stockage externe de l'équipe et ajouter le lien dans `RESSOURCES.md`.
- Ce qui doit rester local sans être versionné peut être placé dans un dossier nommé `_local/` (ignoré par Git, où qu'il soit). Ces fichiers ne sont pas sauvegardés sur GitHub : gardez-en une copie de sécurité ailleurs.
- Jamais de mots de passe, clés API, fichiers `.env` ou données personnelles dans le dépôt.

## 11. Utiliser Claude Code dans le dossier local

1. Ouvrir le dossier cloné `projet-montre` dans Claude Code (application de bureau Claude ou terminal : `cd projet-montre` puis `claude`).
2. Claude lit automatiquement `CLAUDE.md`. Coller le prompt d'initialisation de `00_GESTION_PROJET/GUIDE_CLAUDE.md`.
3. Lui indiquer la mission et l'Issue correspondante ; lui demander de travailler sur une branche dédiée.
4. En fin de mission, lui demander : rapport de mission, mise à jour proposée d'`AVANCEMENT.md`, commit et push de la branche, préparation de la Pull Request.
5. Relire ce que Claude a modifié avant de valider (onglet *Changes* de GitHub Desktop).

Guide complet : `00_GESTION_PROJET/GUIDE_CLAUDE.md`.
