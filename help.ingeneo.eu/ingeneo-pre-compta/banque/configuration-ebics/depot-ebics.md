---
description: >-
  Importer un fichier EBICS (CFONB ou OFX) ou QIF dans le classeur Banque, dans
  INGENEO PRECOMPTA.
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

# Comment déposer un fichier EBICS (CFONB ou OFX) ou QIF dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet d'importer les mouvements bancaires d'un fichier EBICS (CFONB ou OFX) ou QIF dans le classeur `Banque` d'une ou de plusieurs entreprises d'INGENEO PRECOMPTA. Elle prend quelques minutes, selon la taille du fichier. Elle nécessite le droit `Déposer des documents` sur les classeurs `Banque` concernés.

## Objectif

Dans INGENEO PRECOMPTA, le dépôt d'un fichier bancaire importe des mouvements bancaires dans le classeur `Banque` d'une entreprise. Utilisez-le quand la connexion avec Powens ou JeDéclare n'est pas possible.

Un fichier EBICS est un relevé reçu de la banque par le canal EBICS, au format CFONB ou OFX. INGENEO PRECOMPTA accepte trois formats de fichier bancaire : CFONB, OFX et QIF. Un fichier CFONB ou OFX peut contenir plusieurs IBAN, de plusieurs entreprises.

Deux méthodes de dépôt existent dans le menu `Bannettes` d'INGENEO PRECOMPTA :

* le bouton `Déposer` du classeur `Banque` d'une entreprise : formats CFONB, OFX et QIF ;
* l'icône `Importer un fichier bancaire CFONB / OFX`, au-dessus de la liste des entreprises : formats CFONB et OFX uniquement, pour un fichier qui contient les comptes de plusieurs entreprises.

## Prérequis

* Droit INGENEO PRECOMPTA : l'utilisateur doit avoir le droit [`Déposer des documents`](../../administration/detail-des-droits.md) sur le classeur `Banque` de chaque entreprise concernée. Les mouvements ne sont importés que dans les classeurs `Banque` où il a ce droit.
* Classeur `Banque` : l'entreprise doit avoir un classeur comptable de type `Banque`. Sa création est décrite dans [Créer et paramétrer un classeur comptable](../../gestion-des-entreprises/classeurs-comptables.md).
* Comptes bancaires : dans `Entreprises > Editer > Entreprise > Référentiels comptables > Banque`, chaque compte doit porter son IBAN et être lié au classeur `Banque`. Ce paramétrage est décrit dans [Paramétrage EBICS](parametrage-ebics.md).
* Fichier : un fichier bancaire au format CFONB, OFX ou QIF, enregistré sur l'ordinateur.

## Étapes

### Déposer un fichier depuis le classeur Banque d'une entreprise

Dans INGENEO PRECOMPTA, le bouton `Déposer` du classeur `Banque` accepte les fichiers CFONB, OFX et QIF. Seuls les mouvements des IBAN configurés sur ce classeur sont importés directement.

1. Dans INGENEO PRECOMPTA, cliquez sur `Bannettes` dans le menu de gauche.
2. Dans la liste des entreprises, cliquez sur l'entreprise.
3. Dans l'onglet `Comptabilité`, cliquez sur le classeur `Banque`.
4. Cliquez sur `Déposer`.
5. Dans le panneau `Déposer`, vérifiez les comptes de la liste `LISTE DES COMPTES CONFIGURÉS AVEC UN IBAN`.
6. Cliquez sur `Continuer`.
7. Dans la fenêtre de votre ordinateur, sélectionnez le fichier bancaire.
8. Si le fichier est au format QIF, dans le panneau `Comptes bancaires`, cliquez sur le bouton de sélection de la ligne du compte.

Un fichier QIF ne contient pas d'IBAN : le panneau `Comptes bancaires` demande donc à quel compte rattacher ses mouvements. Si le fichier contient des IBAN non reconnus, le panneau `Importer un fichier bancaire` s'ouvre : choisissez l'entreprise et le compte de chaque IBAN à importer, puis cliquez sur `Enregistrer`.

### Importer un fichier multi-entreprise avec l'icône globale

Dans INGENEO PRECOMPTA, l'icône `Importer un fichier bancaire CFONB / OFX` est visible par tous les utilisateurs. Elle répartit les mouvements d'un fichier CFONB ou OFX entre les entreprises, d'après l'IBAN de chaque compte. Elle n'accepte pas les fichiers QIF.

1. Dans INGENEO PRECOMPTA, cliquez sur `Bannettes` dans le menu de gauche.
2. Au-dessus de la liste des entreprises, cliquez sur l'icône en forme de banque `Importer un fichier bancaire CFONB / OFX`.
3. Dans la fenêtre de votre ordinateur, sélectionnez le fichier bancaire.

INGENEO PRECOMPTA affiche `Vérification de votre fichier bancaire...`. Les mouvements de chaque IBAN déjà configuré vont automatiquement dans le classeur `Banque` lié à son compte. Si le fichier contient des IBAN non reconnus ou déjà importés, le panneau `Importer un fichier bancaire` s'ouvre.

### Rapprocher les IBAN non reconnus

Dans INGENEO PRECOMPTA, le panneau `Importer un fichier bancaire` (« Rapprochement entre les IBAN et comptes bancaires ») s'ouvre après un dépôt, depuis le bouton `Déposer` ou depuis l'icône globale. Il liste les IBAN du fichier en deux blocs :

* `LISTE DES IBAN RECONNUS` : colonnes `Ignorer`, `IBAN`, `Entreprise`, `Compte bancaire`, `Solde` ;
* `LISTE DES IBAN NON RECONNUS` : colonnes `IBAN`, `Entreprise`, `Compte bancaire`, `Solde`.

