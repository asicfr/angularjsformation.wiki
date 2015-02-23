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


## Structure de base pour démarrer le développement d'une application Angularjs

    // S'isoler a l'aide d'une fonction anonyme auto executable pour ne pas poluer le contexte global
    (function() {
     
    	// Declarer un module en utilisant angular et necessitant global.services
    	angular.module('mymod', ['global.services']);
     
    })();

## Contrôleur et scope

Le contrôleur va permettre de porter le modèle en enrichissant le scope.  
Le scope doit être vu comme un contexte que la vue utilisera pour récupérer les données ou lancer des traitements.  
Le contrôleur est juste une fonction qu'Angularjs va appeler à chaque fois qu'une vue s'appuiera sur lui.  
Angularjs passera à la fonction contrôleur un nouveau scope.  

Il faut prendre l'habitude de stocker toutes vos variables locales dans une variable racine du scope.  
Ainsi on peut partir sur le code suivant pour créer un controleur :  


"use strict"; // Utiliser le mode strict globalement pour securiser le code et accelerer l'execution
 

    "use strict"; // Utiliser le mode strict globalement pour securiser le code et accelerer l'execution
     
    // S'isoler a l'aide d'une fonction anonyme auto executable pour ne pas poluer le contexte global
    (function() {
     
    	// Declarer les controleurs en tant que fonction javascript standard pour favoriser 
    	// la completion dans les ide et simplifier la comprehension du code javascript
    	var myCtrl = function($scope, $http, myService) { // 
    	  $scope.text = myService.publicVar;
    	};
     
    	// Definir explicitement les dependances nécessaires au controleur pour etre insensible a la minification
    	myCtrl.$inject = ['$scope', '$http', 'myService']; // , 'myService'
     
    	// Recuperer un module a l'aide de son nom sans poluer le contexte global de variables inutiles
    	angular.module('mymod').controller('myctrl', myCtrl);
     
    })();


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


Exemple d'include : 

    // index.html :
    <div data-ng-controller="mycontroller">
      <div data-ng-include="templateurl"></div>
    </div>
     
    // app.js : 
    angular.module('mymod', []).controller('mycontroller', ['$scope', function($scope) {
        $scope.templateurl = 'template1.html';
    }]);
     
    // template1.html :
    Content of template1.html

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

## Filtre

AngularJS permet d'appliquer des post-traitements sur les données à afficher afin par exemple de forcer le texte en majuscule, ou en filtrant certains items suivant un critère.  
La méthode est simple, il siffut d'utiliser le caractère « | » suivi de la fonction qui transforme la donnée.  
Ex : 

<code>
<ul ng-repeat="personne in annuaire | orderBy: 'nom' ">  
   <li>{{personne.nom | uppercase}}</li>  
</ul>
</code>


AngularJS contient de base un certain nombre de filtres : 
* date
* monnaie 
* nombre
* minuscules
* nombre maximum d’éléments
* recherche
* tri

Il est aussi possible de créer son propre filtre en suivant le modèle ci-dessous : 
'''
myApp.filter('monFiltre', function () {
  return function (elem, param1, param2) {
    var out = '';
    ...
    return out;
  }
});
<li ng-repeat="nb in nbs | monFiltre">
  {{ number }}
</li>
'''

