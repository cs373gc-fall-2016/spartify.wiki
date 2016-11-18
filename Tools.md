In accordance with our vision for OpenSourcery's [front end ](https://github.com/cs373gc-fall-2016/spartify/wiki/Front-end) and [back end](https://github.com/cs373gc-fall-2016/spartify/wiki/Back-end), we used the following tools to get our site up and running.

## Collaboration
### Slack
[Slack](https://slack.com/) is a web based chat application with integration features for TravisCI, GitHub, and many other software development tools. The web based nature of Slack helped our team keep in constant collaboration with each other.

## Source control
### Git
[Git](https://git-scm.com/) is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. Our team uses git for both its convenience and its widespread use as an industry standard version control system.

### GitHub
[Github](https://github.com) is a web hosting service for git projects. Github supports a wide array of integration  features with other software development tools, and also many collaboration features such the ability to review code before it gets merged.

## Testing
### Travis-CI
[Travis-CI](https://travis-ci.org/) is a free web based continuous integration service. Travis-CI supports Github integration making it very easy to get up and running with continuous integration. Our team uses Travis-CI to run our unit tests after every commit to our repository. 

## Hosting 
### Namecheap
[Namecheap.com](https://www.namecheap.com/) allowed us to acquire our .me domain at no cost. It also provides a minimal DNS registry service that allowed us to supply the Amazon Route 53 DNS server names for routing.

### Amazon Web Services (AWS)
[Amazon Web Services](https://aws.amazon.com/) is a powerful and robust platform for deploying web apps. Being college students, we don't exactly have the means to afford our own servers, much less set them up for the entire internet to access. Amazon has done all of that work for us with their automated app creating tool Elastic Beanstalk. Now we reap the benefits of having a backend accessible. Still more, Amazon provides a DNS service, Route 53, to direct users to our site. All it took was to add the domains Route 53 gave us to the list of domains recognized by our site on Namecheap.

## Documentation
### Apiary
[Apiary](https://apiary.io/) is an API documentation web service that supports editing in the browser as well as Github Integration. These features make collaboration on API design very smooth and enjoyable. Apiary was used for by our team to document the REST API of the site.

## Back end
### Flask
The back end uses [Flask](http://flask.pocoo.org/) to create the various routes. The are two sets of routes implemented at the moment. The first
set of routes is for the REST API (documented in the [[Design]] page). The second set of routes defines the routes for the front end pages. The backend uses the Jinja2 template framework included with Flask to populate the front end template pages
with data from the database. This templating system will be replaced with an Angularjs implementation of the front end in phase 2.

### Flask SQLAlchemy
The back end uses the [Flask SQLAlchemy](http://flask-sqlalchemy.pocoo.org/2.1/) library to construct the various model classes. This framework allows the use of the models as a database schema with the ability to create the database tables from the model classes. This is done as follows from the project directory:
```
$ python
>>> import db from backend
>>> db.create_all() 
```
This creates the tables in the database which is very convenient as it saves time from having to learn a specific DBMS's
vernacular for creating and setting up tables.

### PostgreSQL
[PostgreSQL](https://www.postgresql.org/) is used as the DBMS for the backend. As mentioned above, apart from installing PostgreSQL itself, not much work is needing in setting up the database as flask_sqlalchemy takes care of most of the work.

## Front end
### Jquery
We use the [Jquery](https://jquery.com/) javascript library for both our own custom frontend javascript code, as well as a dependency for our other front end libraries such Bootstrap and Datatables.

### BootStrap
We use the [Bootstrap](http://getbootstrap.com/) CSS/javascript framework for designing the look and feel of the site. Bootstrap comes with a lot of styling functionality that would be tedious to implement by hand. It enables fast and efficient implementation of web user interfaces.

### Datatables
We use the [Datables](https://datatables.net/) jQuery plugin for our tables. This plugin gives a lot of table functionality for free such as sorting columns, searching tables, table pagination, as well as a whole host of other functionality one might conceive of wanting from a table. We also use Datables optional Bootstrap plugin to make sure our tables have the same look and feel as the rest of the site.

### AngularJS 2
[Angular](https://angular.io/) encourages modularized application design through the separation of view and controller logic. Additionally, Angular provides us an intuitive API to make API calls to the GitHub API and our own backend.

### Primeng
[Primeng](http://www.primefaces.org/primeng/) is a an AngularJS 2 libary that contains many UI widgets. We used many of Primeng's components including, but not limited to, Datables, Data Lists, Tabbed Panels, and Tool Tips in our website. This library allowed us to engage in rapid development since we could use many of these components with little to no modification.