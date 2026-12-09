---
description: >-
  Ce guide de démarrage permet d'envoyer les mandats FE aux entreprises clientes
  et de les faire signer, dans Paramètres > Administration > Enrôlement PA
  d'INGENEO PRECOMPTA.
icon: book-bookmark
---

# Comment démarrer l'envoi et la signature des mandats FE dans INGENEO PRECOMPTA ?

**Résumé :** Ce guide de démarrage permet d'obtenir un mandat FE signé pour chaque entreprise cliente dans INGENEO PRECOMPTA, depuis `Paramètres > Administration > Enrôlement PA`. Il nécessite le droit `Autoriser l'administration de la Facturation Electronique.` dans le profil d'administration.

## Objectif

Dans INGENEO PRECOMPTA, le mandat FE est le mandat de facturation électronique qui autorise la PA SEPTEO à agir pour une entreprise cliente. Ce guide de démarrage présente, dans l'ordre, les étapes qui mènent au statut `Mandat signé` pour chaque entreprise cliente :

1. créer les entreprises clientes ;
2. ajouter un signataire cabinet ;
3. compléter les informations des entreprises ;
4. envoyer les mandats FE aux clients ;
5. signer les mandats FE côté cabinet.

La demande d'enrôlement, qui suit la signature du mandat FE, est décrite dans la page [Procédure d'enrôlement - Cabinet d'expertise comptable](procedure-denrolement-cabinet-dexpertise-comptable.md).

## Prérequis

* Dans INGENEO PRECOMPTA, le profil d'administration de l'utilisateur doit contenir le droit `Autoriser l'administration de la Facturation Electronique.`. Ce droit donne accès à `Paramètres > Administration > Enrôlement PA`, onglets `Informations et mandats`, `Enrôlements` et `Portabilité`.
* Pour ajouter un signataire cabinet dans INGENEO PRECOMPTA, le profil d'administration doit aussi contenir le droit `Autoriser l'accès à l'administration de la plateforme.`. Sans ce droit, l'onglet `Signataires cabinet` et le lien `Mandat et enrôlement Plateforme Agréée (PA)` de l'en-tête ne s'affichent pas.
* Dans INGENEO PRECOMPTA, l'onglet `Informations et mandats` ne liste que les entreprises auxquelles l'utilisateur a accès par ses profils de site ou ses profils d'entreprise.
* Préparez les coordonnées du signataire cabinet : raison sociale, SIREN et adresse postale du cabinet, prénom, nom, adresse e-mail et téléphone portable du signataire.
* Préparez, pour chaque entreprise cliente, le prénom, le nom, l'adresse e-mail et le téléphone portable de son signataire.

## Étapes

### Étape 1 : créer les entreprises clientes dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, un mandat FE ne peut être envoyé que pour une entreprise déjà créée sur la plateforme. Créez d'abord toutes les entreprises clientes à inviter à signer un mandat FE.

* Pour créer une entreprise à la fois, suivez la page [Comment créer une entreprise dans INGENEO PRECOMPTA ?](../../ingeneo-pre-compta/gestion-des-entreprises/creer-une-entreprise.md).
* Pour créer plusieurs entreprises en une fois, suivez la page [Comment créer plusieurs entreprises en une fois par import dans INGENEO PRECOMPTA ?](../../ingeneo-pre-compta/gestion-des-entreprises/creer-une-entreprise-1.md).

### Étape 2 : ajouter un signataire cabinet dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, le signataire cabinet est la personne qui a l'autorité légale pour envoyer et signer électroniquement les mandats FE pour le cabinet. Un signataire cabinet doit exister avant tout envoi de mandat FE. Vous pouvez créer plusieurs signataires cabinet.

1. Dans INGENEO PRECOMPTA, cliquez sur `Paramètres` dans le menu de gauche.
2. Dans `Administration`, cliquez sur `Enrôlement PA`.
3. Cliquez sur l'onglet `Signataires cabinet`.
4. Cliquez sur `Ajouter`.
5. Dans le panneau `Ajouter un signataire`, renseignez `Raison sociale du cabinet`, `Siren du cabinet` et `Adresse postale du cabinet`.
6. Si un signataire cabinet existe déjà, vous pouvez cliquer sur `Reprendre les informations cabinet du premier signataire` au lieu de saisir ces trois champs.
7. Renseignez `Prénom`, `NOM`, `Adresse mail` et `Téléphone portable`.
8. Si vous le souhaitez, ajoutez le `Logo du cabinet`.
9. Dans le bloc `SITES`, laissez `Appliquer sur tous les sites` activé, ou désactivez-le et choisissez les sites dans le champ `Sites`.
10. Cliquez sur `Enregistrer`.

Dans INGENEO PRECOMPTA, les coordonnées d'un signataire cabinet ne sont plus modifiables après sa création. Un signataire cabinet ne peut être supprimé que s'il n'a pas de mandat FE en cours de signature.

