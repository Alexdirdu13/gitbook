---
description: >-
  Rattacher des factures d'achat ou de vente aux mouvements du classeur Banque
  dans INGENEO PRECOMPTA (gestion des BNC).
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

# Comment rapprocher une facture d'un mouvement bancaire (gestion des BNC) dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet de rattacher une ou plusieurs factures d'achat ou de vente à un mouvement bancaire du classeur `Banque` dans INGENEO PRECOMPTA, pour la gestion des BNC (bénéfices non commerciaux). Elle nécessite le droit `Enregistrer les documents` sur le classeur `Banque`.

## Objectif

Dans INGENEO PRECOMPTA, le rapprochement de facture rattache une facture d'un classeur `Factures d'achat` ou `Factures de vente` à un mouvement bancaire du classeur `Banque`. La facture rattachée sert de justificatif au mouvement.

Le rapprochement de facture d'INGENEO PRECOMPTA fonctionne avec les deux valeurs du champ `Type de comptabilité` : `Comptabilité d'engagement` et `Comptabilité de trésorerie`.

Dans INGENEO PRECOMPTA, deux méthodes rattachent une facture à un mouvement bancaire :

* le panneau `Rapprochement bancaire`, ouvert depuis le mouvement, avec des suggestions automatiques ou la liste de toutes les factures ;
* le glisser-déposer d'une facture sur un mouvement, dans l'écran d'un relevé du classeur `Banque`.

Quand le mouvement bancaire est enregistré, son écriture de banque est exportée vers le logiciel comptable. L'export de la facture rattachée comme pièce jointe de cette écriture dépend du logiciel comptable.

{% hint style="warning" %}
Dans INGENEO PRECOMPTA, une facture rattachée à un mouvement bancaire quitte aussitôt son classeur `Factures d'achat` ou `Factures de vente`, même si le mouvement n'est pas encore enregistré ni exporté. Pour garder la facture dans son classeur, activez l'interrupteur `Garder` avant de la rattacher.
{% endhint %}

## Prérequis

* Droit INGENEO PRECOMPTA : le droit [`Enregistrer les documents`](../administration/detail-des-droits.md) sur le classeur `Banque` suffit pour rattacher et détacher des factures.
* Mouvements bancaires : l'entreprise a un classeur `Banque` qui contient des mouvements, récupérés par [Powens](connecteurs-tiers/parametrage-powens.md), par [JeDéclare](connecteurs-tiers/parametrage-jedeclare.md) ou par [dépôt d'un fichier CFONB, OFX ou QIF](configuration-ebics/depot-ebics.md).
* Factures : les factures à rattacher sont déposées dans un classeur `Factures d'achat` ou `Factures de vente` de la même entreprise.
* Type de comptabilité : le champ `Type de comptabilité` se règle dans `Entreprises > Editer > Entreprise > Comptabilité > Paramétrage général`. Ce réglage est décrit dans [Paramétrage général de la comptabilité](../gestion-des-entreprises/parametrage-comptabilite.md).

Avec `Comptabilité de trésorerie`, la loupe d'une facture du classeur `Factures d'achat` n'ouvre que l'aperçu, sans pré-saisie comptable. Pour faire la pré-saisie comptable d'une facture d'achat dans ce cas, cliquez sur `Entrer en mode saisie` dans le classeur `Factures d'achat`.

## Étapes

### Ouvrir le panneau Rapprochement bancaire d'un mouvement

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, chaque mouvement bancaire porte sous ses lignes deux indicateurs :

* l'icône de lien, avec un compteur : nombre de factures rattachées au mouvement (légende `Facture(s) rapprochée(s)`) ;
* le crayon bleu, avec un compteur : nombre de factures suggérées (légende `Suggestion(s)`). Le crayon n'apparaît que s'il existe au moins une suggestion.

1. Dans INGENEO PRECOMPTA, cliquez sur `Bannettes` dans le menu de gauche.
2. Cliquez sur l'entreprise, puis sur le classeur `Banque`.
3. Sous le mouvement, cliquez sur l'icône de lien ou sur le crayon bleu.

Le panneau `Rapprochement bancaire` (« Rattacher des factures à ce mouvement bancaire ») s'ouvre. Il affiche en haut le mouvement (`Journal`, `Date`, `Compte`, `Libellé mouvement`, `Débit`, `Crédit`), puis deux blocs :

* `FACTURE(S) RAPPROCHÉE(S)` : les factures déjà rattachées au mouvement ;
* `RECHERCHER UNE FACTURE POUR RATTACHEMENT` : les onglets `Suggestions automatiques` et `Toutes les factures`.

