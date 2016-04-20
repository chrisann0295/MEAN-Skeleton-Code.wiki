###Authentication

	
<br>


####Grabbing the jsonwebtoken library

	var jwt = require('jsonwebtoken')

This library helps make, encode and decode tokens into a json format.
	
####We Create a Secret To Create Tokens With
This is a secret our app will use to create tokens for our api

	var superSecret = 'ilovescotchscotchyscotchscotch'
	
####Create a sample user

Send a `POST` request to `http://localhost/api/users` with the following params:

* name : Chris
* username : chrisann
* password : soopersecret


**Now we have a user named chris with login info in our database**

<br>

============

###Authenticating a User & Giving them a Token

So we know that, to access our api, the call to the api [POST, GET, DELETE]should contain a legit token. Only then we know that the user trying to access the api is authenticated.

How do we authenticate a user?

1. We check if the user exists in our database
2. If they do, then check for the user's password
3. If password is right, it is a legit user, so we provide them with a token


####Code for authenticating user and provinding them a token

We create a route for `http://localhost/api/authenticate`. This is done before the middleware for authentication. 

So we use the `apiRouter` and create a new route. 

		apiRouter.post('/authenticate', function (req, res) {
		  
		  //find the user
		  //select the name, username and password explicitly
		  
		  User.findOne({
		    username: req.body.username
		  }).select('name username password').exec(function (err, user) {
		
		    if (err) throw err
		
		    if (!user) {
		      res.json({
		        success: false
		      , message: 'Authentication Failed! User not found!'
		      })
		
		    } else if (user) {
		       //Check if password matches
		       
		      var validPassword = user.comparePassword(req.body.password)
		      
		      if (!validPassword) {
		        res.json({
		          success: false
		        , message: 'Authentication Failed! Wrong Password'
		        })
		      } else {
		        //User is found and password is right
		        //Create a token
		        var token = jwt.sign({
		          name: user.name
		        , username: user.username
		        }, superSecret, {
		          expiresInMinutes: 1440
		        })
		
		
		        //return the token as json
		        res.json({
		          success: true
		        , message: 'Enjoy your token!! :D'
		        , token: token
		        })
		      }
		  	}
		
		})
	  })
	  
	  
So now, a legit user has a token.

Why did we need a token? To make calls to the api. 

So now we need to add a check [middleware]for token before anyone tried to access the api

###Route Middleware to Protect API Access Routes
Our api router is the 

	api.Router
	
Right now, the program for api routing is so:

1. Get instance of an express router called apiRouter 
	
		var apiRouter = express.Router()
2. Authentication and token assignment: `http://localhost/api/authenticate` <br>
	This is where the user info is passed in and if validated, user is given a token
	
3. Authentication of the token using a middleware. What we are gonna implement
4. Access to the rest of the api routes like:

	* **POST & GET** on `http://localhost:8080/api/users`
	* **GET, PUT & DELETE** on `http://localhost:8080/api/users/:user_id`
	* More api routes that might be needed.


###Implementing Step 3: Middleware for Authenticating Token

	apiRouter.use(function(req, res, next) {
	  console.log('Somebody came to our appp! Wohooooo!')
	
	  //checking the header or url parameters or post parameters for token
	
	  var token = req.body.token || req.param('token') || req.header['x-access-token']
	
	  //if there is a token, decode it
	  if (token) {
	
	    //verify the secret and check the expiration
	    jwt.verify(token, superSecret, function (err, decoded) {
	      if(err) {
	        return res.status(403).send({
	          success: false
	        , message: 'Failed to authenticate the token! GO AWAY HACKER!'
	        })
	      } else {
	        //If the token is verified
	          req.decoded = decoded
	
	          next()
	      }
	    })
	  } else {
	
	      //There is no token passed
	      //Return a HTTP response of access forbidden : 403 
	      return res.status(403).send({
	        success: false
	      , message: 'No Token Provided.'
	      })
	  }
	
	  //Authentication of token done
	})


**
- We check the header, url and x-access-token for a token. <br>
- If we find one, we authenticate it. <br>
- If successfully authenticated, next() i.e., use can access the api methods.<br>
- If not, go away.
**

<br>

====

###Now.

####API is accesible if you pass in token as:
* **A url:** `GET` http://localhost:8080/api/users?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoiQXZpbmFzaCIsInVzZXJuYW1lIjoibmFzaCIsImlhdCI6MTQzNTM1MTg4MywiZXhwIjoxNDM1NDM4MjgzfQ.mO0je-gEqoPuUyjFOiL9kJhvsmiqrmW7Lz8hk99h2CI 


* **In the header** as a x-access-token 


####Route To Get My [User] Info

We add an api endpoint route, GET on `http://localhost:8080/api/me?` 

		apiRouter.get('/me', function (req, res) {
		  res.send(req.decoded)
		})

This will return something like this:

	{
	  "name": "Chris",
	  "username": "chrisann",
	  "iat": 1435351883,
	  "exp": 1435438283
	}

But the token has to be passed in here, maybe in the header or in the url, so that the user has acccess to api [because the middle ware checks that].