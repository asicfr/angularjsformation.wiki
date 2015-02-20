# Formation Angularjs


## Les bases javascript
voir powerpoint 

## Principes d'angularjs

Le framework Angularjs est un stack complète javascript fonctionnant dans les navigateurs modernes.  
Il est basé sur les éléments suivants :
* les SPA (Single Page Application)
* le pattern MVC / MVVM (Model View ViewModel ou visual Object) pour dissocier le dom de la logique de l'application
* un data binding bi-directionnel entre la vue et le modèle

Avec Angularjs seul il vous est possible de créer de A à Z une application complète mettant en oeuvre l'essentiel des fonctionnalités du Web.  

Faisons un tour sur le site d'angularjs afin de voir les ressources qu'il offre :
[Site d'angularjs](https://angularjs.org/)


## structure de base pour démarrer le développement d'une application Angularjs


## Contrôleur et scope

Le contrôleur va permettre de porter le modèle en enrichissant le scope.  
Le scope doit être vu comme un contexte que la vue utilisera pour récupérer les données ou lancer des traitements.  
Le contrôleur est juste une fonction qu'Angularjs va appeler à chaque fois qu'une vue s'appuiera sur lui.  
Angularjs passera à la fonction contrôleur un nouveau scope.  

Il faut prendre l'habitude de stocker toutes vos variables locales dans une variable racine du scope.  
Ainsi on peut partir sur le code suivant pour créer un controleur :  

## Vue
La vue s'appuie sur une structure Html enrichie.  
Pour une application simple, pas besoin de manipuler le dom en utilisant Jquery par exemple.  
La plupart du temps, il vous suffit d'utiliser des directives :  
    data-ng-*
des double accolades :  
    {{ maVariable }}
et des expressions comme valeur pour ces directives et ces accolades.  
L'intérêt est déjà de ne pas avoir à gérer
Avec ces éléments, il va être simple de gérer l'affichage et la manipulation de données de complexité moyenne.  
Avec ces différents éléments, vous allez ainsi définir directement dans la vue quelles données de votre modèle vous souhaitez utiliser, angularjs se chargera du reste en synchronisant ce modèle et la vue (binding bi-directionnel).  

Exercices : 
* créer un compte sur jsfiddle.net OU partir sur bracket OU eclipse (pas trop conseillé) OU yeoman (long)
* forker l'exemple de base : [structure de base](http://jsfiddle.net/asicfr/kotvLmt4/)
** détaillons ensemble le code de cette structure
* créer un contrôleur
* ajouter au scope une propriété pour renseigner votre prénom
* afficher cette donnée dans un champ texte modifiable et dans un bloc d'affichage avec accolades
* [variante #1](http://jsfiddle.net/asicfr/6xLLxzdk/) ajouter un 2eme champ pointant sur le prénom
* [variante #2](http://jsfiddle.net/asicfr/5pxwu3k1/) ajouter dans la vue un autre bloc géré par le contrôleur 
* [variante #3](http://jsfiddle.net/asicfr/tz3f1psL/) utiliser une fonction javascript pour afficher le prenom dans les accolades


## Injection, isolation etc.

Tout composant d'angularjs est défini à travers une clé.  
Cette clé est utilisée ensuite pour récupérer le composant depuis un autre composant.  
Par exemple, dans l'exercice précédent, "$scope" est explicitement déclaré comme dépendance de notre contrôleur.  
On pourrait utiliser une syntaxe plus simple sans donner explicitement la clé de cette dépendance.  
Angularjs se débrouille alors aec le nom de la variable, mais cela ne fonctionne plus dès lors que l'on minifie notre code.  

Exercices : 
* récupérer d'autres dépendances ???

Pour éviter les conflits, mieux protéger votre code et le rendre portable et facile à maintenir, il faut :
* utiliser les IIFE
* ne pas utiliser de variable global à part angular



## Les tests unitaire
### modèle de code


## Vues et routes
### modèle de code

## Service
### modèle de code

## Ajax et promesses


## Filtre
### modèle de code

## Factory
### modèle de code

## Directive
### modèle de code

## Intercepteur

## Gestion des évenements