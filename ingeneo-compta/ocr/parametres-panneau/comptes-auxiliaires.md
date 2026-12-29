# Comptes auxiliaires

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Comptes auxiliaires**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran administre les comptes auxiliaires (clients, fournisseurs, salariés, divers) de l'exercice en cours, avec leurs adresses, propriétés, coordonnées bancaires et règles d'approbation.

* Pour retrouver des comptes : saisissez un numéro dans la barre de recherche, choisissez une catégorie, ou cliquez sur « Mouvementés ».
* Pour compléter l'adresse d'un tiers à partir de son Siren : renseignez le « N° de Siren », puis bouton \[Lire Siren].
* Pour modifier plusieurs comptes à la fois : bouton \[Modifications en série].
{% endhint %}

Cette option permet d'administrer les comptes auxiliaires de l'exercice (dossier annuel) en cours.

<figure><img src="../../.gitbook/assets/33-cm390.jpg" alt="Écran Comptes auxiliaires"><figcaption><p>Écran « Comptes auxiliaires » de la nouvelle interface</p></figcaption></figure>

Vous pouvez filtrer l'affichage des comptes de votre plan comptable en saisissant un numéro de compte, en choisissant une catégorie (clients, fournisseurs, salariés ou divers) et en cliquant sur le groupe de boutons « Comptes » placé au-dessus de la liste, avec un compteur sur chaque bouton : « Tous » ou « Mouvementés ». Ce groupe remplace le menu « Filtres spéciaux ».

La suppression d’un compte n'est possible qu'à la condition qu’aucune écriture n’ait été passée sur l’exercice pour le compte concerné.

## Sections « Informations générales » et « Identification »

La fiche d'un compte auxiliaire est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md), regroupées sous deux intitulés dans la liste de gauche. Sous « Identité » : « Informations générales », « Identification », « Adresses », « Coordonnées bancaires » et « Documents ». Sous « Comptabilité » : « Saisie », « Options du compte », « Prestataire », « Approbation » et « Soldes ».

Dans le tableau ci-dessous, les champs « Compte collectif », « Catégorie », « Observations », « Numéro de compte », « Intitulé du compte » et « Mode de règlement » sont dans la section « Informations générales » ; « N° de TVA intracommunautaire », « N° de Siren », « Forme juridique », « Code DGFIP », « Code juridique usuel », « Capital » et « Code NAF » sont dans la section « Identification ». La section « Informations générales » comporte aussi, sous l'intertitre « Traçabilité », la date de création.

<figure><img src="../../.gitbook/assets/33-cm390-11-informations-generales.png" alt="Comptes auxiliaires, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