### Étape 3 : compléter les informations des entreprises dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats`, une entreprise au statut `Informations manquantes` n'a pas encore de mandat FE.

Pour compléter une seule entreprise :

1. Dans l'onglet `Informations et mandats`, sur la ligne de l'entreprise, cliquez sur le bouton orange `Compléter`.
2. Dans le panneau `Informations de l'entreprise`, étape `Mandat`, renseignez le bloc `SIGNATAIRE ENTREPRISE` : `Prénom`, `NOM`, `Adresse mail` et `Téléphone portable`.
3. Dans le bloc `SIGNATAIRE CABINET`, sélectionnez le signataire cabinet dans la liste `Signataire du cabinet`.
4. Cliquez sur `Suivant`.

Pour compléter plusieurs entreprises en une fois :

1. Dans l'onglet `Informations et mandats`, cliquez sur `Mises à jour des informations manquantes`.
2. Dans le panneau `Mises à jour des informations manquantes`, cliquez sur `Télécharger le modèle`.
3. Complétez le fichier Excel en respectant les `Règles d'import` affichées dans le panneau.
4. Cliquez sur `Importer un document`.
5. Sélectionnez le fichier complété.

Dans INGENEO PRECOMPTA, les `Règles d'import` du panneau `Mises à jour des informations manquantes` sont les suivantes :

* le code dossier identifie l'entreprise ;
* le prénom, le nom et l'adresse e-mail sont obligatoires ;
* le numéro de téléphone est obligatoire et comporte l'indicatif du pays (exemple pour la France : +33612345678) ;
* le signataire cabinet est obligatoire et n'a pas la même adresse e-mail que l'entreprise.

Après l'import, les demandes de signature des mandats FE partent progressivement par e-mail.

### Étape 4 : envoyer les mandats FE aux clients dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats`, une entreprise au statut `Aucun mandat` a des informations complètes mais pas encore de mandat FE. Choisissez une des options suivantes.

* **Envoi pour une entreprise :** sur la ligne de l'entreprise, cliquez sur le bouton `Envoyer le mandat client en signature`.
* **Envoi pour plusieurs entreprises :** cochez la case de chaque entreprise, puis cliquez sur `Envoyer le mandat client en signature (N)` dans le bandeau qui s'affiche au-dessus de la liste.
* **Mandat FE déjà signé sur papier ou en numérique, pour une entreprise :** sur la ligne de l'entreprise, cliquez sur `Déposer un mandat PDF`.
* **Mandats FE déjà signés, pour plusieurs entreprises :** cliquez sur `Déposer mandats .zip` pour déposer les mandats FE signés dans un fichier ZIP.
* **Attestation de disponibilité :** sur la ligne de l'entreprise, cliquez sur `Signer l'attestation de disponibilité du mandat Client`. Cette option confirme que le mandat FE du client est disponible, sans le déposer. Le statut passe à `À signer : cabinet` et le client n'a pas à signer.

Dans INGENEO PRECOMPTA, après un envoi en signature, le client reçoit un e-mail qui l'invite à signer son mandat FE en ligne. L'entreprise passe au statut `À signer : client`. Pour renvoyer l'e-mail de signature, cliquez sur `Relancer client` sur la ligne de l'entreprise. Vous pouvez aussi relancer plusieurs clients en une fois avec la sélection multiple.

### Étape 5 : signer les mandats FE côté cabinet dans INGENEO PRECOMPTA

Dans INGENEO PRECOMPTA, onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats`, une entreprise au statut `À signer : cabinet` attend la signature du signataire cabinet.

1. Le signataire cabinet reçoit un e-mail qui l'envoie vers un site de signature en ligne.
2. Sur ce site, le signataire cabinet signe le mandat FE. Il peut signer plusieurs mandats FE à la fois.
3. Si le signataire cabinet n'a pas reçu l'e-mail, cliquez sur `Relancer cabinet` sur la ligne de l'entreprise.

Dans INGENEO PRECOMPTA, le bouton `Signature multiple cabinet` de l'onglet `Informations et mandats` applique une seule signature à tous les mandats FE transmis aux clients pour lesquels l'utilisateur est aussi signataire cabinet.

## Résultat attendu

