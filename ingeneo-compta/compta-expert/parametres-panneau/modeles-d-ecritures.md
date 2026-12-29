# Modèles d'écritures

{% hint style="info" %}
**Où le trouver :** Panneau **Paramètres**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran permet de définir des modèles d'écriture (comptes, sens, mode de calcul des montants) utilisés dans la saisie sur trame pour accélérer les écritures similaires.

* Pour créer un modèle : bouton \[Nouveau], saisissez le libellé, ajoutez les lignes avec le bouton \[Ajouter une ligne], puis bouton \[Enregistrer].
* Pour supprimer des modèles : cochez-les, puis bouton \[Supprimer].
{% endhint %}

Les modèles d'écriture définissent les comptes d'une écriture type, le sens de chaque ligne et la façon dont son montant est calculé, pour une utilisation dans la saisie sur trame.

<figure><img src="../../.gitbook/assets/6-modeles-d-ecritures.jpg" alt="Écran Modèles d&#x27;écritures"><figcaption><p>Écran « Modèles d'écritures » de la nouvelle interface</p></figcaption></figure>

Ils permettent de faciliter la saisie d'écritures similaires en calculant automatiquement certains montants à partir d'un montant saisi. Une trame peut aussi être rattachée à un compte, dans la rubrique « Accélérateur de saisie » de sa fiche : ses lignes sont alors créées dès que vous saisissez ce compte.

Cet écran s'ouvre dans le panneau Paramètres (entrée « Paramètres » de la barre latérale) : ouvrez la rubrique « Modèles », puis, dans la barre d'onglets du haut, le menu « Comptabilité » > « Écritures-types ». Le panneau emploie le mot « écriture-type » pour ce que cette page appelle « modèle d'écriture ». Sous l'onglet, la mention « Propre au dossier annuel » et un encadré bleu rappellent qu'une écriture-type est une trame de saisie : ses lignes sont pré-remplies (comptes, libellés, sens) et leurs montants peuvent être calculés par une formule.

## La liste des modèles

<figure><img src="../../.gitbook/assets/6-cm50-02-bouton-nouveau.png" alt="Modèles d&#x27;écritures, Bouton [Nouveau]"><figcaption><p>Bouton [Nouveau]</p></figcaption></figure>

La liste ne comporte qu'une seule colonne de données, **Libellé**, triée par ordre croissant à l'ouverture. Pour savoir ce que contient un modèle, vous devez l'ouvrir : ni le nombre de lignes, ni la date de modification ne sont affichés dans la liste.

Sur chaque ligne, vous disposez d'une case à cocher de sélection et, à droite, de trois pictogrammes toujours visibles :

* le pictogramme « Modifier » (un crayon) ouvre le modèle en modification ;
* le pictogramme « Supprimer » (une corbeille) supprime le modèle ;
* le pictogramme « Dupliquer » (deux feuilles).

L'en-tête de la colonne de gauche propose la case « tout sélectionner » de la page en cours et la case de sélection sur toutes les pages. Au-dessus de la grille, à gauche, la « roue dentée » permet de choisir les colonnes affichées. Cet écran ne comporte ni fenêtre de filtres, ni impression.

bouton **\[Nouveau]**

Ouvre un modèle vierge, comportant déjà une première ligne. Ce bouton est dans le pied du panneau, en bas à droite, à côté de \[Supprimer], qui reste inactif tant qu'aucune ligne n'est cochée.

bouton **\[Supprimer]**

Supprime les modèles que vous avez cochés dans la liste.

## Section « Informations générales »

La fiche d'un modèle remplace la liste dans le panneau. Elle est organisée en deux [sections](../../fonctionnement-general/ergonomie-commune/fonctionnement-d-un-formulaire.md), listées à gauche avec un résumé d'une ligne, dont une seule est affichée à la fois : « Informations générales » (libellé) et « Lignes du modèle » (comptes, sens, calcul du montant).

