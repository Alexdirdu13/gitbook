# Comptes auxiliaires

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Comptes auxiliaires**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran permet de créer et de compléter les comptes auxiliaires (clients, fournisseurs, salariés, divers) que vos règles de traduction désignent en contrepartie.

* Pour créer un tiers : bouton \[Créer un compte auxiliaire], choisissez le « Compte collectif », renseignez « Numéro » et « Intitulé », puis bouton \[Enregistrer].
* Pour compléter une fiche à partir du Siren : saisissez le « N° de Siren », puis bouton \[Lire Siren].
* Pour joindre un document à un tiers : section « Documents », puis bouton « Lier un document ».
{% endhint %}

Cette option permet d'administrer les **comptes auxiliaires** du dossier annuel en cours — vos clients, vos fournisseurs, vos salariés et vos tiers divers. Chaque compte auxiliaire est rattaché à un compte général collectif.

<figure><img src="../../.gitbook/assets/34-cm390.jpg" alt="Écran Comptes auxiliaires"><figcaption><p>Écran « Comptes auxiliaires » de la nouvelle interface</p></figcaption></figure>

Vous accédez à cet écran depuis ce module pour créer ou compléter les tiers que vos règles de traduction désignent en contrepartie, sans avoir à changer de module.

La suppression d'un compte n'est possible qu'à la condition qu'aucune écriture n'ait été passée sur l'exercice pour le compte concerné.

**a) Les filtres au-dessus de la liste**

Une barre de filtre coiffe la liste :

* **N° de compte** : restreint la liste aux comptes dont le numéro correspond à votre saisie.
* **Catégorie** : _Tous_, _Divers_, _Clients_, _Fournisseurs_ ou _Salariés_.
* un groupe de boutons « Comptes », avec un compteur sur chaque bouton, qui remplace le menu « Filtres spéciaux » : _Tous_ et _Mouvementés_. Contrairement à l'écran du plan comptable, il n'existe pas ici de choix « Non mouvementés », ni de groupe « Utilisation ».

Le bouton **\[Filtrer]** applique vos critères. Un bouton **\[Annuler les filtres]** apparaît alors à côté de lui : il rétablit la liste complète et disparaît de nouveau.

**b) La liste des comptes auxiliaires**

La liste est très large — vingt-quatre colonnes — et se fait **défiler horizontalement** : plus de la moitié d'entre elles ne sont pas visibles à l'ouverture, et rien ne vous signale qu'elles existent. Dans l'ordre :

**Numéro** (tri initial croissant) · **Intitulé** · **Catégorie** · **Sens par défaut** · **Analytique** · **Code devise** · **Saisie en devise** · **Solde n-1** · **Solde à date** · **Solde n-2** · **Ecart n-1 vs n-2** · **N° de tva intracommunautaire** · **N° de siren** · **Capital** · **Code Naf** · **Soumis TVA autoliquidée** · **Contrepartie (Accélérateur)** · **Code TVA (Accélérateur)** · **N° de compte TVA (Accélérateur)** · **Gérer les échéances** · **Unité 1** · **Mode de règlement** · **Code DGFIP** · **Code juridique usuel**.

Toutes sont triables, à l'exception de **Ecart n-1 vs n-2** : c'est une colonne calculée, elle n'est ni triable ni utilisable comme critère de filtre.

💡 Servez-vous du pictogramme « Engrenage » de l'en-tête pour masquer les colonnes qui ne vous servent pas et remonter celles qui vous intéressent : sur cet écran, c'est le seul moyen de rendre la liste réellement lisible.

L'en-tête de la première colonne, sans intitulé, porte cinq commandes : une case à cocher qui sélectionne toutes les lignes de la page, une seconde case orange qui étend la sélection à toutes les pages, le pictogramme « Engrenage » (personnalisation des colonnes), le pictogramme « Entonnoir » (fenêtre de filtres) et le pictogramme « Imprimante » (impression de la liste).

Chaque ligne porte quatre commandes : la **case à cocher** de sélection, le pictogramme « Crayon » pour ouvrir la fiche, le pictogramme « Croix verte » pour supprimer le compte, et un dernier pictogramme dont l'infobulle est « Dupliquer ».

**c) Les boutons de bas d'écran**

