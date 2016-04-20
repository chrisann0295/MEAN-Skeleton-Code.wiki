####Mac Installation:
Installing mongoDB using home brew. Update brew first. Then,

	brew install mongodb

####Running Mongodb Server

	mongod
	
In another terminal window, start the mongo console

	mongo
	
Open Robomongo

1. Delete previous connections
2. Click create
3. Name you connection
4. Connect
5. Right click on connected connection
6. Show console
7. Query away...

###Mongo Commands

	show databases

####Show Current Database
	
	db
	
####Selecting a DB

	use <database_name>
	
####Create

	db.users.save({ name: "Chris"});
	db.users.save({ name: "Antony"}, { name: "Maria"});
	
####Read
	
Show all users
	
	db.users.find();
	
Find particular user

	db.users.find({ name: "Antony"});
	
####Update
	
	db.users.update({ name: "Antony"}, name "Antony Anirudh") });
	
####Delete

Delete all

	db.users.remove({});
	
Delete one

	db.users.remove({ name: "Chris"});