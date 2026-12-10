---
description: >-
  Dans INGENEO PRECOMPTA, les mots-clés d'une ligne d'imputation d'un compte
  tiers font proposer cette imputation seulement si l'un d'eux figure dans le
  document.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - ingeneo
---

# Comment définir des mots-clés sur une ligne d'imputation dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet, dans INGENEO PRECOMPTA, de conditionner la proposition d'une ligne d'imputation d'un compte tiers à la présence de mots-clés dans le document. Elle prend environ \[À VÉRIFIER : durée de la procédure] et nécessite l'accès à l'écran de pré-saisie comptable du classeur.

## Objectif

Dans INGENEO PRECOMPTA, un compte tiers peut avoir plusieurs lignes d'imputation dans le panneau `Gestion des imputations` (exemple : un compte de charge et un compte de TVA). Le bouton `Reconnaissance par mots clés` d'une ligne associe des mots-clés à cette imputation.

Quand une ligne d'imputation a des mots-clés, INGENEO PRECOMPTA ne propose son compte dans la pré-saisie comptable que si l'un de ces mots-clés figure dans le document. Sinon, la ligne est proposée sans compte.

Utilisez cette procédure quand un même fournisseur doit être imputé sur des comptes différents selon le contenu de ses factures.

## Prérequis

* Avoir accès à l'écran de pré-saisie comptable du classeur dans le menu `Bannettes`. \[À VÉRIFIER : droit minimum sur le classeur (`Enregistrer les documents` ?)]
* Le compte tiers du document existe dans les référentiels comptables de l'entreprise.
* Le compte tiers a au moins une ligne dans le panneau `Gestion des imputations`.
* Préparer des mots-clés d'au moins 3 caractères, présents sur les factures visées.

Le droit `Autoriser l’accès à la gestion des mots-clés sur les tiers.` n'est pas nécessaire pour enregistrer des mots-clés sur une ligne d'imputation (testé en version 2.21.6).

Procédure observée dans un classeur `Factures d'achat`. \[À VÉRIFIER : le bouton `Reconnaissance par mots clés` existe-t-il aussi dans les classeurs `Factures de vente`, `Banque` et `Notes de frais` ?]

## Étapes

1. Dans INGENEO PRECOMPTA, ouvrez le menu `Bannettes`.
2. Sélectionnez l'entreprise dans la liste des entreprises.
3. Cliquez sur le classeur `Factures d'achat` concerné.
4. Cliquez sur la loupe d'un document du compte tiers, dans la colonne `Actions`.
5. Si la loupe n'ouvre que l'aperçu du document, fermez l'aperçu, puis cliquez sur `Entrer en mode saisie`.
6. Vérifiez que le champ `Compte` de la première ligne d'écriture contient le compte tiers.
7. Cliquez sur `Imputations`, au-dessus des lignes d'écriture.
8. Dans le panneau `Gestion des imputations`, repérez la ligne d'imputation dans la colonne `Compte` (exemple : `626100`).
9. Dans la colonne `Actions` de cette ligne, cliquez sur le bouton `A` (info-bulle `Reconnaissance par mots clés`).
10. Dans le panneau `Gestion des mots clés`, cliquez dans le champ `Mots clés`.
11. Saisissez un mot-clé, puis appuyez sur `Entrée`. Le mot-clé devient une étiquette.
12. Pour reprendre un mot du document, cliquez sur ce mot dans l'aperçu à droite. Il est ajouté comme étiquette et surligné dans l'aperçu.
13. Répétez les étapes 11 ou 12 pour chaque mot-clé.
14. Cliquez sur `Enregistrer`.

Pour supprimer un mot-clé dans INGENEO PRECOMPTA, ouvrez le panneau `Gestion des mots clés` de la ligne, cliquez sur la croix de son étiquette, puis cliquez sur `Enregistrer`.

Le bouton `Retour` du panneau `Gestion des mots clés` ferme le panneau sans enregistrer.

## Résultat attendu

Dans INGENEO PRECOMPTA, le message `Mots clés enregistrés avec succès.` s'affiche. Dans le panneau `Gestion des imputations`, le compteur du bouton `A` de la ligne indique le nombre de mots-clés (exemple : `1`).

Pour les documents de ce compte tiers, l'imputation n'est proposée avec son compte que si au moins un des mots-clés figure dans le document. La condition `OU` s'applique entre les mots-clés. Si aucun mot-clé n'est trouvé, la ligne est proposée sans compte. Les autres lignes d'imputation du compte tiers ne changent pas.

## Erreurs fréquentes

* **Le bouton `Imputations` est grisé.** Cause : le champ `Compte` du compte tiers est vide dans l'écran de pré-saisie comptable. Solution : saisissez le compte tiers, puis cliquez sur `Imputations`.
* **Le message `Le compte '…' est introuvable dans les référentiels comptables.` s'affiche** au clic sur `Imputations`. Cause : le compte tiers n'existe pas dans les référentiels comptables de l'entreprise. Solution : créez ou synchronisez le compte tiers dans `Entreprises > Editer > Entreprise > Référentiels comptables > Comptabilité`.
* **Un mot-clé n'est pas pris en compte.** Cause : il fait moins de 3 caractères (consigne affichée dans le panneau `Gestion des mots clés`). Solution : choisissez un mot-clé d'au moins 3 caractères.
* **Le compte d'une ligne d'imputation n'est plus proposé.** Cause : la ligne a des mots-clés et aucun ne figure dans le document. Solution : ajoutez un mot-clé présent sur ce type de facture, ou supprimez les mots-clés de la ligne.
* **Un mot-clé générique ne sert à rien.** Un mot présent sur toutes les factures du fournisseur (exemple : « Facture ») laisse la ligne toujours proposée. \[À VÉRIFIER : les consignes du panneau du compte tiers (pas d'identifiant reconnu par OCRLAD comme le SIRET, le SIREN, la TVA intracommunautaire, le téléphone, le fax, le site web ou l'IBAN ; pas de mot générique) s'appliquent-elles aussi aux mots-clés d'une ligne d'imputation ?]

## Fiches liées

* [Faire la pré-saisie comptable](la-saisie-comptable.md) : écran de pré-saisie comptable et bouton `Imputations`.
* [Masque de saisie](masque-de-saisie.md) : autre moyen d'imposer des écritures pour un compte tiers.
* [Détail des droits](../administration/detail-des-droits.md) : droits des profils de site et d'entreprise.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-definir-mots-cles-ligne-imputation-ingeneo-precompta
* titre\_menu : Gestion des mots-clés
* type : procedure
* module : Gestion des documents
* version\_outil : 2.21.6
* roles\_concernes : utilisateur avec accès à la pré-saisie comptable
* tags : mots-clés, imputation, pré-saisie comptable, compte tiers, reconnaissance
* formulations\_utilisateur : « gérer les mots-clés d'un tiers » ; « mes mots-clés ne fonctionnent pas » ; « gérer les mots-clés par compte de charge » ; « le compte de charge n'est plus proposé »
* sources : Refonte de la page GitBook ingeneo-pre-compta/gestion-des-documents/gestion-des-mots-cles ; tests dans l'application 2.21.6 sur TEST\_INGENEO (2026-12-10) ; réponses de l'expert (2026-12-10)
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-10
* statut : brouillon

</details>
