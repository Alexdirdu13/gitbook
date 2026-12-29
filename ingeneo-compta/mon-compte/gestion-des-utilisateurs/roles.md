# Rôles

{% hint style="info" %}
**Où le trouver :** Liste des pages, à gauche de l'écran › **Gestion des utilisateurs** › **Rôles**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran permet de créer, modifier, dupliquer et supprimer des rôles, qui regroupent des profils de plusieurs modules pour attribuer en une fois à un utilisateur les droits dont il a besoin.

* Pour créer un rôle : bouton \[+ Créer un rôle], saisissez le Libellé du rôle, activez chaque module concerné et choisissez son profil, puis bouton \[Enregistrer].
* Pour partir d'un rôle existant : menu ⋮ de sa ligne, puis « Dupliquer ».
* Pour supprimer des rôles : sélectionnez-les, puis bouton \[Supprimer], si aucun utilisateur ne les utilise.
{% endhint %}

Un rôle est un regroupement de profils de plusieurs modules : il vous permet d'attribuer en une seule fois, à un utilisateur, les droits dont il a besoin dans chacun des modules. Cette page vous permet de créer, modifier, dupliquer et supprimer vos rôles. L'utilisation des rôles est facultative : vous pouvez affecter des profils à un utilisateur sans lui affecter de rôle.

<figure><img src="../../.gitbook/assets/11-cm16.png" alt="Écran Rôles"><figcaption><p>Écran « Rôles » de la nouvelle interface</p></figcaption></figure>

**a) La liste des rôles**

La grille contient une ligne par rôle et quatre colonnes : **Libellé**, **Date de création**, **Descriptif** et **Nbr util.** qui indique le nombre d'utilisateurs auxquels le rôle est affecté. Il n'y a pas de filtre au-dessus de cette grille.

La barre placée au-dessus de la grille ne comporte que le bouton \[Vue], qui fonctionne comme sur toutes les listes de l'application et est décrit dans la page « Les listes » : il n'y a ni champ de recherche, ni Bouton \[Filtres], ni Bouton \[Exporter]. Un clic sur une ligne la sélectionne ; dans le pied de la grille, « Sélectionner la page » et « Tout sélectionner » sélectionnent les lignes de la page affichée ou toutes les lignes, et le compteur (« 1 à 5 sur 5 ») ainsi que la barre de pagination indiquent le nombre total de rôles et vous permettent de passer d'une page à l'autre.

Chaque ligne se termine par un menu « ⋮ » (trois points) qui propose trois commandes :

* « Modifier » ouvre le rôle en modification,
* « Dupliquer » le duplique,
* « Supprimer » le supprime.

En bas de l'écran, à droite :

* bouton **\[+ Créer un rôle]** : il ouvre une fiche vierge ;
* bouton **\[Supprimer]** : dès qu'une ou plusieurs lignes sont sélectionnées, il figure dans le bandeau de sélection affiché au bas de l'écran (avec « Tout désélectionner ») et supprime les rôles sélectionnés.

**b) La fiche d'un rôle**

La fiche s'ouvre dans un tiroir à droite de l'écran, intitulé « Nouveau rôle » à la création et « Modifier le rôle » ensuite. Son en-tête porte la mention « Fiche rôle » ; elle ne comporte qu'une section, « Rôle », composée de la carte repliable « Informations générales » puis du tableau « Profils par module ».

**Rubrique « Informations générales »**

| Champ                                                                          | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Libellé du rôle**                                                            | Il s'agit de l'identifiant du rôle qui sera notamment repris dans le sélecteur lors de l'affectation d'un rôle à un utilisateur.                                                                                                                                                                                                                                                                                                        |
| **Date de création**                                                           | Renseignée par le logiciel et non modifiable. À la création, elle est préremplie à la date du jour.                                                                                                                                                                                                                                                                                                                                     |
| **Utilisateurs affectés**                                                      | <p>Cette information n'est visible que lors de la modification d'un rôle ; le logiciel vous indique le nombre d'utilisateurs auxquels le rôle a été affecté. Dès que ce nombre est supérieur à zéro, un bouton apparaît à sa droite.<br>bouton <strong>[Visualiser]</strong> : il vous permet d'obtenir la liste de ces utilisateurs.</p>                                                                                               |
| **Descriptif**                                                                 | —                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Indiquez à quel type d'utilisateur s'adresse le rôle**                       | Deux boutons, « Collaborateur cabinet » et « Utilisateur société gérée », dont un seul peut être actif ; à la création d'un rôle, « Collaborateur cabinet » l'est par défaut. Ce choix détermine les modules proposés dans la colonne « Cabinet » du tableau « Profils par module ». Une fois le rôle attribué à des utilisateurs, ce choix est verrouillé : « Le type d'un rôle attribué à des utilisateurs ne peut pas être changé. » |
| **Choisissez ce type d'utilisateur avant de commencer à affecter les profils** | Lorsque vous passez d'un bouton à l'autre, le logiciel recharge la liste des modules du cabinet et les profils que vous y aviez déjà sélectionnés sont remis à vide.                                                                                                                                                                                                                                                                    |