<figure><img src="../../.gitbook/assets/6-cm50-11-rubrique-informations-generales.png" alt="Modèles d&#x27;écritures, Rubrique « Rubrique « Informations générales » »"><figcaption><p>Rubrique « Rubrique « Informations générales » »</p></figcaption></figure>

**Libellé** : obligatoire.

## Section « Lignes du modèle »

<figure><img src="../../.gitbook/assets/6-cm50-12-c-les-lignes-du-modele.png" alt="Modèles d&#x27;écritures, Rubrique « c) Les lignes du modèle »"><figcaption><p>Rubrique « c) Les lignes du modèle »</p></figcaption></figure>

Les lignes qui composeront l'écriture se renseignent une à une, dans le tableau situé sous le libellé. Le pictogramme en forme de corbeille placé en tête de ligne supprime celle-ci.

| Champ                    | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **N° de compte**         | En tapant quelques caractères, le logiciel vous propose la liste des comptes généraux dont le numéro ou l'intitulé contient ces caractères ; vous pouvez alors choisir le compte dans la liste. Vous pouvez également utiliser le pictogramme « Loupe » (raccourci Ctrl + Alt + R) pour rechercher un compte, et le pictogramme « Créer » (un « + » cerclé) pour créer un compte général. |
| **Intitulé compte**      | Renseigné par le logiciel d'après le compte choisi ; vous ne pouvez pas le modifier.                                                                                                                                                                                                                                                                                                      |
| **Compte aux.**          | Cette zone dispose des mêmes aides de saisie que le numéro de compte : le pictogramme « Loupe » pour rechercher un compte auxiliaire et le pictogramme « Créer » (un « + » cerclé) pour en créer un.                                                                                                                                                                                      |
| **Intitulé compte aux.** | Renseigné par le logiciel d'après le compte auxiliaire choisi ; vous ne pouvez pas le modifier.                                                                                                                                                                                                                                                                                           |
| **Sens**                 | Indiquez si, pour cette ligne, le montant sera inscrit au **Débit** ou au **Crédit**. Le sens **Débit** est proposé par défaut sur chaque nouvelle ligne.                                                                                                                                                                                                                                 |
| **Réf**                  | Le logiciel affecte automatiquement une lettre à chaque ligne, dans l'ordre du tableau — A pour la première, B pour la deuxième, et ainsi de suite. Vous ne pouvez pas la choisir.                                                                                                                                                                                                        |
| **Calcul du montant**    | La façon dont le montant de la ligne est obtenu : voir les six modes ci-dessous. La première ligne, de référence A, est la ligne de base : son montant est celui que vous tapez à chaque utilisation.                                                                                                                                                                                     |

**Les modes de calcul du montant**

| Mode             | Ce qu'il produit                                                                                                  |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| **À saisir**     | Le montant est tapé à chaque utilisation.                                                                         |
| **% du total**   | Une part du montant de la ligne A.                                                                                |
| **% du solde**   | Une part de ce qui manque pour équilibrer l'écriture, TVA comprise. À 100 %, la ligne solde l'écriture.           |
| **Taux de TVA**  | Le taux d'un code TVA du dossier, choisi dans « Code TVA » et appliqué aux lignes indiquées dans « Calculé sur ». |
| **Montant fixe** | Toujours le même montant.                                                                                         |
| **Formule**      | Un calcul libre à partir des lettres des lignes, par exemple `B*0.2`. Le séparateur décimal est le point.         |

Exemple pour un achat avec TVA : le fournisseur en ligne A « À saisir », la charge en ligne B « % du solde », la TVA en ligne C « Taux de TVA » calculée sur B.

bouton **\[Ajouter une ligne]**

Ajoute une ligne en bas du tableau.

bouton **\[Enregistrer]**

Enregistre le modèle. C'est le seul bouton du pied de la fiche, en bas à droite du panneau.

**Flèche « < » de retour**

Le bouton \[Retour] n'est plus affiché dans la fiche. La flèche « < », placée à gauche de la barre d'onglets du panneau, referme le modèle et vous ramène à la liste sans rien enregistrer.
