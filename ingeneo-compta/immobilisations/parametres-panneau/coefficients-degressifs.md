# Coefficients dégressifs

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres** › **Immobilisations** › **Coefficients dégressifs**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran conserve, par période de validité, les coefficients dégressifs fixés par l'administration fiscale, qui déterminent les taux des amortissements dégressifs selon la durée d'amortissement du bien.

* Pour enregistrer de nouveaux coefficients : bouton \[Nouveau], saisissez la date de début et les trois coefficients, puis bouton \[Enregistrer].
* Pour corriger ou supprimer la période en cours : pictogramme « Modifier » ou « Supprimer » de la dernière ligne, la seule modifiable.
{% endhint %}

Les coefficients dégressifs sont définis par l'administration fiscale et servent à déterminer les taux des amortissements dégressifs. Le coefficient retenu dépend de la durée d'amortissement du bien : de 3 à 4 ans, de 5 à 6 ans, ou plus de 6 ans.

<figure><img src="../../.gitbook/assets/15-cm202.jpg" alt="Écran Coefficients dégressifs"><figcaption><p>Écran « Coefficients dégressifs » de la nouvelle interface</p></figcaption></figure>

Leur modification n'est pas fréquente, et le logiciel conserve l'historique de leurs évolutions : chaque ligne de la liste est une période de validité, la dernière étant celle qui s'applique aujourd'hui. Vous n'avez donc rien à saisir ici tant que l'administration fiscale ne publie pas de nouveaux coefficients ; le paramétrage est fourni à la création de l'exercice.

Si vous décidez d'enregistrer de nouveaux coefficients, vous indiquez la date à partir de laquelle ils s'appliquent, puis leurs valeurs pour chacune des trois durées.

## La liste des coefficients

Elle présente une ligne par période de validité, de la plus ancienne à la plus récente, avec les colonnes « Du » et « Au » qui délimitent la période, les trois coefficients « de 3 à 4 ans », « de 5 à 6 ans » et « Plus de 6 ans », puis votre « Commentaire ». Toutes les colonnes se trient en cliquant sur leur titre.

Les périodes s'enchaînent sans trou ni chevauchement : la période la plus ancienne commence au 01/01/1900 et la dernière se termine au 31/12/2099. C'est pourquoi vous ne saisissez jamais de date de fin — le logiciel la calcule.

## Les commandes de chaque ligne

Le pictogramme « Modifier » ouvre la période en modification, le pictogramme « Supprimer » la supprime.

Ces deux commandes ne s'exercent que sur la DERNIERE période, celle qui est en cours. Les périodes antérieures constituent l'historique : elles ont servi à calculer des plans d'amortissement, et les modifier reviendrait à réécrire le passé. Si vous les demandez sur une autre ligne, le logiciel refuse et affiche, dans un message d'avertissement titré « Coefficients dégressifs », « Seul le dernier coefficient est modifiable. » ou « Seul le dernier coefficient est supprimable. », puis vous ramène à la liste.

De même, la liste ne peut pas être vidée : s'il ne reste qu'une seule période, le logiciel répond « L'unique coefficient n'est pas supprimable. ».

Lorsque vous supprimez la dernière période, celle qui la précède redevient la période en cours et sa date de fin repasse au 31/12/2099.

Selon les droits qui vous sont accordés, ces commandes et le bouton \[Nouveau] peuvent ne pas apparaître ; sans droit d'enregistrement, le logiciel répond « Vous n'avez pas le droit d'enregistrer des coefficients dégressifs. »

## Bouton \[Nouveau]

Il ouvre une nouvelle période de validité, sous le titre « Nouveaux coefficients dégressifs ». La fiche comporte une seule section, « Informations générales » (« Période, coefficients, commentaire »), faite de trois cartes décrites ci-dessous. Son pied porte les boutons \[Retour] et \[Enregistrer] et indique « Aucune modification en attente » tant que vous n'avez rien changé.

## Les champs d'une période

Les champs sont répartis en trois cartes : « Période d'application » (**Date de début**, **Date de fin**), « Coefficients selon la durée d'amortissement » (les trois coefficients) et « Notes » (**Commentaire**).

| Champ                         | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Date de début**             | <p>La date à partir de laquelle les coefficients que vous saisissez s'appliquent. Une aide sous le champ vous indique la date minimale, sous la forme « À partir du jj/mm/aaaa. La période précédente s'arrêtera la veille. » Elle doit être postérieure à la date de début de la dernière période enregistrée, sinon le logiciel refuse l'enregistrement et affiche « La date de début doit être postérieure au jj/mm/aaaa. »<br>En créant une période, vous fermez la précédente : le logiciel donne à celle-ci, comme date de fin, la veille de la date de début que vous avez saisie.</p> |
| **Date de fin**               | Ce champ n'est pas saisissable : son aide indique « Fixée à la création de la période suivante. » Il affiche 31/12/2099 sur la période en cours, qui reste ouverte jusqu'à ce qu'une période suivante la ferme.                                                                                                                                                                                                                                                                                                                                                                               |
| **Coefficient de 3 à 4 ans**  | Le coefficient qui s'applique aux biens amortis sur une durée de 3 à 4 ans, ces deux durées incluses.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Coefficient de 5 à 6 ans**  | Le coefficient qui s'applique aux biens amortis sur une durée de 5 à 6 ans, ces deux durées incluses.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Coefficient plus de 6 ans** | Le coefficient qui s'applique aux biens amortis sur plus de 6 ans.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Commentaire**               | Une zone libre, où vous pouvez rappeler le texte qui a institué ces coefficients.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

Seule la **Date de début** porte l'astérisque des champs obligatoires.

## La modification d'une période

La fiche présente les mêmes champs, dans le même ordre. Une seule différence : la « Date de début » n'y est plus saisissable, la période étant déjà ouverte. Les trois coefficients et le commentaire, eux, restent modifiables.

## Bouton \[Enregistrer]

Il enregistre la période et vous ramène à la liste.

## Bouton \[Retour]

Il vous ramène à la liste sans rien enregistrer.
