---
description: >-
  Créer la banque et les comptes bancaires d'une entreprise pour importer des
  fichiers EBICS (CFONB ou OFX) ou QIF, dans INGENEO PRECOMPTA.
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

# Comment paramétrer la banque et les comptes bancaires pour le dépôt EBICS dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet de créer la banque et les comptes bancaires d'une entreprise dans INGENEO PRECOMPTA, pour importer ses fichiers EBICS (CFONB ou OFX) ou QIF dans un classeur `Banque`. Elle nécessite le droit `Autoriser l'accès au paramétrage de la comptabilité`.

## Objectif

Dans INGENEO PRECOMPTA, un fichier bancaire déposé n'est importé que dans un compte bancaire paramétré dans `Entreprises > Editer > Entreprise > Référentiels comptables > Banque`. Chaque compte bancaire est lié à un classeur comptable de type `Banque`, qui reçoit ses mouvements bancaires.

Un fichier EBICS est un relevé reçu de la banque par le canal EBICS, au format CFONB ou OFX. Il peut contenir plusieurs IBAN, de plusieurs entreprises. INGENEO PRECOMPTA répartit ses mouvements bancaires d'après l'IBAN de chaque compte bancaire. Un fichier QIF ne contient pas d'IBAN : l'utilisateur choisit le compte bancaire au dépôt.

Utilisez cette procédure avant le premier dépôt d'un fichier bancaire, quand la connexion avec Powens n'est pas utilisée.

## Prérequis

* Droit INGENEO PRECOMPTA : l'utilisateur doit avoir le droit [`Autoriser l'accès au paramétrage de la comptabilité`](../../administration/detail-des-droits.md). Le type d'utilisateur (`Interne` ou `Externe`) n'a aucun effet sur ce droit.
* Classeur `Banque` : l'entreprise doit avoir un classeur comptable de type `Banque`. Sans ce classeur, la liste `Classeur` du compte bancaire ne propose que `Non défini` et le compte ne peut pas être enregistré. La création d'un classeur est décrite dans [Créer et paramétrer un classeur comptable](../../gestion-des-entreprises/classeurs-comptables.md).
* Informations bancaires : l'IBAN complet de chaque compte (27 caractères pour un IBAN français). Le BIC/SWIFT de la banque est facultatif.

## Étapes

### Créer la banque

Dans INGENEO PRECOMPTA, la banque regroupe les comptes bancaires d'une entreprise dans `Référentiels comptables > Banque`. Le nom de la banque n'a aucun effet sur l'import des fichiers bancaires.

1. Dans INGENEO PRECOMPTA, cliquez sur `Entreprises` dans le menu de gauche.
2. Sur l'écran `Entreprises`, sur la ligne de l'entreprise, cliquez sur `Editer`.
3. Dans l'onglet `Entreprise`, cliquez sur `Référentiels comptables`.
4. Cliquez sur `Banque`.
5. Cliquez sur `Ajouter`.
6. Dans le panneau `Création d'une banque`, saisissez le `Nom de la banque`.
7. Si vous connaissez le BIC de la banque, saisissez-le dans le champ `BIC / SWIFT`.
8. Cliquez sur `Enregistrer`.

Le message `Banque créée avec succès.` s'affiche. La banque apparaît dans la liste avec le badge `NON CONNECTÉ` dans la colonne `Récup. Auto.`. Le champ `BIC / SWIFT` accepte un code de 8 ou 11 caractères.

### Ajouter un compte bancaire à la banque

Dans INGENEO PRECOMPTA, le compte bancaire porte l'IBAN qui relie les mouvements d'un fichier bancaire à l'entreprise et à son classeur `Banque`.

1. Ouvrez `Entreprises > Editer > Entreprise > Référentiels comptables > Banque`.
2. Sur la ligne de la banque, cliquez sur `Ajouter un compte bancaire` (icône +).
3. Dans le panneau `Création d'un compte bancaire`, saisissez le `Libelle` du compte.
4. Dans la liste `Classeur`, sélectionnez le classeur comptable de type `Banque`.
5. Dans le champ `IBAN`, saisissez l'IBAN complet du compte.
6. Cliquez sur `Enregistrer`.

