#Angular

###Concepts
####Data-Binding
One true source of data
What this means is, imagine having a variable `count` in a controller. We display this count in the view anf if the count changes in the back, the view is automatically updated, without having to manually inject it or refreshing the page.

Angular **binds** the variable in the controller and the view.


####Dependency Injection
Each module we build is injected into out main application module to create the final product.


####Directives
Bascially applying features to our views. 
Help Angular manipulate the DOM [view].


##Setting Up An Pure Angular App

<br>

	//Name of our app
	angular.module('firstApp', [])  //Main Module
	  
	  .controller('mainController', function () {
	
	    //bind this to the vm (view-model)
	    var vm = this     //Everything initialized with vm is available in this controller and is bound to it
	
	    //define variables and objects on this
	    //this lets them be available to our views
	
	    //define a basic variable
	    vm.message = 'Hello. How art thou?'
	
	    //defining a list of items
	    vm.computers = [
	      { name: 'Mackbook Pro', color: 'Silver', nerdness: 7 }
	    , { name: 'Yoga 2 Pro' , color: 'Gold', nerdness: 5 } 
	    , { name: 'Chromebook', color: 'Black', nerdness: 5 }
	    ]
	
	})
	

**So far we have**:

* Created our main module called firstApp
* Created a controller called mainController
* information in this controller will be bound to itself using vm
* Created a variable called message
* Created a list of items called computers 


###Set Up the HTML

#####1. Add all the sources for css, the js script, etc
#####2. Attributing different parts of the html tag to different apps
	
		<body class="container" ng-app="firstApp" ng-controller="mainController as main"> 
	
	
This means that the body of the html comes from the `FirstApp` and uses the `mainController to get data`

#####Creating a table and retrieving data from the controller using `ng-repeat`

	<table class="table table-bordered">
	      <thead>
	        <tr>
	          <td>Name</td>
	          <td>Color</td>
	          <td>Nerd Level</td>
	        </tr>
	      </thead>
	      <tbody>
	        <tr ng-repeat="computer in main.computers">
	            <td>{{ computer.name }}</td>
	            <td>{{ computer.color }}</td>
	            <td>{{ computer.nerdness }}</td>
	        </tr>
	      </tbody>  
	    </table>


#####Input text dynamically: uses `ng-model`

	
		<input type="text" class="form-control" ng-model="main.message">
		
		
####Adding Dynamically Into a Table
In the `app.js`
	
	 //Info that comes from our form
	    vm.computerData = {} //empty object
	
	    vm.addComputer = function() {
	      vm.computers.push({
	        name: vm.computerData.name
	      , color: vm.computerData.color
	      , nerdness: vm.computerData.nerdness
	      })
	
	      vm.computerData = {}
	    }
	    
We create an empty [input] object called `vm.computerData`. <br>
This will store the info being entered dynamically.
The function `vm.addComputer` pushes this data to the `computers` table that we already have.<br>
Then it clears the input object

In the `index.html`

	<form class="form-inline" ng-submit="main.addComputer()">
	    <input type="text" class="form-control" placeholder="Mackbook" ng-model="main.computerData.name">
	    <input type="text" class="form-control" placeholder="Silver" ng-model="main.computerData.color">
	    <input type="text" class="form-control" placeholder="8" ng-model="main.computerData.nerdness">
	
	    <button type="submit" class="btn btn-success">Add</button>
	  </form>
	  
	  
We are using the `ng-model` to input data into out input object, the `computerData` <br>
We use `ng-submit` directive for "submitting" the info we have.  <br>
It binds the angular expressions. It calls the `main.addComputer()` function on clicking.

Button-type="submit" is a bootstrap button.




##Node + Angular


#####The tree structure is as follows:

-public/

-----views/

--------- pages/ --> the pages that will be injected into the main layout


-----index.html // main layout

-----js/

-package.json

-server.js



#####Create the standard index.html with bootstrap and all that jazz.
 The base url is: 

	<!-- set the base path for angular routing -->
	<base href="/">
	
So wheneven an anchor is added, it will be from the base. 

In this case, it will be `localhost:8080/anchor`


