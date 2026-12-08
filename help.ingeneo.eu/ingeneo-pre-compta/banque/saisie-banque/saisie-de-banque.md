---
description: >-
  Pré-saisie comptable des mouvements du classeur Banque dans INGENEO PRECOMPTA
  : saisie, imputations et validation semi-automatique.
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

# Comment faire la pré-saisie comptable des mouvements bancaires dans INGENEO PRECOMPTA ?

**Résumé :** Cette procédure permet de faire la pré-saisie comptable des mouvements bancaires du classeur `Banque` d'une entreprise dans INGENEO PRECOMPTA : un par un, ou en masse avec la validation semi-automatique. Elle nécessite le droit `Enregistrer les documents` sur le classeur `Banque`.

## Objectif

Dans INGENEO PRECOMPTA, les mouvements bancaires arrivent dans le classeur `Banque` du menu `Bannettes` par Powens, par JeDéclare ou par dépôt d'un fichier CFONB, OFX ou QIF. La pré-saisie comptable leur attribue un journal, des comptes, et si besoin un code TVA et de l'analytique.

INGENEO PRECOMPTA propose deux façons de traiter les mouvements bancaires :

* la saisie mouvement par mouvement : pour contrôler chaque imputation, ajouter de la TVA, répartir le montant en analytique ou l'éclater sur plusieurs lignes d'écriture ;
* la validation semi-automatique : pour traiter en une fois les mouvements récurrents qu'INGENEO PRECOMPTA reconnaît grâce aux imputations et à l'apprentissage.

Une mauvaise imputation des mouvements bancaires fausse la comptabilité de l'entreprise et complique les rapprochements bancaires.

## Prérequis

* Droit INGENEO PRECOMPTA : le droit [`Enregistrer les documents`](../../administration/detail-des-droits.md) sur le classeur `Banque` de l'entreprise permet de traiter les mouvements bancaires.
* Classeur `Banque` : l'entreprise doit avoir un classeur comptable de type `Banque`. Sa création est décrite dans [Créer et paramétrer un classeur comptable](../../gestion-des-entreprises/classeurs-comptables.md).
* Journal par défaut : le classeur `Banque` doit avoir un `Journal par défaut` (onglet `Paramétrage général` du panneau `Editer un classeur comptable`). INGENEO PRECOMPTA reprend ce journal sur chaque mouvement, et le compte de banque défini sur ce journal.
* Compte de banque : le compte de banque du journal (exemple : `512000`) doit exister dans le plan comptable de l'entreprise (`Référentiels comptables`). Sans lui, le bouton `Imputations` affiche une erreur.
* Exercice : un exercice ouvert doit couvrir la date des mouvements. Sinon, l'enregistrement demande de forcer.
* Référentiels comptables : le plan comptable, les comptes tiers et les codes TVA les plus utilisés doivent être à jour.

## Étapes

### Préparer le classeur Banque pour la TVA et l'analytique

Dans INGENEO PRECOMPTA, la colonne `Code TVA` et l'insertion de lignes analytiques n'apparaissent sur les mouvements bancaires que si le classeur `Banque` les active.

1. Dans INGENEO PRECOMPTA, cliquez sur `Bannettes` dans le menu de gauche.
2. Cliquez sur l'entreprise, puis sur le classeur `Banque`.
3. Cliquez sur l'icône à 3 traits orange, à gauche du bouton `Imputations`.
4. Cliquez sur `Paramétrage du classeur`.
5. Dans le panneau `Editer un classeur comptable`, onglet `Paramétrage général`, vérifiez que le champ `Journal par défaut` est rempli.
6. Cliquez sur l'onglet `Eléments comptables`.
7. Pour saisir la TVA, activez l'interrupteur `Actif` de `CODES TVA`.
8. Pour saisir de l'analytique, activez l'interrupteur `Actif` de `ANALYTIQUES`.
9. Cliquez sur `Enregistrer`.

Pour l'analytique, l'entreprise doit aussi avoir des axes et des sections analytiques dans `Entreprises > Editer > Entreprise > Référentiels comptables > Analytiques`. Le bloc `PARAMÉTRAGE DE L'ANALYTIQUE` de `Entreprises > Editer > Entreprise > Comptabilité > Paramétrage avancé` permet de renommer les intitulés `Section #1` à `Section #10` affichés en saisie. Ce renommage est facultatif.

### Saisir un mouvement bancaire

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, chaque mouvement bancaire s'affiche en tableau avec sa date (`Date du mouvement`) et les colonnes `Journal`, `Compte`, `Libellé`, `Débit` et `Crédit`. La première ligne porte le compte de banque. Les lignes suivantes portent la contrepartie.

