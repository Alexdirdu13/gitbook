# Comptes auxiliaires

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Comptes auxiliaires**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran administre les comptes auxiliaires (clients, fournisseurs, salariés, divers), chacun rattaché à un compte collectif qui détermine sa catégorie.

* Pour créer un tiers : bouton \[Créer un compte auxiliaire], choisissez le « Compte collectif », saisissez « Numéro » et « Intitulé », puis bouton \[Enregistrer].
* Pour compléter l'identification d'un tiers : saisissez son « N° de Siren », puis bouton \[Lire Siren].
* Pour reprendre des comptes depuis un fichier : bouton \[Importer], selon un modèle d'import.
{% endhint %}

Cette option permet d'administrer les comptes auxiliaires du dossier annuel en cours. Un compte auxiliaire est toujours rattaché à un compte collectif du plan comptable, qui détermine sa catégorie.

<figure><img src="../../.gitbook/assets/31-cm390.png" alt="Écran Comptes auxiliaires"><figcaption><p>Écran « Comptes auxiliaires » de la nouvelle interface</p></figcaption></figure>

La suppression d'un compte n'est possible qu'à la condition qu'aucune écriture n'ait été passée sur l'exercice pour le compte concerné.

## Zone de filtres

| Champ            | Ce qu'il faut savoir                                                                                                         |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **N° de compte** | Saisissez tout ou partie d'un numéro ; le logiciel retient tous les comptes qui contiennent la suite de caractères indiquée. |
| **Catégorie**    | Cette liste vous permet de ne retenir qu'une catégorie de comptes. Le choix « Tous » n'écarte aucun compte.                  |

Un groupe de boutons « Comptes », placé au-dessus de la liste et muni d'un compteur sur chaque bouton, complète ces critères. Il remplace le menu « Filtres spéciaux » et restreint la liste selon l'activité des comptes : « Tous » ou « Mouvementés ».

La liste présente aussi une barre de recherche, bouton **\[Filtres]**, bouton **\[Vue]** et bouton **\[Exporter]**. Leur fonctionnement, commun à toutes les listes, est décrit dans la page commune « Les listes ».

## Liste des comptes auxiliaires

Les colonnes de cette liste vous appartiennent : le choix des colonnes affichées se fait par le bouton **\[Vue]**. Outre le « Numéro », l'« Intitulé » et la « Catégorie », vous pouvez y afficher le « Sens par défaut », les informations de devise, les soldes de l'exercice et des exercices précédents, les informations d'identification du tiers — « N° de tva intracommunautaire », « N° de siren », « Capital », « Code Naf », « Code DGFIP », « Code juridique usuel » —, le caractère « Soumis TVA autoliquidée », les trois champs de l'accélérateur de saisie, la gestion des échéances, l'unité de quantité et le « Mode de règlement ».

Sur chaque ligne, vous disposez de trois commandes : « Modifier », « Supprimer » et « Dupliquer ». En bas de la liste, le pagineur vous permet de vous déplacer de page en page ; le nombre total de pages est affiché à sa droite.

**Menu ⋮ du pied de liste : « Supprimer les 0 »**

Le menu ⋮, à côté des boutons du pied de liste, propose l'entrée « Supprimer les 0 ». Elle retire les 0 ajoutés en fin de numéro pour compléter les comptes auxiliaires (0ASF00 redevient 0ASF).

* Elle est grisée tant que l'option « Combler avec des 0 » est active. L'infobulle indique : « Désactivez d'abord l'option « Combler avec des 0 » dans les paramètres de la comptabilité, rubrique « Comptes auxiliaires ». »
* Elle porte sur tous les comptes auxiliaires du dossier en cours, et pas seulement sur ceux que vous avez cochés. Elle modifie leurs numéros, ainsi que les lignes d'écriture du dossier en cours concernées.
* Avant d'agir, le logiciel indique le nombre de comptes auxiliaires et de lignes d'écriture concernés, puis demande confirmation. Si aucun numéro n'est complété par des 0, il affiche « Aucun n° de compte auxiliaire n'est complété par des 0. »
* Attention : un numéro de 6 caractères, ou de la longueur des comptes du dossier, qui se termine volontairement par 0 perd aussi ce 0. Vérifiez vos numéros avant de confirmer.
* Le menu n'est proposé qu'aux utilisateurs qui ont le droit « Modifications en série ».

