# Fonctionnement d'une grille

{% hint style="info" %}
**Où le trouver :** Pages communes à tous les modules : rubrique **Généralités** de l'aide
{% endhint %}

{% hint style="success" %}
**En bref** — Cette page explique comment utiliser une grille, c'est-à-dire la liste des éléments d'un écran : recherche, filtres, choix des colonnes, tri, sélection des lignes et export.

* Pour filtrer la liste : bouton \[Filtres], choisissez une colonne dans « + Ajouter un critère sur… », réglez l'opérateur et la valeur, puis bouton \[Filtrer].
* Pour afficher d'autres colonnes : bouton \[Vue], cochez les colonnes voulues, puis bouton \[Appliquer]. Pour aussi changer leur ordre ou leur largeur : « Réorganiser les colonnes… ».
* Pour sortir la liste : bouton \[Exporter], puis « Exporter en Excel » ou « Exporter en PDF ».
{% endhint %}

Une grille présente sous forme de tableau la liste des éléments d'un écran : sociétés, contacts, tickets, panels, etc. Elle se compose, de haut en bas, d'une barre d'outils, du tableau lui-même et d'un pied de grille. Le bouton de création se trouve en bas de la page. Les colonnes, les filtres proposés et les commandes de ligne varient d'un écran à l'autre ; les exemples ci-dessous sont ceux de l'écran « Panels ».

<figure><img src="../../.gitbook/assets/1-fonctionnement-d-une-grille.jpg" alt="Écran Fonctionnement d&#x27;une grille"><figcaption><p>Écran « Fonctionnement d'une grille » de la nouvelle interface</p></figcaption></figure>

## La barre d'outils

<figure><img src="../../.gitbook/assets/1-cm9022-11-la-barre-d-outils.png" alt="Fonctionnement d&#x27;une grille, Rubrique « La barre d&#x27;outils »"><figcaption><p>Rubrique « La barre d'outils »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-12-champ-de-recherche.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Champ de recherche »"><figcaption><p>Rubrique « Champ de recherche »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-13-bouton-filtres.png" alt="Fonctionnement d&#x27;une grille, Bouton [Filtres]"><figcaption><p>Bouton [Filtres]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-14-bouton-vue.png" alt="Fonctionnement d&#x27;une grille, Bouton [Vue]"><figcaption><p>Bouton [Vue]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-15-bouton-exporter.png" alt="Fonctionnement d&#x27;une grille, Bouton [Exporter]"><figcaption><p>Bouton [Exporter]</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-18-filtres-propres-a-un-ecran.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Filtres propres à un écran »"><figcaption><p>Rubrique « Filtres propres à un écran »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-26-filtres-propres-a-un-ecran.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Filtres propres à un écran »"><figcaption><p>Rubrique « Filtres propres à un écran »</p></figcaption></figure>

De gauche à droite : le champ de recherche, le bouton \[Filtres], un rappel des raccourcis clavier (« / recherche · Ctrl + Maj + F filtres · Ctrl + Maj + V vue ») puis, à droite, les boutons \[Vue] et \[Exporter]. Certains écrans n'affichent pas tous ces éléments, ni le rappel des raccourcis, et d'autres en ajoutent (voir plus bas).

**Champ de recherche**

Saisissez quelques lettres : la liste se met à jour seule après une courte pause, sans bouton à actionner. Le texte saisi devient un critère affiché sous la forme d'une puce, par exemple « Libellé Contient … » ; la croix de la puce l'enlève, et le lien « Tout effacer » retire l'ensemble des critères. Le texte grisé du champ nomme l'objet recherché (« Rechercher un panel… », « Rechercher un ticket… »).

bouton **\[Filtres]**

Il ouvre le volet « FILTRER ». Tant qu'aucun critère n'existe, le volet indique « Aucun critère. Choisissez une colonne pour commencer. ». La liste « + Ajouter un critère sur… » propose les colonnes de la grille ; après le choix d'une colonne, une ligne de critère apparaît : la colonne, un opérateur, une valeur et une croix pour supprimer le critère.

**Plusieurs conditions sur une même colonne.** Vous pouvez en poser autant que nécessaire : la liste « + Ajouter un critère sur… » propose, pour une colonne déjà utilisée, « Libellé (2e condition) », puis « Libellé (3e condition) », et ainsi de suite. Un bouton ET / OU relie chaque condition à la précédente : cliquez dessus pour passer de l'un à l'autre. Le même bouton relie les critères entre eux. Les conditions sont lues de gauche à droite, dans l'ordre où vous les avez posées. La croix ✕ retire une condition, ou le critère entier.

Exemple : pour afficher les libellés contenant « loyer », « bail » ou « charges locatives », posez trois conditions « Contient » sur la colonne « Libellé » et reliez-les par OU.

