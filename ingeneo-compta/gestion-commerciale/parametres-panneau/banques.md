# Banques

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Banques**
{% endhint %}

{% hint style="success" %}
**En bref** — Ce fichier, commun à plusieurs modules, tient les banques de votre société. En gestion commerciale, il fait figurer vos coordonnées bancaires sur les pièces et les remises de chèques.

* Pour créer une banque : bouton \[Créer une banque], renseignez la fiche, puis bouton \[Enregistrer].
{% endhint %}

Le fichier « Banques » est utilisé dans plusieurs modules Ingeneo Compta (Comptabilité, Caisse, Gestion commerciale, etc.) et a plusieurs utilités (gestion des remises en banque, des virements SEPA, de la récupération automatique des écritures, etc.). Il est donc commun à tous les modules qui l'utilisent.

<figure><img src="../../.gitbook/assets/18-cm1074.jpg" alt="Écran Banques"><figcaption><p>Écran « Banques » de la nouvelle interface</p></figcaption></figure>

Pour ce qui concerne la facturation, il permet de faire figurer les coordonnées bancaires de votre société sur les pièces commerciales ainsi que sur les remises de chèques.

Les banques peuvent être créées manuellement dans ce fichier ou automatiquement lors du paramétrage des comptes dont vous souhaitez récupérer les écritures. Si la banque a été créée automatiquement, plusieurs de ses informations seront déjà renseignées.

Cet écran s'ouvre par le panneau « Paramètres » : rubrique « Données », groupe « Dossier et comptabilité », entrée « Banques ». Un bandeau bleu en haut de l'écran rappelle que chaque banque du dossier porte ses coordonnées bancaires, ainsi que le compte comptable et le journal sur lesquels ses opérations sont enregistrées.

L'écran présente la liste des banques du dossier, une ligne par banque, avec cinq colonnes : **Libellé**, **Domiciliation**, **BIC**, **RIB** et **IBAN**. Les cinq colonnes sont triables ; d'autres colonnes peuvent être ajoutées ou retirées à l'aide du bouton \[Vue].

Au-dessus de la liste, la barre « Rechercher une banque… » et les boutons \[Filtres], \[Vue] et \[Exporter] permettent de chercher une banque, de filtrer la liste, de personnaliser les colonnes et de l'imprimer ou de l'exporter.

Il n'y a pas de case à cocher : un clic sur une ligne la sélectionne, un second clic la désélectionne. Sous la liste, le lien « Sélectionner la page » sélectionne toutes les lignes affichées et le lien « Tout sélectionner (10) » étend la sélection à toutes les pages (le nombre entre parenthèses est celui des banques de la liste). Tant qu'une ligne est sélectionnée, un bandeau « 1 banque sélectionnée » avec le bouton \[Supprimer] et une croix « × » apparaît au-dessus du pied de l'écran ; le bouton de création reste affiché. La croix, comme la touche Échap, annule la sélection.

Au survol d'une ligne, le pictogramme « Autres actions » (trois points verticaux) apparaît à droite de la ligne. Il ouvre deux entrées : « Modifier », qui ouvre la fiche de la banque, et « Supprimer », qui la supprime.

Le relevé d'identité bancaire et l'IBAN figurent en clair dans cette liste comme dans la fiche : soyez attentif aux impressions et aux exports que vous en faites.

bouton **\[Créer une banque]**

Il est en bas à droite de l'écran, hors de la liste, et ouvre une fiche vierge pour créer une banque manuellement.

bouton **\[Supprimer]**

Il se trouve dans le bandeau de sélection et supprime les banques sélectionnées dans la liste.

La fiche d'une banque est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md), présentées ci-dessous dans leur ordre d'affichage : « Informations générales », « Coordonnées bancaires », « Comptabilité », « Import des relevés », « Remises en banque » et « Historique ». Les sections « Import des relevés » et « Remises en banque » ne présentent au départ qu'une question assortie d'un interrupteur, et ne déplient leurs champs que si vous activez cet interrupteur.

## Section « Informations générales »

<figure><img src="../../.gitbook/assets/18-cm1074-12-informations-generales.png" alt="Banques, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/18-cm1074-16-informations-generales.png" alt="Banques, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

