# Profils

{% hint style="info" %}
**Où le trouver :** Liste des pages, à gauche de l'écran › **Gestion des utilisateurs** › **Profils**
{% endhint %}

{% hint style="success" %}
**En bref** — Cet écran permet de créer, modifier, dupliquer et supprimer les profils d'utilisation, qui listent pour un module les fonctions auxquelles un utilisateur a accès.

* Pour créer un profil : bouton \[+ Créer un profil], choisissez le Module, saisissez le Libellé du profil, activez les fonctionnalités autorisées, puis bouton \[Enregistrer].
* Pour partir d'un profil existant : menu ⋮ de sa ligne, « Dupliquer », indiquez le nouveau libellé, puis bouton \[Enregistrer].
* Pour supprimer des profils : sélectionnez-les, puis bouton \[Supprimer], si aucun utilisateur ne les utilise.
{% endhint %}

Un profil d'utilisation correspond à la liste des fonctions auxquelles a accès un utilisateur, pour un module donné. Cette page vous permet de créer, modifier, dupliquer et supprimer vos profils.

<figure><img src="../../.gitbook/assets/11-cm13.png" alt="Écran Profils"><figcaption><p>Écran « Profils » de la nouvelle interface</p></figcaption></figure>

**a) La liste des profils**

La liste déroulante « Module », à gauche de la barre située au-dessus de la grille, permet de n'afficher que les profils d'un module ; à l'ouverture de la page, aucun module n'est choisi et tous les profils sont listés. À droite de la barre, le bouton \[Vue] règle les colonnes affichées ; cet écran n'a ni champ de recherche, ni bouton \[Filtres], ni bouton \[Exporter].

La grille contient une ligne par profil et trois colonnes : **Module**, **Libellé** et **Nbr util.** qui indique le nombre d'utilisateurs auxquels le profil est affecté. Ces trois colonnes sont triables.

Il n'y a plus de case à cocher : un clic sur une ligne la sélectionne, et les liens « Sélectionner la page » et « Tout sélectionner » sous la grille étendent la sélection. La barre de pagination, au bas de la grille, indique le nombre total de profils et vous permet de passer d'une page à l'autre.

Chaque ligne porte à droite un bouton à trois points (⋮) dont le menu propose :

* « Modifier », qui ouvre le profil en modification,
* « Supprimer », qui le supprime,
* « Dupliquer », qui le duplique.

En bas de l'écran, à droite :

* bouton **\[+ Créer un profil]** : il ouvre une fiche vierge ;
* bouton **\[Supprimer]**, qui apparaît dans le bandeau de sélection (« 1 profil sélectionné », « Tout désélectionner ») dès qu'une ligne est sélectionnée : il supprime les profils que vous avez sélectionnés dans la grille.

**b) La fiche d'un profil**

La fiche s'ouvre dans un tiroir à droite de l'écran, intitulé « Nouveau profil » à la création et « Modifier le profil » ensuite. Son en-tête porte la mention « Fiche profil » ; elle ne comporte qu'une section, « Profil ». Elle se compose de la carte « Informations générales », puis des fonctionnalités du module.

**Rubrique « Informations générales »**

| Champ                     | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Module**                | Un profil est toujours relatif à un module. Le sélecteur propose la liste de tous les modules actifs dans l'application. Quand vous choisissez un module, le logiciel affiche la liste des fonctionnalités dont l'accès est paramétrable. Le module est obligatoire à la création du profil.                                                                                                                                                                                                                                              |
| **Libellé du profil**     | Obligatoire.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Descriptif**            | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Date de création**      | Renseignée par le logiciel et non modifiable. À la création, elle est préremplie à la date du jour.                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Utilisateurs affectés** | <p>Cette information n'est visible que lors de la modification d'un profil ; le logiciel vous indique le nombre d'utilisateurs auxquels le profil a été affecté. Dès que ce nombre est supérieur à zéro, un bouton apparaît à sa droite.<br>bouton <strong>[Voir la liste]</strong> : il ouvre la fenêtre « Liste des utilisateurs », qui donne le <strong>Code</strong>, le <strong>Prénom</strong> et le <strong>Nom</strong> de chacun des utilisateurs concernés.<br>bouton <strong>[Fermer]</strong> : il referme cette fenêtre.</p> |

**c) Les fonctionnalités du profil**

Cette partie de la fiche liste toutes les fonctions du logiciel pour lesquelles l'accès est paramétrable. Une fonctionnalité peut correspondre à un écran comme à un pictogramme ou à un bouton de la zone d'action de l'écran.

Tant que vous n'avez pas choisi de module, elle affiche le seul message « Aucune fonctionnalité n'est liée à ce module. ». Les fonctionnalités apparaissent dès que vous sélectionnez un module, toutes inactives.