1. Dans INGENEO PRECOMPTA, cliquez sur `Bannettes` dans le menu de gauche.
2. Cliquez sur l'entreprise, puis sur le classeur `Banque`.
3. Sur la ligne de contrepartie du mouvement, cliquez dans le champ `Compte`.
4. Saisissez le numéro du compte, ou son début.
5. Appuyez sur la touche `Entrée`.
6. Si le panneau `Recherche d'un enregistrement` s'ouvre, cliquez sur la coche verte de la colonne `Actions` sur la ligne du compte.
7. Si le classeur affiche la colonne `Code TVA`, saisissez le code TVA de la ligne.
8. Vérifiez que l'indicateur sous le mouvement affiche `Ecart de 0,00`.
9. Cliquez sur le bouton d'enregistrement orange, en bas à droite du mouvement.

Le panneau `Recherche d'un enregistrement` s'ouvre quand le code saisi est introuvable (message `Le compte est introuvable.`) ou correspond à plusieurs comptes (message `Plusieurs comptes disponible pour '…'`). Il liste les comptes du plan comptable (type `PLAN COMPTABLE`) et les comptes tiers (exemple : type `FOURNISSEUR`). Pour créer un compte depuis ce panneau, cliquez sur `Ajouter...`, puis sur `un compte tiers` ou `un compte général`.

### Éclater un mouvement sur plusieurs lignes d'écriture

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, un mouvement bancaire peut être réparti sur plusieurs comptes de contrepartie.

1. Sous le mouvement, cliquez sur le bouton `+`, à gauche.
2. Sur la nouvelle ligne, saisissez le compte dans le champ `Compte`.
3. Saisissez le montant dans la colonne `Débit` ou `Crédit`.
4. Répétez les étapes 1 à 3 pour chaque ligne.
5. Vérifiez que l'indicateur sous le mouvement affiche `Ecart de 0,00`.
6. Cliquez sur le bouton d'enregistrement orange du mouvement.

Pour supprimer une ligne de contrepartie, cliquez sur la corbeille rouge, à gauche de la ligne.

### Ajouter une ligne analytique à un mouvement

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, l'insertion d'une ligne analytique nécessite l'élément `ANALYTIQUES` actif dans le classeur et des axes analytiques dans l'entreprise.

1. Survolez avec la souris le bas de la ligne d'écriture à répartir.
2. Quand un trait orange avec un `+` apparaît (info-bulle `Insérer une ligne analytique`), cliquez sur le `+`.
3. Sur la ligne jaune ajoutée, renseignez l'axe dans le champ `Axe`.
4. Renseignez la section.
5. Renseignez le pourcentage ou le montant.
6. Vérifiez que l'indicateur sous le mouvement affiche `Ecart analytique de 0,00`.
7. Cliquez sur le bouton d'enregistrement orange du mouvement.