| Champ                                   | Ce qu'il faut savoir                                                                                                                                                                                                                                                                      |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Libellé**                          | Champ obligatoire. Il permet de différencier les différentes banques entre elles, il doit donc être unique.                                                                                                                                                                               |
| 2. **Domiciliation**                    | —                                                                                                                                                                                                                                                                                         |
| 3. **Type de compte**                   | Le sélecteur propose une nature de compte : compte chèque, compte de dépôt, compte épargne, compte joint, compte titres, carte bancaire, emprunt, ainsi que différents produits d'épargne salariale et d'assurance.                                                                       |
| 4. **Numéro de carte bancaire associé** | Le pictogramme « Information » placé à côté du champ précise que ce numéro est notamment utile en cas d'import de fichier OFX — un relevé de carte bancaire n'étant pas identifié par un numéro de compte, c'est ce numéro de carte qui permet de rattacher les lignes à la bonne banque. |

## Section « Coordonnées bancaires »

Cette section, dont le résumé est « RIB, IBAN, BIC », réunit les coordonnées de la banque.

| Champ       | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. **RIB**  | Il se saisit en quatre zones accolées : code banque, code guichet, numéro de compte et clé.                                                                                                                                                                                                                                                                              |
| 2. **IBAN** | Il se saisit en plusieurs zones accolées, à la suite du code pays. Un pictogramme d'information, à droite des cases de l'IBAN, rappelle par son infobulle que l'IBAN est indispensable à la transmission de la banque et de ses relevés au portail de services : sans IBAN valide, ils n'y sont pas envoyés, et le RIB seul ne suffit pas, l'IBAN n'en étant pas déduit. |
| 3. **BIC**  | —                                                                                                                                                                                                                                                                                                                                                                        |

**Collage et dépôt du RIB**

Vous pouvez coller un RIB ou un IBAN complet, avec ou sans espaces, dans l'une des zones : le logiciel répartit les caractères sur les zones. Un IBAN collé, même dans une zone du RIB, remplit les zones de l'IBAN ; un RIB complet (23 caractères) remplit les quatre zones du RIB.

Sous le BIC, la zone « Déposez votre RIB pour compléter automatiquement les coordonnées bancaires » (« PDF, JPG ou PNG · glissez le fichier ici ou utilisez le bouton ») permet de faire lire votre RIB par le logiciel. Déposez le fichier dans la zone, ou utilisez le bouton \[Importer le RIB] : après « Lecture du RIB en cours… », le logiciel renseigne le RIB, l'IBAN et le BIC.

* Si les coordonnées lues diffèrent de celles de la fiche, le logiciel affiche « Les coordonnées lues diffèrent de celles de la fiche », avec, pour chaque champ, la valeur actuelle et la valeur lue sur le RIB. Choisissez le bouton \[Remplacer par les valeurs lues] ou le bouton \[Conserver les valeurs actuelles].
* Le document est enregistré avec la fiche. Il reste affiché avec les commandes \[Voir les zones lues] (fenêtre « Zones lues sur le RIB »), \[Télécharger] et « Importer un autre RIB », ainsi qu'un pictogramme pour retirer le document. Une banque porte un seul document RIB, supprimé avec la banque.
* La zone de dépôt n'apparaît que si la lecture du RIB est activée sur votre installation. Dans le cas contraire, seul un RIB déjà enregistré s'affiche.

## Section « Comptabilité »

Cette section, dont le résumé est « Journal, compte, découvert autorisé », rattache la banque à la comptabilité.

| Champ                      | Ce qu'il faut savoir                                                                                                                                                                               |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Journal**             | Le sélecteur ne propose que les journaux **de type banque** du dossier, sous la forme « Code - Libellé ». C'est le journal dans lequel seront enregistrées les écritures relatives à cette banque. |
| 2. **N° de compte banque** | Cette zone n'est pas saisissable. Il s'agit du numéro de compte banque associé au journal, que le logiciel reprend depuis le fichier « Journaux ».                                                 |
| 3. **Découvert autorisé**  | Ce montant peut être utilisé dans les indicateurs ou dans les alertes du module Vision.                                                                                                            |

## Section « Import des relevés »

Le résumé de cette section est « Récupération automatique, compte d'attente ».

<figure><img src="../../.gitbook/assets/18-cm1074-13-parametrage-pour-l-import-des-releves-bancaires.png" alt="Banques, Rubrique « Paramétrage pour l&#x27;import des relevés bancaires »"><figcaption><p>Rubrique « Paramétrage pour l'import des relevés bancaires »</p></figcaption></figure>