## Sections « Informations générales » et « Identification »

La fiche d'un compte auxiliaire est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md), regroupées sous deux intitulés dans la liste de gauche. Sous « Identité » : « Informations générales », « Identification », « Adresses », « Coordonnées bancaires » et « Documents ». Sous « Comptabilité » : « Saisie », « Options du compte », « Prestataire » et « Soldes ».

Dans le tableau ci-dessous, les champs « Compte collectif », « Numéro », « Intitulé », « Catégorie », « Observations » et « Mode de règlement » sont dans la section « Informations générales » ; « N° de TVA intracommunautaire », « N° de Siren », « Forme juridique », « Capital » et « Code NAF » sont dans la section « Identification ».

<figure><img src="../../.gitbook/assets/31-cm390-12-informations-generales.png" alt="Comptes auxiliaires, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

| Champ                            | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Compte collectif**          | C'est lui qui rattache le compte auxiliaire au plan comptable et qui détermine sa catégorie. Son intitulé vous est rappelé juste en dessous, sans être saisissable.                                                                                                                                                                                                                                                                                                   |
| 2. **Numéro**                    | Le numéro de compte doit être unique et n'est plus modifiable après création du compte. Un pictogramme d'information rappelle la règle de composition : « Les caractères autorisés sont les lettres majuscules et les chiffres. »                                                                                                                                                                                                                                     |
| 3. **Intitulé**                  | Ce champ pourra être automatiquement repris dans les libellés d'écritures et est modifiable à tout moment.                                                                                                                                                                                                                                                                                                                                                            |
| 4. **Catégorie**                 | Elle est déterminée par le compte collectif auquel vous avez rattaché le compte, et n'est donc pas saisissable.                                                                                                                                                                                                                                                                                                                                                       |
| 5. **Observations**              | <p>Ce champ libre vous permet de noter ce que vous voulez sur le tiers.<br>Sous l'intertitre « Traçabilité », la fiche rappelle la date de création du compte. Cette information n'est pas saisissable.</p>                                                                                                                                                                                                                                                           |
| **N° de TVA intracommunautaire** | Ce numéro, propre à chaque entreprise, est obligatoire sur les factures aussi bien pour l'émetteur que pour le destinataire. Le logiciel s'en sert également pour reconnaître les fournisseurs dans le module « OCR ».                                                                                                                                                                                                                                                |
| **N° de Siren**                  | Le Bouton \[Lire Siren], placé à sa droite, interroge le répertoire des entreprises et complète pour vous les informations d'identification du tiers.                                                                                                                                                                                                                                                                                                                 |
| **Forme juridique**              | <p>Une loupe vous permet de la rechercher dans la liste des formes juridiques.<br><strong>Code DGFIP</strong> et <strong>Code juridique usuel :</strong> ils découlent de la forme juridique et ne sont pas saisissables.</p>                                                                                                                                                                                                                                         |
| **Capital**                      | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Code NAF**                     | Une loupe vous permet de rechercher le code ; seul son libellé reste modifiable une fois le code choisi.                                                                                                                                                                                                                                                                                                                                                              |
| **Mode de règlement**            | Il s'agit du mode de règlement par défaut du tiers, qui sera repris en différents lieux du logiciel. Les modes de règlement se paramètrent dans le panneau « Paramètres », rubrique « Données », « Dossier et comptabilité », « Modes de règlement ».                                                                                                                                                                                                                 |
| **Soumis à TVA autoliquidée**    | Ce champ n'est proposé que pour un compte de catégorie fournisseur. Il détermine le régime d'autoliquidation applicable aux factures du fournisseur, et sert notamment à générer les écritures correspondantes dans le module « OCR ». Sept valeurs vous sont proposées : « Non soumis », retenu par défaut, « B2 - Intracom », « A3 - Prestations intracom », « B4 - Achats Art 283-1 », « A4 - Importation », « A2 - Sous-traitance » et « A5 - Sortie suspensif ». |

