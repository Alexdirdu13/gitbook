# Contrats de location

{% hint style="info" %}
**Où le trouver :** Liste **Fiches**, à gauche de l'écran › **Contrats de location**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran gère les contrats de location du dossier, sans option d'achat : la fiche décrit le bien, la durée, les loyers, les frais et l'assurance ; le logiciel calcule l'échéancier et le comptabilise.

* Pour créer un contrat : bouton \[Ajouter un contrat de location], renseignez la nature, les caractéristiques et les loyers dans la section « Général », puis bouton \[Enregistrer].
* Pour remplir la fiche à partir du contrat : bouton \[Importer un contrat], si votre installation le propose.
* Pour consulter l'échéancier des loyers : commande « Tableau des échéances » du menu ⋮ de la fiche.
* Pour comptabiliser les frais et les loyers d'une période : commande « Comptabilisation manuelle » du menu ⋮ de la fiche, puis bouton \[Valider].
{% endhint %}

Cette option permet de gérer tous les contrats de location du dossier. Une fiche de contrat de location décrit la location d'un bien telle que le loueur vous l'a consentie : le bien loué, la durée, les loyers, les frais et l'assurance. À partir de ces informations, le logiciel calcule l'échéancier des loyers et sait comptabiliser les frais puis chaque échéance.

<figure><img src="../../.gitbook/assets/15-cm860.jpg" alt="Écran Contrats de location"><figcaption><p>Écran « Contrats de location » de la nouvelle interface</p></figcaption></figure>

Un contrat de location se distingue d'un crédit-bail sur un point : il ne comporte pas d'option d'achat. Vous ne trouverez donc sur cette fiche ni montant d'option, ni transfert en immobilisation.

## La liste des contrats de location

Il n'y a pas de sélecteur de filtre au-dessus de cette grille, contrairement aux listes des emprunts et des crédits-bails.

La grille présente cinq colonnes : **Code** (colonne sur laquelle la liste est triée à l'ouverture, dans l'ordre croissant), **Libellé**, **Montant du bien HT**, **Date de début** et **Date de fin**. Toutes sont triables.

Vous pouvez cocher plusieurs lignes, y compris au-delà de la page affichée, puis employer le bouton **\[Supprimer]** de la barre basse pour supprimer la sélection en une fois. Lorsque la liste ne contient encore aucun contrat, elle affiche « Aucun élément à afficher. »

## Bouton \[Ajouter un contrat de location]

Il ouvre une fiche de contrat de location vide, titrée « Nouveau contrat de location ». La fiche est découpée en trois sections : « Général », « Comptabilité » et « Documents et notes ». Chaque section réunit des cartes, décrites ci-dessous dans l'ordre où elles s'affichent. Deux d'entre elles n'apparaissent que selon la nature du bien loué.

Une colonne « Synthèse » rappelle les chiffres clés : le loyer TTC, le montant TTC du bien, le nombre d'échéances, la date de début, la dernière échéance et le coût global HT. Elle affiche « – » tant que la valeur correspondante n'est pas renseignée ou calculée.

Trois comptes de la carte « Journal et comptes » (section « Comptabilité ») peuvent arriver déjà renseignés sur une fiche neuve — le compte d'assurance, le compte de frais de dossier et le compte de TVA. Ils sont repris du paramétrage des comptes du module, rubrique « Contrats de location » : ils ne sont donc préremplis que si votre cabinet y a déclaré un compte par défaut, et la fiche s'ouvre avec ces trois zones vides dans le cas contraire. Vous pouvez de toute façon les remplacer.

## Bouton \[Importer un contrat]

Il se trouve dans le pied de la liste, à côté du bouton \[Ajouter un contrat de location]. Il ouvre une fiche de contrat de location vide, avec la fenêtre de lecture du contrat déjà ouverte : voir la carte « Identification » ci-dessous. Ce bouton n'apparaît que si la lecture des contrats est configurée sur votre installation.

## Section « Général »

### Carte « Identification »

<figure><img src="../../.gitbook/assets/15-cm860-11-informations-generales.png" alt="Contrats de location, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

