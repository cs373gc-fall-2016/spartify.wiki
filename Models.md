![UML](http://yuml.me/21f8d720.png)

Logical model of the entities we are relating

#Four Main Models
First of all, we chose Project, Language, Contributor, and Company as our four data models because they are the components that make up an open source project. The Project model represents the open source repository itself; the Company model represents the organization that owns the open source project; the Contributor model represents a person that has worked on the open source project; and finally the Language model represents  a programming language that an open source project uses.

##Project Attributes
We created an attribute called ID to be the primary key in the Project table because it unique identifies one project from the others (there will be no two projects that share the same ID) and the ID will never change. Next we decided that the 5 attributes we wanted to track from a project were its name (what the project is called), its URL (where it is located on the internet), its creation date (when the project was created), whether or not the project was private, and a description of the project. We wanted to keep things general as even though we are initially only collecting data from GitHUb, we wanted to leave the option open to collect data from other sources such as BitBucket in the future. This is why for example we named the URL attribute "url" rather than something like "github_url". We also felt the other 4 attributes we wanted to track were general enough that other open source hosting sites would likely track them as well, thus leaving our data model flexible for expansion.

##Language Attributes
For the language model we also created an ID attribute so we could uniquely identify the different languages easily. The other pieces of data that we wanted to track for a programming language were its name (what is it called), its creator(s), whether it was a compiled or interpreted language, when the language first appeared (when did it first start being used), and a description. Again, we felt that these attributes were general enough to keep our data model flexible for future expansion.

####Paradigm
We wanted to track language paradigms as well. Since a language could have multiple paradigms we decided to to break this off as a separate model. Thus its not one of our primary models, but it is technically a separate model and so we diagrammed it as such. A paradigm only has an ID and a name. The paradigm represents a programming paradigm such as object-oriented, functional, etc.

##Contributor Attributes
For the Contributor model we also created an ID attribute so we could uniquely identify the different contributors easily.
For the other attributes we wanted to track a contributors username (how they are identified), their email (how to contact them), their url (where is there profile located), their avatar url (an image that represents the contributor), and their location (where they are geographically located). Again, we felt that these attributes were general enough to keep our data model flexible for future expansion.

##Company Attributes
For the Company model we also created an ID attribute so we could uniquely identify the different companies easily.
For the other attributes we wanted to track a companies name (how they are identified), their email (how to contact them), their url (where is there profile located), their avatar url (an image that represents the company), and a description. Again, we felt that these attributes were general enough to keep our data model flexible for future expansion.

##Relationship Among The Models
####Company to Project
A company can own many projects whereas a project can be owned by only one company. Therefore the relationship between companies and projects is one-to-many.

####Company to Contributor
A company can have many member contributors and a contributor can be a member of many companies. Therefore the relationship between companies and contributors is many-to-many. Since this is a many-to-many relationship we needed to create a join table, which we called CompanyMembership, that associates companies and contributors.

####Project to Contributor
A project can have many contributors and a contributor can participate in many projects. Therefore the relationship between projects and contributors is many-to-many. Since this is a many-to-many relationship we needed to create a join table, which we called ProjectParticipation, that associates companies and contributors.

####Project to Language
A project can use many languages and a language can be used in many projects. Therefore the relationship between projects and contributors is many-to-many. Since this is a many-to-many relationship we needed to create a join table, which we called LanguageUsage, that associates projects and languages.

####Language to Paradigm
A language can implement many paradigms and a paradigm can be implemented in many languages. Therefore the relationship between languages and paradigms is many-to-many. Since this is a many-to-many relationship we needed to create a join table, which we called ParadigmsUsed, that associates projects and paradigms.

These are the basic relationships between our different models. For a description of how our data model impacted the design of our API check out the [[Design]] page.