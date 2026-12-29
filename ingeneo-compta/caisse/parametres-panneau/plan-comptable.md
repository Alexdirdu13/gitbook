# Plan comptable

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Plan comptable**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran administre les comptes généraux du plan comptable : création, modification, chargement d'un modèle, import, export et suppression des comptes non mouvementés.

* Pour créer un compte : bouton \[Créer un compte], renseignez « Numéro » et « Intitulé », puis bouton \[Enregistrer].
* Pour partir d'un plan type : bouton \[Charger un modèle] ; vos comptes existants sont conservés.
* Pour modifier plusieurs comptes d'un coup : bouton \[Modifications en série], ou « Modification groupée » sur les comptes sélectionnés.
{% endhint %}

Cette option permet d'administrer les comptes généraux du plan comptable.

<figure><img src="../../.gitbook/assets/31-cm413.png" alt="Écran Plan comptable"><figcaption><p>Écran « Plan comptable » de la nouvelle interface</p></figcaption></figure>

{% hint style="info" %}
Notez que vous avez la possibilité de charger un modèle de plan comptable parmi les modèles fournis par Ingeneo Compta ou ceux éventuellement créés par vous-même dans le module « Administration », menu « Divers », sous-menu « Modèles de plans comptables ». Si vous avez déjà créé des comptes, ils seront conservés lors du chargement du modèle.
{% endhint %}

La suppression d'un compte n'est possible qu'à la condition qu'aucune écriture n'ait été passée sur l'exercice pour le compte concerné.

## Zone de filtres

Trois critères sont proposés au-dessus de la liste :

| Champ            | Ce qu'il faut savoir                                                                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **N° de compte** | Saisissez tout ou partie d'un numéro. Le logiciel retient tous les comptes qui contiennent la suite de caractères indiquée : « 411 » ramène donc aussi le compte 641100000. |
| **Cycle**        | Si vous avez défini des cycles de révision, cette liste vous permet de ne retenir que les comptes rattachés à l'un d'eux. Le choix « Tous » n'écarte aucun compte.          |

Deux groupes de boutons, placés au-dessus de la liste et munis chacun d'un compteur, complètent ces critères. Ils remplacent le menu « Filtres spéciaux ». Le groupe « Comptes » restreint la liste selon l'activité des comptes : « Tous », « Mouvementés » ou « Non mouvementés ». Le groupe « Utilisation » la restreint selon l'état du compte : « Tous », « Utilisables » ou « En réserve ».

La liste présente aussi une barre de recherche, bouton **\[Filtres]**, bouton **\[Vue]**. Leur fonctionnement, commun à toutes les listes, est décrit dans la page commune « Les listes ».

## Liste des comptes

Les colonnes de cette liste vous appartiennent : le choix des colonnes affichées se fait par le bouton **\[Vue]**. Vous pouvez notamment afficher le « Numéro » et l'« Intitulé » du compte, son « Cycle de révision », son « Type », sa « Nature de compte », son « Sens par défaut », son caractère « Lettrable », son « Contrôle de cycle », les indicateurs « Analytique », « Période d'effet », « Code devise » et « Saisie en devise », ainsi que les soldes « Solde n-1 », « Solde n-2 » et l'« Ecart n-1 vs n-2 ». La plupart des colonnes sont triables par un clic sur leur en-tête.

Sur chaque ligne, vous disposez de trois commandes : « Modifier », « Supprimer » et « Dupliquer ». En bas de la liste, le pagineur vous permet de vous déplacer de page en page, d'aller directement à la première ou à la dernière, ou de saisir un numéro de page ; le nombre total de pages est affiché à sa droite.

## Section « Informations générales »

La fiche d'un compte est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md). La liste de gauche propose, dans l'ordre : « Informations générales », « Propriétés », « Accélérateur de saisie », « TVA », « Options du compte » et « Soldes ». Une ligne d'en-tête rappelle le numéro et l'intitulé du compte, ainsi que « créé le … par … ».

<figure><img src="../../.gitbook/assets/31-cm413-12-informations-generales.png" alt="Plan comptable, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/31-cm413-13-informations-generales.png" alt="Plan comptable, Rubrique « Informations générales »"><figcaption><p>Rubrique « Informations générales »</p></figcaption></figure>