* bouton **\[Créer un compte auxiliaire]** : ouvre une fiche de compte auxiliaire vierge.
* bouton **\[Modifications en série]** : applique une même modification à plusieurs comptes.
* bouton **\[Réaffectation]** : reporte les écritures d'un compte auxiliaire sur un autre.
* bouton **\[Importer]** : reprend des comptes auxiliaires depuis un fichier.
* bouton **\[Purger]** : 🛑 supprime des comptes auxiliaires en masse. Ce bouton a la même apparence que les précédents : n'y touchez qu'en connaissance de cause.
* bouton **\[Supprimer]** : supprime les comptes dont vous avez coché la case de sélection.

Il n'y a pas de bouton d'export sur cet écran, contrairement à celui du plan comptable.

**d) La fiche : des sections qui dépendent de la catégorie**

La fiche d'un compte auxiliaire est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md), regroupées sous deux intitulés dans la liste de gauche. Sous « Identité » : _Informations générales_, _Identification_, _Adresses_, _Coordonnées bancaires_ et _Documents_. Sous « Comptabilité » : _Saisie_, _Options du compte_, _Prestataire_, _Approbation_ et _Soldes_.

**Toutes ces sections ne s'affichent pas pour tous les comptes.** Deux sections, _Prestataire_ et _Approbation_, ne concernent que les comptes de catégorie _Fournisseurs_ et n'apparaissent pas sur un compte client. Le champ **Soumis à TVA autoliquidée** obéit à la même règle : cinq choix, _Non soumis_, _Acquisitions intracommunautaires de biens_, _Prestations de services intracommunautaires_, _Importations hors EU_ et _Sous-traitance BTP_. Il sert notamment à générer les écritures d'autoliquidation de la TVA.

**e) Section « Informations générales »**

* **Compte collectif** : champ obligatoire. C'est le compte général auquel le compte auxiliaire est rattaché. Son **Intitulé compte collectif** s'affiche à côté, en lecture seule.
* **Numéro** : il n'est **pas modifiable** après création du compte, et doit être unique. Son infobulle rappelle : _« Les caractères autorisés sont les lettres majuscules et les chiffres. »_
* **Intitulé** : champ obligatoire. Il peut être repris automatiquement dans les libellés d'écritures, et reste modifiable à tout moment.
* **Catégorie** : non modifiable. Elle est déduite du compte collectif auquel vous avez rattaché le compte. Le logiciel gère quatre catégories : clients, fournisseurs, salariés et divers.
* **Observations** : une zone de saisie libre sur plusieurs lignes.
* **Créé le** : sous l'intertitre « Traçabilité », avec son auteur. Cette information n'est pas modifiable.
* **Mode de règlement** : facultatif. C'est le mode de règlement par défaut du tiers, repris en différents endroits du logiciel. ⚠️ La liste comporte, à côté des modes usuels, quelques modes techniques créés par le logiciel pour ses propres imports comptables : n'en choisissez aucun.

**Section « Identification »**

* **N° de TVA intracommunautaire** : ce numéro, propre à chaque entreprise, est obligatoire sur les factures, pour l'émetteur comme pour le destinataire. Le logiciel s'en sert aussi pour reconnaître les fournisseurs dans le module OCR.
* **N° de Siren** : facultatif. Le bouton **\[Lire Siren]** placé à côté interroge, à partir de ce numéro, un service externe d'informations sur les entreprises, et complète la fiche avec les informations d'identité qu'il renvoie. Le numéro doit avoir été saisi au préalable ; si la recherche échoue, un message s'affiche et la fiche n'est pas modifiée.
* **Forme juridique** : facultatif, avec une loupe de recherche.
* **Capital** : facultatif.
* **Code DGFIP** et **Code juridique usuel** : en lecture seule.
* **Code NAF** : en lecture seule, présenté en deux parties, le code puis son libellé.

**f) Section « Adresses »**

Un tableau recense les adresses du tiers, avec leur **Intitulé**, leur **Contact** et l'indication **Adresse par défaut**. Chaque ligne se modifie, se supprime ou se duplique par ses pictogrammes, et le bouton « + Nouvelle adresse », sous le tableau, ajoute une adresse.

**g) Section « Saisie »**

