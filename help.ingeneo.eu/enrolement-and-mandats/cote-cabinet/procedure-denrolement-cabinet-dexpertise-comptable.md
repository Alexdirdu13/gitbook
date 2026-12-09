---
description: >-
  Cette procédure permet d'enrôler les entreprises clientes sur la PA SEPTEO,
  dans Paramètres > Administration > Enrôlement PA d'INGENEO PRECOMPTA.
icon: memo-circle-check
---

# Comment enrôler une entreprise cliente sur la PA SEPTEO dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet d'enrôler les entreprises clientes du cabinet sur la PA SEPTEO, depuis `Paramètres > Administration > Enrôlement PA` d'INGENEO PRECOMPTA : ajout d'un signataire cabinet, suivi des mandats FE, puis demande d'enrôlement. Sa durée dépend du traitement par la DGFIP. Elle nécessite le droit `Autoriser l'administration de la Facturation Electronique.` dans le profil d'administration.

## Objectif

Dans INGENEO PRECOMPTA, l'enrôlement inscrit les mailles d'adressage d'une entreprise cliente dans l'annuaire du PPF avec la PA SEPTEO. Une fois enrôlée, l'entreprise peut recevoir ses factures électroniques.

L'écran `Paramètres > Administration > Enrôlement PA` d'INGENEO PRECOMPTA regroupe les trois étapes de l'enrôlement :

1. ajouter un signataire cabinet (onglet `Signataires cabinet`) ;
2. obtenir un mandat FE signé pour chaque entreprise (onglet `Informations et mandats`) ;
3. envoyer la demande d'enrôlement et suivre son statut (onglet `Enrôlements`).

Le mandat FE est le mandat de facturation électronique qui autorise la PA SEPTEO à agir pour une entreprise cliente. Le pas-à-pas complet de l'envoi et de la signature des mandats FE est décrit dans la page [Comment démarrer l'envoi et la signature des mandats FE dans INGENEO PRECOMPTA ?](guide-de-demarrage-mandats.md).

## Prérequis

* Dans INGENEO PRECOMPTA, le profil d'administration de l'utilisateur doit contenir le droit `Autoriser l'administration de la Facturation Electronique.`. Ce droit donne accès à `Paramètres > Administration > Enrôlement PA`, onglets `Informations et mandats`, `Enrôlements` et `Portabilité`.
* Pour ajouter un signataire cabinet dans INGENEO PRECOMPTA, le profil d'administration doit aussi contenir le droit `Autoriser l'accès à l'administration de la plateforme.`. Sans ce droit, l'onglet `Signataires cabinet` ne s'affiche pas.
* Les entreprises clientes doivent être créées sur la plateforme INGENEO PRECOMPTA. L'onglet `Informations et mandats` ne liste que les entreprises auxquelles l'utilisateur a accès par ses profils de site ou ses profils d'entreprise.
* Pour la demande d'enrôlement, préparez pour chaque entreprise cliente : son adresse, son code postal, sa ville, la fréquence de déclaration de TVA, l'exigibilité de la TVA et ses mailles d'adressage.

## Étapes

### Étape 1 : accéder à l'écran Enrôlement PA dans INGENEO PRECOMPTA

1. Dans INGENEO PRECOMPTA, cliquez sur `Paramètres` dans le menu de gauche.
2. Dans `Administration`, cliquez sur `Enrôlement PA`.

Le lien `Mandat et enrôlement Plateforme Agréée (PA)` de l'en-tête d'INGENEO PRECOMPTA ouvre le même écran. Il ne s'affiche qu'avec le droit `Autoriser l'accès à l'administration de la plateforme.`.

### Étape 2 : ajouter un signataire cabinet dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, un signataire cabinet doit exister avant l'enrôlement des entreprises. Le signataire cabinet est la personne qui a l'autorité légale pour envoyer et signer électroniquement les mandats FE pour le cabinet.

1. Dans `Paramètres > Administration > Enrôlement PA`, cliquez sur l'onglet `Signataires cabinet`.
2. Cliquez sur `Ajouter`.
3. Dans le panneau `Ajouter un signataire`, renseignez l'ensemble des champs demandés.
4. Cliquez sur `Enregistrer`.

Dans INGENEO PRECOMPTA, les coordonnées d'un signataire cabinet ne sont plus modifiables après sa création. Le détail des champs du panneau `Ajouter un signataire` figure dans la page [Comment démarrer l'envoi et la signature des mandats FE dans INGENEO PRECOMPTA ?](guide-de-demarrage-mandats.md).

### Étape 3 : gérer les mandats FE dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, l'onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats` liste les entreprises de la plateforme et le statut de leur mandat FE. Il propose quatre boutons au-dessus de la liste :