## Section « Adresses »

Une fiche de compte auxiliaire peut contenir plusieurs adresses. Le bouton « + Nouvelle adresse » de la section ouvre le formulaire d'une adresse ; la liste présente ensuite, pour chacune, son « Intitulé », son « Contact » et son caractère d'« Adresse par défaut ». Tant qu'aucune adresse n'est saisie, la liste affiche « Liste vide ».

L'intitulé est obligatoire : c'est lui qui vous permet de distinguer les adresses entre elles. Lorsque vous désignez une adresse comme adresse par défaut, c'est elle qui sera reprise à la création de toute nouvelle pièce commerciale.

## Section « Saisie », intertitre « Propriétés »

<figure><img src="../../.gitbook/assets/31-cm390-13-proprietes.png" alt="Comptes auxiliaires, Rubrique « Propriétés »"><figcaption><p>Rubrique « Propriétés »</p></figcaption></figure>

**Sens par défaut** : il indique si, lors de la saisie, le curseur se positionnera par défaut sur un montant au débit ou sur un montant au crédit.

## Section « Saisie », intertitre « Accélérateur de saisie »

<figure><img src="../../.gitbook/assets/31-cm390-14-accelerateur-de-saisie.png" alt="Comptes auxiliaires, Rubrique « Accélérateur de saisie »"><figcaption><p>Rubrique « Accélérateur de saisie »</p></figcaption></figure>

Cette fonctionnalité est particulièrement utile pour les écritures récurrentes : elle vous permet de définir une écriture qui sera générée automatiquement lorsque le compte sera saisi sur la première ligne d'un mouvement, et de positionner directement le curseur sur la cellule voulue.

Cet intertitre ne comporte qu'un champ, **Trame**. Une trame est un modèle d'écriture : ses lignes sont créées dès que ce compte est saisi sur la première ligne d'une écriture, si les accélérateurs de saisie sont activés. Une même trame peut servir à plusieurs comptes. La contrepartie et le code TVA de l'écriture générée se règlent dans les lignes de la trame, pas sur la fiche du compte.

| Élément                                    | Ce qu'il faut savoir                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trame**                                  | La liste propose « Aucune » et les trames existantes. La zone « Rechercher une trame » permet d'en retrouver une ; si rien ne correspond, le logiciel affiche « Aucune trame ne correspond. »                         |
| Pictogramme « Crayon » (Modifier la trame) | Il ouvre la trame choisie pour la modifier ; il reste grisé tant qu'aucune trame n'est choisie. Le changement vaut pour tous les comptes qui utilisent cette trame ; les écritures déjà enregistrées ne changent pas. |
| Pictogramme « + » (Créer une trame)        | Il ouvre le panneau « Enregistrer comme trame », intitulé « Nouvelle trame ». La trame est choisie sur la fiche et liée au compte à l'enregistrement de la fiche.                                                     |

Chaque pictogramme n'est proposé que si vous avez le droit correspondant (modifier une trame, en créer une).

Un compte qui n'a pas de trame, mais dont la contrepartie (et, éventuellement, le code TVA) ont été renseignés par ailleurs, par exemple après un import, affiche sous la liste : « Sans trame, la contrepartie … restent proposés en saisie. » Ce réglage reste appliqué tant que vous ne choisissez pas de trame.

## Section « Prestataire »

Cette section n'est proposée que pour un compte de catégorie fournisseur. Elle porte deux options :

