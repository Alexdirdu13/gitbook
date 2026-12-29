# Plan comptable

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Données** › **Dossier et comptabilité** › **Plan comptable**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran permet de créer ou compléter les comptes généraux du plan comptable, notamment ceux dont vos règles de traduction ont besoin (compte d'attente, frais bancaires).

* Pour créer un compte : bouton \[Nouveau], renseignez « Numéro » et « Intitulé », puis bouton \[Enregistrer].
* Pour retrouver un compte : saisissez son numéro dans « N° de compte », puis bouton \[Filtrer].
* Pour reprendre un plan comptable modèle : bouton \[Charger un modèle].
{% endhint %}

Cette option permet d'administrer les **comptes généraux** du plan comptable du dossier annuel en cours. Le plan comptable est commun à tous les modules qui l'utilisent : un compte créé ici est aussitôt disponible ailleurs.

<figure><img src="../../.gitbook/assets/34-cm413.jpg" alt="Écran Plan comptable"><figcaption><p>Écran « Plan comptable » de la nouvelle interface</p></figcaption></figure>

Vous accédez à cet écran depuis ce module afin de créer ou de compléter les comptes dont vous avez besoin pour vos règles de traduction — un compte d'attente, un compte de frais bancaires — sans avoir à changer de module. La fiche d'un compte est organisée en [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md) : voir les paragraphes d), e) et f) ci-dessous.

La suppression d'un compte n'est possible qu'à la condition qu'aucune écriture n'ait été passée sur l'exercice pour le compte concerné.

**a) Les filtres au-dessus de la liste**

Une barre de filtre coiffe la liste :

* **N° de compte** : ⚠️ ce champ cherche **« contient »** et non « commence par », contrairement à ce que son intitulé laisse attendre. La saisie _606_ ramène bien les comptes commençant par 606, mais aussi tout compte dont le numéro comporte cette suite de chiffres ailleurs — un compte 486060000000, par exemple.
* **Cycle** : restreint la liste à un cycle de révision. La valeur _Tous_ ne restreint rien.
* deux groupes de boutons, avec un compteur sur chaque bouton, qui remplacent le menu « Filtres spéciaux » : le groupe « Comptes » (_Tous_, _Mouvementés_ et _Non mouvementés_) et le groupe « Utilisation » (_Tous_, _Utilisables_ et _En réserve_). Le bouton **\[Filtrer]** applique vos critères. Un bouton **\[Annuler les filtres]** apparaît alors à côté de lui : il rétablit la liste complète et disparaît de nouveau.

**b) La liste des comptes**

La liste est large : elle comporte quinze colonnes et se fait **défiler horizontalement**. Les colonnes de droite, qui portent les soldes, ne sont pas visibles à l'ouverture. Dans l'ordre :

**Numéro** (tri initial croissant) · **Intitulé** · **Cycle de révision** · **Type** · **Nature de compte** · **Sens par défaut** · **Lettrable** · **Contrôle de cycle** · **Analytique** · **Période d'effet** · **Code devise** · **Saisie en devise** · **Solde n-1** · **Solde n-2** · **Ecart n-1 vs n-2**.

Toutes ces colonnes sont triables, à l'exception de la dernière, **Ecart n-1 vs n-2** : c'est une colonne calculée, elle n'est ni triable ni utilisable comme critère de filtre.

L'en-tête de la première colonne, sans intitulé, porte cinq commandes : une case à cocher qui sélectionne toutes les lignes de la page, une seconde case orange qui étend la sélection à toutes les pages, le pictogramme « Engrenage » (personnalisation des colonnes), le pictogramme « Entonnoir » (fenêtre de filtres) et le pictogramme « Imprimante » (impression de la liste).

La fenêtre de filtres est bien plus riche que la barre de filtre décrite ci-dessus : elle porte sur les quatorze colonnes affichées et sur une trentaine d'autres informations du compte — intitulé 2, dates et auteurs de création et de modification, paramètres de TVA, d'échéances, de quantités, observations, etc.

Chaque ligne porte quatre commandes : la **case à cocher** de sélection, le pictogramme « Crayon » pour ouvrir la fiche, le pictogramme « Croix verte » pour supprimer le compte, et un dernier pictogramme dont l'infobulle est « Dupliquer ».

**c) Les boutons de bas d'écran**