| Champ                            | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Compte collectif**          | Le compte collectif doit obligatoirement être renseigné. Un compte auxiliaire est obligatoirement rattaché à un seul compte collectif.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2. **Catégorie**                 | <p>La catégorie est automatiquement renseignée en fonction du compte collectif auquel vous avez rattaché le compte.<br>L’application gère 4 catégories de comptes auxiliaires : Clients / Fournisseurs / Salariés et Divers.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 3. **Observations**              | <p>Zone de texte libre.<br>La zone <strong>Créé le</strong> est une zone d'affichage renseignée par le logiciel.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Intitulé du compte collectif** | Il est affiché automatiquement pour contrôle.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Numéro de compte**             | <p>Le numéro de compte doit être unique et n’est plus modifiable après création du compte.<br>Si dans la page « Paramètres généraux » vous avez indiqué un préfixe, il est automatiquement proposé en fonction de la catégorie de compte que le logiciel a détecté à l'aide du compte collectif. En effet, un compte auxiliaire ne peut être rattaché qu'à une seule catégorie de comptes collectifs. Le compte collectif qui est associé au compte auxiliaire sera donc modifiable en saisie pourvu que le nouveau compte collectif soit de la même catégorie (clients, fournisseurs, salariés ou divers).<br>Le logiciel vous propose le préfixe que vous avez éventuellement paramétré dans les paramètres généraux.</p> |
| **Intitulé du compte**           | Ce champ pourra être automatiquement repris dans les libellés d'écritures et est modifiable à tout moment.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **N° de TVA intracommunautaire** | Ce numéro unique à chaque entreprise est désormais obligatoire sur toutes les factures aussi bien pour l'émetteur que pour le destinataire. Il est également utilisé dans Ingeneo Compta pour la reconnaissance des fournisseurs dans le module OCR.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **N° de Siren**                  | <p>Champ facultatif. Si vous renseignez le Siren, le bouton <strong>[Lire Siren]</strong> qui utilise une API, renseignera automatiquement une adresse qu'il intitulera « Adresse principale ».<br><strong>Forme juridique</strong>, <strong>Code DGFIP</strong>, <strong>Code juridique usuel</strong>, <strong>Capital</strong> et <strong>Code NAF</strong> : champs de la rubrique.</p>                                                                                                                                                                                                                                                                                                                                 |
| **Mode de règlement**            | Champ facultatif. Il s'agit du mode de règlement par défaut qui sera repris en différents lieux du logiciel. Les valeurs proposées sont « Chèques », « Carte bancaire », « Prélèvement », « Virement » et « Espèces ».                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Soumis à TVA autoliquidée**    | Ce champ est notamment utile pour générer les écritures d'autoliquidation de la TVA intracommunautaire dans le module OCR lorsqu'un fournisseur est situé dans la zone CEE. Les valeurs proposées sont « Non soumis », « B2 - Intracom », « A3 - Prestations intracom », « B4 - Achats Art 283-1 », « A4 - Importation », « A2 - Sous-traitance » et « A5 - Sortie suspensif ».                                                                                                                                                                                                                                                                                                                                             |

## Section « Adresses »

Un compte auxiliaire peut contenir autant d'adresses que vous le souhaitez. Chaque adresse doit contenir au moins un intitulé, un nom de contact et sa civilité.

Lorsque vous indiquez qu'une adresse est l'adresse par défaut, c'est elle qui sera affectée lors de la création de toute nouvelle pièce commerciale.

Le « Code Officiel Géographique Insee » est nécessaire pour la DAS2.

Les adresses sont communes aux fichiers clients et comptes auxiliaires.

## Section « Saisie », intertitre « Propriétés »

<figure><img src="../../.gitbook/assets/33-cm390-12-proprietes.png" alt="Comptes auxiliaires, Rubrique « Propriétés »"><figcaption><p>Rubrique « Propriétés »</p></figcaption></figure>

**Sens par défaut** : définit si lors de la saisie le curseur sera positionné par défaut sur un montant au débit ou un montant au crédit.

Si la catégorie est « Fournisseurs », le sens par défaut se positionne automatiquement sur « Crédit ».

Si la catégorie est « Clients », le sens par défaut se positionne automatiquement sur « Débit ».

Si la catégorie est « Salariés », le sens par défaut se positionne automatiquement sur « Crédit ».

Si la catégorie est « Divers », le sens par défaut se positionne automatiquement sur « Débit ».

## Section « Saisie », intertitre « Accélérateur de saisie »

<figure><img src="../../.gitbook/assets/33-cm390-13-accelerateur-de-saisie.png" alt="Comptes auxiliaires, Rubrique « Accélérateur de saisie »"><figcaption><p>Rubrique « Accélérateur de saisie »</p></figcaption></figure>

Cette fonctionnalité est disponible dans la saisie en journal si elle a été activée pour le journal considéré. Elle est particulièrement utile pour les écritures récurrentes.

Vous avez la possibilité de définir un accélérateur de saisie qui générera automatiquement une écriture lorsque le compte de votre formulaire sera saisi sur la première ligne d’un mouvement.

Cet intertitre ne comporte qu'un champ, **Trame**. Une trame est un modèle d'écriture : ses lignes sont créées dès que ce compte est saisi sur la première ligne d'une écriture, si les accélérateurs de saisie sont activés. Une même trame peut servir à plusieurs comptes. La contrepartie et le code TVA de l'écriture générée se règlent dans les lignes de la trame, pas sur la fiche du compte.

