# Véhicules

{% hint style="info" %}
**Où le trouver :** Liste **Fiches**, à gauche de l'écran › **Véhicules**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran rassemble les véhicules du dossier et les informations de leur carte grise servant au calcul des deux taxes annuelles sur les véhicules de tourisme.

* Pour créer un véhicule : bouton \[Ajouter un véhicule], renseignez les informations de la carte grise, puis bouton \[Enregistrer].
* Pour saisir l'affectation et le kilométrage d'une année : bouton \[Ajouter une année] de la section « Informations annuelles ».
{% endhint %}

Cette option rassemble les véhicules du dossier et les informations qui servent au calcul des deux taxes annuelles sur les véhicules de tourisme : la taxe sur les émissions de dioxyde de carbone et la taxe sur les émissions de polluants atmosphériques. C'est l'édition « Calcul TVS » du panneau « Éditions » qui édite ensuite la fiche d'aide au calcul de ces deux taxes.

<figure><img src="../../.gitbook/assets/15-cm909.jpg" alt="Écran Véhicules"><figcaption><p>Écran « Véhicules » de la nouvelle interface</p></figcaption></figure>

Les informations demandées sont celles de la carte grise du véhicule. Chaque champ concerné rappelle, dans son pictogramme d'information, la rubrique de la carte grise où trouver la valeur à saisir.

Un véhicule peut arriver dans cette liste de deux façons : vous le créez ici, ou le logiciel l'y inscrit parce que vous avez décrit un véhicule dans une fiche immobilisation, un crédit-bail ou un contrat de location — dans ces trois fiches, positionner le champ « Nature » sur « Véhicule » fait apparaître les champs du véhicule (cartes « Identification du véhicule » et « Caractéristiques fiscales » sur une immobilisation, carte « Informations complémentaires du véhicule » sur un crédit-bail ou un contrat de location), qui demandent les mêmes renseignements. Le champ « Origine » indique, pour chaque véhicule, de laquelle de ces provenances il s'agit.

## La liste des véhicules

Elle présente, dans cet ordre, les colonnes « Immatriculation », « Origine », « Modèle », « Première immatriculation », « Emission CO2 », « Type », « Norme euro », « Puissance fiscale », « Motorisation », « Carburant », « Créé le » et « Créé par ». Toutes se trient en cliquant sur leur titre. La liste étant large, une barre de défilement horizontale vous permet d'atteindre les dernières colonnes.

Tant qu'aucun véhicule n'existe dans le dossier, la liste affiche « Aucun élément à afficher. ».

Une barre de commandes située au-dessus de la liste propose bouton **\[Filtres]**, bouton **\[Vue]** et bouton **\[Exporter]**, ainsi que deux commandes de sélection, « Sélectionner la page » et « Tout sélectionner », cette dernière indiquant entre parenthèses le nombre de véhicules du dossier. Le menu du bouton **\[Exporter]** réunit l'impression et les exports : « Imprimer », « Aperçu édition HTML », « Exporter en Excel », « Exporter en PDF » et « Envoyer la liste par e-mail ».

## Bouton \[Ajouter un véhicule]

Il se trouve dans le pied de la liste. Il ouvre une fiche vierge, dont les trois sections (« Général », « Informations annuelles » et « Documents ») sont décrites ci-dessous. Une colonne « Synthèse » reste affichée à côté des sections : elle rappelle l'**Immatriculation**, le **Modèle**, l'**Origine**, la date de détention, l'**Émission CO2** et la **Puissance fiscale**. Le pied de la fiche porte les boutons \[Retour] et \[Enregistrer].

## Bouton \[Supprimer]

Il supprime les véhicules dont vous avez coché la ligne dans la liste.

Selon les droits qui vous sont accordés, ce bouton et le bouton **\[Ajouter un véhicule]** peuvent ne pas apparaître.

## Section « Général », carte « Identification et détention »

<figure><img src="../../.gitbook/assets/15-cm909-11-informations-generales.png" alt="Véhicules, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

Le bouton \[Importer la carte grise] ouvre le volet « Lecture de la carte grise » : déposez la carte grise (PDF, JPG ou PNG), puis cliquez sur \[Analyser]. Le document est enregistré dans les documents de la fiche et les champs lus sont surlignés en violet à la fermeture du volet. Une fois la carte grise lue, le bouton devient \[Voir les zones lues].

| Champ                                | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Immatriculation**                  | Le numéro d'immatriculation du véhicule, rubrique A de la carte grise.                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Modèle**                           | Le modèle du véhicule, rubriques D.1 et D.3 de la carte grise.                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Origine**                          | <p>D'où vient le véhicule. Les quatre valeurs proposées sont « Immobilisation », « Crédit-bail », « Contrat de location » et « Véhicule personnel ».<br>Ce choix n'est pas à votre main : il est renseigné par le logiciel et s'affiche en grisé. Un véhicule que vous créez depuis cette option est toujours d'origine « Véhicule personnel » ; les trois autres origines désignent les véhicules décrits dans une fiche immobilisation, un crédit-bail ou un contrat de location.</p> |
| **Code** et **Libellé**              | Selon l'origine du véhicule, le code et le libellé de l'immobilisation, du crédit-bail ou du contrat de location dont il provient.                                                                                                                                                                                                                                                                                                                                                      |
| **Date de début de détention**       | La date à partir de laquelle le véhicule est détenu.                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Date de fin de détention**         | La date à laquelle cette détention prend fin. Laissez-la vide tant que le véhicule est détenu. Pour un véhicule d'origine « Véhicule personnel », elle ne peut pas être antérieure à la date de début : le logiciel refuse alors l'enregistrement avec le message « La date de fin de détention doit être postérieure à la date début de détention. »                                                                                                                                   |
| **Date de création** et **Créé par** | La date de création du véhicule et son auteur.                                                                                                                                                                                                                                                                                                                                                                                                                                          |