* `Signature multiple cabinet` : applique une seule signature à tous les mandats FE transmis aux clients pour lesquels l'utilisateur est aussi signataire cabinet.
* `Mises à jour des informations manquantes` : télécharge un modèle de fichier d'import à compléter avec les informations des dossiers (SIREN, informations personnelles, adresse postale). Après l'import, les entreprises au statut `Informations manquantes` sont mises à jour et les demandes de signature partent progressivement par e-mail.
* `Déposer mandats .zip` : dépose en une seule opération des mandats FE déjà signés, dans un fichier ZIP.
* `Exporter` : exporte la liste des entreprises et leur statut. L'utilisateur reçoit un e-mail avec un lien de téléchargement.

Dans l'onglet `Informations et mandats` d'INGENEO PRECOMPTA, une action requise se fait sur une entreprise ou sur plusieurs à la fois, par la sélection multiple. Les statuts du mandat FE et les actions associées sont les suivants :

* `Informations manquantes` : aucun mandat FE n'est déposé. Cliquez sur `Compléter` pour renseigner les informations de l'entreprise dans le panneau `Informations de l'entreprise`, ou utilisez `Mises à jour des informations manquantes` pour plusieurs entreprises.
* `Aucun mandat` : les informations de l'entreprise sont complètes, mais aucun mandat FE n'est disponible. Trois options sont possibles :
  * envoyer le mandat FE en signature électronique, par e-mail, avec le partenaire Yousign (`Envoyer le mandat client en signature`) ;
  * signer l'attestation de disponibilité du mandat Client (`Signer l'attestation de disponibilité du mandat Client`) : elle confirme que le mandat FE est disponible sans le déposer, l'entreprise passe au statut `À signer : cabinet` et le client n'a pas à signer ;
  * déposer un mandat FE signé pour une entreprise (`Déposer un mandat PDF`).
* `À signer : client` : le mandat FE attend la signature du client. Cliquez sur `Relancer client` pour renvoyer l'e-mail de signature, pour un client ou pour plusieurs clients à la fois.
* `À signer : cabinet` : le mandat FE attend la signature du signataire cabinet.
* `Mandat signé` : le mandat FE est reçu et signé, qu'il ait été déposé ou signé électroniquement.
* `Dépôt manuel` : le mandat FE a été déposé, par exemple sous format papier. La suite est la même que pour un mandat FE signé électroniquement.
* `Mandat cabinet` : le mandat FE a été rédigé et produit par le cabinet. La suite est la même que pour un mandat FE signé électroniquement.

### Étape 4 : compléter les informations d'enrôlement d'une entreprise dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, la demande d'enrôlement utilise les informations de l'étape `Enrôlement` du panneau `Informations de l'entreprise`.

1. Dans l'onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats`, sur la ligne de l'entreprise, cliquez sur `Compléter`.
2. Dans le panneau `Informations de l'entreprise`, renseignez l'étape `Mandat`.
3. Cliquez sur l'étape `Enrôlement`.
4. Vérifiez le bloc `INFORMATIONS DU REPRÉSENTANT LÉGAL`. Ses champs `Nom`, `Prénom`, `Adresse mail` et `Téléphone` sont repris du bloc `SIGNATAIRE ENTREPRISE` de l'étape `Mandat` et ne se modifient pas ici.
5. Dans le bloc `INFORMATIONS POUR L'ENRÔLEMENT DE L'ENTREPRISE`, renseignez `Adresse`, `Code postal` et `Ville`. Le champ `Région` est facultatif.
6. Dans le bloc `RÉGIME DE TVA`, sélectionnez la `Fréquence de déclaration` : `Déclaration mensuelle`, `Déclaration trimestrielle`, `Déclaration simplifiée` ou `Exonération de TVA`.
7. Sélectionnez l'`Exigibilité` : `TVA sur les encaissements` ou `TVA sur les débits`.
8. Vérifiez les mailles d'adressage. Une maille de type `SIREN` est préremplie avec le SIREN de l'entreprise et une `Date d'effet`.
9. Si l'entreprise a un plan d'adressage spécifique, choisissez un autre `Type d'identifiant d'adressage` (`SIREN + SIRET` ou `SIREN + SUFFIXE`), ou ajoutez une maille avec le bouton `+`.
10. Cliquez sur `Enregistrer`.

Dans INGENEO PRECOMPTA, le panneau `Informations de l'entreprise` recommande d'utiliser une seule maille SIREN pour l'inscription d'une entreprise sur l'annuaire du PPF avec la PA SEPTEO. Les mailles SUFFIXE servent aux entreprises qui demandent un plan d'adressage spécifique.