| Élément                                    | Ce qu'il faut savoir                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trame**                                  | La liste propose « Aucune » et les trames existantes. La zone « Rechercher une trame » permet d'en retrouver une ; si rien ne correspond, le logiciel affiche « Aucune trame ne correspond. »                         |
| Pictogramme « Crayon » (Modifier la trame) | Il ouvre la trame choisie pour la modifier ; il reste grisé tant qu'aucune trame n'est choisie. Le changement vaut pour tous les comptes qui utilisent cette trame ; les écritures déjà enregistrées ne changent pas. |
| Pictogramme « + » (Créer une trame)        | Il ouvre le panneau « Enregistrer comme trame », intitulé « Nouvelle trame ». La trame est choisie sur la fiche et liée au compte à l'enregistrement de la fiche.                                                     |

Chaque pictogramme n'est proposé que si vous avez le droit correspondant (modifier une trame, en créer une).

Un compte qui n'a pas de trame, mais dont la contrepartie (et, éventuellement, le code TVA) ont été renseignés par ailleurs, par exemple après un import, affiche sous la liste : « Sans trame, la contrepartie … restent proposés en saisie. » Ce réglage reste appliqué tant que vous ne choisissez pas de trame.

## Section « Prestataire »

Cette section n'est disponible que pour les comptes auxiliaire de catégorie « Fournisseurs ».

| Champ                                          | Ce qu'il faut savoir                                                                                                                                                                                                                          |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Prestataire de services au sens de la DAS2** | Si le compte auxiliaire correspond à un prestataire de services, vous pouvez répondre « Oui » pour l’intégrer à votre déclaration DAS2. Entrez ensuite la profession et s'il s'agit d'une « Personne morale » ou d'une « Personne physique ». |
| **Prestataire de services au sens de la TVA**  | Cette option est à activer pour les prestataires de services qui n'ont pas opté pour la TVA sur les débits.                                                                                                                                   |

## Section « Coordonnées bancaires »

Vous avez la possibilité de créer autant de banques que nécessaire pour un tiers.

**Banque par défaut** : si vous répondez « Oui », c'est cette banque qui vous sera systématiquement proposée pour le tiers en question à chaque fois que cela sera nécessaire.

**Référence unique de mandat** et **Date de signature de mandat :** ces deux champs sont utilisés pour déclencher les prélèvements automatiques. Reportez-vous à l'aide traitant de ce sujet pour plus d'informations.

## Section « Options du compte », intertitre « Devises »

<figure><img src="../../.gitbook/assets/33-cm390-15-devises.png" alt="Comptes auxiliaires, Rubrique « Devises »"><figcaption><p>Rubrique « Devises »</p></figcaption></figure>

La section « Options du compte » réunit, sous des intertitres, des réglages qui avaient chacun leur rubrique : « Analytique » (la question **Gérer ce compte analytiquement**, avec les axes à cocher et une ventilation type pour chacun) et « Devises ». Son résumé mentionne aussi les échéances et les quantités.

| Champ                                 | Ce qu'il faut savoir                                                                                                                                                                                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. **Autoriser la saisie en devises** | <p>Si cette option est activée, vous pourrez saisir, dans ce compte, des écritures dans d'autres devises que la devise locale indiquée dans la page « Multimodules ».<br>Pour saisir des écritures en devises, il faut que cette même option soit activée dans les journaux concernés.</p> |
| **Devise par défaut pour ce compte**  | Cette option n'est affichée que si vous avez autorisé la saisie en devises. Choisissez dans le sélecteur la devise qui sera proposée par défaut lors de la saisie d'une écriture sur ce compte. La devise pourra être modifiée lors de la saisie de chaque écriture.                       |

## Section « Approbation »

Cette section n'est disponible que pour les comptes auxiliaires de catégorie « Fournisseurs ». Elle comporte deux interrupteurs, activés ou désactivés : **Les factures de ce fournisseurs doivent-elles être approuvées automatiquement ?** et **Souhaitez-vous attribuer un circuit d’approbation particulier pour ce fournisseur ?**

Les circuits d'approbation se paramètrent dans la page « Circuits d’approbation ».

## Section « Soldes »