Cette section réunit, sous deux intertitres, ce qui préparait la saisie d'écritures sur le tiers. Sous « Propriétés », un seul réglage, **Sens par défaut**, à choisir entre _Débit_ et _Crédit_. Son infobulle en donne l'utilité : _« Permettra, lors de la saisie d'écritures, de positionner directement le curseur sur la cellule définie. »_ En pratique, il vaut _Débit_ sur un compte client et _Crédit_ sur un compte fournisseur.

**h) Sous l'intertitre « Accélérateur de saisie »**

Il prépare la saisie d'écritures sur le tiers.

* **Contrepartie** : le compte de charge ou de produit habituellement mouvementé avec ce tiers, avec une loupe de recherche. Son **Intitulé** s'affiche à côté, en lecture seule.
* **Code TVA** : son infobulle indique : _« Indiquez un code TVA si vous souhaitez générer automatiquement une ligne de TVA. »_ Le **Taux de TVA** correspondant s'affiche à côté, en lecture seule.
* **N° de compte** : le compte de TVA à utiliser, à choisir dans une liste. Son **Intitulé** s'affiche à côté, en lecture seule. ⚠️ Cette liste ne propose que des comptes de TVA **déductible** : vous ne pouvez donc pas paramétrer d'accélérateur de TVA collectée, même sur un compte client.

**i) Section « Options du compte »**

Elle regroupe, sous des intertitres, les réglages qui avaient chacun leur rubrique. Sous « Analytique », la question **Gérer ce compte analytiquement** : cochez les axes utilisés par le compte, puis choisissez une ventilation type pour chacun. Sous « Devises », **Autoriser la saisie en devises**. Le résumé de la section mentionne aussi les échéances et les quantités : selon le compte, elle peut présenter en plus **Gérer les échéances pour ce compte** et **Gérer les quantités pour ce compte**. Répondre « Oui » active la gestion correspondante pour ce tiers.

**j) Section « Prestataire »** _(comptes fournisseurs uniquement)_

| Champ                                          | Ce qu'il faut savoir                                                                                                                                |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Prestataire de services au sens de la DAS2** | Répondez « Oui » si les sommes versées à ce tiers doivent figurer dans la déclaration DAS2.                                                         |
| **Prestataire de services au sens de la TVA**  | Son infobulle précise le cas d'emploi : _« A activer uniquement pour les prestataires de services qui n'ont pas opté pour la TVA sur les débits. »_ |

**k) Section « Coordonnées bancaires »**

Vous pouvez enregistrer autant de coordonnées bancaires que nécessaire pour un tiers. Le tableau en présente l'**Intitulé**, l'**Iban** et l'indication **Défaut** ; le bouton « + Nouvelle coordonnée bancaire », sous le tableau, en ajoute une.

L'intitulé doit être unique : c'est lui qui vous permet de distinguer les banques du tiers entre elles. Celle qui porte l'indication de défaut est celle que le logiciel vous proposera systématiquement pour ce tiers.

**l) Les devises**

La question **Autoriser la saisie en devises** se trouve dans la section « Options du compte », sous l'intertitre « Devises ».

**m) Section « Approbation »** _(comptes fournisseurs uniquement)_

Elle ne présente qu'une question : **Les factures de ce fournisseurs doivent-elles être approuvées automatiquement ? :**. Son infobulle en donne le cas d'emploi : _« Si vous répondez "Oui", les factures prises en charge se verront attribuer le statut électronique "Approuvée" automatiquement. Cette option est faite par exemple pour des fournisseurs tels qu'EDF. »_

**n) Section « Soldes »**

Cette rubrique est entièrement en **lecture seule** : elle restitue la situation du compte et ne se saisit pas. Elle présente le **Solde à date**, le **Solde n-1**, l'indication **Mouvementé en n-1**, l'**Ecart n vs n-1**, le **Solde n-2** et l'**Ecart n-1 vs n-2**. Ces montants peuvent être vides si l'exercice concerné n'existe pas dans le dossier.

**o) Section « Documents »**

Vous pouvez rattacher des documents au tiers — un contrat, un relevé d'identité bancaire, un justificatif. Tant qu'aucun document n'est lié, la section affiche « Aucun document lié ». Le bouton « Lier un document » permet d'en rattacher un.

Un seul bouton \[Enregistrer] se trouve dans la barre commune du bas de la fiche : il enregistre toutes les sections.
