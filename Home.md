Welcome to the AngularArrows wiki!

**FUNCKY!**

# Learning Goals for AngularArrows Tutorial

- In HTML file add 'ng-app' to <html>
- create app.js
- 'app.js' links 'ng-app' to application
- create 'angular.module' with name 'myApp' with empty injection dependency array as the second parameter
- create a directive within the HTML file using 'ng-model ='name' with value of {{name}} for a HTML <input> //displays 2 way data binding at the easiest level.
- Create 'ng-controller' in another file
- In this ng-controller, we're going to show 2 way data binding as well, but in this ng-controller we need to add a submit button on the html doc so the user can submit their name to the controller. (should talk about $scope or any other services here).
- Create an AngularJS 'factory' in another JavaScript file and inject '$http' service dependency. This is going to do a get request from the omdbapi.  
- Because we already had them do a ng-submit in the html, all we need to do is change it to their favorite movie, once they submit it, it should do a get request.
- In the 'ng-controller', manipulate the data from the 'factory'. to print out the year the movie came out.
- Learn to inject 'ui-router' as a dependency on the HTML file and 'app.js', to use the partial view.
- Create 1 partial HTML
- Use 'ui-router' to display partial HTML

* http://www.omdbapi.com/