| Champ                             | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                             |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Numéro**                     | Le numéro de compte doit être unique et n'est plus modifiable après création du compte. En création, une loupe vous permet de le rechercher dans le référentiel comptable, et un pictogramme d'information rappelle la règle de composition : « Les caractères autorisés sont les lettres majuscules et les chiffres. Le numéro doit commencer par 3 chiffres. » |
| 2. **Type de compte**             | Un compte peut être collectif ou standard. Ce choix n'est plus modifiable après création : la liste apparaît alors grisée.                                                                                                                                                                                                                                       |
| 3. **Intitulé**                   | Ce champ pourra être automatiquement repris dans les libellés d'écritures et est modifiable à tout moment.                                                                                                                                                                                                                                                       |
| 4. **Intitulé 2**                 | Il vous permet de compléter la désignation du compte.                                                                                                                                                                                                                                                                                                            |
| 5. **Nature**                     | La nature du compte est déterminée par le logiciel et n'est pas saisissable.                                                                                                                                                                                                                                                                                     |
| 6. **Description du référentiel** | Ce champ n'existe qu'en création. Il n'est pas saisissable et vous restitue la description du compte dans le référentiel comptable.                                                                                                                                                                                                                              |
| 7. **Observations**               | <p>Ce champ libre vous permet de noter ce que vous voulez sur le compte.<br>Enfin, l'en-tête de la fiche vous rappelle qui a créé le compte, avec la date de création. Cette information n'est pas saisissable.</p>                                                                                                                                              |
| **Compte collectif**              | Un compte collectif regroupe des comptes auxiliaires qui lui sont rattachés et doivent obligatoirement être renseignés lors de la saisie.                                                                                                                                                                                                                        |
| **Compte standard**               | Un compte standard admet la saisie sans compte auxiliaire.                                                                                                                                                                                                                                                                                                       |

## Section « TVA »

<figure><img src="../../.gitbook/assets/31-cm413-14-tva.png" alt="Plan comptable, Rubrique « TVA »"><figcaption><p>Rubrique « TVA »</p></figcaption></figure>

Cette section ne concerne que les comptes standards : elle n'est pas présentée pour un compte collectif.

| Champ                  | Ce qu'il faut savoir                                                                                                                                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. **Régime de TVA**   | Il vous est rappelé, sans être saisissable ici. Un pictogramme d'information vous indique où le modifier : « Si vous souhaitez modifier le régime de TVA, veuillez vous rendre dans le menu "Paramètres", sous-option "Paramètres généraux", rubrique "Régime de TVA". » |
| 2. **Soumis à la TVA** | Ce critère permet de définir si le compte est relatif à des opérations soumises à TVA. Si vous répondez « Oui », quatre champs supplémentaires apparaissent.                                                                                                             |
| **Code TVA**           | Choisissez-le parmi les codes que vous avez paramétrés dans le panneau « Paramètres », rubrique « Données », « Dossier et comptabilité », « Codes TVA ».                                                                                                                 |
| **Taux de TVA**        | Le logiciel le reprend du code que vous avez choisi ; il n'est pas saisissable.                                                                                                                                                                                          |
| **N° de compte**       | Choisissez parmi les comptes de TVA celui qui devra être repris dans l'écriture.                                                                                                                                                                                         |
| **Intitulé**           | L'intitulé du compte de TVA que vous venez de choisir. Il n'est pas saisissable.                                                                                                                                                                                         |

## Section « Propriétés »

Elle règle le comportement du compte en saisie et en restitution. Sous l'intertitre « Sens et comportement en saisie » : **Sens par défaut** (Débit ou Crédit), **Lettrable**, **Saisie d'une période d'effet** et **Compte utilisable** (si vous indiquez « Non », plus aucune écriture ne peut être enregistrée avec ce numéro de compte). Sous l'intertitre « Restitution et échanges » : **Détail en réouverture**, **Centraliser dans le grand-livre** et **Envoi systématique en demande info client**.

## Section « Accélérateur de saisie »

Cette section ne comporte qu'un champ, **Trame**. Une trame est un modèle d'écriture : ses lignes sont créées dès que ce compte est saisi sur la première ligne d'une écriture, si les accélérateurs de saisie sont activés. Une même trame peut servir à plusieurs comptes. La contrepartie et le code TVA de l'écriture générée se règlent dans les lignes de la trame, pas sur la fiche du compte.

| Élément                                    | Ce qu'il faut savoir                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trame**                                  | La liste propose « Aucune » et les trames existantes. La zone « Rechercher une trame » permet d'en retrouver une ; si rien ne correspond, le logiciel affiche « Aucune trame ne correspond. »                         |
| Pictogramme « Crayon » (Modifier la trame) | Il ouvre la trame choisie pour la modifier ; il reste grisé tant qu'aucune trame n'est choisie. Le changement vaut pour tous les comptes qui utilisent cette trame ; les écritures déjà enregistrées ne changent pas. |
| Pictogramme « + » (Créer une trame)        | Il ouvre le panneau « Enregistrer comme trame », intitulé « Nouvelle trame ». La trame est choisie sur la fiche et liée au compte à l'enregistrement de la fiche.                                                     |

Chaque pictogramme n'est proposé que si vous avez le droit correspondant (modifier une trame, en créer une).