Cette section contient un certain nombre de valeurs (Solde n-1, Solde n-2, Ecart n vs n-1 et Ecart n-1 vs n-2) qui sont calculées et mises à jour par le logiciel au moment où vous entrez dans la fiche du compte.

## Section « Documents »

Cette section présente les documents rattachés au compte, dans une liste comportant les colonnes **Description**, **Nom du fichier**, **Date** et **Créé par**. Tant qu'aucun document n'est lié, elle affiche « Aucun document lié ».

Le bouton « Lier un document » permet d'en rattacher un.

## Bouton \[Modifications en série]

<figure><img src="../../.gitbook/assets/33-cm390-20-bouton-modifications-en-serie-modifications-en-serie.png" alt="Comptes auxiliaires, Bouton [Modifications en série]"><figcaption><p>Bouton [Modifications en série]</p></figcaption></figure>

Ce bouton permet d'opérer simultanément les mêmes modifications à une sélection de comptes.

* **Rubrique « Sélection »**\
  Vous devez tout d'abord indiquer si les comptes à modifier sont ceux que vous avez sélectionnés dans la liste à l'aide des boîtes à cocher ou si vous souhaitez définir des filtres pour opérer une sélection.\
  Si vous n'avez coché aucun compte dans la liste, le choix est automatiquement positionné sur « Définir des filtres ».
* **Rubrique « Comptes à modifier »**\
  Vous devez indiquer une catégorie de comptes auxiliaires, vous pouvez indiquer une fourchette de comptes ou une série de comptes et de racines de comptes.\
  Les modifications seront appliquées à la liste la plus restrictive (en d'autres termes, pour être concerné, le compte devra respecter chacune des conditions).
* **Rubrique « Eléments à modifier »**\
  Vous disposez d'une série de paramètres, présents dans la fiche de chaque compte, pour lesquels vous pouvez indiquer de ne pas les modifier ou de choisir une valeur. Vos choix seront affectés à tous les comptes de la sélection. En fonction de vos choix, pour certains paramètres, des valeurs complémentaires peuvent être demandées.\
  Reportez-vous à l'aide ci-dessus pour plus d'information sur le fonctionnement de tous les paramètres.

## Bouton \[Purger]

<figure><img src="../../.gitbook/assets/33-cm390-20-bouton-modifications-en-serie-purger.png" alt="Comptes auxiliaires, Bouton [Purger]"><figcaption><p>Bouton [Purger]</p></figcaption></figure>

Cette option permet de supprimer tous les comptes auxiliaires pour, par exemple, charger un autre modèle de plan comptable.

Seuls les comptes non mouvementés dans l'exercice en cours et non utilisés dans les paramétrages sont supprimés.

**Menu ⋮ du pied de liste : « Supprimer les 0 »**

Le menu ⋮, à côté des boutons du pied de liste, propose l'entrée « Supprimer les 0 ». Elle retire les 0 ajoutés en fin de numéro pour compléter les comptes auxiliaires (0ASF00 redevient 0ASF).

* Elle est grisée tant que l'option « Combler avec des 0 » est active. L'infobulle indique : « Désactivez d'abord l'option « Combler avec des 0 » dans les paramètres de la comptabilité, rubrique « Comptes auxiliaires ». »
* Elle porte sur tous les comptes auxiliaires du dossier en cours, et pas seulement sur ceux que vous avez cochés. Elle modifie leurs numéros, ainsi que les lignes d'écriture du dossier en cours concernées.
* Avant d'agir, le logiciel indique le nombre de comptes auxiliaires et de lignes d'écriture concernés, puis demande confirmation. Si aucun numéro n'est complété par des 0, il affiche « Aucun n° de compte auxiliaire n'est complété par des 0. »
* Attention : un numéro de 6 caractères, ou de la longueur des comptes du dossier, qui se termine volontairement par 0 perd aussi ce 0. Vérifiez vos numéros avant de confirmer.
* Le menu n'est proposé qu'aux utilisateurs qui ont le droit « Modifications en série ».

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/33-cm390-14-gestion-analytique.png" alt="Comptes auxiliaires, Gestion analytique"><figcaption><p>Gestion analytique</p></figcaption></figure>
