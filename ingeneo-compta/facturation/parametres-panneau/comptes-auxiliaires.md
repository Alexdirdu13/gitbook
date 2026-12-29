# Comptes auxiliaires

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Comptes auxiliaires**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran administre les comptes auxiliaires (clients, fournisseurs, salariés, divers) du dossier annuel ouvert, chacun rattaché à un compte collectif.

* Pour créer un compte auxiliaire : bouton \[Créer un compte auxiliaire], renseignez la fiche, puis bouton \[Enregistrer].
* Pour n'afficher qu'une catégorie : choisissez-la dans le sélecteur « Catégorie ».
{% endhint %}

Cette option permet d'administrer les comptes auxiliaires du dossier annuel ouvert. Un compte auxiliaire est rattaché à un seul compte collectif, et le logiciel gère quatre catégories de comptes auxiliaires : clients, fournisseurs, salariés et divers. Cet écran s'ouvre par le panneau « Paramètres » : rubrique « Données », puis onglet « Dossier et comptabilité » et, dans son menu déroulant, entrée « Comptes auxiliaires ». Un bandeau bleu en haut de l'écran, sous la mention « Propre au dossier annuel », rappelle qu'il s'agit des comptes de tiers rattachés à un compte collectif.

<figure><img src="../../.gitbook/assets/25-cm390.jpg" alt="Écran Comptes auxiliaires"><figcaption><p>Écran « Comptes auxiliaires » de la nouvelle interface</p></figcaption></figure>

## La liste des comptes auxiliaires

Au-dessus de la liste, la barre « Rechercher un compte auxiliaire… » (qui remplace la zone **N° de compte**), le bouton \[Filtres] et un sélecteur « Catégorie » permettent de restreindre l'affichage. Le sélecteur « Catégorie » propose « Divers », « Clients », « Fournisseurs » et « Salariés ». Il n'y a plus de menu \[Filtres spéciaux] : au-dessus de la liste, un groupe de boutons « Comptes » propose « Tous » et « Mouvementés », chacun avec son compteur. Le bouton \[Filtres] ouvre un menu « Filtrer » : le lien « + Ajouter un critère sur… » permet de choisir une colonne, puis le bouton **\[Vider les filtres]** retire les critères et le bouton **\[Filtrer]** les applique. Tant que vous n'avez rien filtré, le compteur du pied de liste (« 1 à 9 sur 341 » et « Tout sélectionner (341) » sur ce dossier) porte sur l'ensemble des comptes auxiliaires du dossier, toutes catégories confondues, mouvementés ou non.

La liste présente vingt-quatre colonnes : le numéro et l'intitulé du compte, sa catégorie, ses propriétés comptables, ses soldes, puis les informations d'identification du tiers — numéro de TVA intracommunautaire, numéro de Siren, capital, code NAF, mode de règlement, etc. Elle s'ouvre triée par numéro croissant. La grille est plus large que l'écran : utilisez le défilement horizontal pour atteindre les dernières colonnes. Le bouton \[Vue] permet de choisir les colonnes affichées : 24 colonnes sont affichées d'origine sur les 47 proposées.

