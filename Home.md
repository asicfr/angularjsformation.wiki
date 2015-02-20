# Formation Angularjs


## bases javascript
voir powerpoint 

## principes d'angularjs (mvvm / visual object - spa)

Le framework Angularjs est un stack complète javascript fonctionnant dans les navigateurs modernes.  
Il est basé sur les éléments suivants :
* les SPA (Single Page Application)
* le pattern MVC / MVVM (Model View ViewModel ou visual Object) pour dissocier le dom de la logique de l'application
* un data binding bi-directionnel entre la vue et le modèle

Avec Angularjs seul il vous est possible de créer de A à Z une application complète mettant en oeuvre l'essentiel des fonctionnalités du Web.  

Faisons un tour sur le site d'angularjs afin de voir les ressources qu'il offre :
[[https://angularjs.org/]]


## structure de base pour démarrer le développement d'une application Angularjs


## ctrl et scope

Le contrôleur va permettre de porter le modèle en enrichissant le scope.  
Le scope doit être vu comme un contexte que la vue utilisera pour récupérer les données ou lancer des traitements.  
Le contrôleur est juste une fonction qu'Angularjs va appeler à chaque fois qu'une vue s'appuiera sur lui.  
Angularjs passera à la fonction contrôleur un nouveau scope.  

Il faut prendre l'habitude de stocker toutes vos variables locales dans une variable racine du scope.  
Ainsi on peut partir sur le code suivant pour créer un controleur :  


### modèle de code


## vue
La vue s'appuie sur une structure Html enrichie.  
Pour une application simple, pas besoin de manipuler le dom en utilisant Jquery par exemple.  
La plupart du temps, il vous suffit d'utiliser des directives :  
    data-ng-*
des double accolades :  
    {{ maVariable }}
et des expressions comme valeur pour ces directives et ces accolades.  

Avec ces éléments, il va être simple de gérer l'affichage et la manipulation de données de complexité moyenne.  
Avec ces différents éléments, vous allez ainsi définir directement dans la vue quelles données de votre modèle vous souhaitez utiliser, angularjs se chargera du reste en synchronisant ce modèle et la vue (binding bi-directionnel).  

1er exercice : 
* créer un compte sur jsfiddle.net OU partir sur bracket OU eclipse (pas trop conseillé)
* forker l'exemple de base : [[http://jsfiddle.net/asicfr/kotvLmt4/ | base]]
** détaillons ensemble le code de cette structure
* créer un contrôleur
* définissez y votre modèle contenant votre prénom
* afficher cette donnée dans un champ texte modifiable
* [[http://jsfiddle.net/asicfr/6xLLxzdk/ | variante #1]] ajouter un 2eme champ pointant sur le prénom
* [[http://jsfiddle.net/asicfr/5pxwu3k1/ | variante #2]] ajouter dans la vue un autre bloc géré par le contrôleur 
* [[http://jsfiddle.net/asicfr/tz3f1psL/ | variante #3]] utiliser une fonction javascript pour afficher dans les accolades le prenom, et ajouter des traces dans cette fonction



## Injection, isolation 

Best practices pour éviter les conflits, mieux protéger votre code et le rendre portable et facile à maintenir.




## les tests unitaire
### modèle de code


## vues et routes
### modèle de code

## service
### modèle de code

## ajax et promesses


## filtre
### modèle de code

## factory
### modèle de code

## directive
### modèle de code