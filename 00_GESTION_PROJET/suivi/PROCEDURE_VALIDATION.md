# Procédure de validation des modifications

Cette procédure s'applique à toute intégration dans `main`, que GitHub puisse ou non l'imposer techniquement.

## Pourquoi une procédure manuelle ?

Le dépôt est privé et appartient à un compte GitHub gratuit. Vérification faite le 2026-12-11 dans *Settings → Rules → Rulesets*, GitHub indique que les règles de protection ne seront pas appliquées à ce dépôt privé sans passage à une offre payante (compte d'organisation GitHub Team). Aucune règle n'a donc été créée, pour ne pas donner une fausse impression de protection : la règle repose sur l'engagement de l'équipe et des assistants Claude (voir `CLAUDE.md`).

## Règles

1. **Pas de modification directe sur `main`** : toujours une branche puis une Pull Request.
2. **Une relecture minimum** par un autre membre avant fusion (commentaire ou approbation sur la Pull Request).
3. **Validation collective** (accord des membres concernés) pour :
   - une décision importante (`DECISIONS.md`) ;
   - la direction artistique ;
   - le fichier Blender de référence (proportions, matériaux validés) ;
   - un livrable final (`07_LIVRABLES/`).
4. **Exception** : corrections mineures (faute de frappe, lien cassé) fusionnables par leur auteur, en le signalant dans la Pull Request.
5. **Jamais de force push**, jamais de suppression d'historique.

## Déroulé

| Étape | Qui | Action | Statut GitHub Projects |
|---|---|---|---|
| 1 | Auteur | Pousse sa branche et ouvre une Pull Request (modèle rempli, `Closes #…`) | En cours → À valider |
| 2 | Relecteur | Vérifie, commente, demande des corrections ou approuve | À valider |
| 3 | Auteur | Corrige si besoin (nouveaux commits sur la même branche) | À valider |
| 4 | Relecteur ou auteur après approbation | *Merge pull request* | Terminé |
| 5 | Auteur | Met à jour `AVANCEMENT.md` si nécessaire, dépose le rapport de mission | Terminé |

## Si l'équipe passe un jour sur une offre qui le permet

Activer dans *Settings → Rules → Rulesets* une règle sur `main` : Pull Request obligatoire, 1 approbation, interdiction du force push et de la suppression de branche. Aucune souscription ne doit être faite sans accord de l'équipe.