### Étape 5 : envoyer la demande d'enrôlement dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, l'onglet `Paramètres > Administration > Enrôlement PA > Enrôlements` affiche uniquement les entreprises qui ont un mandat FE signé. Une entreprise au statut `Sans enrôlement` peut être enrôlée.

Pour enrôler une seule entreprise :

1. Dans l'onglet `Enrôlements`, sur la ligne de l'entreprise, cliquez sur le bouton vert `Enrôler sur la PA`.

Pour enrôler plusieurs entreprises en une fois :

1. Dans l'onglet `Enrôlements`, cochez la case de chaque entreprise.
2. Dans le bandeau qui s'affiche au-dessus de la liste, cliquez sur `Demande d'enrôlement (N)`.

Dans INGENEO PRECOMPTA, la demande d'enrôlement est transmise automatiquement. Aucune autre action n'est nécessaire de la part du cabinet. Le délai de traitement dépend de la DGFIP.

### Étape 6 : suivre le statut de l'enrôlement dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, la colonne `Statut enrôlement` de l'onglet `Paramètres > Administration > Enrôlement PA > Enrôlements` affiche l'un des cinq statuts suivants :

* `Sans enrôlement` : aucune demande d'enrôlement n'est envoyée. Le bouton `Enrôler sur la PA` est disponible.
* `Enrôlement en cours` : la demande d'enrôlement est envoyée et son traitement est en cours. La colonne `Date envoi enrôlement` indique sa date d'envoi. Tant que l'enrôlement n'est pas finalisé, le bouton rouge `Annuler l'enrôlement` de la ligne annule la demande.
* `Enrôlement validé` : l'entreprise est enrôlée. Ses mailles d'adressage sont inscrites dans l'annuaire du PPF avec la PA SEPTEO et elle peut recevoir ses factures électroniques.
* `Enrôlement refusé` : la DGFIP a répondu à une erreur. Un second tag indique le motif de refus.
* `Erreur lors de l'enrôlement` : une erreur s'est produite pendant la préparation de l'enrôlement par le cabinet.

Dans l'onglet `Enrôlements` d'INGENEO PRECOMPTA, le survol du tag de statut ou du tag de motif de refus affiche le détail de l'erreur. Le bouton `Filtres` permet de trier la liste par `Statut enrôlement`, `Motif de refus`, `Statut portabilité` et `Site`. Le bouton `Voir` de la ligne affiche les informations de l'entreprise en lecture seule.

## Résultat attendu

Dans INGENEO PRECOMPTA, onglet `Paramètres > Administration > Enrôlement PA > Enrôlements`, chaque entreprise enrôlée affiche le statut `Enrôlement validé`. Ses mailles d'adressage sont inscrites dans l'annuaire du PPF avec la PA SEPTEO, et l'entreprise peut recevoir ses factures électroniques.

## Erreurs fréquentes

