---
description: >-
  Connecter un compte JeDéclare et rapprocher les entreprises pour récupérer
  leurs mouvements bancaires dans INGENEO PRECOMPTA.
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

# Comment paramétrer JeDéclare pour récupérer les mouvements bancaires dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet de connecter un compte JeDéclare à INGENEO PRECOMPTA, puis de rapprocher les entreprises pour récupérer automatiquement leurs mouvements bancaires. Elle prend environ \[À VÉRIFIER : durée de la procédure] et nécessite les droits `Autoriser l'accès à la configuration de la plateforme.` et `Autoriser l'accès à l'administration de la plateforme.` du profil d'administration.

## Objectif

Dans INGENEO PRECOMPTA, la connexion avec JeDéclare récupère automatiquement les mouvements bancaires des entreprises clientes. Elle utilise un compte « récupérateur de flux » JeDéclare.

Le paramétrage de JeDéclare dans INGENEO PRECOMPTA se fait en deux temps :

* sur la plateforme : enregistrement du compte JeDéclare et rapprochement des entreprises, dans `Paramètres > Configuration > Agrégateurs` ;
* dans chaque entreprise : activation de la synchronisation, dans `Entreprises > Editer > Entreprise > Référentiels comptables > Banque`.

INGENEO PRECOMPTA rapproche les entreprises avec celles de JeDéclare par leur raison sociale.

## Prérequis

* Dans INGENEO PRECOMPTA, le premier paramétrage de JeDéclare demande deux droits du profil d'administration : `Autoriser l'accès à la configuration de la plateforme.` et `Autoriser l'accès à l'administration de la plateforme.`.
* \[À VÉRIFIER : droit nécessaire pour cliquer sur `Synchronisation avec` dans `Référentiels comptables > Banque` d'une entreprise.]
* Le cabinet possède un compte « récupérateur de flux » JeDéclare : nom d'utilisateur ou adresse e-mail, et mot de passe. Sans ce compte, faites la demande directement auprès de JeDéclare.
* La raison sociale de chaque entreprise est identique dans INGENEO PRECOMPTA et dans JeDéclare.
* \[À VÉRIFIER : la banque et le compte bancaire de l'entreprise doivent-ils exister dans `Référentiels comptables > Banque`, avec un classeur `Banque`, avant la synchronisation JeDéclare ?]

## Étapes

### Enregistrer le compte JeDéclare sur la plateforme INGENEO PRECOMPTA

1. Dans INGENEO PRECOMPTA, ouvrez le menu `Paramètres`.
2. Cliquez sur l'onglet `Configuration`.
3. Cliquez sur `Agrégateurs`. L'onglet `Banques` s'affiche.
4. Cliquez sur `+ Ajouter`.
5. Sélectionnez `JeDeclare.com`. Le panneau `Agrégateur bancaire` s'ouvre sur l'étape `Authentification`.
6. Dans le champ `Nom d'utilisateur / Adresse e-mail`, saisissez l'identifiant du compte « récupérateur de flux » JeDéclare.
7. Dans le champ `Mot de passe`, saisissez le mot de passe de ce compte.
8. Cliquez sur `Enregistrer`.

### Rapprocher les entreprises dans le panneau `Agrégateur bancaire` d'INGENEO PRECOMPTA

Après l'enregistrement du compte JeDéclare, le panneau `Agrégateur bancaire` affiche l'étape `Rapprochement` (« Rapprocher vos entreprises »). Le tableau a trois colonnes : `Entreprises dans INGENEO` (code dossier et raison sociale), `Entreprises dans l'agrégateur` et `Actif`.

1. Sur la ligne de l'entreprise dans la colonne `Entreprises dans INGENEO`, vérifiez l'entreprise affichée dans la liste `Entreprises dans l'agrégateur`. \[À VÉRIFIER : la liste est-elle préremplie quand les raisons sociales correspondent ?]
2. Si la liste `Entreprises dans l'agrégateur` ne montre pas la bonne entreprise, sélectionnez l'entreprise JeDéclare correspondante.
3. Activez l'interrupteur `Actif` de la ligne.
4. Répétez les étapes 1 à 3 pour chaque entreprise à connecter à JeDéclare.
5. Cliquez sur `Enregistrer`.

### Activer la synchronisation JeDéclare dans une entreprise d'INGENEO PRECOMPTA

1. Dans INGENEO PRECOMPTA, ouvrez le menu `Entreprises`.
2. Sur la ligne de l'entreprise, cliquez sur le bouton orange d'édition de la colonne `Actions`.
3. Dans l'onglet `Entreprise`, ouvrez `Référentiels comptables > Banque`.
4. Cliquez sur `Synchronisation avec`, suivi du logo jedeclare.com. Ce bouton se trouve sous `Importer un FEC`.

