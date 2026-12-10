---
description: >-
  Créer, utiliser, définir par défaut, modifier ou supprimer un masque de saisie
  d'un compte tiers dans l'écran de pré-saisie comptable d'INGENEO PRECOMPTA.
  Nécessite le droit Enregistrer les documents.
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

# Comment créer et utiliser un masque de saisie dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet de créer un masque de saisie pour un compte tiers dans INGENEO PRECOMPTA, puis de l'appliquer par `CTRL` + code ou de le définir par défaut. Elle prend environ 1 minute et nécessite le droit `Enregistrer les documents` sur le classeur comptable.

## Objectif

Dans INGENEO PRECOMPTA, un masque de saisie mémorise les lignes d'écriture d'un compte tiers : compte, `Code TVA`, `Type` et `Sens`. Il se rappelle par le raccourci `CTRL` + code dans l'écran de pré-saisie comptable du menu `Bannettes`.

Un masque de saisie est propre à un compte tiers. Il n'est proposé que sur les documents de ce compte tiers.

Un masque de saisie défini par défaut s'applique automatiquement à l'ouverture de chaque document de ce compte tiers. Il prend alors le dessus sur la reconnaissance automatique.

Utilisez un masque de saisie pour les pré-saisies comptables récurrentes d'un même compte tiers, ou pour harmoniser les écritures d'une équipe. Un compte tiers peut avoir plusieurs masques de saisie. Définissez par défaut le masque de la pré-saisie la plus fréquente, puis créez un masque pour chaque autre pré-saisie fréquente.

Pour des pré-saisies ponctuelles ou très variables, ou si la reconnaissance automatique propose déjà la bonne pré-saisie, un masque de saisie n'est pas utile.

## Prérequis

* Avoir le droit par classeur `Enregistrer les documents` sur le classeur comptable du document. Ce droit suffit pour créer, utiliser, modifier et supprimer un masque de saisie dans INGENEO PRECOMPTA.
* Avoir, dans le menu `Bannettes`, un document du compte tiers concerné, avec son compte tiers renseigné dans la pré-saisie comptable.

## Étapes

### Créer un masque de saisie

1. Dans INGENEO PRECOMPTA, ouvrez le menu `Bannettes`.
2. Sélectionnez l'entreprise.
3. Sélectionnez le classeur comptable du document.
4. Cliquez sur la loupe en bout de ligne du document. L'écran de pré-saisie comptable s'ouvre.
5. Complétez la pré-saisie comptable avec les comptes à mémoriser.
6. Cliquez sur le bouton `Masque de saisie`, à gauche du bouton `Enregistrer`.
7. Sélectionnez `Créer un nouveau masque de saisie`. Le panneau `Gestion des imputations` s'ouvre à l'étape `Masques de saisies`.
8. Vérifiez les lignes du nouveau bloc : elles reprennent les comptes de charge et de TVA de la pré-saisie comptable, sans la ligne du compte tiers ni les montants.
9. Si une ligne est en trop, cliquez sur la croix rouge de cette ligne.
10. Si une ligne manque, cliquez sur le bouton `+` sous les lignes, puis renseignez `Compte`, `Code TVA`, `Type` et `Sens`.
11. Dans le champ `Code du masque`, à droite de `CTRL +`, saisissez un chiffre de `0` à `9`.
12. Dans le champ `Nom du masque`, saisissez un nom qui identifie le masque.
13. Si le masque doit s'appliquer automatiquement aux documents de ce compte tiers, activez l'interrupteur `Définir par défaut`.
14. Cliquez sur `Enregistrer`. Le message `Masques de saisies enregistrés avec succès.` s'affiche.
15. Fermez le panneau `Gestion des imputations` avec la croix en haut à gauche.
16. Fermez l'écran de pré-saisie comptable, puis rouvrez-le. Le nouveau masque n'apparaît dans le menu `Masque de saisie` qu'après cette réouverture.

Dans le panneau `Gestion des imputations`, le bouton `Ajouter un masque de saisie` ajoute un bloc vide, avec une ligne à renseigner.

### Appliquer un masque de saisie

1. Dans le menu `Bannettes`, ouvrez l'écran de pré-saisie comptable d'un document du compte tiers.
2. Appuyez sur `CTRL` + le code du masque (exemple : `CTRL + 1`).

Pour choisir le masque dans une liste, cliquez sur `Masque de saisie`, à gauche du bouton `Enregistrer`, ou appuyez sur `Ctrl + Espace`. Sélectionnez ensuite `Utiliser le masque #N - nom du masque`. Chaque entrée de la liste rappelle son raccourci (exemple : `CTRL + 1`).

Le masque remplace les lignes de la pré-saisie comptable par ses propres lignes. INGENEO PRECOMPTA répartit les montants du document sur ces lignes. Exemple observé sur une facture de 20,00 € TTC : 16,67 sur le `Compte d'imputation` et 3,33 sur le `Compte de TVA`. Contrôlez la pré-saisie comptable, puis cliquez sur `Enregistrer`.

### Définir un masque de saisie par défaut

1. Dans l'écran de pré-saisie comptable d'un document du compte tiers, cliquez sur le bouton `Imputations`.
2. Dans le panneau `Gestion des imputations`, cliquez sur l'étape `Masques de saisies`.
3. Sur le bloc du masque, activez l'interrupteur `Définir par défaut`.
4. Cliquez sur `Enregistrer`.

Un compte tiers n'a qu'un seul masque de saisie par défaut. Activer `Définir par défaut` sur un masque désactive celui des autres masques du compte tiers.