Un clic sur une ligne la sélectionne ; sous la liste, les boutons \[Sélectionner la page] et \[Tout sélectionner (n)] sélectionnent les lignes. Au survol, le pictogramme « Autres actions » (trois points), en fin de ligne, ouvre un menu de trois entrées : « Modifier », « Dupliquer » et « Supprimer ». Dès qu'une ligne est sélectionnée, une barre de sélection (« 1 compte auxiliaire sélectionné ») apparaît au-dessus du pied de l'écran, sans retirer les boutons du bas ; elle porte les boutons \[Supprimer], \[Modifications en série] et \[Réaffectation], puis une croix « × » qui annule la sélection (la touche Échap aussi). Le bouton \[Vue] ouvre un menu « Mes vues » et « Colonnes affichées », avec les boutons \[Rétablir les colonnes d'origine] et \[Appliquer] ; le bouton \[Exporter] ouvre le menu d'aperçu, d'impression et d'export de la liste.

Le menu \[Filtres] propose une vingtaine de critères de plus que la liste n'a de colonnes : les coordonnées bancaires du tiers, ses caractéristiques de prestataire, son circuit d'approbation, les dates et les auteurs de création et de modification, les observations. Vous pouvez donc rechercher un compte sur une information qui n'est pas affichée dans la liste. Un seul en-tête de colonne n'a pas de critère correspondant : **Ecart n-1 vs n-2**, qui est calculé.

bouton **\[Créer un compte auxiliaire]**

Placé en bas à droite de l'écran, hors de la liste, il ouvre une fiche vierge pour créer un compte auxiliaire.

bouton **\[Supprimer]**

Il se trouve dans la barre de sélection et porte sur les comptes sélectionnés dans la liste.

**Les traitements du bas de la liste**

Trois autres boutons complètent le bas de l'écran : le bouton **\[Modifications en série]**, le bouton **\[Importer]** et le bouton **\[Purger]**. Le bouton **\[Réaffectation]** se trouve, lui, dans la barre de sélection, avec \[Supprimer] et \[Modifications en série]. Ce sont des traitements de masse : ils portent sur le fichier des comptes auxiliaires du dossier, et non sur les seuls comptes cochés.

**Menu ⋮ du pied de liste : « Supprimer les 0 »**

Le menu ⋮, à côté des boutons du pied de liste, propose l'entrée « Supprimer les 0 ». Elle retire les 0 ajoutés en fin de numéro pour compléter les comptes auxiliaires (0ASF00 redevient 0ASF).

* Elle est grisée tant que l'option « Combler avec des 0 » est active. L'infobulle indique : « Désactivez d'abord l'option « Combler avec des 0 » dans les paramètres de la comptabilité, rubrique « Comptes auxiliaires ». »
* Elle porte sur tous les comptes auxiliaires du dossier en cours, et pas seulement sur ceux que vous avez cochés. Elle modifie leurs numéros, ainsi que les lignes d'écriture du dossier en cours concernées.
* Avant d'agir, le logiciel indique le nombre de comptes auxiliaires et de lignes d'écriture concernés, puis demande confirmation. Si aucun numéro n'est complété par des 0, il affiche « Aucun n° de compte auxiliaire n'est complété par des 0. »
* Attention : un numéro de 6 caractères, ou de la longueur des comptes du dossier, qui se termine volontairement par 0 perd aussi ce 0. Vérifiez vos numéros avant de confirmer.
* Le menu n'est proposé qu'aux utilisateurs qui ont le droit « Modifications en série ».

## La fiche d'un compte auxiliaire

La fiche est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md) : une liste à gauche, en deux groupes, et une seule section affichée à la fois. Le groupe « Identité » réunit « Informations générales », « Identification », « Adresses », « Coordonnées bancaires » et « Documents ». Le groupe « Comptabilité » réunit « Saisie », « Options du compte », « Prestataire » et « Soldes ». Les propriétés et l'accélérateur de saisie, qui étaient deux rubriques, sont désormais réunis dans la section « Saisie » ; les échéances, les quantités, l'analytique et les devises sont des intertitres de la section « Options du compte ». Deux boutons fléchés au-dessus de la fiche, « Compte précédent » (Ctrl + ↑) et « Compte suivant » (Ctrl + ↓), passent au compte voisin dans la liste. Elle se termine par le bouton **\[Enregistrer]**. Pour revenir à la liste, utilisez le chevron « Retour » à gauche de la barre d'onglets du panneau Paramètres. Toutes les sections ne sont pas présentées à tous les comptes : deux d'entre elles, « Prestataire » et « Approbation », n'existent que sur un compte de catégorie « Fournisseurs », et l'intertitre « Multi établissement » n'apparaît que si le dossier gère plusieurs établissements. Enfin, la fiche de **création** est plus courte que celle de modification : la section « Soldes », notamment, n'y figure pas. Le **Numéro** y reste grisé jusqu'à ce que vous ayez renseigné le compte collectif.

## Section « Informations générales »