## Section « Général », carte « Caractéristiques techniques et fiscales »

| Champ                                                      | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date de première immatriculation en France**             | Rubrique B de la carte grise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Emission CO2**                                           | Les émissions de dioxyde de carbone du véhicule, en gramme par kilomètre, rubrique V.7 de la carte grise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Puissance fiscale**                                      | La puissance administrative du véhicule, rubrique P.6 de la carte grise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| <p><strong>Norme euro</strong><br><em>Obligatoire</em></p> | La norme antipollution du véhicule, rubrique V.9 de la carte grise. La liste propose « EURO 1 » à « EURO 6d-TEMP », puis « EURO 0 » et « EURO I » à « EURO VI » ; tant que vous n'avez rien choisi, elle affiche « Sélectionnez ». C'est le seul champ de la fiche signalé comme obligatoire par un astérisque ; à l'enregistrement, le logiciel exige pourtant aussi l'immatriculation (qui doit être unique), le type de véhicule, la puissance fiscale (comprise entre 1 et 99), la motorisation et, pour les motorisations « Thermique » et « Hybride », le type de carburant. |
| **Type de véhicule**                                       | Choisissez entre « Véhicule de tourisme », « Véhicule utilitaire », « Moto » et « Vélomoteur, scooter ». La valeur figure à la rubrique J.1 de la carte grise. Aucun choix n'est présélectionné.                                                                                                                                                                                                                                                                                                                                                                                   |
| **Motorisation**                                           | Choisissez entre « Thermique », « Hydrogène », « Hybride » et « Electrique ». La fiche s'ouvre sur « Thermique ».                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Type de carburant**                                      | <p>Choisissez entre « Diesel », « Super sans plomb », « Superéthanol E85 » et « GPL ». La fiche s'ouvre sur « Diesel ».<br>Ce champ ne concerne pas les véhicules électriques : dès que vous positionnez la motorisation sur « Electrique », la ligne « Type de carburant » disparaît de la rubrique. Elle réapparaît pour les trois autres motorisations.</p>                                                                                                                                                                                                                     |
| **Motif d'exonération sur le CO2**                         | Le motif pour lequel le véhicule est exonéré de la taxe sur les émissions de dioxyde de carbone.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Motif d'exonération sur les polluants**                  | Le motif pour lequel il est exonéré de la taxe sur les émissions de polluants atmosphériques.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## Section « Informations annuelles »

<figure><img src="../../.gitbook/assets/15-cm909-12-informations-annuelles.png" alt="Véhicules, Rubrique « Informations annuelles »"><figcaption><p>Rubrique « Informations annuelles »</p></figcaption></figure>

Le calcul des deux taxes est annuel : cette section porte donc, année par année, son pourcentage d'affectation et son kilométrage. Elle se présente sous la forme d'un tableau de trois colonnes — « Année », « Pourcentage d'affectation » et « Kilomètres » — qui affiche « Liste vide » tant que vous n'y avez rien saisi.

## Bouton \[Ajouter une année]

Il ajoute une ligne au tableau des informations annuelles. L'année en cours y est déjà inscrite ; il vous reste à saisir le pourcentage d'affectation et les kilomètres.

## Bouton \[Retirer la dernière année]

Il retire la dernière ligne du tableau des informations annuelles. Il n'apparaît que lorsque ce tableau comporte au moins une ligne.

## Section « Documents »

<figure><img src="../../.gitbook/assets/15-cm909-13-documents.png" alt="Véhicules, Rubrique « Documents »"><figcaption><p>Rubrique « Documents »</p></figcaption></figure>

Vous pouvez joindre à la fiche du véhicule tous les documents utiles, sa carte grise par exemple. Le tableau affiche « Aucun document lié » tant qu'aucun document n'est joint, puis, pour chacun, sa description, le nom du fichier, sa date et son auteur.

Le bouton \[Lier un document] vous propose trois sources, selon l'endroit où se trouve le document :

* **Depuis mon poste**, pour un fichier enregistré sur votre ordinateur ;
* **Depuis la GED**, pour un document déjà classé dans la gestion électronique de documents ;
* **Depuis l'OCR**, pour un document déjà présent dans le module de reconnaissance de documents.

## Bouton \[Enregistrer]

<figure><img src="../../.gitbook/assets/15-cm909-14-bouton-enregistrer-enregistrer.png" alt="Véhicules, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>

Il enregistre la fiche et vous ramène à la liste des véhicules.

## Bouton \[Retour]

Il vous ramène à la liste des véhicules sans rien enregistrer.
