###API Routing: CRM


###CRUD methods on 'User' model

Method| CRUD Equivalent
------| -------------
POST | CREATE
GET | READ
PUT | UPDATE
DELETE | DELETE


####Routing when requests come in from urls like:
######from http://localhost:8080/api/users

When a website is gonna be using the api, they will access this above url and send a POST method with the user name, username and password. 

	apiRouter.route('/users')

####1. Create User: POST

`POST: create users`

`Create a user (accessed at POST http://localhost:8080/api/users)`

	.post(function(req, res) {

	//Create a new instance of the User model

    var user = new User()

    //Set user details that comes fromt the request
    user.name = req.body.name
    user.username = req.body.username
    user.password = req.body.password

    //Save the user and check for errors
    user.save(function(err) {
    
    	//Duplicate entry
    	if (err) {
       	if(err.code === 11000)
        	return res.json({success: false, message: "A user with that username already exisits!"})

        else
          return res.send(err)
      }

    	res.json({message: 'User created!'})
    	})
    })
    
Response will be like:
	
	{
		"message": "User created!"
	}
 
####2. Get all users: GET

When an aplication wants the list of all users, they will do a **GET** on `/users`

`GET: Get users accessed at GET http://localhost:8080/api/users`

	.get(function (req,res) {

    	User.find(function (err,users) {
      		if (err) res.send(err)
      			res.json(users) //return the users
      	})
    })
 
 This returns a json string of all users in the db like:
 

	[
		{
			"_id": "557f9db432628be54632fef0",
			"username": "chrisann",
			"name": "Chrisanda",
			"__v": 0
		},
		{
			"_id": "55806305927c9e4296ac735c",
			"username": "usertwo",
			"name": "User",
			"__v": 0
		}
	]
    
####4. Get user by id: GET 

For this we need to define a new route such that the user id can be passed in as a param.
Like so: `http://localhost:8080/api/users/:user_id`


Define the router: 
	
	apiRouter.route('/users/:user_id')
	
###### GET by user_id

	 .get(function (req, res) {
	    User.findById(req.params.user_id, function (err, user) { //findById is a mongoose fn
	      if (err) res.send(err)
	
	      res.json(user)
	    })
	  })
	  

Request **GET** on: `http://localhost:8080/api/users/557f9db432628be54632fef0`

Response:

	{
		"_id": "557f9db432628be54632fef0",
		"username": "chrisann",
		"name": "Chrisanda",
		"__v": 0
	}
	
####5. Update by user_id: PUT

Using the same route defined for taking user_id as input, we define `.put`

	 .put(function (req, res) {
	    User.findById(req.params.user_id, function (err, user) {
	      if (err) res.send(err)
	
	      if (req.body.name) user.name = req.body.name
	      if (req.body.username) user.username = req.body.username
	      if (req.body.password) user.password = req.body.password
	
	      //SAVE
	      user.save(function (err) {
	        if (err) res.send(err)
	
	        res.json({ message: 'User updated!'})
	      })
	    })
	  })

Request **PUT** on: `http://localhost:8080/api/users/557f9db432628be54632fef0`

So when this is requested, whatever the body is passing in, the name, username or password, will be updated in the database.

**Note**: We have to save it in the database. 

####6. Delete user by user_id: DELETE

We use the same route to delete user by id, `.delete`

	.delete(function (req, res) {
	    User.remove({ //Removes model matching the conditions [model.remove(conditions, callback)]
	      _id: req.params.user_id
	    }, function (err, user) {
	        if (err) return res.send(err)
	
	        res.json({ message: 'Sucessfully deleted! :('})
	    })
    })
    
Request **DELETE** on: `http://localhost:8080/api/users/557f9db432628be54632fef0`

This will delete the user corresponding to the user_id: `557f9db432628be54632fef0`