Exercices : 
* créer un contrôleur contenant la liste des nombres suivants : 
** 35, 10, 100, 25, 80, 41, 60, 11, 17, 20  
* afficher cette liste dans la vue dans l'ordre en utilisant un filtre fourni avec Angularjs  
* [variante #1]() créer votre propre filtre pour n'afficher que les éléments inférieurs à 50  
* [variante #2](http://jsfiddle.net/asicfr/nmxbnq7s/) créer votre propre filtre pour n'afficher que les éléments inférieurs à un paramètre passé au filtre  
* [variante #3](http://jsfiddle.net/asicfr/ct17vhfe/) faites porter la fonction de filtre par le contrôleur  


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


## Vues et routes


## Service

    "use strict"; // Utiliser le mode strict globalement pour securiser le code et accelerer l'execution
     
    // S'isoler a l'aide d'une fonction anonyme auto executable pour ne pas poluer le contexte global
    (function() {
     
    	// déclaration d'un module dedie aux services
    	angular.module('global.services', []);
     
    	// Declarer les services en tant que fonction javascript standard pour favoriser 
    	// la completion dans les ide et simplifier la comprehension du code javascript
    	var myService = function($http) {
    	  var privateVar = "inaccessible de l'exterieur";
    	  this.publicVar = "accessible de l'exterieur";
    	};
     
    	// Definir explicitement les dependances nécessaires au service pour etre insensible a la minification
    	myService.$inject = ['$http'];
     
    	// rattacher le service au module
    	angular.module('global.services').service('myService', myService);
     
    })();

## Ajax et promesses



## Factory



## Directive

    (function() {
        "use strict"; // Utiliser le mode strict globalement pour securiser le code et accelerer l'execution
     
        // definir un module dedié pour les directives
        angular.module('global.directives', []);
     
        // Declarer les directives en tant que fonction javascript standard pour favoriser
        // la completion dans les ide et simplifier la comprehension du code javascript
        var myDirective = function() {
            // fonction link de la directive
            var mylink = function(scope, element, attrs) {
                // cette étape post link permet d'avoir accès à l'élement html sur lequel porte la directive,
                // aux attributs de la directive ... 
                element.addClass("myStyle"); // ajoute un style sur l'element
            };
     
            // fonction controleur de la directive
            var mycontroller = function($scope) {
                $scope.myvalue = Math.random().toString(36).replace(/[^a-z]+/g, '').substr(0, 5);
            };
            mycontroller.$inject = ['$scope']; // injection explicite des dépendances, obligatoire avec ng-strict-di app
     
            // on renvoie la definition de la directive
            return {
                restrict: "AE", // utilisable en tant qu'attribut ou à l'aide d'un élement html (tag)
                scope: {}, // utilisez toujours un scope privé pour la directive afin de l'isoler
                template: "service result : {{myvalue}}", // template inline, utiliser plutot un template externalisé
                link: mylink, // declare post link fonction
                controller: mycontroller // declare controller fonction
            };
        };
     
        // rattacher la directive au module
        angular.module("global.directives").directive("myDirective", myDirective);
     
    })();


## Intercepteur

## Gestion des évenements


## Exemple complet d'application et directive avec mapping des fonctions métiers :[modifier]
    
    (function() {
        "use strict";
     
        // module principal avec une dépendance : global.directives
        angular.module("myApp", ['global.directives']);
     
        // controleur principal
        var myCtrl = function($scope) {
            $scope.myCtrlValue = "my ctrl value";
     
            // 1ere fonction
            $scope.myCtrlFunction1 = function() {
                console.log("call myCtrlFunction1");
                return "my Ctrl Function 1";
            };
     
            // 2eme fonction
            $scope.myCtrlFunction2 = function() {
                console.log("call myCtrlFunction2");
                return "my Ctrl Function 2";
            };
        };
        myCtrl.$inject = ['$scope']; // définition explicite des dépendances, obligatoire en mode ng-strict-di
        angular.module("myApp").controller("myCtrl", myCtrl);
     
        // -------------------------------------------------------------------------------------------
        // module des directives
        angular.module('global.directives', []);
     
        // my directive
        var myDirective = function() {
            // link function for the directive
            var mylink = function(scope, element, attrs) {
                element.addClass("myStyle"); // ajoute un style sur l'element html
                if (attrs.declareService) { // check attributs
                    console.log("declare-service=" + attrs.declareService);
                } else {
                    console.log("declare-service=empty");
                }
            };
     
            // controleur de la directive        
            var mycontroller = function($scope) {
                if ($scope.callThat) {
                    $scope.myvalue = $scope.callThat();
                } else {
                    $scope.myvalue = "binding function not found";
                }
            };
            mycontroller.$inject = ['$scope']; // définition explicite des dépendances, obligatoire en mode ng-strict-di
     
            // return la definition de la  directive 
            return {
                scope: { // scope privé avec le binding des fonctions externes et des valeurs
                    'callThat': '&declareService', // fonction externe
                    'ctrlInfo' : '=declareVariable' // variable externe
                },
                template: "service result : {{myvalue}} - <input type='test' ng-model='ctrlInfo' />", // template en ligne
                link: mylink, // declare link fonction
                controller: mycontroller // declare controller fonction
            };
        };
     
        // lie la directive au module des directives
        angular.module("global.directives").directive("myDirective", myDirective);
     
    })();