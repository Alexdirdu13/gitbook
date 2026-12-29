# Clés API

{% hint style="info" %}
**Où le trouver :** Menu **API**, section **Clés API**
{% endhint %}

{% hint style="success" %}
**En bref** — Cette section vous permet d'obtenir et de révoquer les clés propres à votre abonnement qui donnent accès aux API Ingeneo Compta : la « Clé complète » et la « Clé en lecture seule ».

* Pour produire ou changer la clé complète : dans le bloc « Clé complète », bouton \[Générer une nouvelle clé], puis confirmez ; la clé précédente est révoquée.
* Pour donner un simple droit de consultation à un prestataire : dans le bloc « Clé en lecture seule », bouton \[Générer une nouvelle clé], puis relevez la clé avec le pictogramme « œil barré ».
* Pour révoquer une clé : bouton \[Supprimer la clé] du bloc concerné.
{% endhint %}

Le menu « API » ouvre un écran titré « API, connecteurs et données externes ». Sa liste de gauche comporte deux groupes : « API INGENEO COMPTA », qui contient « Clés API », et « SERVICES EXTERNES », qui contient « Connecteurs » et « Données externes ». La section « Clés API » vous permet d'obtenir et de révoquer les clés qui donnent accès aux API Ingeneo Compta. Elle en propose deux, présentées dans deux blocs : la « Clé complète » et la « Clé en lecture seule ». Chaque bloc porte une pastille d'état, « Active » lorsque la clé existe.

Le pied de l'écran, commun à toutes les sections, rappelle à gauche l'état des clés (« Clé complète : active », « Clé en lecture seule : active ») et propose à droite un bouton d'accès à la documentation de l'API.

<figure><img src="../../.gitbook/assets/42-cm840.png" alt="Écran Clef abonné API"><figcaption><p>Écran « Clef abonné API » de la nouvelle interface</p></figcaption></figure>

Ces clés sont propres à votre abonnement : elles ne se saisissent pas, le logiciel les produit lui-même lorsque vous cliquez sur le bouton de génération. L'écran ne comporte d'ailleurs aucun bouton d'enregistrement.

## Bloc « Clé complète »

<figure><img src="../../.gitbook/assets/42-cm840-11-cle-api-acces-complet.png" alt="Clef abonné API, Rubrique « Clé API (accès complet) »"><figcaption><p>Rubrique « Clé API (accès complet) »</p></figcaption></figure>

Le bloc s'ouvre sur la phrase « Cette clé, propre à chaque abonné, donne accès à l'ensemble des API Ingeneo Compta, en lecture et en écriture. En générer une nouvelle révoque la précédente ; la supprimer bloque les accès par API. »

La clé en cours est masquée. Elle n'est pas modifiable : vous ne pouvez ni la saisir, ni la corriger.

Le pictogramme « œil barré » placé à côté de la clé l'affiche en clair, ce qui vous permet de la relever pour la communiquer à l'outil qui appellera les API ; un second clic la masque de nouveau. Cette commande est purement visuelle : elle ne modifie ni n'enregistre rien.

Les boutons \[Générer une nouvelle clé] et \[Supprimer la clé] figurent dans le bloc.

## Bloc « Clé en lecture seule »

<figure><img src="../../.gitbook/assets/42-cm840-12-cle-api-lecture-seule.png" alt="Clef abonné API, Rubrique « Clé API (lecture seule) »"><figcaption><p>Rubrique « Clé API (lecture seule) »</p></figcaption></figure>

Le bloc s'ouvre sur la phrase « Une clé supplémentaire, à confier à un prestataire qui ne doit que consulter les données de Ingeneo Compta, sans pouvoir les modifier ni les supprimer. En générer une nouvelle révoque la précédente ; la supprimer bloque les accès de ce prestataire. »

Ce bloc se présente et se comporte comme le précédent : la clé y est masquée, elle n'est pas modifiable, et le même pictogramme « œil barré » l'affiche puis la masque. Il porte les mêmes boutons, \[Générer une nouvelle clé] et \[Supprimer la clé].

Cette seconde clé est celle que vous confiez à un prestataire à qui vous ne voulez donner qu'un droit de consultation : toute demande qui ne serait pas une simple lecture est refusée lorsqu'elle est présentée avec cette clé.

## Générer et supprimer une clé

<figure><img src="../../.gitbook/assets/42-cm840-13-la-barre-d-actions-de-bas-d-ecran.png" alt="Clef abonné API, Rubrique « La barre d&#x27;actions de bas d&#x27;écran »"><figcaption><p>Rubrique « La barre d'actions de bas d'écran »</p></figcaption></figure>

Chacun des deux blocs porte deux boutons :

bouton **\[Générer une nouvelle clé]** : il produit la clé du bloc, et c'est également par lui que vous la changez.

bouton **\[Supprimer la clé]** : il révoque la clé du bloc. La clé complète ou la clé en lecture seule se révoque ainsi séparément.

Chacune de ces quatre commandes dépend d'un droit qui lui est propre : selon les droits accordés à votre code utilisateur, l'une d'elles peut donc manquer alors que les autres sont présentes. Leur affichage ne dépend en revanche pas de l'existence d'une clé. Lorsque la clé correspondante n'existe pas, la commande de suppression ne supprime rien : elle vous signale que vous ne disposez d'aucune clé de ce type.

Lorsqu'une clé existe déjà, la génération d'une nouvelle clé révoque la précédente : la fenêtre de confirmation vous le rappelle.