Les deux listes ont les colonnes `Classeur`, `Date facture`, `Tiers`, `Numéro facture`, `Montant` et `Garder`.

### Rattacher une facture suggérée

Dans INGENEO PRECOMPTA, panneau `Rapprochement bancaire`, l'onglet `Suggestions automatiques` propose les factures qui correspondent au mouvement bancaire. Un mouvement peut recevoir en suggestion jusqu'à 3 factures dont la somme est égale à son montant. Une facture peut être suggérée sur plusieurs mouvements, jusqu'à son rattachement à l'un d'eux.

1. Dans le panneau `Rapprochement bancaire`, cliquez sur l'onglet `Suggestions automatiques`.
2. Vérifiez la facture proposée : `Tiers`, `Date facture`, `Numéro facture`, `Montant`.
3. Pour voir la facture, cliquez sur l'œil de sa ligne.
4. Cliquez sur la coche verte de la ligne de la facture.

La facture passe dans le bloc `FACTURE(S) RAPPROCHÉE(S)`.

Dans l'onglet `Suggestions automatiques` d'INGENEO PRECOMPTA, chaque facture porte, sous le nom de son classeur, un badge `Scoring: N`. Ce score ne dépasse pas 20. Il dépend des éléments de reconnaissance de la facture, par exemple le tiers, la date et le montant. Le badge `Scoring` n'apparaît que dans l'onglet `Suggestions automatiques`. \[À VÉRIFIER : liste exacte des critères du score `Scoring` et nombre de points de chaque critère (réponse du développeur donnée de mémoire : 4 ou 5 critères, 1 ou 2 points en général).]

### Rattacher une facture depuis la liste de toutes les factures

Dans INGENEO PRECOMPTA, panneau `Rapprochement bancaire`, l'onglet `Toutes les factures` liste les factures de tous les classeurs `Factures d'achat` et `Factures de vente` de l'entreprise, quel que soit le sens du mouvement. Utilisez-le quand l'onglet `Suggestions automatiques` est vide ou ne propose pas la bonne facture.

1. Dans le panneau `Rapprochement bancaire`, cliquez sur l'onglet `Toutes les factures`.
2. Dans le champ `Rechercher :`, saisissez un élément de la facture : tiers, numéro de facture ou montant.
3. Pour voir la facture, cliquez sur l'œil de sa ligne.
4. Cliquez sur la coche verte de la ligne de la facture.
5. Pour rattacher une autre facture au même mouvement, répétez les étapes 2 à 4.

L'onglet `Toutes les factures` d'INGENEO PRECOMPTA propose aussi les factures datées après le mouvement et les factures sans date (`?`). Une facture dont la pré-saisie comptable est déjà enregistrée reste proposée. Sa ligne prend la couleur de son statut d'export (blanc pour `Exporté`), et ses informations n'ont plus de crayon.

### Garder la facture dans son classeur après le rattachement

Dans INGENEO PRECOMPTA, panneau `Rapprochement bancaire`, l'interrupteur `Garder` d'une facture a pour info-bulle « L'activation de cette option permettra le rapprochement à nouveau de ce justificatif avec un autre mouvement ». Avec `Garder` activé, la facture rattachée reste dans son classeur `Factures d'achat` ou `Factures de vente`.

1. Dans le panneau `Rapprochement bancaire`, sur la ligne de la facture, activez l'interrupteur `Garder`.
2. Cliquez sur la coche verte de la ligne.

### Corriger les informations d'une facture depuis le panneau

Dans INGENEO PRECOMPTA, panneau `Rapprochement bancaire`, un crayon suit les valeurs `Date facture`, `Tiers`, `Numéro facture` et `Montant` d'une facture dont la pré-saisie comptable n'est pas enregistrée. La correction modifie la facture elle-même, dans son classeur.

1. Sur la ligne de la facture, cliquez sur le crayon de la valeur à corriger.
2. Saisissez la nouvelle valeur.
3. Cliquez sur la coche verte à droite du champ.

Pour annuler la saisie, cliquez sur la croix rouge à droite du champ.

### Rattacher une facture par glisser-déposer depuis l'écran d'un relevé

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, l'écran d'un relevé permet de rattacher une facture par glisser-déposer. Le volet de droite de cet écran a les onglets `Aperçu`, `Achats` et `Ventes`, avec le nombre de factures de chaque onglet.

1. Dans le classeur `Banque`, cliquez sur le menu `Regrouper`.
2. Choisissez `Par relevé (journalier)`, `Par relevé (hebdomadaire)` ou `Par relevé (mensuel)`.
3. Sur la ligne du relevé, cliquez sur la loupe.
4. Dans le volet de droite, cliquez sur l'onglet `Achats` ou `Ventes`.
5. Faites glisser la ligne de la facture sur le mouvement, dans le volet de gauche.