| Champ                         | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                               |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Compte collectif**          | 12 caractères au maximum. Un compte auxiliaire est rattaché à un seul compte collectif.                                                                                                                                                                                                                                            |
| **Intitulé compte collectif** | Non modifiable. Le logiciel l'affiche pour contrôle.                                                                                                                                                                                                                                                                               |
| **Numéro**                    | Non modifiable après création du compte, 12 caractères au maximum. Le pictogramme d'information rappelle que les caractères autorisés sont les lettres majuscules et les chiffres.                                                                                                                                                 |
| **Intitulé**                  | 80 caractères au maximum. Il reste modifiable à tout moment.                                                                                                                                                                                                                                                                       |
| **Catégorie**                 | Non modifiable. Elle découle du compte collectif auquel vous avez rattaché le compte.                                                                                                                                                                                                                                              |
| **Observations**              | <p>Zone de texte libre, 1 024 caractères au maximum.<br>Viennent ensuite les dates et les auteurs de création et de modification, non modifiables. Le logiciel n'affiche la ligne de modification que si le compte a effectivement été modifié depuis sa création.</p>                                                             |
| **Mode de règlement**         | Choisissez-le dans la liste (virement, prélèvement, chèque, etc.).                                                                                                                                                                                                                                                                 |
| **Soumis à TVA autoliquidée** | Ce choix n'est présenté que sur un compte de catégorie « Fournisseurs ». Il vaut « Non soumis » par défaut, et vous pouvez désigner la nature des opérations concernées : « B2 - Intracom », « A3 - Prestations intracom », « B4 - Achats Art 283-1 », « A4 - Importation », « A2 - Sous-traitance » ou « A5 - Sortie suspensif ». |

## Section « Identification »

| Champ                            | Ce qu'il faut savoir                                                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **N° de TVA intracommunautaire** | 15 caractères au maximum.                                                                                              |
| **N° de Siren**                  | 9 caractères au maximum. Le champ est accompagné du bouton **\[Lire Siren]**.                                          |
| **Forme juridique**              | Non saisissable directement. Le pictogramme « Loupe » qui l'accompagne vous permet de la rechercher.                   |
| **Code DGFIP**                   | —                                                                                                                      |
| **Code juridique usuel**         | Non modifiable.                                                                                                        |
| **Capital**                      | —                                                                                                                      |
| **Code NAF**                     | Il se compose d'un code, non modifiable, et d'un libellé ; un pictogramme « Loupe » vous permet de rechercher le code. |

## Section « Adresses »