La ventilation analytique est détaillée dans [Paramétrer et saisir l'analytique](../../gestion-des-entreprises/analytique.md).

### Enregistrer un mouvement comme brouillon

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, `Enregistrer comme brouillon` garde une saisie en cours sans comptabiliser le mouvement, même si le journal ou un compte manque. Utilisez-le pour une saisie complexe (TVA, analytique, éclatement) à terminer plus tard.

1. Cliquez sur la flèche à droite du bouton d'enregistrement orange du mouvement.
2. Cliquez sur `Enregistrer comme brouillon`.

Le message `Saisie enregistrée avec succès.` s'affiche et le mouvement reste dans le classeur `Banque`. La validation semi-automatique ne traite pas un mouvement enregistré comme brouillon.

### Enregistrer plusieurs mouvements en une fois

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, le bouton `Enregistrer...` en bas de page enregistre plusieurs mouvements. L'indicateur `N modification(s) non enregistrée(s)` affiche le nombre de mouvements modifiés.

1. Cliquez sur la flèche à droite du bouton `Enregistrer...`, en bas de page.
2. Cliquez sur l'action voulue : `... sur la page en cours`, `Tous les mouvements modifiés` ou `Enregistrer comme brouillon`.

### Enregistrer un mouvement daté hors de l'exercice

Dans INGENEO PRECOMPTA, si la date d'un mouvement n'est comprise dans aucune période d'export de l'entreprise, l'enregistrement affiche le message `La date de facture n'est comprise dans aucune période d'export défini au niveau de l'entreprise.` avec deux boutons : `Corriger ma saisie` et `Forcer l'enregistrement`.

1. Vérifiez la date du mouvement.
2. Si la date est fausse, cliquez sur `Corriger ma saisie`, puis corrigez la date.
3. Si la date est correcte mais hors de l'exercice, cliquez sur `Forcer l'enregistrement`.

Avec `Forcer l'enregistrement`, l'écriture est enregistrée au 1er janvier de l'année en cours.

### Créer une imputation avec une chaîne de reconnaissance

Dans INGENEO PRECOMPTA, une imputation associe le compte de banque du classeur à un compte de contrepartie. Une chaîne de reconnaissance (texte du libellé bancaire) permet à INGENEO PRECOMPTA de proposer ce compte sur les mouvements dont le libellé la contient. Les imputations se gèrent avec le bouton `Imputations` du classeur `Banque`.

1. Dans INGENEO PRECOMPTA, menu `Bannettes`, cliquez sur l'entreprise, puis sur le classeur `Banque`.
2. Cliquez sur `Imputations`.
3. Dans le panneau `Gestion des imputations`, onglet `Imputations`, cliquez sur `Ajouter`.
4. Dans le panneau `Edition d'une imputation`, champ `Plan comptable`, saisissez le compte de contrepartie.
5. Cliquez sur le compte dans la liste proposée.
6. Si la contrepartie porte de la TVA, renseignez le champ `Code TVA`.
7. Dans la liste `Sens`, choisissez `Débit` ou `Crédit`.
8. Dans la liste `Type`, choisissez `Compte d'imputation`.
9. Cliquez sur `Enregistrer`.
10. Sur la ligne de l'imputation créée, cliquez sur le bouton en forme d'engrenage.
11. Dans le panneau `Paramétrage de l'imputation`, onglet `Chaines de reconnaissance`, cliquez sur `Ajouter`.
12. Dans le champ `Chaine de reconnaissance`, saisissez le texte du libellé bancaire à reconnaître.
13. Vérifiez que l'interrupteur `Activer cette chaine de reconnaissance` est activé.
14. Cliquez sur `Enregistrer`.

Exemple observé : une imputation `512000` vers `627000`, sens `Débit`, avec la chaîne « MOUVEMENT TEST », propose `627000` au débit du mouvement « MOUVEMENT TEST CFONB ». Avec le sens `Crédit`, rien n'est proposé pour ce mouvement de sortie.

Informations complémentaires sur le panneau `Gestion des imputations` d'INGENEO PRECOMPTA :

* la liste des imputations a les colonnes `Code dossier`, `Compte`, `Code TVA`, `Occurrence`, `Type`, `Sens`, `Export comptable` et `Actions` ;
* `Occurrence` compte les utilisations de l'imputation : `0` à la création, puis `1` après l'enregistrement d'un mouvement qui l'utilise ;
* une chaîne saisie par un utilisateur porte le badge `Défini par l'utilisateur` dans l'onglet `Chaines de reconnaissance` ;
* l'option `Ne pas générer d'export comptable` du panneau `Edition d'une imputation`, avec la liste `Motif`, marque « Ne pas exporter » les mouvements comptabilisés ensuite avec cette imputation. Le connecteur comptable les ignore avec toutes leurs écritures. Les mouvements déjà comptabilisés ne sont pas modifiés.

### Activer la validation semi-automatique

Dans INGENEO PRECOMPTA, la méthode de validation se règle dans le paramétrage avancé du classeur `Banque`.

1. Dans INGENEO PRECOMPTA, menu `Bannettes`, cliquez sur l'entreprise, puis sur le classeur `Banque`.
2. Cliquez sur l'icône à 3 traits orange, à gauche du bouton `Imputations`.
3. Cliquez sur `Paramétrage du classeur`.
4. Dans le panneau `Editer un classeur comptable`, cliquez sur l'onglet `Paramétrage avancé`.
5. Dans le bloc `VALIDATION AUTOMATIQUE`, champ `Méthode de validation automatique`, choisissez `Semi-automatique`.
6. Pour limiter la validation aux petits montants, renseignez `Valider uniquement les factures dont le montant est inférieur à : (laisser vide si aucune restriction)`.
7. Cliquez sur `Enregistrer`.

Les trois valeurs de `Méthode de validation automatique` dans INGENEO PRECOMPTA :

* `Désactivé` : aucune validation automatique ;
* `Semi-automatique` : INGENEO PRECOMPTA propose les imputations, et l'utilisateur lance la validation avec le bouton `Validation semi-automatique` du classeur `Banque` ;
* `Automatique` : les mouvements reconnus sont enregistrés sans intervention de l'utilisateur.

Le champ `Valider uniquement les factures dont le montant est inférieur à :` s'applique au montant du mouvement bancaire. Le champ `Compte d'attente en cas de non-reconnaissance de la contrepartie` apparaît aussi avec `Semi-automatique`. \[À VÉRIFIER : effet du champ `Compte d'attente en cas de non-reconnaissance de la contrepartie` sur les mouvements bancaires. En test (2.21.3), la simulation ne l'a pas repris sur des mouvements non reconnus.]