Les opérateurs dépendent de la nature de la colonne. Pour une colonne de texte, vous trouvez par exemple « Égal », « Contient », « Commence par », « Termine par » ou « Est vide » ; pour une colonne Oui/Non, « Oui » et « Non ». Avec « Égal », la valeur se choisit dans la liste des valeurs présentes dans la colonne.

Le lien « Vider les filtres » retire tous les critères, et le bouton \[Filtrer] applique ceux que vous avez posés. Quand des critères sont actifs, un badge numéroté s'affiche sur le bouton \[Filtres].

**Filtres propres à un écran**

Certains écrans ajoutent à la barre d'outils des filtres qui leur sont propres. Par exemple, sur « Tickets », un bouton \[Filtres spéciaux] propose les choix « Créés par » (Tous / Moi), « Statut » (Tous / Ouverts / Fermés) et « Priorité » ; le statut « Ouverts » est actif à l'arrivée, ce qui explique que la liste puisse s'afficher vide (le badge du bouton indique 1). Sur « Tickets », la barre ajoute aussi deux listes « Module » et « Type », un champ « N° de ticket » et le lien « Tout effacer ». Sur « Annuaire », une liste « Catégorie » se trouve à côté du bouton \[Filtres]. Sur « CRM > Actions », des dates, une liste d'utilisateurs et trois compteurs (« Toutes », « En cours », « Terminées ») figurent au-dessus de la liste.

bouton **\[Vue]**

Il ouvre un volet en deux parties.

| Champ                  | Ce qu'il faut savoir                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mes vues**           | Le volet affiche « Aucune vue enregistrée. » tant que vous n'en avez pas, et propose « + Enregistrer la vue actuelle ».                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Colonnes affichées** | En tête, l'entrée « Réorganiser les colonnes… » (« Ordre, affichage et largeur, dans une seule liste ») ouvre un tiroir à droite, décrit plus bas. Vient ensuite un champ « Rechercher une colonne… » et des cases à cocher, une par colonne de la grille, y compris des colonnes qui ne sont pas affichées d'origine. Quand la liste est longue, elle est paginée (« 1/3 »). Cocher ou décocher une case ne change rien dans la grille tant que vous n'avez pas cliqué sur le bouton \[Appliquer]. En pied du volet, un compteur indique le nombre de colonnes affichées (« 3 colonnes affichées sur 4 ») et le lien « Rétablir les colonnes d'origine » revient à l'affichage initial. |

**Le tiroir « Réorganiser les colonnes »**

Il s'ouvre à droite et rappelle le nombre de colonnes affichées (« 6 colonnes affichées sur 107 », par exemple). Un champ « Chercher une colonne… » permet de retrouver une colonne. Chaque ligne du tiroir correspond à une colonne et porte son rang, une poignée, une case à cocher, son libellé, sa largeur en pixels et trois flèches (mettre en premier, monter, descendre). Pour changer l'ordre, saisissez une position puis Entrée pour placer une colonne d'un coup, glissez la ligne, ou utilisez les flèches (Alt + ↑ / ↓ sur une ligne). La case affiche ou masque la colonne, qui garde sa place. En pied du tiroir, \[Rétablir les colonnes d'origine], \[Annuler] et \[Appliquer].

bouton **\[Exporter]**

Le volet porte pour titre « LA LISTE AFFICHÉE » suivi du nombre d'éléments, qui suit les filtres appliqués (« 14 PANELS »). Il propose « Aperçu » (édition HTML), « Imprimer » (Ctrl+P), « Exporter en Excel », « Exporter en PDF » et « Envoyer la liste par e-mail ».

## Le tableau

<figure><img src="../../.gitbook/assets/1-cm9022-16-les-colonnes-et-le-tri.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Les colonnes et le tri »"><figcaption><p>Rubrique « Les colonnes et le tri »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-17-la-colonne-de-commandes.png" alt="Fonctionnement d&#x27;une grille, Rubrique « La colonne de commandes »"><figcaption><p>Rubrique « La colonne de commandes »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-19-selectionner-une-ligne.jpg" alt="Fonctionnement d&#x27;une grille, Rubrique « Sélectionner une ligne »"><figcaption><p>Rubrique « Sélectionner une ligne »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-22-lignes-vides-et-liste-vide.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Lignes vides et liste vide »"><figcaption><p>Rubrique « Lignes vides et liste vide »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-23-lignes-vides-et-liste-vide.jpg" alt="Fonctionnement d&#x27;une grille, Rubrique « Lignes vides et liste vide »"><figcaption><p>Rubrique « Lignes vides et liste vide »</p></figcaption></figure>

**Les colonnes et le tri**

Un petit triangle, à côté du libellé d'une colonne, indique le tri en cours : « ▲ » ou « ▼ » selon le sens. Cliquez sur l'en-tête d'une autre colonne pour trier la liste sur cette colonne ; le triangle se déplace sur elle. Si les colonnes affichées dépassent la largeur de l'écran, une barre de défilement horizontale apparaît sous la grille.