Dans INGENEO PRECOMPTA, onglet `Paramètres > Administration > Enrôlement PA > Informations et mandats`, chaque entreprise dont le mandat FE est signé affiche le statut `Mandat signé`. Ce statut s'affiche que le mandat FE ait été déposé ou signé électroniquement. Les colonnes `Date d'envoi`, `Date sign. entreprise` et `Date sign. cabinet` sont renseignées. Le bouton `Télécharger le mandat signé` de la ligne télécharge le mandat FE signé.

Dans INGENEO PRECOMPTA, l'onglet `Enrôlements` n'affiche que les entreprises qui ont un mandat FE signé. La demande d'enrôlement se fait ensuite depuis cet onglet : voir [Procédure d'enrôlement - Cabinet d'expertise comptable](procedure-denrolement-cabinet-dexpertise-comptable.md).

Dans INGENEO PRECOMPTA, le bouton `Exporter` de l'onglet `Informations et mandats` exporte la liste des entreprises et leur statut. Un e-mail contenant un lien de téléchargement est envoyé à l'utilisateur.

## Erreurs fréquentes

* **Le menu `Paramètres` ou l'écran `Enrôlement PA` n'apparaît pas dans INGENEO PRECOMPTA.** Cause : le profil d'administration de l'utilisateur ne contient pas le droit `Autoriser l'administration de la Facturation Electronique.`. Le droit `Autoriser l'accès au paramétrage de la facturation électronique.` du profil de site ne suffit pas. Solution : demandez à un administrateur de la plateforme d'activer ce droit dans le profil d'administration.
* **L'onglet `Signataires cabinet` n'apparaît pas dans `Paramètres > Administration > Enrôlement PA`.** Cause : le profil d'administration ne contient pas le droit `Autoriser l'accès à l'administration de la plateforme.`. Solution : demandez à un administrateur de la plateforme INGENEO PRECOMPTA d'activer ce droit.
* **Une entreprise cliente est absente de l'onglet `Informations et mandats` dans INGENEO PRECOMPTA.** Cause : l'entreprise n'est pas créée sur la plateforme, ou l'utilisateur n'y a pas accès par un profil de site ou un profil d'entreprise. Solution : créez l'entreprise, ou demandez l'accès à l'entreprise.
* **Le message `L'adresse mail du signataire cabinet ne peut pas être la même que celle du signataire entreprise.` s'affiche dans le panneau `Informations de l'entreprise`.** Cause : le signataire de l'entreprise et le signataire cabinet ont la même adresse e-mail. Solution : saisissez l'adresse e-mail propre au signataire de l'entreprise.
* **Les coordonnées d'un signataire cabinet sont erronées dans INGENEO PRECOMPTA.** Cause : les coordonnées d'un signataire cabinet ne sont plus modifiables après sa création. Solution : un signataire cabinet sans mandat FE en cours de signature peut être supprimé avec le bouton rouge de sa ligne, dans l'onglet `Signataires cabinet`.
* **Une signature est en cours mais doit être arrêtée dans INGENEO PRECOMPTA.** Pour une entreprise au statut `À signer : client` ou `À signer : cabinet`, cliquez sur le bouton `Annuler la signature` de la ligne.

## Fiches liées

* [Comment créer une entreprise dans INGENEO PRECOMPTA ?](../../ingeneo-pre-compta/gestion-des-entreprises/creer-une-entreprise.md) : création d'une entreprise cliente, préalable à l'envoi du mandat FE.
* [Comment créer plusieurs entreprises en une fois par import dans INGENEO PRECOMPTA ?](../../ingeneo-pre-compta/gestion-des-entreprises/creer-une-entreprise-1.md) : création en masse des entreprises clientes.
* [Procédure d'enrôlement - Cabinet d'expertise comptable](procedure-denrolement-cabinet-dexpertise-comptable.md) : demande d'enrôlement après la signature du mandat FE.
* [Détail des droits](../../ingeneo-pre-compta/administration/detail-des-droits.md) : droits `Autoriser l'administration de la Facturation Electronique.` et `Autoriser l'accès à l'administration de la plateforme.`.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-demarrer-mandats-fe-ingeneo-precompta
* titre : Comment démarrer l'envoi et la signature des mandats FE dans INGENEO PRECOMPTA ?
* titre\_menu : Guide de démarrage — Mandats
* type : procedure
* module : Facturation électronique
* version\_outil : 2.21.6 (version observée)
* roles\_concernes : administrateur avec `Autoriser l'administration de la Facturation Electronique.` (et `Autoriser l'accès à l'administration de la plateforme.` pour les signataires cabinet)
* tags : mandat FE ; signataire cabinet ; enrôlement PA ; PA SEPTEO ; signature ; guide de démarrage
* formulations\_utilisateur : « comment envoyer les mandats à mes clients » ; « par où commencer pour la PA » ; « ajouter un signataire cabinet » ; « signer les mandats en masse » ; « je ne vois pas l'onglet Signataires cabinet »
* sources : Refonte de la page GitBook /enrolement-and-mandats/cote-cabinet/guide-de-demarrage-mandats ; page GitBook /enrolement-and-mandats/cote-cabinet/procedure-denrolement-cabinet-dexpertise-comptable ; observation et test des droits dans l'application INGENEO PRECOMPTA 2.21.6 (2026-12-09) ; réponses de l'expert 2026-12-09
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-09
* statut : brouillon

</details>