Le message `Compte bancaire créé avec succès.` s'affiche. Le compte apparaît sous la banque, avec son IBAN et son classeur.

Autres champs du panneau `Création d'un compte bancaire` :

* `Libelle personnalisé` : champ facultatif. \[À VÉRIFIER : utilité du champ `Libelle personnalisé` et écran où il s'affiche ; en 2.21.3, il n'apparaît ni dans la liste `Référentiels comptables > Banque`, ni dans le panneau `Déposer`, ni dans le classeur `Banque`.]
* `Provenance` : champ en lecture seule. Il affiche `Saisie manuelle` pour un compte créé avec `Ajouter un compte bancaire`.

Le champ `IBAN` est facultatif dans le panneau, mais il conditionne l'import des fichiers bancaires :

* un compte sans IBAN n'apparaît pas dans la liste `LISTE DES COMPTES CONFIGURÉS AVEC UN IBAN` du panneau `Déposer` du classeur `Banque` ;
* un compte sans IBAN est proposé au dépôt d'un fichier QIF, dans le panneau `Comptes bancaires` ;
* un compte sans IBAN peut être choisi au rapprochement d'un IBAN non reconnu, dans le panneau `Importer un fichier bancaire` ; INGENEO PRECOMPTA inscrit alors l'IBAN du fichier dans le champ `IBAN` du compte.

### Partager le compte bancaire avec le portail de services

Dans INGENEO PRECOMPTA, le bloc `PARTAGE AVEC LE PORTAIL DE SERVICES` du panneau `Création d'un compte bancaire` est facultatif. Si un portail de services est actif pour l'entreprise, les mouvements bancaires du compte partagé y sont aussi visibles, en miroir.

1. Dans le panneau `Création d'un compte bancaire` ou `Edition d'un compte bancaire`, activez l'interrupteur `Partager ce compte et ses mouvements`.
2. Dans le champ `Envoyer les mouvements à partir du`, vérifiez la date de début du partage.
3. Cliquez sur `Enregistrer`.

L'interrupteur `Partager ce compte et ses mouvements` est désactivé par défaut. Le compte et ses mouvements à partir de cette date sont envoyés au portail de services, puis tenus à jour à chaque import.

### Modifier un compte bancaire ou son IBAN

1. Ouvrez `Entreprises > Editer > Entreprise > Référentiels comptables > Banque`.
2. Sur la ligne du compte bancaire, cliquez sur `Editer` (icône crayon orange).
3. Dans le panneau `Edition d'un compte bancaire`, modifiez le champ à corriger, par exemple `IBAN` ou `Classeur`.
4. Cliquez sur `Enregistrer`.

Pour modifier le nom ou le BIC de la banque, cliquez sur `Editer la banque` sur la ligne de la banque. Le panneau `Edition d'une banque` s'ouvre.

### Supprimer une banque ou un compte bancaire

Dans INGENEO PRECOMPTA, `Référentiels comptables > Banque` propose deux boutons de suppression : `Supprimer la banque` sur la ligne d'une banque, et `Supprimer` sur la ligne d'un compte bancaire.

{% hint style="danger" %}
Dans INGENEO PRECOMPTA, `Référentiels comptables > Banque`, le bouton `Supprimer la banque` supprime la banque ET tous ses comptes bancaires, même si des comptes y sont rattachés. Aucun blocage ne s'affiche, seulement la confirmation `Voulez-vous vraiment supprimer cet enregistrement ? Cette action est irréversible.`. Les mouvements bancaires déjà importés restent dans le classeur `Banque`.
{% endhint %}

1. Sur la ligne de la banque, cliquez sur `Supprimer la banque` (icône corbeille rouge).
2. Dans le panneau `Suppression`, lisez `Confirmez-vous la suppression ?`.
3. Cliquez sur `Oui`.

Le message `Banque supprimée avec succès.` s'affiche. Ne confondez pas avec la suppression d'un classeur comptable `Banque`, qui supprime tout le contenu du classeur.

## Résultat attendu

