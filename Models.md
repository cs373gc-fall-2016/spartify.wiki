![UML](http://yuml.me/21f8d720)

Logical model of the entities we are relating

#Four Main Models
First of all, we chose Project, Company, Contributor, and Language as our four data models because they are all necessary to create an open source project. The Project represents the open source repository itself; the Company is the organization in which the open source project is created by; the Contributor represents a list of people who worked on the open source; and finally the Language model is the list of languages that the open source project is written in.

##Project Attributes
We created an attribute called ID to be the primary key in a Project table because it unique identifies one project from the others (there will be no two projects that share the same ID) and the ID will never change. Next, we also created name and url attributes in Project that are representative of a Project. 

To be continued...
[UML](https://github.com/cs373gc-fall-2016/spartify/blob/master/OpenSourcery.pdf)