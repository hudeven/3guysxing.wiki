<header>
REST APIs
</header>
<main>
## 1. event
###/event
*    post (body: event object):	create an event

### /event/:id
*    get:	get an event by id
*    put:	update
*    delete:

### /event/:filter
*    get:	get an event by location / datetime

## 2. blog
### /blog
*    post (body: event object):	create a blog

### /event/:id
*    get:	get a blog by id
*    put:	update
*    delete:	

###/event/:filter
*    get:	get a blog by location / datetime

##3. Contacts
### /contacts/:id
*    get:	get all the contacts of the user with id = :id
*    delete:

###/contacts/add/request
*    post (body: A, B, ...):
	
###/contacts/accept

###/contacts/decline

##4. group
* similar to contacts

##5. chat
</main>