**La colonne de commandes**

À l'extrémité droite de chaque ligne, une colonne sans titre porte les commandes de la ligne : au minimum le menu « ⋮ ». Certains écrans y ajoutent des pictogrammes directs ; par exemple « Missions en cours » affiche « Accéder au détail des tâches » (œil) et « Editer le grand livre » (document) avant le « ⋮ ».

**Sélectionner une ligne**

La grille n'affiche pas de case à cocher : cliquez sur une ligne pour la sélectionner (elle est surlignée en rose, avec un liseré orange à gauche). Un clic avec la touche Maj sélectionne toutes les lignes comprises entre la dernière ligne cliquée et la nouvelle ; un clic avec la touche Ctrl ajoute une ligne à la sélection.

**Double-clic**

Un double-clic sur une ligne déclenche la commande « Modifier » de cette ligne, quand elle est disponible, et ouvre donc la fiche ; certains écrans désignent une autre commande. Il n'a pas d'effet lorsque vous double-cliquez sur un lien, un bouton ou une commande de la ligne.

**Lignes vides et liste vide**

Des lignes grises vides complètent la hauteur de la grille sous les données. Quand aucun élément ne correspond, la première ligne affiche « Aucun élément à afficher. ».

## La barre de sélection

<figure><img src="../../.gitbook/assets/1-cm9022-21-la-barre-de-selection.png" alt="Fonctionnement d&#x27;une grille, Rubrique « La barre de sélection »"><figcaption><p>Rubrique « La barre de sélection »</p></figcaption></figure>

Dès qu'une ligne est sélectionnée, une barre de sélection apparaît : une pastille sombre, flottante, centrée au bas de la liste, juste au-dessus du pied de l'écran. Elle ne remplace rien : le pied de l'écran garde ses boutons (le bouton de création, le menu « ⋮ ») pendant la sélection.

La barre indique le nombre d'éléments sélectionnés (« 1 panel sélectionné », « 4 panels sélectionnés ») ; quand toute la liste est sélectionnée, elle ajoute « toutes les pages ». Elle porte ensuite les boutons des actions possibles sur la sélection, par exemple, sur certains écrans comme « Panels », le bouton \[Supprimer] qui agit sur les lignes sélectionnées, puis une croix « × ». Ces boutons dépendent de l'écran et de l'état des lignes sélectionnées.

Pour annuler la sélection, cliquez sur la croix « × » de la barre ou appuyez sur la touche Échap : la sélection est effacée et la barre disparaît. Il n'y a pas de lien « Tout désélectionner » dans la barre.

## Le pied de grille

<figure><img src="../../.gitbook/assets/1-cm9022-20-le-pied-de-grille.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Le pied de grille »"><figcaption><p>Rubrique « Le pied de grille »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-24-a-gauche-la-pagination.png" alt="Fonctionnement d&#x27;une grille, Rubrique « À gauche : la pagination »"><figcaption><p>Rubrique « À gauche : la pagination »</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/1-cm9022-25-au-centre-les-liens-de-selection.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Au centre : les liens de sélection »"><figcaption><p>Rubrique « Au centre : les liens de sélection »</p></figcaption></figure>

**À gauche : la pagination**

Les flèches de page entourent le numéro de la page courante et le nombre de pages (« 1 / 2 »). La pagination n'apparaît pas quand la liste est vide.

**Au centre : les liens de sélection**

« Sélectionner la page » sélectionne les lignes de la page affichée ; « Tout sélectionner (14) » sélectionne toutes les lignes de la liste filtrée, le nombre entre parenthèses étant leur total. Quand les lignes de la page sont sélectionnées, le premier lien devient « Désélectionner la page » ; quand toute la liste l'est, le second devient « Tout désélectionner (14) ».

**À droite : le compteur**

« 1 à 14 sur 14 » indique les lignes affichées et le total de la liste, par exemple « 1 à 14 sur 18 » quand la liste compte deux pages. Le compteur n'apparaît pas quand la liste est vide.

## Le bouton de création

<figure><img src="../../.gitbook/assets/1-cm9022-27-le-bouton-de-creation.png" alt="Fonctionnement d&#x27;une grille, Rubrique « Le bouton de création »"><figcaption><p>Rubrique « Le bouton de création »</p></figcaption></figure>

En bas à droite de la page, un bouton orange crée un nouvel élément ; son libellé est propre à chaque écran (« + Créer un panel », « + Créer un ticket », « + Créer un contact », « + Ajouter une société »…). Il reste affiché quand une ligne est sélectionnée : la barre de sélection s'ajoute alors au-dessus du pied de l'écran. Certains écrans ajoutent d'autres boutons à côté, ainsi qu'un petit bouton « ⋮ » (« Autres actions »), comme « Sociétés gérées » (voir la page « Champs dynamiques »).
