# Banques

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Banques**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran tient les banques du dossier, dont les coordonnées figurent sur vos pièces commerciales et vos remises de chèques.

* Pour créer une banque : bouton \[Créer une banque], renseignez ses coordonnées, puis bouton \[Enregistrer].
{% endhint %}

Le fichier des banques est utilisé par plusieurs modules Ingeneo Compta. Pour ce qui concerne la facturation, il permet de faire figurer les coordonnées bancaires de votre société sur les pièces commerciales ainsi que sur les remises de chèques.

<figure><img src="../../.gitbook/assets/25-cm1074.jpg" alt="Écran Banques"><figcaption><p>Écran « Banques » de la nouvelle interface</p></figcaption></figure>

Cet écran s'ouvre par le panneau « Paramètres » : rubrique « Données », groupe « Dossier et comptabilité », entrée « Banques ». Un bandeau bleu en haut de l'écran rappelle que chaque banque du dossier porte ses coordonnées bancaires, ainsi que le compte comptable et le journal sur lesquels ses opérations sont enregistrées.

## La liste des banques

La liste présente cinq colonnes, toutes triables : **Libellé**, **Domiciliation**, **BIC**, **RIB** et **IBAN**. Le compteur du pied de liste porte sur l'ensemble des banques du dossier : aucun filtre ne le restreint au chargement de l'écran. Une banque peut figurer dans la liste sans coordonnées complètes : la domiciliation et le BIC ne sont pas obligatoires.

Il n'y a pas de case à cocher : un clic sur une ligne la sélectionne, un second clic la désélectionne. Tant qu'une ligne est sélectionnée, une barre de sélection « 1 banque sélectionnée » avec le bouton \[Supprimer] et une croix « × » qui annule la sélection (la touche Échap aussi) apparaît au-dessus du pied de l'écran, sans retirer le bouton de création. Au survol d'une ligne, le pictogramme « Autres actions » (trois points verticaux) apparaît à droite de la ligne : il ouvre deux entrées, « Modifier », qui ouvre la fiche de la banque, et « Supprimer », qui la supprime.

Au-dessus de la liste, la barre « Rechercher une banque… » et les boutons \[Filtres], \[Vue] et \[Exporter] permettent de chercher une banque, de filtrer la liste, de personnaliser les colonnes et de l'imprimer ou de l'exporter : \[Exporter] ouvre le menu d'édition de la liste (aperçu, impression, export Excel ou PDF, envoi par e-mail). Sous la liste, le lien « Sélectionner la page » sélectionne toutes les lignes affichées et le lien « Tout sélectionner (10) » étend la sélection à toutes les pages (le nombre entre parenthèses est celui des banques de la liste).

Le bouton \[Vue] ouvre un menu en deux parties : « Mes vues » (« Enregistrer la vue actuelle ») et « Colonnes affichées », où vous cochez les colonnes à afficher (« 5 colonnes affichées sur 20 » par défaut), avec le bouton **\[Rétablir les colonnes d'origine]** et le bouton **\[Appliquer]**. Seules les cinq colonnes ci-dessus sont visibles par défaut, mais la liste peut également présenter quinze colonnes masquées par défaut, dans cet ordre : **Compte banque**, **Journal**, **Import des relevés bancaires**, **Compte d'attente**, **Référence par défaut des écritures**, **Import des remises en banque**, **Compte de remise en banque**, **Journal de remise en banque**, **Type de compte**, **Date de création**, **Créée par**, **Date de modification**, **Modifiée par**, **Découvert autorisé** et **Carte bancaire**. Le bouton \[Filtres] ouvre un menu « Filtrer » : « + Ajouter un critère sur… » propose ces vingt mêmes colonnes, dans le même ordre ; vous pouvez donc rechercher une banque sur une information qui n'est pas affichée dans la liste. Ses boutons sont le bouton **\[Filtrer]**, qui lance la recherche, et le bouton **\[Vider les filtres]**. Les boutons \[Mémoriser les paramètres] et \[Charger les paramètres] ne sont plus proposés.

bouton **\[Créer une banque]**

Placé en bas à droite de l'écran, hors de la liste, il ouvre une fiche vierge pour créer une banque.

bouton **\[Supprimer]**

Il se trouve dans la barre de sélection, qui apparaît au-dessus du pied de l'écran tant qu'une ligne est sélectionnée, et supprime les banques sélectionnées dans la liste.

## La fiche d'une banque

<figure><img src="../../.gitbook/assets/25-cm1074-15-bouton-enregistrer.png" alt="Banques, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>

La fiche est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md) : une liste à gauche, une seule section affichée à la fois. Elle en comporte six, présentées dans cet ordre : « Informations générales », « Coordonnées bancaires », « Comptabilité », « Import des relevés », « Remises en banque » et « Historique ». La fiche se termine par le bouton **\[Enregistrer]**, en bas à droite ; le bouton \[Retour] n'y est plus affiché : le chevron « Retour », à gauche de la barre d'onglets du panneau, revient à la liste sans enregistrer les modifications en cours.

