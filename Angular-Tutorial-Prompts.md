* In order for your Angular application to work, we will have to initialize the application in our HTML file and to do so we attach a specific attribute to a DOM element where we want our Angular application to appear. `ng-app` is commonly given as an attribute to either `<html>` or `<body>` element, but for the purposes of our tutorial we will attach it to the `<html>` element. Please give `ng-app` the value of `myApp`.

* The application is a JavaScript file so in our **app.js** editor we provided you will with starter code

* Angular is best known for its two-way data binding and as an example we will explore Angular `models`. In the `<body>`, create an `<input>` element with an attribute of `ng-model` and a value of `movie`. Angular references data with a particular syntax, `{{DATA_REFERENCE}}` (double curly braces). This displays the content declared within Angular attribute also known as **directives**. Directives are identified in the HTML document with the `ng-`.

* Following the [coding style](https://github.com/johnpapa/angular-styleguide) when creating a `module` in the **app.js**, we will be making a `controller`

* We will display two-way data binding with the use of a `controller` instead of using `ng-model`.  In your `controller`, make sure that your function takes in `$scope`, and set `$scope.name` equal to your name. Angular **services** are generally identified as variables with dollar signs before them, i.e. `$scope` or `$http`. The services are objects and functions that Angular provides for functionality that a developer would use on a regular basis. For Angular, `$scope` is an object that refers to the application model. This is a very broad defintion of scope, 



https://github.com/angular/angular.js/wiki/Understanding-Scopes