####In app.js
We create an angular module called routerApp [appname], and define all the controllers [almost one controller per page] like so: 

		angular.module('routerApp', [])
		
		  //############### INDEX CONTROLLER
		  .controller('mainController', function () {
		
		    var vm = this
		
		    vm.bigMessage = 'This is a big message. \n You can tell.'
		
		  })
		
		//==================================================================
		  //############### HOME PAGE CONTROLLER
		  .controller('homeController', function () {
		
		    var vm = this
		
		    vm.message = "This is the home page"
		  })
		
		//==================================================================
		//############### ABOUT PAGE CONTROLLER
		  .controller('aboutController', function () {
		
		    var vm = this
		
		    vm.message = "This is the about page"
		  })
		
		//==================================================================
		//############### CONTACT PAGE CONTROLLER
		  .controller('contactController', function () {
		
		    var vm = this
		
		    vm.message = "This is the contact page"
		  }) 
		  
		  
		  
####In the index.html:
We let the index.html know what the default controller is to use. 

	<body class="container" ng-app="routerApp" ng-controller="mainController as main">
	
	

###Injecting Pages in the Main Layout

We need to defined the routes that will get used for each page. We need to inject these views. We do this using `$routeProvider` and `.when()`


What this essentially is, "when" "this url is visited", do "xyz"
	
	.when('/', {
	        templateUrl: 'views/page/home.html'
	      , controller: 'homeController'
	      , controllerAs: 'home'
	      })
	      
	      
When, "base url : `http://localhost:8080`" is visited, load the view [template file] `views/page/home.html`, which will use `homeController` and we will reference this whole thing as `home` in the index or whereever. 

So the code is (in app.routes.js):

	angular.module('routerRoutes', ['ngRoute'])
	
	  .config(function ($routeProvider, $locationProvide) {
	    $routeProvider
	
	      .when('/', {
	        templateUrl: 'views/page/home.html'
	      , controller: 'homeController'
	      , controllerAs: 'home'
	      })
	
	      .when('/about', {
	        templateUrl: 'views/page/about.html'
	      , controller: 'aboutController'
	      , controllerAs: 'about'
	      })
	
	      .when('/contact', {
	        templateUrl: 'views/page/contact.html'
	      , controller: 'contactController'
	      , controllerAs: 'contact'
	      })
	
	    $locationProvide.html5Mode(true)
	  })
	  
	  
By default, AngularJS will route URLs with a hashtag. For example, Angular will have
`http://example.com/`, `http://example.com/#/about`, and `http://example.com/#/contact`.


It is very easy to get clean URLs and remove the hashtag from the URL.


There are 2 things that need to be done.


1. Configuring $locationProvider
2. Setting <base> in the <head> of our document for relative links



###Injecting Route Into Main App

**In the app.js**

	angular.module('routerApp', ['routerRoutes'])
	
Because our router module is called `routerRoutes`. We pass that into this app. 

###Configuring the Views

In our template views, we add the following

	pages/home.html
		<div class="jumbotron text-center">
			<h1>Home Page</h1>
			<p>{{ home.message }}</p>
		</div>

		
	pages/about.html
		<div class="jumbotron text-center">
			<h1>About Page</h1>
			<p>{{ about.message }}</p>
		</div>

		
	pages/contact.html
		<div class="jumbotron text-center">
			<h1>Contact Page</h1>
			<p>{{contact.message }}</p>
		</div>
		
	
	
We call the variables w.r.t the controller names we defined in the `app.routes`, `controllerAs`
	
	
By then end of this, we have a single page app with 3 different views!


###Making things pretty

Finally, adding animations to our entrance and exits of pages. 

This is done using the `ngAnimate` module.
So we add this to our main app by adding it in the list of dependencies like so

	angular.module('routerApp', ['routerRoutes', 'ngAnimate'])


ngAnimate will add and remove CSS classes to different Angular directives based on if they are
entering or leaving the view. This happens automatically without us needing to configure anything.
The classes that are added and removed automatically when we load up our site are .ng-enter or
.ng-leave. These are applied to the div where we apply the ng-view directive. We won’t see these
yet, but if you go into your browser inspector when you are clicking between pages, you’ll see the
.ng-enter and .ng-leave classes being applied.

Then we link a new stylesheet called the `animate.css`

And do some css stuff to these files and we have awesome animations at hand! :D
	
	
	
	
	
