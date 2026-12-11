# 04_PRODUIT_3D — Produit 3D

Modélisation et rendu de la montre sur Blender.

## Contenu

| Élément | Usage |
|---|---|
| `blender/` | Fichiers `.blend` de travail et de référence (Git LFS). |
| `scripts/` | Scripts Python Blender (génération, automatisation, rendu). |
| `textures/` | Textures utilisées par les scènes (lourdes : Git LFS ou stockage externe). |
| `materiaux/` | Documentation et bibliothèques de matériaux validés. |
| `modelisation/` | Notes techniques : dimensions, proportions, références, plans. |
| `eclairage/` | Configurations d'éclairage et HDRI (sources dans `RESSOURCES.md`). |
| `animations/` | Notes et fichiers d'animation ; les séquences rendues vont sur le stockage externe. |
| `rendus/` | Rendus de validation légers (PNG/JPG) ; rendus 4K et vidéos sur le stockage externe. |

## Règles

- **Ne jamais écraser un fichier `.blend` original** : enregistrer une nouvelle version (`montre_v001.blend`, `montre_v002.blend`…).
- Une seule personne modifie un fichier `.blend` à la fois ; l'annoncer dans l'Issue GitHub.
- Documenter chaque version dans `blender/JOURNAL_VERSIONS.md` (auteur, date, scènes, changements, ressources nécessaires).
- Utiliser *File → External Data → Make Paths Relative* pour que les textures se retrouvent chez tous les membres.
- Les sauvegardes automatiques (`.blend1`) et caches sont ignorés par Git : gardez-en une copie locale si besoin.
- Vérifier la taille avant d'ajouter un fichier : le quota Git LFS est partagé (voir `DECISIONS.md` — D005).
