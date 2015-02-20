# Formation Angularjs


## bases javascript
## principes d'angularjs (mvvm / visual object - spa)

Le framework Angularjs est un stack complète javascript fonctionnant dans les navigateurs modernes.  
Il est basé sur les éléments suivants :
* les SPA (Single Page Application)
* le pattern MVC / MVVM (Model View ViewModel ou visual Object)
* un data binding bi-directionnel entre la vue et le modèle


## vue
La vue s'appuie sur une structure Html enrichie.  
Pour une application simple, pas besoin de manipuler le dom en utilisant Jquery par exemple.  
En utilisant les directives :
    data-ng-*
et les double accolades :
    {{ maVariable }}
fournies par Angularjs, il va être simple de gérer l'affichage et la manipulation de données de complexité moyenne.  
Avec ces différents éléments, vous allez ainsi définir directement dans la vue quelles données de votre modèle vous souhaitez utiliser, angularjs se chargera du reste en synchronisant ce modèle et la vue (binding bi-directionnel).  

1er exercice : 
* créer un contrôleur
* définissez y votre modèle contenant votre prénom
* afficher cette donnée dans un champ texte modifiable


## ctrl et scope
### modèle de code


## isolation du code, best practices



## les tests unitaire
### modèle de code
## service
### modèle de code
## filtre
### modèle de code
## factory
### modèle de code
## routing
### modèle de code
## directive
### modèle de code