## Section « Informations générales »

<figure><img src="../../.gitbook/assets/25-cm1074-12-informations-generales.png" alt="Banques, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/25-cm1074-16-informations-generales.png" alt="Banques, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

| Champ                                   | Ce qu'il faut savoir                                                                                                              |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Libellé**                          | 50 caractères au maximum. Il permet de différencier les banques entre elles dans les sélecteurs et dans la liste.                 |
| 2. **Domiciliation**                    | Facultative, 24 caractères au maximum.                                                                                            |
| 3. **Type de compte**                   | Choisissez dans la liste la nature du compte (compte chèque, compte de dépôt, compte épargne, emprunt, etc.).                     |
| 4. **Numéro de carte bancaire associé** | 16 caractères au maximum. Le pictogramme d'information rappelle que ce numéro est notamment utile en cas d'import de fichier OFX. |

## Section « Coordonnées bancaires »

| Champ       | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **RIB**  | Il se saisit en quatre zones successives : code banque, code guichet, numéro de compte et clé.                                                                                                                                                                                                       |
| 2. **IBAN** | Il se saisit en neuf zones successives. Une aide, sous le libellé de l'IBAN, rappelle que l'IBAN est indispensable à la transmission de la banque et de ses relevés au portail de services : sans IBAN valide, ils n'y sont pas envoyés, et le RIB seul ne suffit pas, l'IBAN n'en étant pas déduit. |
| 3. **BIC**  | 11 caractères au maximum.                                                                                                                                                                                                                                                                            |

**Collage et dépôt du RIB**

Vous pouvez coller un RIB ou un IBAN complet, avec ou sans espaces, dans l'une des zones : le logiciel répartit les caractères sur les zones. Un IBAN collé, même dans une zone du RIB, remplit les zones de l'IBAN ; un RIB complet (23 caractères) remplit les quatre zones du RIB.

Sous le BIC, la zone « Déposez votre RIB pour compléter automatiquement les coordonnées bancaires » (« PDF, JPG ou PNG · glissez le fichier ici ou utilisez le bouton ») permet de faire lire votre RIB par le logiciel. Déposez le fichier dans la zone, ou utilisez le bouton \[Importer le RIB] : après « Lecture du RIB en cours… », le logiciel renseigne le RIB, l'IBAN et le BIC.

* Si les coordonnées lues diffèrent de celles de la fiche, le logiciel affiche « Les coordonnées lues diffèrent de celles de la fiche », avec, pour chaque champ, la valeur actuelle et la valeur lue sur le RIB. Choisissez le bouton \[Remplacer par les valeurs lues] ou le bouton \[Conserver les valeurs actuelles].
* Le document est enregistré avec la fiche. Il reste affiché avec les commandes \[Voir les zones lues] (fenêtre « Zones lues sur le RIB »), \[Télécharger] et « Importer un autre RIB », ainsi qu'un pictogramme pour retirer le document. Une banque porte un seul document RIB, supprimé avec la banque.
* La zone de dépôt n'apparaît que si la lecture du RIB est activée sur votre installation. Dans le cas contraire, seul un RIB déjà enregistré s'affiche.

## Section « Comptabilité »

| Champ                     | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Journal**            | <p>La liste ne propose que les journaux de banque du dossier.<br><strong>N° de compte banque :ce champ ne se saisit pas</strong>, ni à la création ni en modification : il s'affiche désactivé dans les deux cas. C'est le logiciel qui le renseigne d'après le <strong>Journal</strong> que vous choisissez — dès que vous sélectionnez un journal, le compte de banque associé à ce journal apparaît. Pour changer ce numéro, c'est donc le journal qu'il faut changer, ou le compte rattaché à ce journal.</p> |
| 2. **Découvert autorisé** | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

## Section « Historique »

En modification, cette section affiche la date de création et l'auteur de la création de la fiche (**Date de création**, **Créée par**), non modifiables. Ces informations n'existent pas en création.

## Section « Import des relevés »

<figure><img src="../../.gitbook/assets/25-cm1074-13-parametrage-pour-l-import-des-releves-bancaires.png" alt="Banques, Rubrique « Paramétrage pour l&#x27;import des relevés bancaires »"><figcaption><p>Rubrique « Paramétrage pour l'import des relevés bancaires »</p></figcaption></figure>

La section ne présente d'abord qu'une question : **Souhaitez-vous paramétrer les informations nécessaires à la récupération des relevés bancaires ? :**, que commande un interrupteur.

## Section « Remises en banque »

<figure><img src="../../.gitbook/assets/25-cm1074-14-parametrage-pour-la-comptabilisation-des-remises-e.png" alt="Banques, Rubrique « Paramétrage pour la comptabilisation des remises en banque »"><figcaption><p>Rubrique « Paramétrage pour la comptabilisation des remises en banque »</p></figcaption></figure>

La section ne présente d'abord qu'une question : **Souhaitez-vous enregistrer les remises en banque dans un compte et un journal spécifiques ? :**, que commande un interrupteur.