Dans INGENEO PRECOMPTA, `Entreprises > Editer > Entreprise > Référentiels comptables > Banque` affiche la banque, avec le badge `NON CONNECTÉ` dans la colonne `Récup. Auto.`. Sous la banque, chaque compte bancaire affiche son libellé (colonne `Compte`), son IBAN (colonne `IBAN`) et son classeur `Banque` (colonne `Classeur`).

Dans le menu `Bannettes`, le panneau `Déposer` du classeur `Banque` liste chaque compte avec IBAN dans `LISTE DES COMPTES CONFIGURÉS AVEC UN IBAN`. L'entreprise est prête pour le dépôt d'un fichier EBICS (CFONB ou OFX) ou QIF.

## Erreurs fréquentes

**Le message `Il ne s'agit pas d'un IBAN valide.` s'affiche.** Dans INGENEO PRECOMPTA, panneau `Création d'un compte bancaire`, l'IBAN saisi est incomplet ou erroné. Solution : vérifiez l'IBAN complet du compte (27 caractères pour un IBAN français). Un IBAN saisi avec des espaces est accepté.

**Le message `Veuillez remplir le champ.` s'affiche sous `Classeur`.** Dans INGENEO PRECOMPTA, panneau `Création d'un compte bancaire`, aucun classeur `Banque` n'est sélectionné. Si la liste `Classeur` ne propose que `Non défini`, l'entreprise n'a pas de classeur comptable de type `Banque` : créez-le, puis ajoutez le compte bancaire.

**Le compte n'apparaît pas dans le panneau `Déposer` du classeur `Banque`.** Dans INGENEO PRECOMPTA, la liste `LISTE DES COMPTES CONFIGURÉS AVEC UN IBAN` n'affiche que les comptes qui ont un IBAN. Si aucun compte du classeur n'en a, le panneau affiche `Aucun compte ne contient un IBAN sur ce classeur.`. Solution : renseignez l'IBAN du compte dans `Référentiels comptables > Banque`, avec `Editer`.

**Le bouton `Rattacher une banque depuis INGENEO Entreprises` n'apparaît pas.** Dans INGENEO PRECOMPTA, `Référentiels comptables > Banque` n'affiche ce bouton que pour les entreprises liées à INGENEO ENTREPRISE. Pour une autre entreprise, créez la banque avec `Ajouter`.

## Fiches liées

* [Dépôt EBICS](depot-ebics.md) : dépôt d'un fichier EBICS (CFONB ou OFX) ou QIF dans le classeur `Banque`, après ce paramétrage.
* [Créer et paramétrer un classeur comptable](../../gestion-des-entreprises/classeurs-comptables.md) : création du classeur `Banque` lié aux comptes bancaires.
* [Comment connecter un compte bancaire avec Powens dans INGENEO PRECOMPTA ?](../connecteurs-tiers/parametrage-powens.md) : récupération automatique des mouvements bancaires, sans dépôt de fichier.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-parametrer-banque-comptes-bancaires-ebics-ingeneo-precompta
* titre : Comment paramétrer la banque et les comptes bancaires pour le dépôt EBICS dans INGENEO PRECOMPTA ?
* titre\_menu : Banque et comptes bancaires
* type : procedure
* module : Banque
* version\_outil : 2.21.3 (version observée)
* roles\_concernes : utilisateur avec le droit `Autoriser l'accès au paramétrage de la comptabilité`
* tags : EBICS, banque, compte bancaire, IBAN, classeur Banque, référentiels comptables
* formulations\_utilisateur : « Comment paramétrer EBICS ? » ; « Comment ajouter un IBAN à une entreprise ? » ; « Comment créer un compte bancaire pour le dépôt EBICS ? » ; « Mon IBAN n'est pas valide » ; « Mon compte n'apparaît pas au dépôt du fichier bancaire » ; « Comment supprimer une banque ? »
* sources : Refonte de la page GitBook ingeneo-pre-compta/banque/configuration-ebics/parametrage-ebics ; démo Arcade (retirée, sans contenu supplémentaire selon l'expert) ; observation et tests dans l'application INGENEO PRECOMPTA 2.21.3 sur l'environnement de démonstration (2026-12-07) ; réponses de l'expert 2026-12-07
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-07
* statut : brouillon

</details>