**c) Le tableau « Profils par module »**

Le rôle étant une sorte de « super profil », vous devez indiquer, pour chaque module, le profil d'utilisation qui sera attribué.

Le tableau présente un module par ligne, avec deux colonnes d'accès côte à côte : **Cabinet** et **Sociétés gérées**. La première porte les droits sur les données du cabinet, la seconde ceux sur les données des sociétés gérées. Un module qui n'est pas proposé dans une colonne y porte la mention « Non proposé » : c'est le cas, dans la colonne « Sociétés gérées », des modules réservés à une utilisation par les cabinets.

Pour donner un accès, activez l'interrupteur de la cellule, puis choisissez le profil parmi les boutons qui apparaissent à côté. Tant que l'interrupteur est désactivé, la cellule indique « Aucun accès » : pour ne pas donner d'accès au module, il suffit de le laisser ainsi. Un module pour lequel vous n'avez encore créé aucun profil indique « Aucun profil disponible » : commencez par créer le profil dans la page « Profils ».

Au-dessus du tableau, les compteurs (par exemple « Cabinet 0 / 2 » et « Sociétés gérées 4 / 22 ») donnent le nombre de modules activés pour chaque colonne. Pour retrouver un module, utilisez le champ « Rechercher un module » ou les boutons « Tous », « Avec accès » et « Sans accès ». Les boutons \[Tout activer] et \[Tout désactiver] agissent sur tous les modules ; l'interrupteur « Tous », en tête de chaque colonne, agit sur la seule colonne. Le pied du tableau indique le nombre de modules affichés.

Dans les cabinets, il y a deux types d'utilisateurs : les collaborateurs du cabinet et les utilisateurs des clients pour lesquels le cabinet leur a ouvert un accès. Le paramétrage des rôles doit donc gérer ces deux types d'utilisateurs, et c'est l'objet du choix décrit au paragraphe b).

### Cas d'un rôle destiné à un « Collaborateur cabinet »

Vous paramétrez les droits dont dispose l'utilisateur lorsqu'il est connecté aux données du cabinet, dans la colonne « Cabinet », et les droits dont il dispose quand il est connecté aux données des clients du cabinet (appelés "Sociétés gérées" dans l'application Ingeneo Compta), dans la colonne « Sociétés gérées ».

La liste des modules du cabinet est alors complète : elle contient aussi les modules qui sont réservés à une utilisation par les cabinets.

### Cas d'un rôle destiné à un « Utilisateur société gérée »

Vous paramétrez les droits dont dispose l'utilisateur lorsqu'il est connecté aux données de sa (ou ses) société(s), dans la colonne « Sociétés gérées », et les droits dont il dispose quand il est connecté aux données du cabinet, dans la colonne « Cabinet ». En effet, pour certains modules, le cabinet peut ouvrir des accès restreints à ses clients (partage de la GED par exemple).

La liste des modules du cabinet est alors réduite aux seuls modules que le cabinet peut partager avec ses clients.

**d) Les boutons de la fiche**

* bouton **\[Enregistrer]** : il valide vos saisies. Il reste grisé, et le pied affiche « Aucune modification en attente », tant que vous n'avez rien changé ;
* bouton **\[Annuler]**, ou fermeture du tiroir : ils quittent la fiche sans enregistrer et sans demander de confirmation.

**e) Le rôle "Administrateur principal"**

Afin qu'un abonné ne puisse par mégarde s'interdire l'accès à son abonnement, le rôle "Administrateur principal" dispose de quelques restrictions :

* son libellé et sa description ne sont pas modifiables.

Sur sa fiche, un pictogramme d'information est affiché à droite du libellé et vous en avertit : « Le rôle "Administrateur principal" n'est que partiellement modifiable ». Le descriptif est grisé. Le choix du type d'utilisateur, lui, n'est pas affiché du tout. Dans le tableau « Profils par module », les lignes dont le profil ne peut pas être changé portent également un cadenas — « Le profil affecté à ce module n'est pas modifiable. » — et leur interrupteur et leurs boutons de profil sont verrouillés. Les autres lignes restent modifiables : le bouton d'enregistrement est donc bien présent.

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/11-cm16-11-informations-generales.png" alt="Rôles, Informations générales"><figcaption><p>Informations générales</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm16-12-liste-des-profils-par-module-accessible-au-cabinet.png" alt="Rôles, Liste des profils par module accessible au cabinet"><figcaption><p>Liste des profils par module accessible au cabinet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm16-13-liste-des-profils-par-module-accessible-aux-societ.png" alt="Rôles, Liste des profils par module accessible aux sociétés gérées"><figcaption><p>Liste des profils par module accessible aux sociétés gérées</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm16-21-bouton-creer-un-role.png" alt="Rôles, Bouton [Créer un rôle]"><figcaption><p>Bouton [Créer un rôle]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm16-22-la-liste-des-roles.png" alt="Rôles, La liste des rôles"><figcaption><p>La liste des rôles</p></figcaption></figure>
