In accordance with our vision for OpenSourcery's [front end ](https://github.com/cs373gc-fall-2016/spartify/wiki/Front-end) and [back end](https://github.com/cs373gc-fall-2016/spartify/wiki/Back-end), we applied these technologies to get our site up and running.

## Source control
### Git
 Everyone's favorite source control software. Well, almost everyone.

### GitHub
 Hosts our repo and this very wiki.

## Hosting 
### Namecheap
 Allows us our .me domain at no cost to us.

### Amazon Web Services (AWS)
Amazon Web Services is a powerful and robust platform for deploying web apps. Being college students, we don't exactly have the means to afford our own servers, much less set them up for the entire internet to access. Amazon has done all of that work for us with their automated app creating tool Elastic Beanstalk. Now we reap the benefits of having a backend accessible. Still more, Amazon provides a DNS service, Route 53, to direct users to our site. All it took was to add the domains Route 53 gave us to the list of domains recognized by our site on Namecheap.

## Documentation
### Apiary
We used Apiary for documentation on the endpoints that users would hit when using OpenSourcery. Apiary provides an easy-to-write and easy-to-read platform for describing the nature of the requests required to bring the user the information they seek. Since our data will be scraped from at least the GitHub API and we won't have user accounts, most of these calls wind up being GET requests, as no user-mandated changes to the database should be made.

## Back end
### Flask
The back end uses flask to create the various routes. The are two sets of routes implemented at the moment. The first
set of routes is for the REST API (documented in the [[Design]] page). The second set of routes defines is used for the front end pages. The backend uses the Jinja2 template framework included with Flask to poplate the front end template pages
with data from the database. This templating system will be replaced with an Angularjs implementation of the front end in phase 2.

## Database
### Flask Sqlalchemy
The backend uses the flask_sqlalchemy libary to construct the various model classes. This framework allows  the use of the models as a database schema and creates the database tables using the models. This is done as follows from the project directory:
```
$ python
>>> import db from backend
>>> db.create_all() 
```
This creates the tables in the database which is very convenient as it save time from having to learn a specific DBMS's
vernacular for creating and setting up tables.

### PostgreSQL
PostgreSQL is used as the DBMS for the backend. As mentioned above, apart from installing PostgreSQL itself, not much work is needing in setting up the database as flask_sqlalchemy takes care of most of the work.

## Front end
### BootStrap
We [downloaded bootstrap ](http://getbootstrap.com/) to the /statis/js directory in our repository.

### AngularJS 2
We haven't done this yet. Angular encourages modularized application design through the separation of view and controller logic. Additionally, Angular provides us an intuitive API to make API calls to the GitHub API and our own backend.

### ReactJS
We haven't done that yet. 