L'onglet `Achats` affiche le bandeau « Vous avez la possibilité de rattacher un justificatif par glisser-déposer sur le mouvement. ». Après le glisser-déposer, le compteur de lien du mouvement augmente d'une unité, comme avec la coche verte du panneau `Rapprochement bancaire`.

Dans l'écran d'un relevé d'INGENEO PRECOMPTA, le bouton `+ Déposer` dépose une nouvelle facture dans le classeur `Factures d'achat` ou `Factures de vente`, selon l'onglet ouvert. La facture déposée peut ensuite être rattachée à un mouvement.

### Lire le compteur et le badge de montants

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, la couleur du compteur de lien d'un mouvement compare le total des factures rattachées au montant du mouvement :

* gris avec `0` : aucune facture rattachée ;
* orange : factures rattachées, total différent du montant du mouvement ;
* vert : factures rattachées, total égal au montant du mouvement.

Dans le panneau `Rapprochement bancaire` d'INGENEO PRECOMPTA, le bloc `FACTURE(S) RAPPROCHÉE(S)` affiche un badge `total des factures / montant du mouvement` :

* rouge, avec le reste à rapprocher, quand le total est inférieur au montant (exemple : `0,00 € / 1,25€ (RESTANT : 1,25€)`) ;
* orange, avec un triangle, quand le total est supérieur au montant (exemple : `10,20 € / 1,25€`).

### Consulter une facture rattachée

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, un mouvement qui a au moins une facture rattachée affiche un œil à droite du compteur de lien (info-bulle `Voir la facture rapprochée`).

1. Sous le mouvement, cliquez sur l'œil `Voir la facture rapprochée`.

L'aperçu `Facture rapprochée` s'ouvre à droite des mouvements.

Dans le panneau `Rapprochement bancaire` d'INGENEO PRECOMPTA, chaque facture rattachée a trois boutons en bout de ligne :

* l'œil : affiche la facture dans le panneau ;
* le bouton bleu foncé carré : ouvre la facture dans un nouvel onglet du navigateur, la `Visionneuse` (onglets `Aperçu`, `Historique des actions`, `Notes`, `Documents rapprochés`) ;
* la corbeille rouge : détache la facture du mouvement.

### Détacher une facture d'un mouvement

Dans INGENEO PRECOMPTA, la corbeille rouge du bloc `FACTURE(S) RAPPROCHÉE(S)` détache la facture du mouvement bancaire, sans demande de confirmation. La facture revient dans son classeur `Factures d'achat` ou `Factures de vente`.

1. Dans le classeur `Banque`, sous le mouvement, cliquez sur l'icône de lien.
2. Dans le panneau `Rapprochement bancaire`, bloc `FACTURE(S) RAPPROCHÉE(S)`, cliquez sur la corbeille rouge de la ligne de la facture.
3. Cliquez sur `Retour`.

### Enregistrer le mouvement avec sa facture

Dans INGENEO PRECOMPTA, le rattachement ne comptabilise pas le mouvement bancaire. Le mouvement se comptabilise ensuite comme les autres mouvements du classeur `Banque` : saisie de la contrepartie, puis enregistrement, un par un ou par validation semi-automatique. La procédure est décrite dans [Pré-saisie comptable des mouvements bancaires](saisie-banque/saisie-de-banque.md).

1. Dans le classeur `Banque`, sur la ligne de contrepartie du mouvement, saisissez le compte dans le champ `Compte`.
2. Vérifiez que l'indicateur sous le mouvement affiche `Ecart de 0,00`.
3. Cliquez sur le bouton d'enregistrement orange, en bas à droite du mouvement.

Le message `Saisie enregistrée avec succès.` s'affiche et le mouvement quitte le classeur `Banque`. Les mouvements sont transférés en comptabilité avec leurs justificatifs après validation manuelle, semi-automatique ou automatique. L'envoi de la facture en pièce jointe dépend du logiciel comptable.

### Retrouver un mouvement et sa facture dans le menu Rechercher

Dans INGENEO PRECOMPTA, le menu `Rechercher` retrouve le mouvement enregistré et la facture rattachée. Sa recherche est décrite dans [Rechercher un document](../gestion-des-documents/rechercher-un-document.md).