### Désactiver JeDéclare pour une entreprise d'INGENEO PRECOMPTA

1. Dans INGENEO PRECOMPTA, ouvrez `Paramètres > Configuration > Agrégateurs`.
2. \[À VÉRIFIER : bouton de la colonne `Actions` qui rouvre l'étape `Rapprochement` du compte JeDéclare.]
3. Sur la ligne de l'entreprise, désactivez l'interrupteur `Actif`.
4. Cliquez sur `Enregistrer`.

## Résultat attendu

Dans INGENEO PRECOMPTA, le compte JeDéclare apparaît dans `Paramètres > Configuration > Agrégateurs`, onglet `Banques`. Le tableau affiche les colonnes `Agrégateur`, `Nom d'utilisateur` et `Date d'ajout`.

Une fois la synchronisation activée dans l'entreprise, les mouvements bancaires sont récupérés au rythme de JeDéclare. \[À VÉRIFIER : délai avant la première récupération et classeur `Banque` qui reçoit les mouvements bancaires.]

\[À VÉRIFIER : comment vérifier, dans `Référentiels comptables > Banque`, que la synchronisation JeDéclare est active (badge de la colonne `Récup. Auto.`, message) ?]

## Erreurs fréquentes

* **Le cabinet n'a pas de compte « récupérateur de flux » JeDéclare.** Le panneau `Agrégateur bancaire` d'INGENEO PRECOMPTA demande les identifiants de ce compte. Faites la demande directement auprès de JeDéclare pour les obtenir.
* **Le rapprochement des entreprises ne fonctionne pas.** INGENEO PRECOMPTA rapproche les entreprises par leur raison sociale. Vérifiez que la raison sociale est exactement la même dans INGENEO PRECOMPTA et dans JeDéclare. Sinon, sélectionnez l'entreprise dans la liste `Entreprises dans l'agrégateur` de l'étape `Rapprochement`.
* **Les identifiants JeDéclare sont refusés.** \[À VÉRIFIER : message affiché dans le panneau `Agrégateur bancaire` d'INGENEO PRECOMPTA quand les identifiants sont erronés.]
* **Le bouton `Synchronisation avec` n'apparaît pas dans `Référentiels comptables > Banque`.** \[À VÉRIFIER : conditions d'affichage du bouton (compte JeDéclare enregistré, interrupteur `Actif` activé, droit de l'utilisateur).]

## Fiches liées

* [Détail des droits](../../administration/detail-des-droits.md) : libellé et effet des droits `Autoriser l'accès à la configuration de la plateforme.` et `Autoriser l'accès à l'administration de la plateforme.`.
* [Comment connecter un compte bancaire avec Powens dans INGENEO PRECOMPTA ?](parametrage-powens.md) : autre service de récupération automatique des mouvements bancaires.
* [Comment déposer un fichier EBICS (CFONB ou OFX) ou QIF dans INGENEO PRECOMPTA ?](../configuration-ebics/depot-ebics.md) : import manuel des mouvements bancaires quand la récupération automatique n'est pas possible.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-parametrer-jedeclare-ingeneo-precompta
* titre : Comment paramétrer JeDéclare pour récupérer les mouvements bancaires dans INGENEO PRECOMPTA ?
* titre\_menu : Paramétrer JeDéclare
* type : procedure
* module : Banque
* version\_outil : 2.21.3 (libellés de `Paramètres > Configuration > Agrégateurs` et de `Référentiels comptables > Banque` relevés le 2026-12-07 ; étape `Rapprochement` et bouton `Synchronisation avec` relevés dans les démos Arcade)
* roles\_concernes : administrateur de la plateforme, collaborateur du cabinet
* tags : JeDéclare, agrégateur bancaire, mouvements bancaires, rapprochement, banque
* formulations\_utilisateur : « Paramétrage JeDéclare » ; « Comment connecter JeDéclare à INGENEO ? » ; « Récupérer les relevés bancaires avec JeDéclare » ; « Le rapprochement des entreprises JeDéclare ne fonctionne pas » ; « Désactiver JeDéclare pour une entreprise »
* sources : Refonte de la page GitBook ingeneo-pre-compta/banque/connecteurs-tiers/parametrage-jedeclare ; démos Arcade « Interconnexion JeDéclare - Administrateur » et « Interconnexion JeDéclare - Entreprise » (retirées) ; observation de l'application 2.21.3 (2026-12-07) ; réponses de l'expert (2026-12-07)
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-07
* statut : brouillon

</details>