Un compte qui n'a pas de trame, mais dont la contrepartie (et, éventuellement, le code TVA) ont été renseignés par ailleurs, par exemple après un import, affiche sous la liste : « Sans trame, la contrepartie … restent proposés en saisie. » Ce réglage reste appliqué tant que vous ne choisissez pas de trame.

## Section « Options du compte »

Elle regroupe, sous des intertitres, des réglages qui avaient chacun leur rubrique. Sous « Analytique », **Gérer ce compte analytiquement** : cochez les axes utilisés par le compte, puis choisissez une ventilation type pour chacun. Sous « Devises », **Autoriser la saisie en devises** : cette option détermine si les écritures portées sur ce compte peuvent être saisies dans une autre monnaie que celle du dossier.

## Section « Soldes »

Cette section est une restitution : aucun de ses champs n'est saisissable. Un tableau présente, pour l'exercice en cours (N), l'exercice N−1 et l'exercice N−2, le « Solde », l'« Écart » et l'indication « Mouvementé ». Les écarts sont calculés par rapport à l'exercice précédent.

La section « Soldes » n'est pas présentée pendant la création d'un compte : un compte qui n'existe pas encore n'a pas de solde.

## Bouton \[Créer un compte]

<figure><img src="../../.gitbook/assets/31-cm413-11-bouton-creer-un-compte-creer-un-compte.png" alt="Plan comptable, Bouton [Créer un compte]"><figcaption><p>Bouton [Créer un compte]</p></figcaption></figure>

Il ouvre une fiche vierge, organisée en sections.

## Bouton \[Charger un modèle]

<figure><img src="../../.gitbook/assets/31-cm413-11-bouton-creer-un-compte-charger-un-modele.png" alt="Plan comptable, Bouton [Charger un modèle]"><figcaption><p>Bouton [Charger un modèle]</p></figcaption></figure>

Il permet de charger un modèle de plan comptable parmi ceux qui figurent dans le module « Administration ». Si le plan comptable dans lequel vous chargez un modèle contient déjà des comptes, seuls les comptes n'existant pas encore seront créés. Si les numéros de comptes du modèle sont plus courts que ceux de votre plan comptable, ils seront automatiquement comblés avec des 0.

## Bouton \[Importer]

Il permet d'importer un plan comptable à partir d'un fichier issu d'un autre logiciel. Vous désignez le modèle d'import à appliquer et le fichier à reprendre. Si le logiciel refuse le fichier, c'est que sa structure ne correspond pas à celle décrite dans le modèle : c'est le modèle qu'il faut alors revoir.

## Bouton \[Exporter]

Il permet d'extraire votre plan comptable dans un fichier, selon un modèle d'export que vous désignez. Le fichier généré peut ensuite être enregistré à votre convenance.

## Bouton \[Modifications en série]

<figure><img src="../../.gitbook/assets/31-cm413-11-bouton-creer-un-compte-modifications-en-serie.png" alt="Plan comptable, Bouton [Modifications en série]"><figcaption><p>Bouton [Modifications en série]</p></figcaption></figure>

Il permet d'opérer simultanément les mêmes modifications à une sélection de comptes : vous désignez d'abord les comptes concernés, puis les paramètres à leur appliquer.

## Bouton \[Auxiliariser]

Il transforme les comptes que vous avez sélectionnés dans la liste en comptes auxiliaires, rattachés à un compte collectif que vous désignez.

## Bouton \[Purger le plan comptable]

<figure><img src="../../.gitbook/assets/31-cm413-11-bouton-creer-un-compte-purger-le-plan-comptable.png" alt="Plan comptable, Bouton [Purger le plan comptable]"><figcaption><p>Bouton [Purger le plan comptable]</p></figcaption></figure>

Il permet de supprimer tous les comptes pour, par exemple, charger un autre modèle de plan comptable. Seuls les comptes non mouvementés dans l'exercice en cours et non utilisés dans les paramétrages sont supprimés.

## Bouton \[Supprimer]

Il supprime les comptes que vous avez sélectionnés dans la liste, dans la limite rappelée en tête de cette page.

## Bouton \[Enregistrer]

<figure><img src="../../.gitbook/assets/31-cm413-16-bouton-enregistrer.png" alt="Plan comptable, Bouton [Enregistrer]"><figcaption><p>Bouton [Enregistrer]</p></figcaption></figure>

Il enregistre la fiche du compte.

## Bouton \[Retour]

Il vous ramène à la liste des comptes sans enregistrer les modifications que vous auriez faites dans la fiche.

Selon le paramétrage de votre dossier, la fiche d'un compte peut présenter des sections supplémentaires. Certains boutons peuvent également ne pas vous être proposés : leur affichage dépend des droits attachés à votre profil.

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/31-cm413-15-options-du-compte.png" alt="Plan comptable, Options du compte"><figcaption><p>Options du compte</p></figcaption></figure>