1. Dans INGENEO PRECOMPTA, cliquez sur `Rechercher` dans le menu de gauche.
2. Sélectionnez l'entreprise.
3. Cliquez sur `Lancer la recherche`.
4. Dans les résultats, repérez la facture par son badge `Rattaché à 1 mouvement`, sous le nom du document.
5. Pour voir le mouvement, cliquez sur la loupe de sa ligne, dans le classeur `Banque`.

Dans la vue du mouvement, le compteur de lien indique le nombre de factures rattachées, et l'œil affiche la facture. La couleur d'une ligne de résultat suit le statut du document (exemple : bleu pour `En bannette`) ou son statut d'export (exemple : blanc pour `Exporté`).

## Résultat attendu

Dans INGENEO PRECOMPTA, classeur `Banque`, le compteur de lien du mouvement affiche le nombre de factures rattachées : en vert si leur total est égal au montant du mouvement, en orange sinon. L'œil `Voir la facture rapprochée` affiche la facture.

Sans `Garder`, la facture rattachée n'apparaît plus dans son classeur `Factures d'achat` ou `Factures de vente`. Dans le menu `Rechercher`, elle porte le badge `Rattaché à 1 mouvement`.

## Erreurs fréquentes

**L'onglet `Suggestions automatiques` est vide.** Dans INGENEO PRECOMPTA, aucune facture ne correspond au mouvement bancaire. Solution : dans le panneau `Rapprochement bancaire`, cliquez sur l'onglet `Toutes les factures`, puis recherchez la facture dans le champ `Rechercher :`.

**Une facture a disparu du classeur `Factures d'achat` ou `Factures de vente`.** Dans INGENEO PRECOMPTA, la facture a été rattachée à un mouvement bancaire sans l'option `Garder`. Solution : retrouvez-la dans le menu `Rechercher` (badge `Rattaché à 1 mouvement`). Pour la remettre dans son classeur, détachez-la avec la corbeille rouge du panneau `Rapprochement bancaire` du mouvement.

**Le compteur de lien du mouvement est orange.** Dans INGENEO PRECOMPTA, le total des factures rattachées est différent du montant du mouvement. Solution : ouvrez le panneau `Rapprochement bancaire`, lisez le badge du bloc `FACTURE(S) RAPPROCHÉE(S)`, puis rattachez la facture manquante ou détachez la facture en trop.

**La loupe d'une facture d'achat n'ouvre que l'aperçu, sans pré-saisie comptable.** Dans INGENEO PRECOMPTA, l'entreprise est en `Comptabilité de trésorerie`. Solution : dans le classeur `Factures d'achat`, cliquez sur `Entrer en mode saisie`.

**Les informations d'une facture n'ont pas de crayon dans le panneau.** Dans INGENEO PRECOMPTA, la pré-saisie comptable de la facture est déjà enregistrée. Ses informations ne se corrigent plus depuis le panneau `Rapprochement bancaire`. La facture reste rattachable.

## Fiches liées

* [Pré-saisie comptable des mouvements bancaires](saisie-banque/saisie-de-banque.md) : enregistrement des mouvements du classeur `Banque` après le rattachement.
* [Paramétrage général de la comptabilité](../gestion-des-entreprises/parametrage-comptabilite.md) : champ `Type de comptabilité` de l'entreprise.
* [Rechercher un document](../gestion-des-documents/rechercher-un-document.md) : retrouver le mouvement et sa facture.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-rapprocher-facture-mouvement-bancaire-ingeneo-precompta
* titre : Comment rapprocher une facture d'un mouvement bancaire (gestion des BNC) dans INGENEO PRECOMPTA ?
* titre\_menu : Gestion des BNC - Rapprochement de facture
* type : procedure
* module : Banque
* version\_outil : 2.21.3 (version observée)
* roles\_concernes : utilisateur avec le droit `Enregistrer les documents` sur le classeur `Banque`
* tags : banque, BNC, rapprochement de facture, mouvement bancaire, justificatif, comptabilité de trésorerie
* formulations\_utilisateur : « Comment rattacher une facture à un mouvement de banque ? » ; « Comment faire le rapprochement de facture pour un BNC ? » ; « Ma facture a disparu du classeur d'achat » ; « Pourquoi le compteur du mouvement est orange ? » ; « Je ne peux pas saisir mes factures d'achat en comptabilité de trésorerie »
* sources : Refonte de la page GitBook ingeneo-pre-compta/banque/gestion-des-bnc-rapprochement-de-facture ; démos Arcade (retirées) ; observation et tests de l'application INGENEO PRECOMPTA 2.21.3 sur l'entreprise de test et en consultation sur une autre entreprise (2026-12-08) ; réponses de l'expert 2026-12-08 ; réponse du développeur relayée par l'expert 2026-12-09
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-09
* statut : brouillon

</details>