### Lancer la validation semi-automatique

Dans INGENEO PRECOMPTA, le bouton `Validation semi-automatique` (icône en forme de tête de robot) n'apparaît dans le classeur `Banque` qu'avec la méthode `Semi-automatique`.

1. Dans INGENEO PRECOMPTA, menu `Bannettes`, cliquez sur l'entreprise, puis sur le classeur `Banque`.
2. Vérifiez les propositions d'imputation des mouvements.
3. Cliquez sur `Validation semi-automatique`.
4. Cliquez sur `Simuler le process de validation automatique`.
5. Dans le panneau `Validation automatique`, lisez la colonne `Résultat` de chaque mouvement.
6. Cliquez sur `Retour`.
7. Corrigez les mouvements en échec.
8. Cliquez sur `Validation semi-automatique`.
9. Cliquez sur `Démarrer la validation automatique`.

Le panneau `Validation automatique` a les colonnes `Etat`, `Document`, `Reconnaissance` et `Résultat`. Le bouton `Télécharger le rapport` télécharge ce résultat. La simulation n'enregistre aucun mouvement.

La validation automatique d'INGENEO PRECOMPTA lit la dernière version enregistrée de chaque mouvement, pas la saisie en cours. Elle ne traite pas les mouvements enregistrés comme brouillon, même si le panneau affiche `Document enregistré` pour eux.

{% hint style="warning" %}
Dans INGENEO PRECOMPTA, classeur `Banque`, vérifiez les imputations proposées avant de cliquer sur `Démarrer la validation automatique`, surtout pour les nouveaux types de mouvements. Lancez d'abord `Simuler le process de validation automatique` : la simulation n'enregistre aucun mouvement.
{% endhint %}

### Comprendre une proposition d'imputation

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, le menu à 3 traits sous chaque mouvement propose `Historique des actions / notes` et `Algorithme de reconnaissance`.

1. Sous le mouvement, cliquez sur l'icône à 3 traits.
2. Cliquez sur `Algorithme de reconnaissance`.

Le panneau `LAD - Lecture Automatique de Documents` affiche les étapes de la reconnaissance :

* le journal : celui défini au niveau du classeur ;
* le compte de banque : celui défini au niveau du journal ;
* les lignes de comptes généraux : recherche d'une imputation par la chaîne de reconnaissance, dans l'ordre des modes `chaîne définie par un utilisateur`, `exact`, `contient` et `non-strict` ;
* les lignes analytiques.

### Changer l'affichage ou regrouper les mouvements par relevé

Dans INGENEO PRECOMPTA, menu `Bannettes`, classeur `Banque`, les menus `Affichage` et `Regrouper`, au-dessus des mouvements, changent la présentation de la liste.

Le menu `Affichage` propose deux valeurs :

* `Par équilibrage` (valeur par défaut) : chaque mouvement est un bloc avec toutes ses lignes (compte de banque et contrepartie) et l'indicateur `Ecart de …` ;
* `Par contrepartie` : une seule ligne par mouvement, sur la contrepartie, avec les colonnes `Date`, `Journal`, `Compte`, `Libellé`, `Code TVA`, `Débit` et `Crédit`.

Le menu `Regrouper` propose quatre valeurs :

* `Par mouvement` (valeur par défaut) : un bloc par mouvement ;
* `Par relevé (journalier)`, `Par relevé (hebdomadaire)` et `Par relevé (mensuel)` : la liste affiche des relevés au lieu des mouvements (exemple : « Relevé du 02/12/2026 », badge `2 restant(s) / 2 mouvement(s)`).

Pour ouvrir un relevé, cliquez sur la loupe de sa ligne. L'écran affiche à gauche la saisie des mouvements du relevé. À droite, l'aperçu `Relevé journalier` donne la période, l'IBAN, `Total débit`, `Total crédit` et `Solde calculé`.

## Résultat attendu

Dans INGENEO PRECOMPTA, après un enregistrement réussi, le message `Saisie enregistrée avec succès.` s'affiche. Le mouvement quitte le classeur `Banque` du menu `Bannettes` : le compteur du classeur et le nombre de mouvements en bas de page diminuent d'une unité.

Après `Démarrer la validation automatique`, le panneau `Validation automatique` affiche `Document enregistré` pour chaque mouvement validé.

## Erreurs fréquentes