Pour importer les mouvements d'un IBAN non reconnu :

1. Sur la ligne de l'IBAN, dans la liste `Entreprise`, sélectionnez l'entreprise. Vous pouvez aussi cliquer sur la loupe pour rechercher l'entreprise dans le panneau `Entreprises`.
2. Dans la liste `Compte bancaire`, sélectionnez le compte. Le classeur lié au compte s'affiche sous la liste (`Classeur : …`).
3. Cliquez sur `Enregistrer`, en bas à droite du panneau.

Les mouvements de l'IBAN vont dans le classeur `Banque` de l'entreprise choisie, si l'utilisateur a les droits sur ce classeur. INGENEO PRECOMPTA mémorise ce rapprochement pour les imports suivants. Les IBAN non reconnus laissés vides ne sont pas importés : un clic sur `Enregistrer` importe uniquement les mouvements des IBAN reconnus.

{% hint style="warning" %}
Dans INGENEO PRECOMPTA, panneau `Importer un fichier bancaire`, un IBAN marqué `Déjà importé` a son interrupteur `Ignorer` activé par défaut. Si vous désactivez cet interrupteur puis cliquez sur `Enregistrer`, ses mouvements sont importés une seconde fois : des mouvements en double apparaissent dans le classeur `Banque`.
{% endhint %}

## Résultat attendu

Dans INGENEO PRECOMPTA, après le dépôt, un bandeau vert s'affiche brièvement en bas à gauche : `Votre fichier bancaire est en cours de traitement, vous serez notifié dès que les documents seront disponibles.`.

* Le traitement prend quelques minutes, selon la taille du fichier.
* Rechargez la page pour voir les mouvements bancaires dans le classeur `Banque` du menu `Bannettes`.
* Les mouvements sont ensuite prêts pour la pré-saisie comptable dans le classeur `Banque`.

## Erreurs fréquentes

**Le message `Le fichier que vous avez déposé n'est pas pris en charge par la plateforme.` s'affiche.** Dans INGENEO PRECOMPTA, ce bandeau rouge, en bas à gauche, signale un fichier qui n'est pas au format CFONB, OFX ou QIF (exemple : PDF, Excel). Solution : demandez à la banque le relevé au format CFONB ou OFX. Certaines banques proposent plusieurs formats d'export.

**Un fichier QIF est refusé par l'icône globale.** Dans INGENEO PRECOMPTA, l'icône `Importer un fichier bancaire CFONB / OFX` n'accepte que les fichiers CFONB et OFX. Solution : déposez le fichier QIF avec le bouton `Déposer` du classeur `Banque` de l'entreprise.

**Le panneau `Importer un fichier bancaire` signale des mouvements déjà importés.** Dans INGENEO PRECOMPTA, le bandeau `Les mouvements d'un ou de plusieurs IBAN ont déjà été importés à partir de ce même fichier bancaire.` et le badge `Déjà importé` signalent un fichier déjà déposé. Solution : laissez l'interrupteur `Ignorer` activé pour ces IBAN, afin d'éviter les doublons.

**Les mouvements n'apparaissent pas dans le classeur `Banque`.** Dans INGENEO PRECOMPTA, vérifiez quatre points :

* la page a été rechargée après le traitement ;
* l'IBAN est configuré sur un compte lié au classeur `Banque`, dans `Référentiels comptables > Banque` ;
* l'IBAN n'a pas été laissé vide dans le bloc `LISTE DES IBAN NON RECONNUS` ;
* l'utilisateur a le droit `Déposer des documents` sur ce classeur `Banque`.

## Fiches liées

* [Paramétrage EBICS](parametrage-ebics.md) : configuration de la banque et des comptes avec leur IBAN, préalable au dépôt.
* [Comment connecter un compte bancaire avec Powens dans INGENEO PRECOMPTA ?](../connecteurs-tiers/parametrage-powens.md) : récupération automatique des mouvements bancaires, sans dépôt de fichier.
* [Saisie de banque](../saisie-banque/saisie-de-banque.md) : traitement des mouvements bancaires dans le classeur `Banque`.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-deposer-fichier-bancaire-ebics-ingeneo-precompta
* titre : Comment déposer un fichier EBICS (CFONB ou OFX) ou QIF dans INGENEO PRECOMPTA ?
* titre\_menu : Déposer un fichier EBICS ou QIF
* type : procedure
* module : Banque
* version\_outil : 2.21.3 (version observée)
* roles\_concernes : utilisateur avec le droit `Déposer des documents` sur le classeur `Banque`
* tags : EBICS, CFONB, OFX, QIF, fichier bancaire, classeur Banque, IBAN, mouvements bancaires
* formulations\_utilisateur : « Comment déposer un fichier EBICS ? » ; « Comment importer un relevé CFONB ? » ; « Comment importer un fichier bancaire pour plusieurs entreprises ? » ; « Mon fichier bancaire n'est pas pris en charge » ; « J'ai des mouvements bancaires en double » ; « IBAN non reconnu à l'import »
* sources : Refonte de la page GitBook ingeneo-pre-compta/banque/configuration-ebics/depot-ebics ; démo Arcade (retirée) ; observation de l'application INGENEO PRECOMPTA 2.21.3 (2026-12-07) ; réponses de l'expert 2026-12-07 ; réponse de l'expert 2026-10-15 (formats du classeur `Banque`, fiche proc-deposer-documents-manuellement-ingeneo-precompta)
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-07
* statut : brouillon

</details>