* **L'écran `Enrôlement PA` n'apparaît pas dans `Paramètres > Administration` d'INGENEO PRECOMPTA.** Cause : le profil d'administration de l'utilisateur ne contient pas le droit `Autoriser l'administration de la Facturation Electronique.`. Solution : demandez à un administrateur de la plateforme d'activer ce droit dans le profil d'administration.
* **Une entreprise est absente de l'onglet `Enrôlements` d'INGENEO PRECOMPTA.** Cause : l'onglet `Enrôlements` n'affiche que les entreprises qui ont un mandat FE signé. Solution : obtenez d'abord le mandat FE signé dans l'onglet `Informations et mandats`.
* **Le message `L'adresse est obligatoire.`, `Le code postal est obligatoire.`, `La ville est obligatoire.`, `La fréquence de déclaration TVA est obligatoire.` ou `L'exigibilité TVA est obligatoire.` s'affiche dans le panneau `Informations de l'entreprise` d'INGENEO PRECOMPTA.** Cause : un champ obligatoire de l'étape `Enrôlement` est vide. Solution : renseignez le champ indiqué, puis cliquez sur `Enregistrer`.
* **Le message `Le prénom est obligatoire.`, `Le nom est obligatoire.`, `L'adresse email est obligatoire.` ou `Le numéro de téléphone est obligatoire.` s'affiche à l'étape `Enrôlement` du panneau `Informations de l'entreprise` d'INGENEO PRECOMPTA.** Cause : le bloc `SIGNATAIRE ENTREPRISE` de l'étape `Mandat` est incomplet. Solution : cliquez sur l'étape `Mandat` et renseignez le signataire de l'entreprise.
* **Une entreprise est au statut `Enrôlement refusé` avec le motif `Indisponibilité annuaire` dans INGENEO PRECOMPTA.** Cause : le numéro SIREN n'est pas disponible dans l'annuaire du PPF. Solution : le client contacte son SIE (service des impôts des entreprises) par la messagerie sécurisée de son espace professionnel. Il peut aussi appeler l'assistance nationale gratuite de la DGFIP au 0 806 807 807.
* **Une entreprise est au statut `Enrôlement refusé` avec le motif `Portabilité requise` dans INGENEO PRECOMPTA.** Cause : une maille d'adressage de l'entreprise chevauche une maille déjà enregistrée par une autre PA sur une période. Solution : faites une demande de portabilité vers la PA SEPTEO, décrite dans la page [Comment transférer une entreprise d'une autre PA vers la PA SEPTEO dans INGENEO PRECOMPTA ?](procedure-de-portabilite-cabinet-dexpertise-comptable/comment-transferer-une-entreprise-dune-autre-pa-vers-la-pa-septeo.md).
* **Une entreprise est au statut `Enrôlement refusé` avec le motif `Action nécessaire` dans INGENEO PRECOMPTA.** Cause : la maille d'adressage est déjà associée à un autre compte PA. Solution : si l'entreprise ne souhaite pas changer de PA, laissez la situation en l'état. Sinon, faites une demande de portabilité vers la PA SEPTEO.
* **Une entreprise est au statut `Enrôlement refusé` à cause d'informations erronées dans INGENEO PRECOMPTA.** Cause : la DGFIP a répondu à une erreur dans les informations de l'entreprise ; le survol du tag affiche le détail. Solution : corrigez les informations erronées dans le panneau `Informations de l'entreprise`, puis relancez l'enrôlement avec `Enrôler sur la PA`.
* **Une entreprise est au statut `Erreur lors de l'enrôlement` dans INGENEO PRECOMPTA.** Cause : une erreur s'est produite pendant la préparation de l'enrôlement ; le survol du tag affiche le détail. Solution : corrigez les informations de l'entreprise, puis renvoyez l'enrôlement avec `Enrôler sur la PA`.
* **Le message `Impossible de récupérer ou créer le compte EISP.` s'affiche au survol du statut `Erreur lors de l'enrôlement` dans INGENEO PRECOMPTA.** Solution : contactez le support INGENEO.

## Fiches liées

* [Comment démarrer l'envoi et la signature des mandats FE dans INGENEO PRECOMPTA ?](guide-de-demarrage-mandats.md) : pas-à-pas complet du signataire cabinet et des mandats FE, avant la demande d'enrôlement.
* [Comment transférer une entreprise d'une autre PA vers la PA SEPTEO dans INGENEO PRECOMPTA ?](procedure-de-portabilite-cabinet-dexpertise-comptable/comment-transferer-une-entreprise-dune-autre-pa-vers-la-pa-septeo.md) : demande de portabilité après un refus `Portabilité requise` ou `Action nécessaire`.
* [Détail des droits](../../ingeneo-pre-compta/administration/detail-des-droits.md) : droits `Autoriser l'administration de la Facturation Electronique.` et `Autoriser l'accès à l'administration de la plateforme.`.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-enroler-entreprise-pa-septeo-ingeneo-precompta
* titre : Comment enrôler une entreprise cliente sur la PA SEPTEO dans INGENEO PRECOMPTA ?
* titre\_menu : Procédure d'enrôlement
* type : procedure
* module : Facturation électronique
* version\_outil : 2.21.6 (version observée)
* roles\_concernes : administrateur avec `Autoriser l'administration de la Facturation Electronique.` (et `Autoriser l'accès à l'administration de la plateforme.` pour les signataires cabinet)
* tags : enrôlement PA ; PA SEPTEO ; mandat FE ; signataire cabinet ; annuaire du PPF ; enrôlement refusé
* formulations\_utilisateur : « comment enrôler mes clients sur la PA » ; « que veut dire Enrôlement refusé » ; « Indisponibilité annuaire, que faire ? » ; « comment annuler une demande d'enrôlement » ; « où renseigner le régime de TVA pour l'enrôlement »
* sources : Refonte de la page GitBook /enrolement-and-mandats/cote-cabinet/procedure-denrolement-cabinet-dexpertise-comptable ; observation de l'application INGENEO PRECOMPTA 2.21.6 sur l'entreprise de démonstration « TEST EBICS » (2026-12-09, sans demande d'enrôlement) ; captures des info-bulles fournies par l'expert ; réponses de l'expert 2026-12-09
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-09
* statut : brouillon

</details>