🛑 **Cet écran porte dix boutons, dont sept déclenchent un traitement portant sur l'ensemble du plan comptable.** Prenez garde : ils sont tous rendus de la même façon, et rien ne distingue visuellement une simple navigation d'une suppression de masse — **\[Purger le plan comptable]** a exactement l'apparence de bouton **\[Nouveau]**.

* bouton **\[Nouveau]** : ouvre une fiche de compte vierge.
* bouton **\[Charger un modèle]** : reprend un plan comptable modèle, parmi ceux fournis avec le logiciel ou ceux que votre cabinet a créés. Les comptes que vous avez déjà créés sont conservés lors du chargement.
* bouton **\[Importer]** : reprend un plan comptable depuis un fichier. Le compte rendu de l'import s'affiche ensuite sous forme de liste, une ligne par anomalie rencontrée.
* bouton **\[Exporter]** : produit un fichier reprenant le plan comptable.
* bouton **\[Modifications en série]** : applique une même modification à plusieurs comptes. Quand vous avez sélectionné des comptes, la barre de sélection propose aussi « Modification groupée ».
* bouton **\[Réaffectation]** : reporte les écritures d'un compte sur un autre.
* bouton **\[Auxiliariser]** : transforme des comptes généraux en comptes auxiliaires rattachés à un compte collectif.
* bouton **\[Purger le plan comptable]** : 🛑 supprime des comptes en masse. À n'employer qu'en connaissance de cause.
* bouton **\[Supprimer]** : supprime les comptes dont vous avez coché la case de sélection.
* bouton **\[Migration 2025]** : il fait migrer le plan comptable du dossier vers le plan comptable général de 2025. 🛑 C'est une opération exceptionnelle et non réversible, qui supprime notamment les comptes n'appartenant plus au référentiel et vous demande de leur choisir un compte de remplacement. Ne l'employez pas dans le cadre de votre travail courant sur les relevés bancaires : conduisez-la depuis le module de comptabilité, où elle est décrite en détail.

**d) Section « Informations générales » de la fiche**

La fiche s'ouvre sur cette section. La liste des sections, à gauche, propose dans l'ordre : « Informations générales », « Propriétés », « Accélérateur de saisie », « TVA », « Options du compte » et « Soldes ». La barre du bas indique « Aucune modification en attente » ou le nombre de modifications non enregistrées, et le bouton \[Enregistrer] est unique.

| Champ              | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Numéro**         | Il n'est **pas modifiable** après création du compte, et doit être unique. Son infobulle rappelle la règle de composition : _« Les caractères autorisés sont les lettres majuscules et les chiffres. Le numéro doit commencer par 3 chiffres. »_                                                                                                                                                                                     |
| **Intitulé**       | Champ obligatoire. Il peut être repris automatiquement dans les libellés d'écritures, et reste modifiable à tout moment.                                                                                                                                                                                                                                                                                                             |
| **Intitulé 2**     | C'est un second intitulé libre.                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Type de compte** | <p>Un compte est soit <em>Standard</em>, soit <em>Collectif</em>. Il n'est pas possible d'en changer si des écritures ont été passées sur le compte.<br>• <strong>Compte collectif</strong> : il regroupe des comptes auxiliaires qui lui sont rattachés, et l'un d'eux doit obligatoirement être renseigné lors de la saisie d'une écriture.<br>• <strong>Compte standard</strong> : il admet la saisie sans compte auxiliaire.</p> |
| **Nature**         | Non modifiable. La nature du compte est déterminée automatiquement par le logiciel.                                                                                                                                                                                                                                                                                                                                                  |
| **Cycle**          | Le cycle de révision du compte.                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Observations**   | Une zone de saisie libre sur plusieurs lignes.                                                                                                                                                                                                                                                                                                                                                                                       |

Une ligne d'en-tête, au-dessus des sections, rappelle le numéro et l'intitulé du compte, ainsi que « créé le (date) par (auteur) ». Ces informations de création ne sont pas modifiables.

**e) Les autres sections de la fiche**

**Section « Propriétés »**