À l'ouverture d'un document de ce compte tiers, le masque par défaut remplace la pré-saisie proposée par la reconnaissance automatique. Un triangle orange s'affiche en tête de la grille de pré-saisie comptable, avec l'info-bulle `Un masque de saisie par défaut est utilisé pour ce compte tiers.`

### Modifier ou supprimer un masque de saisie

1. Dans l'écran de pré-saisie comptable d'un document du compte tiers, cliquez sur le bouton `Imputations`.
2. Dans le panneau `Gestion des imputations`, cliquez sur l'étape `Masques de saisies`.
3. Pour modifier le masque, changez son code, son nom, ses lignes ou l'interrupteur `Définir par défaut`.
4. Pour supprimer le masque, cliquez sur la croix rouge en haut à droite de son bloc.
5. Cliquez sur `Enregistrer`. Le message `Masques de saisies enregistrés avec succès.` s'affiche.

Quand le compte tiers n'a plus de masque, le panneau affiche « Aucun masque de saisie défini sur ce compte tiers. ».

## Résultat attendu

Dans l'écran de pré-saisie comptable d'un document du compte tiers, le menu `Masque de saisie` propose l'entrée `Utiliser le masque #N - nom du masque` avec son raccourci (exemple : `CTRL + 1`). Le raccourci `CTRL` + code remplace les lignes de la pré-saisie comptable par celles du masque, avec les montants du document répartis.

Si le masque est défini par défaut, il s'applique dès l'ouverture d'un document du compte tiers, et un triangle orange s'affiche en tête de la grille de pré-saisie comptable.

## Erreurs fréquentes

| Situation                                                                                                                                                     | Cause                                                                                                                                                                | Solution                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Après la création, le masque n'apparaît pas dans le menu `Masque de saisie` de l'écran de pré-saisie comptable.                                               | Le menu n'est mis à jour qu'à l'ouverture de l'écran.                                                                                                                | Fermez l'écran de pré-saisie comptable, puis rouvrez-le.                                                            |
| Le menu `Masque de saisie` ne propose que `Créer un nouveau masque de saisie` sur un document.                                                                | Un masque de saisie est propre à un compte tiers. Le document appartient à un autre compte tiers.                                                                    | Ouvrez un document du compte tiers du masque, ou créez un masque pour ce compte tiers.                              |
| `CTRL` + code ne fait rien dans l'écran de pré-saisie comptable.                                                                                              | Le masque appartient à un autre compte tiers, l'écran n'a pas été rouvert depuis la création du masque, ou un raccourci Windows identique intercepte la combinaison. | Vérifiez le compte tiers du document, rouvrez l'écran, ou appliquez le masque depuis le menu `Masque de saisie`.    |
| Une lettre saisie dans le champ `Code du masque` n'est pas conservée.                                                                                         | Le code n'accepte qu'un chiffre de `0` à `9`.                                                                                                                        | Saisissez un chiffre de `0` à `9`.                                                                                  |
| La loupe d'un document du menu `Bannettes` n'ouvre que le panneau `Aperçu du document`.                                                                       | L'entreprise est en comptabilité de trésorerie.                                                                                                                      | Dans le classeur comptable, cliquez sur `Entrer en mode saisie` pour ouvrir l'écran de pré-saisie comptable.        |
| À l'ouverture d'un document, la pré-saisie comptable ne correspond pas à la reconnaissance automatique, et un triangle orange s'affiche en tête de la grille. | Un masque de saisie par défaut est appliqué pour ce compte tiers. Il prend le dessus sur la reconnaissance automatique.                                              | Appliquez un autre masque par `CTRL` + code, corrigez les lignes, ou désactivez `Définir par défaut` sur le masque. |
| Le panneau `Gestion des imputations` affiche un bloc de masque vide en trop.                                                                                  | Chaque clic sur `Créer un nouveau masque de saisie` ajoute un bloc. Un bloc non enregistré reste affiché tant que l'écran n'est pas rechargé.                        | Avant `Enregistrer`, supprimez le bloc en trop avec la croix rouge en haut à droite du bloc.                        |

## Fiches liées

* [Comment faire la pré-saisie comptable d'un document dans INGENEO PRECOMPTA ?](la-saisie-comptable.md) : écran de pré-saisie comptable où se créent et s'appliquent les masques de saisie.
* [Raccourcis clavier](../divers/raccourcis-clavier.md) : raccourcis `Ctrl + Espace` et `Ctrl + (0 à 9)` de l'écran de pré-saisie comptable.
* [Référence : droits des profils de droits dans INGENEO PRECOMPTA](../administration/detail-des-droits.md) : droit par classeur `Enregistrer les documents`.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-creer-utiliser-masque-saisie-ingeneo-precompta
* titre : Comment créer et utiliser un masque de saisie dans INGENEO PRECOMPTA ?
* titre\_menu : Masque de saisie
* type : procedure
* module : Gestion des documents
* version\_outil : 2.21.6
* roles\_concernes : utilisateur avec le droit Enregistrer les documents
* tags : masque de saisie, pré-saisie comptable, compte tiers, raccourci clavier, Bannettes, définir par défaut
* formulations\_utilisateur : « Comment créer un masque de saisie ? » ; « Comment rappeler une saisie avec CTRL ? » ; « Mon masque n'apparaît pas sur la facture » ; « Le raccourci de mon masque ne fonctionne pas » ; « Comment mettre une saisie par défaut pour un fournisseur ? »
* sources : Refonte de la page GitBook ingeneo-pre-compta/gestion-des-documents/masque-de-saisie ; page GitBook « Raccourcis clavier » ; tests dans l'application 2.21.6 sur l'entreprise TEST\_INGENEO (2026-12-10) ; réponses de l'expert 2026-12-10
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-10
* statut : brouillon

</details>
