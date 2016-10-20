The back end is implmented using the Flask micro framework for Python along with flask_sqlalchemy libary and PostgreSQL. 
# Flask
The back end uses flask to create the various routes. The are two sets of routes implemented at the moment. The first
set of routes is for the REST API (documented in the [[Design]] page). The second set of routes defines is used for the front end pages. The backend uses the Jinja2 template framework included with Flask to poplate the front end template pages
with data from the database. This templating system will be placed with an Angularjs implementation of the front end in phase 2.

# Flask Sqlalchemy
The backend uses the flask_sqlalchemy libary to construct the various model classes. This framework allows  the use of the models as a database schema and creates the database tables using the models. This is done as follows from the project directory:
```
$ python
>>> import db from backend
>>> db.create_all() 
```
This creates the tables in the database which is very convenient as it save time from having to learn a specific DBMS's
vernacular for creating and setting up tables.

# PostgreSQL
PostgreSQL is used as the DBMS for the backend. As mentioned above apart from installing PostgreSQL not much work is needing in setting up the database as flask_sqlalchemy takes care of most of the work.