**Le message `Le journal n'est pas défini.` s'affiche à l'enregistrement.** Dans INGENEO PRECOMPTA, le mouvement n'a pas de journal : les champs `Journal` et `Compte` manquants sont entourés de rouge. Solution : renseignez le `Journal par défaut` du classeur `Banque` (`Paramétrage du classeur` > onglet `Paramétrage général`), ou saisissez le journal sur la ligne.

**Le message `Vous devez sélectionner un journal par défaut.` s'affiche dans le paramétrage du classeur.** Dans INGENEO PRECOMPTA, le panneau `Editer un classeur comptable` ne s'enregistre pas sans `Journal par défaut`. Solution : créez le journal de banque dans `Référentiels comptables`, puis sélectionnez-le dans `Journal par défaut`.

**Le message `Le compte 'XXXXXX' est introuvable dans les référentiels comptables.` s'affiche au clic sur `Imputations`.** Dans INGENEO PRECOMPTA, le compte de banque défini sur le journal du classeur n'existe pas dans le plan comptable de l'entreprise (exemple : `512000`). Solution : créez ce compte dans le plan comptable.

**La validation affiche `Tiers non reconnu` ou `Le compte tiers n'est pas renseigné.`** Dans INGENEO PRECOMPTA, le mouvement n'a pas de compte de contrepartie enregistré. Solution : saisissez le compte, enregistrez le mouvement autrement que comme brouillon, ou créez une imputation avec une chaîne de reconnaissance.

**La validation affiche `[Vigilance] La date de facture est en dehors de l'exercice comptable.`** Dans INGENEO PRECOMPTA, aucun exercice ouvert ne couvre la date du mouvement. Solution : demandez l'ouverture de l'exercice, ou enregistrez le mouvement un par un avec `Forcer l'enregistrement` si sa date est correcte.

**Un mouvement validé reste dans le classeur `Banque`.** Dans INGENEO PRECOMPTA, la validation automatique ne traite pas les mouvements enregistrés comme brouillon. Solution : enregistrez le mouvement avec le bouton d'enregistrement orange, sans l'option `Enregistrer comme brouillon`.

**Aucune colonne `Code TVA` ni ligne analytique n'apparaît.** Dans INGENEO PRECOMPTA, les éléments `CODES TVA` et `ANALYTIQUES` ne sont pas actifs dans le classeur `Banque`. Solution : activez-les dans `Paramétrage du classeur` > onglet `Eléments comptables`.

## Fiches liées

* [Créer et paramétrer un classeur comptable](../../gestion-des-entreprises/classeurs-comptables.md) : journal par défaut, éléments comptables et paramétrage avancé du classeur `Banque`.
* [Paramétrer et saisir l'analytique](../../gestion-des-entreprises/analytique.md) : axes, sections et ventilation analytique.
* [Déposer un fichier EBICS ou QIF](../configuration-ebics/depot-ebics.md) : import des mouvements bancaires par fichier.
* [Connecter un compte bancaire avec Powens](../connecteurs-tiers/parametrage-powens.md) : récupération automatique des mouvements bancaires.
* [Paramétrer JeDéclare](../connecteurs-tiers/parametrage-jedeclare.md) : récupération des mouvements bancaires par JeDéclare.

<details>

<summary>Métadonnées de la fiche</summary>

* id : proc-faire-presaisie-mouvements-bancaires-ingeneo-precompta
* titre : Comment faire la pré-saisie comptable des mouvements bancaires dans INGENEO PRECOMPTA ?
* titre\_menu : Pré-saisie comptable des mouvements
* type : procedure
* module : Banque
* version\_outil : 2.21.3 (version observée)
* roles\_concernes : utilisateur avec le droit `Enregistrer les documents` sur le classeur `Banque`
* tags : banque, mouvements bancaires, classeur Banque, imputations, chaîne de reconnaissance, validation semi-automatique
* formulations\_utilisateur : « Comment saisir mes mouvements bancaires ? » ; « Comment automatiser la saisie de banque ? » ; « Où activer la validation semi-automatique ? » ; « Comment créer une règle d'imputation sur un libellé bancaire ? » ; « Comment ajouter de l'analytique sur un mouvement de banque ? » ; « Le journal n'est pas défini »
* sources : Refonte de la page GitBook ingeneo-pre-compta/banque/saisie-banque/saisie-de-banque ; démo Arcade (retirée) ; observation et tests de l'application INGENEO PRECOMPTA 2.21.3 sur une entreprise de test (2026-12-08) ; réponses de l'expert 2026-12-08
* redacteur : CG
* relecteur :
* derniere\_verification : 2026-12-08
* statut : brouillon

</details>