| Champ                                          | Ce qu'il faut savoir                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Prestataire de services au sens de la DAS2** | Répondez « Oui » si les honoraires versés à ce tiers doivent figurer dans votre déclaration DAS2. |
| **Prestataire de services au sens de la TVA**  | À n'activer que pour les prestataires de services qui n'ont pas opté pour la TVA sur les débits.  |

## Section « Coordonnées bancaires »

Vous avez la possibilité de créer autant de banques que nécessaire pour un tiers. Le bouton « + Nouvelle coordonnée bancaire » de la section ouvre le formulaire d'une banque ; la liste présente ensuite, pour chacune, son « Intitulé », son « Iban » et son caractère par défaut. Tant qu'aucune banque n'est saisie, la liste affiche « Liste vide ».

L'intitulé est obligatoire, car c'est lui qui vous permet de différencier les banques entre elles. La banque désignée par défaut est celle que le logiciel vous proposera systématiquement pour ce tiers.

## Section « Options du compte », intertitre « Devises »

<figure><img src="../../.gitbook/assets/31-cm390-15-devises.png" alt="Comptes auxiliaires, Rubrique « Devises »"><figcaption><p>Rubrique « Devises »</p></figcaption></figure>

La section « Options du compte » réunit, sous des intertitres, des réglages qui avaient chacun leur rubrique : « Analytique » (la question **Gérer ce compte analytiquement**, avec les axes à cocher et une ventilation type pour chacun) et « Devises ». Son résumé mentionne aussi les échéances et les quantités.

**Autoriser la saisie en devises** : cette option détermine si les écritures portées sur ce compte peuvent être saisies dans une autre monnaie que celle du dossier.

## Section « Soldes »

Cette section est une restitution : aucun de ses champs n'est saisissable. Elle vous présente le « Solde à date », le « Solde n-1 », l'« Ecart n vs n-1 » et le « Solde n-2 » d'une part, le caractère « Mouvementé en n-1 » et l'« Ecart n-1 vs n-2 » d'autre part.

## Section « Documents »

Cette section vous permet de rattacher des documents au tiers. La liste présente, pour chacun, sa « Description », le « Nom du fichier », sa « Date » et l'intervenant qui l'a créé. Tant qu'aucun document n'est rattaché, la section affiche « Aucun document lié ».

Le bouton « Lier un document » permet de rattacher un document au tiers.

## Bouton \[Créer un compte auxiliaire]

<figure><img src="../../.gitbook/assets/31-cm390-11-bouton-creer-un-compte-auxiliaire-creer-un-compte-auxiliaire.png" alt="Comptes auxiliaires, Bouton [Créer un compte auxiliaire]"><figcaption><p>Bouton [Créer un compte auxiliaire]</p></figcaption></figure>

Il ouvre une fiche vierge de compte auxiliaire, sensiblement plus courte que celle d'un compte existant : seules les rubriques « Informations générales », « Propriétés », « Accélérateur de saisie » et « Devises » vous sont présentées.

Dans la rubrique « Informations générales », vous ne renseignez alors que le « Compte collectif », le « Numéro » — obligatoire et saisissable à ce moment seulement — l'« Intitulé » et les « Observations » ; la « Catégorie » vous est rappelée sans être saisissable. Les informations d'identification du tiers — numéro de TVA intracommunautaire, numéro de Siren, forme juridique, codes, capital, code NAF, mode de règlement et régime d'autoliquidation — ne vous sont proposées qu'une fois le compte enregistré.

Il en va de même des rubriques « Adresses », « Coordonnées bancaires », « Soldes » et « Documents », qui n'apparaissent qu'à la réouverture de la fiche.

Selon le paramétrage de votre dossier et la catégorie du compte, la fiche peut présenter des sections supplémentaires. Certains boutons peuvent également ne pas vous être proposés : leur affichage dépend des droits attachés à votre profil.

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/31-cm390-16-bouton-enregistrer.png" alt="Comptes auxiliaires, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>