La section présente la liste des adresses du tiers, en trois colonnes : **Intitulé**, **Contact** et **Adresse par défaut**. Le bouton **\[Nouvelle adresse]** (son libellé est précédé d'un « + ») vous permet d'en ajouter une. Un compte peut ne porter aucune adresse : la section affiche alors « Liste vide ».

## Section « Saisie »

La section « Saisie » réunit ce qui était présenté dans deux rubriques, « Propriétés » et « Accélérateur de saisie ».

### Propriétés

**Sens par défaut** : vous choisissez entre « Débit » et « Crédit ». Ce choix est obligatoire.

### Accélérateur de saisie

Cet intertitre prépare la saisie des écritures sur ce compte.

Cet intertitre ne comporte qu'un champ, **Trame**. Une trame est un modèle d'écriture : ses lignes sont créées dès que ce compte est saisi sur la première ligne d'une écriture, si les accélérateurs de saisie sont activés. Une même trame peut servir à plusieurs comptes. La contrepartie et le code TVA de l'écriture générée se règlent dans les lignes de la trame, pas sur la fiche du compte.

| Élément                                    | Ce qu'il faut savoir                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trame**                                  | La liste propose « Aucune » et les trames existantes. La zone « Rechercher une trame » permet d'en retrouver une ; si rien ne correspond, le logiciel affiche « Aucune trame ne correspond. »                         |
| Pictogramme « Crayon » (Modifier la trame) | Il ouvre la trame choisie pour la modifier ; il reste grisé tant qu'aucune trame n'est choisie. Le changement vaut pour tous les comptes qui utilisent cette trame ; les écritures déjà enregistrées ne changent pas. |
| Pictogramme « + » (Créer une trame)        | Il ouvre le panneau « Enregistrer comme trame », intitulé « Nouvelle trame ». La trame est choisie sur la fiche et liée au compte à l'enregistrement de la fiche.                                                     |

Chaque pictogramme n'est proposé que si vous avez le droit correspondant (modifier une trame, en créer une).

Un compte qui n'a pas de trame, mais dont la contrepartie (et, éventuellement, le code TVA) ont été renseignés par ailleurs, par exemple après un import, affiche sous la liste : « Sans trame, la contrepartie … restent proposés en saisie. » Ce réglage reste appliqué tant que vous ne choisissez pas de trame.

## Section « Options du compte »

La section « Options du compte » réunit, sous des intertitres, ce qui était présenté dans plusieurs rubriques : les échéances, les quantités, l'établissement, l'analytique et les devises. Certains de ces intertitres ne s'affichent que selon le paramétrage du dossier.

### Échéances

L'intertitre présente l'interrupteur **Gérer les échéances pour ce compte :**.

### Quantités

L'intertitre présente l'interrupteur **Gérer les quantités pour ce compte :** ; à la création, il présente directement deux sélecteurs, **Unité 1 :** et **Unité 2 :**.

### Multi établissement

Cet intertitre n'apparaît que si le dossier gère plusieurs établissements. Il vous permet de rattacher le compte à un **Établissement**, choisi dans la liste des établissements de la société.

### Analytique

**Gérer ce compte analytiquement** : interrupteur. Tant qu'il est désactivé, l'intertitre ne présente que cet interrupteur. L'activer fait apparaître une grille à deux colonnes, **Axe** et **Ventilation Type**, où vous désignez, pour chaque axe analytique du dossier, la ventilation à proposer par défaut sur ce compte.

### Devises

**Autoriser la saisie en devises** : interrupteur. L'activer vous permet de désigner la devise du compte.

## Section « Prestataire »

Cette section n'est présentée que sur un compte de catégorie « Fournisseurs ». Elle porte deux interrupteurs :

* **Prestataire de services au sens de la DAS2** : activer l'interrupteur fait apparaître deux champs, **Profession :** — obligatoire — et **Type :**, où vous choisissez entre « Personne morale » et « Personne physique ». Le pictogramme d'information, qui accompagne la profession et n'est donc visible qu'après cette activation, précise de renseigner obligatoirement cette zone si le bénéficiaire réside dans un État de l'Union européenne autre que la France et s'il a perçu au cours de l'année des droits d'auteur ou des droits d'inventeur.
* **Prestataire de services au sens de la TVA** : le pictogramme d'information précise de n'activer cette option que pour les prestataires de services qui n'ont pas opté pour la TVA sur les débits.

## Section « Coordonnées bancaires »

La section présente la liste des banques du tiers, en trois colonnes : **Intitulé**, **Iban** et **Défaut**. Vous pouvez créer autant de banques que nécessaire pour un même tiers à l'aide du bouton **\[Nouvelle coordonnée bancaire]** (son libellé est précédé d'un « + »). Une seule d'entre elles est la banque par défaut, celle qui vous sera proposée pour ce tiers chaque fois que ce sera nécessaire.

## Section « Approbation »

Cette section n'est présentée que sur un compte de catégorie « Fournisseurs ». Elle porte des interrupteurs qui s'enchaînent :

* la première vous demande si les factures de ce fournisseur doivent être approuvées automatiquement. Son pictogramme d'information précise qu'activer cet interrupteur attribue automatiquement le statut électronique « Approuvée » aux factures prises en charge, et donne l'exemple d'un fournisseur tel qu'un distributeur d'énergie. L'activer fait disparaître l'interrupteur suivant ;
* la seconde vous demande si vous souhaitez attribuer à ce fournisseur un circuit d'approbation particulier. Son pictogramme d'information précise qu'à « Non », tous les utilisateurs disposant du droit d'approbation pourront approuver les factures de ce fournisseur ;
* activer le second interrupteur fait apparaître un troisième interrupteur, **Souhaitez-vous mettre en place un circuit de validation personnalisé ? :**, et la liste **Libellé du circuit d'approbation :**. L'écran vous y indique qu'à « Non » vous choisissez un circuit parmi les modèles déjà paramétrés, et qu'à « Oui » vous le définissez spécifiquement pour ce fournisseur.

## Section « Soldes »

Cette section est en lecture seule : elle vous présente le solde à date du compte, ses soldes des deux exercices précédents, les écarts entre ces soldes, et vous indique si le compte a été mouvementé sur l'exercice précédent.

## Section « Documents »

La section présente les documents attachés au compte, en quatre colonnes : **Description**, **Nom du fichier**, **Date** et **Créé par**. Tant qu'aucun document n'est lié, elle affiche « Aucun document lié ». Un bouton unique, le bouton **\[Lier un document]**, permet d'en ajouter.