Cette section ne présente au départ qu'une question : **Souhaitez-vous paramétrer les informations nécessaires à la récupération des relevés bancaires ?**

Si ce compte banque est utilisé pour la récupération automatique des relevés bancaires, vous devez impérativement activer l'interrupteur de cette question. Le logiciel affiche alors quatre informations supplémentaires.

| Champ                                  | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date de début de récupération**      | Cette zone n'est pas saisissable. Son pictogramme « Information » précise qu'il s'agit de la date que vous avez indiquée lors du premier import pour cette banque.                                                                                                                                                                                                                                                                                                           |
| **Date de dernière récupération**      | Cette zone n'est pas saisissable. Son pictogramme « Information » précise qu'il s'agit de la date de la dernière récupération d'écriture automatique, ou de la date de la dernière demande d'import manuel.                                                                                                                                                                                                                                                                  |
| **Compte d'attente**                   | Dès que vous avez activé l'interrupteur. Entrez le numéro de compte qui sera affecté à toutes les lignes de contrepartie des lignes d'écritures de banque pour lesquelles aucune règle de traduction n'a été prévue. Ainsi les écritures seront bien générées et vous devrez les reclasser dans le logiciel de comptabilité. Vous pouvez saisir directement le numéro, le rechercher à l'aide du pictogramme « Loupe », ou créer le compte à l'aide du pictogramme « Plus ». |
| **Référence par défaut des écritures** | Entrez la référence par défaut qui sera affectée à toutes les écritures ventilées dans le compte d'attente.                                                                                                                                                                                                                                                                                                                                                                  |

## Section « Remises en banque »

<figure><img src="../../.gitbook/assets/18-cm1074-14-parametrage-pour-la-comptabilisation-des-remises-e.png" alt="Banques, Rubrique « Paramétrage pour la comptabilisation des remises en banque »"><figcaption><p>Rubrique « Paramétrage pour la comptabilisation des remises en banque »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/18-cm1074-15-bouton-enregistrer.png" alt="Banques, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>

Le résumé de cette section est « Comptabilisation des remises ». Elle ne présente au départ qu'une question : **Souhaitez-vous enregistrer les remises en banque dans un compte et un journal spécifiques ?**

Son pictogramme « Information » vous l'explique ainsi : si vous répondez « Non », les remises en banque saisies dans la saisie de caisse et les paiements SEPA seront enregistrées dans le compte et le journal de la banque ; si vous répondez « Oui », il vous faut paramétrer le compte comptable et le journal dans lesquels ces opérations seront comptabilisées. Le logiciel affiche alors deux champs, tous deux obligatoires.

| Champ            | Ce qu'il faut savoir                                                                                                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **N° de compte** | Vous pouvez saisir directement le numéro, le rechercher à l'aide du pictogramme « Loupe », ou créer le compte à l'aide du pictogramme « Plus ».                                           |
| **Journal**      | Le sélecteur propose ici un choix plus large que celui de la section « Comptabilité » : les journaux **de type banque, caisse et opérations diverses**, sous la forme « Code - Libellé ». |

A quoi sert ce paramétrage ? Les remises en banque sont enregistrées par défaut dans le compte banque associé au journal. Mais si vous récupérez aussi vos relevés bancaires automatiquement, vous allez récupérer une nouvelle fois les écritures de remise en banque.

Pour éviter cette double comptabilisation, vous avez la possibilité de paramétrer un autre compte (compte de transit) et un autre journal d'intégration des écritures de remise en banque.

Ainsi, quand vous validerez une remise en banque, les comptes clients seront crédités et le compte de transit sera débité du total. Quand vous récupérerez l'écriture de remise en banque depuis le relevé, la contrepartie de votre banque devra être enregistrée dans le compte de transit.

## Section « Historique »

Cette section, dont le résumé est « Création et dernière modification », affiche en lecture seule la **Date de création** de la fiche et le nom de la personne qui l'a créée (**Créée par**). La **Date de modification** et le nom de la personne qui a modifié la fiche (**Modifiée par**) s'y ajoutent une fois que la banque a été modifiée.

bouton **\[Enregistrer]**

Enregistre la fiche de la banque et vous ramène à la liste.

**Retour à la liste**

Le bouton \[Retour] est masqué dans la fiche : le chevron « Retour », à gauche de la barre d'onglets du panneau, revient à la liste sans enregistrer les modifications en cours.