* L'interrupteur **Profil auto-progressif** : activé, ce profil donne accès à toutes les fonctions du module concerné ainsi qu'à toutes les nouvelles qui seront mises en ligne au fil du temps sans que vous n'ayez à les activer. Le pictogramme d'information (i) affiché à droite de l'option porte l'infobulle suivante : « Un profil auto-progressif a accès à toutes les fonctionnalités actuelles mais également à toutes les nouvelles qui seront mises en ligne au fil du temps sans que vous n'ayez à les activer. » Le fait d'activer l'interrupteur active toutes les fonctions et le fait de désactiver une seule fonction le désactive.
* À gauche, le compteur « Fonctionnalités actives » (par exemple « 115 / 115 »), le champ « Rechercher une fonctionnalité » et la liste des catégories, chacune avec son compteur (par exemple « Relevés bancaires 14 / 14 »). Cliquez sur une catégorie pour afficher son contenu à droite.
* À droite, la catégorie choisie, avec le nombre d'actions actives et de fonctionnalités (par exemple « 14 / 14 actions actives · 1 / 1 fonctionnalité »). Les boutons \[Tout activer] et \[Tout désactiver] agissent sur toute la catégorie ; les boutons « Toutes », « Actives » et « Inactives » filtrent l'affichage ; « Tout déplier » et « Tout replier » ouvrent ou ferment toutes les cartes.
* Chaque fonctionnalité est présentée dans une carte dotée d'un interrupteur ; dépliée, elle montre ses actions, que vous activez une à une.

Pour autoriser une action, il suffit de l'activer : le logiciel active automatiquement l'écran et la catégorie qui permettent d'y accéder. À l'inverse, si vous désactivez une fonctionnalité correspondant à un écran, le logiciel désactive toutes les actions des niveaux inférieurs.

**d) Les boutons de la fiche**

* bouton **\[Enregistrer]**, en bas à droite : il valide vos saisies. Il reste grisé, et le pied affiche « Aucune modification en attente », tant que vous n'avez rien changé ;
* bouton **\[Annuler]**, ou fermeture du tiroir : ils quittent la fiche sans enregistrer.

**e) Les profils non modifiables**

Les profils ayant pour libellé "Administrateur principal" pour les modules "Mon compte" et "Administration" ne sont pas modifiables (ni, a fortiori, supprimables) car ils sont utilisés avec le rôle "Administrateur principal".

Reportez-vous à la gestion des rôles pour avoir plus d'explication sur ces profils non modifiables.

Vous avez néanmoins la possibilité de dupliquer ces profils pour en créer de nouveaux qui seront modifiables.

Sur la fiche d'un tel profil, un pictogramme d'information est affiché à droite du libellé et vous en avertit : « Le profil "Administrateur principal" n'est pas modifiable ». Le sélecteur de module, le libellé, le descriptif et l'option d'auto-progressivité sont grisés, les fonctionnalités sont toutes actives et ne peuvent pas être modifiées, et le bouton d'enregistrement n'est pas affiché.

## Ce que changent les droits à l'écran

Les fonctions cochées dans un profil ne règlent pas seulement l'accès aux écrans : certaines masquent des éléments de l'écran. Un utilisateur qui ne voit pas un bouton, un onglet ou un chiffre que voit son collègue a, le plus souvent, un profil différent.

Pour le module « Tableau de bord », la liste des fonctions comporte notamment :

* **Mes chiffres clés** : sans cette fonction, l'onglet « Chiffres clés client » du tableau de bord n'est pas proposé ;
* **Accès rapide** : sans cette fonction, l'entrée « Accès rapide » de la barre latérale et son panneau ne sont pas proposés ; dans le module OCR, le bouton \[Ouvrir le dépôt] ouvre alors le panneau « Lier un document » au lieu du panneau « Dépôt » ;
* **Demandes informations client**, **Facture électronique**, **Actualités** et **Liens** : chacune commande l'onglet correspondant de l'Accès rapide, avec ses propres fonctions en dessous (par exemple « Approuver document » et « Refuser document » sous « Facture électronique »).

Ces éléments du tableau de bord ne sont en outre proposés que sur un dossier de votre portefeuille.

Un module n'apparaît dans la barre latérale que si un profil de ce module est affecté à l'utilisateur : voir la rubrique « Un module n'apparaît pas ? » de la page [Page d'accueil](../../fonctionnement-general/ergonomie-commune/page-d-accueil.md).

Les modules Agenda et Messagerie, retirés de la nouvelle interface, ne sont plus proposés dans la liste « Module » ; les profils déjà créés pour ces modules restent visibles dans la grille.

## Autres vues de l'écran

<figure><img src="../../.gitbook/assets/11-cm13-11-informations-generales.png" alt="Profils, Informations générales"><figcaption><p>Informations générales</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm13-12-liste-des-fonctionnalites-auxquelles-l-utilisateur.png" alt="Profils, Liste des fonctionnalités auxquelles l&#x27;utilisateur affecté de ce profil a accès"><figcaption><p>Liste des fonctionnalités auxquelles l'utilisateur affecté de ce profil a accès</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm13-13-bouton-visualiser.png" alt="Profils, Bouton [Visualiser]"><figcaption><p>Bouton [Visualiser]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm13-21-bouton-creer-un-profil.png" alt="Profils, Bouton [Créer un profil]"><figcaption><p>Bouton [Créer un profil]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/11-cm13-22-la-liste-des-profils.png" alt="Profils, La liste des profils"><figcaption><p>La liste des profils</p></figcaption></figure>