Elle règle le comportement du compte en saisie et en restitution. Sous l'intertitre « Sens et comportement en saisie » : **Sens par défaut** (Débit ou Crédit, pour positionner le curseur sur la cellule voulue lors de la saisie), **Lettrable**, **Saisie d'une période d'effet** (si « Oui », vous saisissez une date de début et de fin d'effet pour chaque écriture passée sur ce compte) et **Compte utilisable** (si vous indiquez « Non », plus aucune écriture ne peut être enregistrée sur ce compte). Sous l'intertitre « Restitution et échanges » : **Détail en réouverture**, **Centraliser dans le grand-livre** et **Envoi systématique en demande info client**.

**Section « Accélérateur de saisie »**

Cette section ne comporte qu'un champ, **Trame**. Une trame est un modèle d'écriture : ses lignes sont créées dès que ce compte est saisi sur la première ligne d'une écriture, si les accélérateurs de saisie sont activés. Une même trame peut servir à plusieurs comptes. La contrepartie et le code TVA de l'écriture générée se règlent dans les lignes de la trame, pas sur la fiche du compte.

| Élément                                    | Ce qu'il faut savoir                                                                                                                                                                                                  |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trame**                                  | La liste propose « Aucune » et les trames existantes. La zone « Rechercher une trame » permet d'en retrouver une ; si rien ne correspond, le logiciel affiche « Aucune trame ne correspond. »                         |
| Pictogramme « Crayon » (Modifier la trame) | Il ouvre la trame choisie pour la modifier ; il reste grisé tant qu'aucune trame n'est choisie. Le changement vaut pour tous les comptes qui utilisent cette trame ; les écritures déjà enregistrées ne changent pas. |
| Pictogramme « + » (Créer une trame)        | Il ouvre le panneau « Enregistrer comme trame », intitulé « Nouvelle trame ». La trame est choisie sur la fiche et liée au compte à l'enregistrement de la fiche.                                                     |

Chaque pictogramme n'est proposé que si vous avez le droit correspondant (modifier une trame, en créer une).

Un compte qui n'a pas de trame, mais dont la contrepartie (et, éventuellement, le code TVA) ont été renseignés par ailleurs, par exemple après un import, affiche sous la liste : « Sans trame, la contrepartie … restent proposés en saisie. » Ce réglage reste appliqué tant que vous ne choisissez pas de trame.

**Section « TVA »**

Elle présente le **Régime de TVA** et l'indication **Soumis à la TVA**. Pour modifier le régime de TVA, la section renvoie au menu « Paramètres », sous-option « Paramètres généraux », rubrique « Régime de TVA ».

**Section « Options du compte »**

Elle regroupe, sous des intertitres, les réglages qui avaient chacun leur rubrique : sous « Analytique », **Gérer ce compte analytiquement** (cochez les axes utilisés par le compte, puis choisissez une ventilation type pour chacun) ; sous « Devises », **Autoriser la saisie en devises**.

**Section « Soldes »**

Cette section est entièrement en **lecture seule** : elle restitue la situation du compte et ne se saisit pas. Un tableau présente, pour l'exercice en cours (N), l'exercice N−1 et l'exercice N−2, le **Solde**, l'**Écart** et l'indication **Mouvementé**. Les écarts sont calculés par rapport à l'exercice précédent. Ces montants peuvent être vides si l'exercice concerné n'existe pas dans le dossier.

Un seul bouton \[Enregistrer] se trouve dans la barre commune du bas de la fiche : il enregistre toutes les sections.

**f) Les sections selon vos accès**

Les sections proposées dépendent des modules auxquels vous avez accès : il se peut que certaines — par exemple « Propriétés », « Accélérateur de saisie » ou « Options du compte » — ne vous soient pas toutes présentées. Elles ne sont pas absentes du logiciel.

Les informations qu'elles portent se retrouvent aussi dans la fenêtre de filtres de la liste : celle-ci propose des critères — gestion des échéances, délai de règlement, gestion des quantités, paramètres de TVA du compte — qui correspondent à ces sections.

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/34-cm374-02-bouton-nouveau.png" alt="Plan comptable, Bouton [Nouveau]"><figcaption><p>Bouton [Nouveau]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/34-cm374-11-informations-generales.png" alt="Plan comptable, Informations générales"><figcaption><p>Informations générales</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/34-cm374-12-informations-generales.png" alt="Plan comptable, Informations générales"><figcaption><p>Informations générales</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/34-cm374-13-tva.png" alt="Plan comptable, TVA"><figcaption><p>TVA</p></figcaption></figure>