Le bouton \[Importer le contrat] figure en tête de cette carte. Il ouvre la fenêtre « Lecture du contrat de location », où vous déposez le contrat et l'échéancier des loyers : plusieurs fichiers sont possibles, aux formats PDF, JPG ou PNG. Le bouton \[Analyser] reste inactif tant qu'aucun document n'est déposé : l'écran indique « Validation impossible sans document. » Les documents déposés sont enregistrés dans les documents de la fiche, et les champs lus sont surlignés en violet à la fermeture de la fenêtre.

Un compteur indique le nombre de documents lus (« 0 document(s) lu(s) » tant que rien n'a été lu). Une fois un contrat lu, le bouton devient \[Voir les zones lues] : la fenêtre présente alors les zones lues pour alimenter la fiche, et son bouton \[Importer un autre document] permet d'en déposer un nouveau.

Ce bouton n'apparaît que si la lecture des contrats est configurée sur votre installation.

| Champ                                                                          | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p>1. <strong>Code du contrat de location</strong><br><em>Obligatoire</em></p> | 20 caractères au maximum. Il doit être unique ; si vous reprenez un code déjà employé, le logiciel refuse l'enregistrement en indiquant que le code est déjà utilisé et vous demande d'en choisir un autre. Seules les lettres, les chiffres, le tiret, le souligné et le point sont admis. **Le code n'est plus modifiable après le premier enregistrement** : en modification, il s'affiche verrouillé. |
| <p>2. <strong>Libellé</strong><br><em>Obligatoire</em></p>                     | 50 caractères au maximum.                                                                                                                                                                                                                                                                                                                                                                                 |
| 3. **Nature**                                                                  | Trois choix, « Autres » (valeur par défaut), « Immeuble » et « Véhicule ». Ce choix commande l'affichage des deux cartes complémentaires décrites ci-dessous : c'est donc la première chose à renseigner. **La nature n'est plus modifiable après le premier enregistrement** ; les boutons s'affichent alors inactifs.                                                                                   |

### Carte « Informations complémentaires du véhicule »

Cette carte n'apparaît que si la nature retenue est « Véhicule ». Elle sert à renseigner ce que la taxation des véhicules de société exige de connaître ; la plupart des champs se lisent directement sur la carte grise, et leur infobulle vous indique dans quelle rubrique de celle-ci les trouver. Les deux motifs d'exonération en bas de la carte sont regroupés sous le libellé « Motifs d'exonération ».

Le bouton \[Importer la carte grise] de cette carte ouvre la fenêtre « Lecture de la carte grise » : déposez la carte grise (PDF, JPG ou PNG), puis bouton \[Analyser]. Les zones lues (A, B, D.1, D.3, J.1, P.3, P.6, V.7 et V.9) alimentent la fiche ; le document est enregistré dans les documents de la fiche et les champs lus sont surlignés en violet à la fermeture de la fenêtre. Une fois la carte grise lue, le bouton devient \[Voir les zones lues], et la fenêtre propose un bouton \[Importer un autre document]. Ce bouton n'apparaît que si la lecture des cartes grises est configurée sur votre installation.

| Champ                                                             | Ce qu'il faut savoir                                                                                                                                                                                                                                                                     |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| <p><strong>Immatriculation</strong><br><em>Obligatoire</em></p>   | 9 caractères au maximum — rubrique A de la carte grise. À la création, l'immatriculation doit être unique : le logiciel refuse un véhicule déjà connu du dossier.                                                                                                                        |
| **Modèle**                                                        | 40 caractères au maximum — rubriques D.1 et D.3 de la carte grise.                                                                                                                                                                                                                       |
| **Date de première immatriculation en France**                    | — rubrique B de la carte grise.                                                                                                                                                                                                                                                          |
| **Emission CO2**                                                  | En gramme par kilomètre — rubrique V.7 de la carte grise.                                                                                                                                                                                                                                |
| <p><strong>Type de véhicule</strong><br><em>Obligatoire</em></p>  | — rubrique J.1 de la carte grise. Quatre choix : « Véhicule de tourisme » (valeur par défaut), « Véhicule utilitaire », « Moto » et « Vélomoteur, scooter ».                                                                                                                             |
| <p><strong>Norme euro</strong><br><em>Obligatoire</em></p>        | — rubrique V.9 de la carte grise. Le sélecteur affiche « Sélectionnez » tant que vous n'avez pas choisi, et propose les normes de EURO 1 à EURO 6d-TEMP puis de EURO 0 à EURO VI.                                                                                                        |
| <p><strong>Puissance fiscale</strong><br><em>Obligatoire</em></p> | De 1 à 99 — rubrique P.6 de la carte grise.                                                                                                                                                                                                                                              |
| <p><strong>Motorisation</strong><br><em>Obligatoire</em></p>      | Quatre choix : « Thermique », « Hydrogène », « Hybride » et « Electrique ». **Aucune valeur n'est présélectionnée** : vous devez impérativement en choisir une, sans quoi l'enregistrement est refusé.                                                                                   |
| <p><strong>Type de carburant</strong><br><em>Obligatoire</em></p> | Il ne s'affiche, et ne devient obligatoire, que pour les motorisations « Thermique » et « Hybride ». Quatre choix, sans présélection : « Diesel », « Super sans plomb », « Superéthanol E85 » et « GPL ». Pour les motorisations « Electrique » et « Hydrogène », le champ n'existe pas. |
| **Motif d'exonération sur le CO2**                                | Saisie libre.                                                                                                                                                                                                                                                                            |
| **Motif d'exonération sur les polluants**                         | Saisie libre.                                                                                                                                                                                                                                                                            |

### Carte « Informations complémentaires de l'immeuble »

<figure><img src="../../.gitbook/assets/15-cm860-22-informations-complementaires-de-l-immeuble.png" alt="Contrats de location, Rubrique « Informations complémentaires de l&#x27;immeuble »"><figcaption><p>Rubrique « Informations complémentaires de l'immeuble »</p></figcaption></figure>

Cette carte n'apparaît que si la nature retenue est « Immeuble ». Elle renseigne les informations que la liasse fiscale attend d'un immeuble.

| Champ                                                               | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Adresse**                                                      | Un seul libellé, mais trois lignes de saisie, de 38 caractères chacune.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 2. **Commune**                                                      | Saisissez le début de son nom : la zone propose des communes sous la forme « code - nom (département) », par exemple « 109 - Nantes (44) » ; la loupe placée à droite de la zone ouvre un panneau « Sélection d'une commune », dont la liste (Code INSEE, Ville, Département) se filtre par nom ou par code INSEE. **Code postal :** et **Ville :** sont en lecture seule (« Déduit de la commune ») : ils se remplissent d'après la commune choisie ; quand la commune compte plusieurs codes postaux (Nantes, par exemple), le code postal devient une liste « Sélectionnez » où vous choisissez le vôtre. **Pays :** « FRANCE » est proposé à l'ouverture. |
| <p>3. <strong>Nombre de locaux</strong><br><em>Obligatoire</em></p> | De 1 à 999. La valeur 1 est proposée par défaut.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 4. **Dispositif de déduction spécifique**                           | Le sélecteur propose « Aucun » par défaut, puis les dispositifs de déduction des revenus fonciers : « Besson ancien », les variantes « Scellier », « Carrières et gisements minéraux productifs de revenus », les conventionnements ANAH — Borloo ancien, secteur intermédiaire, social ou très social, puis les conventionnements Cosse avec leur taux de déduction.                                                                                                                                                                                                                                                                                         |
| 5. **Dispositif de déduction au titre de l'amortissement**          | Le sélecteur propose « Aucun » par défaut, puis « Périssol », « Robien classique », « Robien classique en zone de revitalisation rurale », « Robien recentré », « Robien recentré en zone de revitalisation rurale », « Borloo neuf » et « Besson neuf ».                                                                                                                                                                                                                                                                                                                                                                                                     |
| 6. **Nature de l'immeuble**                                         | À la saisie mais nécessaire à l'enregistrement. Sept choix : « Immeuble urbain » (valeur par défaut), « Immeuble rural », « Immeuble de rapport », « Appartement », « Maison », « Parking » et « Autre qualification ».                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 7. **Etat de l'immeuble**                                           | Deux choix, « Bâti » (valeur par défaut) et « Non bâti ».                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

### Carte « Montant du bien »

| Champ                                                                 | Ce qu'il faut savoir                                                                                                                                                           |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p>1. <strong>Montant HT du bien</strong><br><em>Obligatoire</em></p> | C'est la valeur du bien loué. Le champ porte encore l'astérisque des champs obligatoires, mais **il ne l'est plus** : vous pouvez enregistrer la fiche sans l'avoir renseigné. |
| 2. **Montant de TVA**                                                 | —                                                                                                                                                                              |
| 3. **Montant TTC du bien**                                            | Calculé automatiquement, non modifiable.                                                                                                                                       |
| 4. **Coût global HT**                                                 | Calculé automatiquement, non modifiable. Il correspond au total des loyers HT augmenté des frais HT.                                                                           |

### Carte « Caractéristiques du contrat de location »

<figure><img src="../../.gitbook/assets/15-cm860-12-caracteristiques-du-contrat-de-location.png" alt="Contrats de location, Rubrique « Caractéristiques du contrat de location »"><figcaption><p>Rubrique « Caractéristiques du contrat de location »</p></figcaption></figure>

C'est la carte qui commande le calcul de l'échéancier.

| Champ                                                                 | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                       |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p>1. <strong>Date de début</strong><br><em>Obligatoire</em></p>      | Un pictogramme de calendrier vous permet de la choisir.                                                                                                                                                                                                                                                                                    |
| <p>2. <strong>Nombre d'échéances</strong><br><em>Obligatoire</em></p> | De 1 à 999. Renseignez-le tôt : plusieurs contrôles de la fiche en dépendent.                                                                                                                                                                                                                                                              |
| 3. **Date de dernière échéance**                                      | Non modifiable. Elle est calculée automatiquement à partir de la date de début, de la périodicité et du nombre d'échéances. Comme son nom l'indique, c'est la date de la **dernière échéance**, et non la date de fin du contrat : pour un contrat démarrant le 01/01 avec douze échéances mensuelles, elle vaut le 01/12 et non le 31/12. |
| 4. **Périodicité**                                                    | Vous avez le choix entre « Mensuelle » (valeur par défaut), « Trimestrielle » et « Annuelle ». La périodicité semestrielle, disponible sur les emprunts, n'est pas proposée pour les contrats de location.                                                                                                                                 |
| 5. **Type d'échéances**                                               | Choisissez entre « A échoir » et « Echues » ; la valeur retenue par défaut est **« A échoir »**.                                                                                                                                                                                                                                           |

### Carte « Loyers »

<figure><img src="../../.gitbook/assets/15-cm860-13-loyers.png" alt="Contrats de location, Rubrique « Loyers »"><figcaption><p>Rubrique « Loyers »</p></figcaption></figure>

| Champ                                                       | Ce qu'il faut savoir                                                                                                                                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p>1. <strong>Loyer HT</strong><br><em>Obligatoire</em></p> | Entrez le montant de chaque échéance.                                                                                                                                    |
| 2. **TVA**                                                  | —                                                                                                                                                                        |
| 3. **Loyer TTC**                                            | Calculé automatiquement, non modifiable.                                                                                                                                 |
| 4. **Activer la déduction des loyers**                      | « Non » par défaut. Répondez « Oui » pour faire apparaître la carte « Déduction des loyers » : elle concerne la part de loyer que la fiscalité n'autorise pas à déduire. |

### Carte « Déduction des loyers »

| Champ                                       | Ce qu'il faut savoir                                                                                                                                                                                                                          |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Plafond applicable**                      | Il ne s'affiche que si vous avez répondu « Oui ». Son infobulle précise que la base d'amortissement fiscal est renseignée par rapport au plafond de déductibilité des amortissements des véhicules de tourisme selon le BOI-BIC-AMT-20-40-50. |
| **Part annuelle des loyers non déductible** | Il ne s'affiche que si vous avez répondu « Oui », et il n'est pas modifiable : le logiciel le calcule.                                                                                                                                        |
| **Le premier loyer est-il différent ?**     | « Non » par défaut. Répondez « Oui » si le contrat prévoit un premier loyer majoré : la carte « Premier loyer » apparaît alors, avec les trois champs décrits plus bas.                                                                       |

### Carte « Premier loyer »

<figure><img src="../../.gitbook/assets/15-cm860-14-premier-loyer.png" alt="Contrats de location, Rubrique « Premier loyer »"><figcaption><p>Rubrique « Premier loyer »</p></figcaption></figure>

Cette carte ne s'affiche que si vous avez répondu « Oui » à la question « Le premier loyer est-il différent ? ».

| Champ                 | Ce qu'il faut savoir                                                                                                                                       |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Premier loyer HT**  | Il est **obligatoire** dès que vous avez répondu « Oui » à la question de la carte « Déduction des loyers » : l'enregistrement est refusé s'il reste vide. |
| **TVA**               | —                                                                                                                                                          |
| **Premier loyer TTC** | Calculé automatiquement, non modifiable.                                                                                                                   |

### Carte « Coûts annexes »

<figure><img src="../../.gitbook/assets/15-cm860-15-couts-annexes.png" alt="Contrats de location, Rubrique « Coûts annexes »"><figcaption><p>Rubrique « Coûts annexes »</p></figcaption></figure>

Aucun champ de cette carte n'est obligatoire.

| Champ                      | Ce qu'il faut savoir                                                                      |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| 1. **Total des frais HT**  | Une infobulle rappelle qu'il s'agit des frais de dossier et de tous types d'autres frais. |
| 2. **TVA sur frais**       | —                                                                                         |
| 3. **Total des frais TTC** | Calculé automatiquement, non modifiable.                                                  |

### Carte « Assurance »

<figure><img src="../../.gitbook/assets/15-cm860-16-assurance.png" alt="Contrats de location, Rubrique « Assurance »"><figcaption><p>Rubrique « Assurance »</p></figcaption></figure>

| Champ                                                                     | Ce qu'il faut savoir                                                                               |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| 1. **Type d'assurance**                                                   | Deux choix seulement, « Sans assurance » (valeur par défaut) et « Montant fixe par échéance ».     |
| <p><strong>Montant fixe par échéance</strong><br><em>Obligatoire</em></p> | Il ne s'affiche, et ne devient obligatoire, que si vous avez retenu « Montant fixe par échéance ». |
| **Montant total**                                                         | Non modifiable, calculé par le logiciel. Il ne s'affiche que dans le même cas.                     |

Si vous basculez sur « Montant fixe par échéance » sans avoir renseigné le nombre d'échéances, le logiciel ouvre une fenêtre d'erreur portant « Le nombre d'échéances doit être renseigné. » : sans ce nombre, il ne peut pas calculer le montant total de l'assurance.

## Section « Comptabilité »

### Carte « Journal et comptes »

<figure><img src="../../.gitbook/assets/15-cm860-18-parametres-comptables.png" alt="Contrats de location, Rubrique « Paramètres comptables »"><figcaption><p>Rubrique « Paramètres comptables »</p></figcaption></figure>

Cette carte réunit le journal et les comptes nécessaires à la comptabilisation des écritures du contrat de location.

| Champ       | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Journal** | <p>Le sélecteur propose les journaux du dossier ; il affiche « Sélectionnez » tant que vous n'avez pas choisi.<br>Viennent ensuite quatre comptes, tous facultatifs : <strong>Compte de charge des loyers</strong>, <strong>Compte d'assurance</strong>, <strong>Compte de frais de dossier</strong> et <strong>Compte de TVA</strong>. Notez la différence avec la fiche d'un crédit-bail, où le compte de charge des loyers est obligatoire. Il n'y a pas ici de compte d'immobilisations, puisqu'un contrat de location ne débouche sur aucune acquisition.<br>Chaque ligne de compte comporte le numéro, l'intitulé du compte en regard — non modifiable, il se remplit dès que le numéro est reconnu — puis deux commandes : le bouton <strong>[+]</strong> qui crée le compte s'il n'existe pas encore, et une loupe qui ouvre la recherche dans le plan comptable. Un numéro qui ne correspond à aucun compte existant est refusé à l'enregistrement, de même qu'un numéro dont la racine ne correspond pas à celle paramétrée pour cet emploi dans le paramétrage des comptes du module ; le message d'erreur vous rappelle alors la racine attendue.</p> |

### Carte « Fournisseur »

Cette carte désigne le loueur.

| Champ                  | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Compte fournisseur** | C'est le compte du loueur. Vous pouvez saisir directement le numéro, ou taper quelques caractères pour laisser le logiciel vous proposer les comptes correspondants. La ligne comporte un bouton **\[+]** qui crée le compte auxiliaire s'il n'existe pas encore, et une loupe qui ouvre la recherche. |
| **Code fournisseur**   | 20 caractères au maximum.                                                                                                                                                                                                                                                                              |
| **Nom fournisseur**    | 40 caractères au maximum. Il reste à votre saisie tant que le compte fournisseur n'est pas renseigné ; dès qu'il l'est, le nom est repris de l'intitulé du compte auxiliaire.                                                                                                                          |

### Carte « Comptabilisation des échéances »

| Champ                                                                             | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Souhaitez-vous déclencher la comptabilisation automatique des loyers ?**        | « Non » par défaut. Si vous répondez « Oui », le logiciel vérifie chaque nuit s'il a des écritures de loyers à comptabiliser pour ce contrat, les génère et les enregistre en comptabilité sans autre intervention de votre part.                                                                                                                                                                                                                             |
| <p><strong>Date de début de comptabilisation</strong><br><em>Obligatoire</em></p> | Elle ne s'affiche, et ne devient obligatoire, que si vous avez répondu « Oui » à la question précédente. Elle doit être comprise dans la période de saisie ou dans les dates de l'exercice. Attention à ce que dit son infobulle : la comptabilisation automatique porte sur les **loyers**, mais la comptabilisation des **frais** du contrat de location reste à demander une fois, à l'aide de la commande « Comptabilisation manuelle » décrite plus bas. |

## Section « Documents et notes »

### Carte « Documents »

<figure><img src="../../.gitbook/assets/15-cm860-17-documents.png" alt="Contrats de location, Rubrique « Documents »"><figcaption><p>Rubrique « Documents »</p></figcaption></figure>

Vous pouvez joindre des documents à la fiche du contrat de location : le contrat, l'échéancier remis par le loueur, la facture du bien. Tant qu'aucun document n'est lié, la carte affiche « Aucun document lié ». Le tableau présente quatre colonnes — **Description**, **Nom du fichier**, **Date** et **Créé par** — et chaque ligne porte une commande « Supprimer ce document ».

Un seul bouton, **\[Lier un document]**, sert à joindre un document, quelle que soit son origine (votre poste, la GED ou l'OCR). Il ouvre la fenêtre « Lier un document », que vous validez par le bouton **\[Lier le document]** et que vous fermez par le bouton **\[Annuler]**. Pour un document de la GED, la fenêtre « Sélection d'un document » affiche l'arborescence : cliquez sur une ligne pour la sélectionner, puis bouton **\[Sélectionner]**.

### Carte « Commentaires »

<figure><img src="../../.gitbook/assets/15-cm860-19-commentaires.png" alt="Contrats de location, Rubrique « Commentaires »"><figcaption><p>Rubrique « Commentaires »</p></figcaption></figure>

C'est une zone de saisie libre, facultative, de 1 024 caractères au maximum, modifiable à tout moment.

## Le pied de la fiche

Le pied de la fiche porte le message « Aucune modification en attente » (il signale les modifications non enregistrées dès que vous touchez à la fiche), le bouton \[Retour], le bouton \[Enregistrer] et un menu ⋮ (« Autres actions »). Ce menu propose les commandes « Tableau des échéances », « Comptabilisation manuelle » et « Imprimer l'échéancier ».

## Bouton \[Enregistrer]

<figure><img src="../../.gitbook/assets/15-cm860-20-bouton-enregistrer-enregistrer.png" alt="Contrats de location, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>

Il enregistre la fiche. Selon les droits qui vous sont accordés, il peut ne pas vous être proposé.

## Commande « Tableau des échéances »

<figure><img src="../../.gitbook/assets/15-cm860-20-bouton-enregistrer-tableau-des-echeances.png" alt="Contrats de location, Bouton [Tableau des échéances]"><figcaption><p>Bouton [Tableau des échéances]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/15-cm860-21-bouton-tableau-des-echeances.png" alt="Contrats de location, Bouton [Tableau des échéances]"><figcaption><p>Bouton [Tableau des échéances]</p></figcaption></figure>

Cette commande du menu ⋮ n'est proposée que sur une fiche déjà enregistrée, et selon les droits qui vous sont accordés. Elle enregistre au passage les valeurs en cours de la fiche, si elles sont valides et si votre profil vous autorise la modification, puis ouvre l'échéancier des loyers calculé à partir de ses caractéristiques, sous la forme d'un tableau d'une ligne par échéance : **N° échéance**, **Date échéance**, **Loyer HT**, **Montant TVA**, **Assurance**, **Loyer TTC**, **Cumul échéances** et **Échéances restantes**. Une ligne de totaux ferme le tableau. Si aucune échéance ne peut être calculée, le tableau affiche « Aucune échéance à afficher. »

Cet échéancier est en consultation seule : comme celui d'un crédit-bail, et contrairement à celui d'un emprunt, il ne peut pas être personnalisé ligne à ligne. Deux boutons seulement y figurent, bouton **\[Imprimer l'échéancier]** et bouton **\[Retour]**.

## Commande « Comptabilisation manuelle »

<figure><img src="../../.gitbook/assets/15-cm860-20-bouton-enregistrer-comptabilisation-manuelle.png" alt="Contrats de location, Bouton [Comptabilisation manuelle]"><figcaption><p>Bouton [Comptabilisation manuelle]</p></figcaption></figure>

Cette commande du menu ⋮ n'est proposée que sur une fiche déjà enregistrée, et selon les droits qui vous sont accordés. Elle ouvre une fenêtre qui vous rappelle d'abord ceci : la comptabilisation manuelle génère des écritures sur la base de ce qui figure dans la fiche, et si les écritures ont déjà été générées — manuellement ou automatiquement — de nouvelles écritures seront générées, à vous de faire les ajustements nécessaires en comptabilité. Autrement dit, le logiciel ne détecte pas les doublons à votre place.

**Comptabilisation des frais** : répondez « Oui » pour comptabiliser en même temps les frais de dossier du contrat de location. C'est une opération à ne faire qu'une seule fois, à la mise en place du contrat.

**Date de début** et **Date de fin :** obligatoires. Elles délimitent la période dont vous souhaitez comptabiliser les loyers, et doivent toutes deux être comprises dans la période de saisie.

bouton **\[Valider]** : il lance la comptabilisation. Le logiciel vous indique ensuite le nombre de lignes d'écriture générées, ou vous répond qu'aucune ligne n'a été générée. S'il ne peut pas comptabiliser, il vous donne la liste des raisons — le plus souvent un compte ou une information manquante dans la section « Comptabilité ».

bouton **\[Annuler]** : il ferme la fenêtre sans rien comptabiliser.

## Commande « Imprimer l'échéancier »

<figure><img src="../../.gitbook/assets/15-cm860-20-bouton-enregistrer-imprimer-l-echeancier.png" alt="Contrats de location, Bouton [Imprimer l&#x27;échéancier]"><figcaption><p>Bouton [Imprimer l'échéancier]</p></figcaption></figure>

Cette commande du menu ⋮ peut, selon les droits qui vous sont accordés, ne pas vous être proposée. Elle est également disponible en création, avant tout enregistrement. Elle ouvre une fenêtre d'édition où vous choisissez :

| Champ                           | Ce qu'il faut savoir                                |
| ------------------------------- | --------------------------------------------------- |
| **Avec des sous-totaux par an** | Répondez « Oui » pour obtenir un sous-total annuel. |
| **Format**                      | HTML, PDF ou Excel.                                 |

**Orientation** et **Largeur :** ces deux choix n'apparaissent que pour le format PDF. L'infobulle de la largeur précise qu'elle ajuste la taille si la largeur des colonnes dépasse la largeur de la page.

bouton **\[Edition]** génère le document ; bouton **\[Annuler]** ferme la fenêtre.

## Bouton \[Retour]

Il revient à la liste des contrats de location sans rien enregistrer.
