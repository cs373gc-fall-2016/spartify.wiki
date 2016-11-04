![UML](http://yuml.me/21f8d720)

Logical model of the entities we are relating

#Four Main Models
First of all, we chose Project, Language, Contributor, and Company as our four data models because they are the components that make up an open source project. The Project model represents the open source repository itself; the Company model represents the organization that owns the open source project; the Contributor model represents a person that has worked on the open source project; and finally the Language model represents  a programming language that an open source project uses.

##Project Attributes
We created an attribute called ID to be the primary key in the Project table because it unique identifies one project from the others (there will be no two projects that share the same ID) and the ID will never change. Next, we also created name and url attributes in Project that are representative of a Project. The name and url can also serve as the candidate keys for the Project model. Finally, we decided to include other features of a Project such as the creation date, its description, and whether or not it is private on GitHub. Each of the attributes plays a role in shaping the Project model.

##Language Attributes
A project can be written in multiple languages. Therefore, we created a second model named Language. The Language's primary key is also its ID. The name attribute represents the name of the language, serving as a candidate key. Thus, it makes sense that in the Language model, the super key is {ID, name}. Additionally, the model would not be complete without a description, a type (functional or compiled), and when it first appeared because they are useful information to know about a language. All in all, those attributes make up a Language and make our table feel more robust.

##Contributor Attributes
Of course, a project cannot be done without contributors. The third model in our website is Contributor. The primary key is once again, the ID that is non-repeated and unique to every contributor. Just like Language, it has a name attribute for a candidate key, but a Contributor also has an email address attribute that combined with others {ID, name, email} will form the super key. What else can we know about a Contributor? We know its url (GitHub user link), its avatar_url (GitHub profile picture), and the location of the contributor. Quite interesting features.

##Company Attributes
Finally, who created those open source projects? Logically, we created a fourth model called Company to answer that question. In the Company model, we have its ID as the primary key for easy identification and tracking, the name as the candidate key. A Company also needs a contact information just like a Contributor, so we included an email attribute and an url that users can look up. Finally, we added the avatar_url to show the company logos and a description attribute to inform the user more information about this model.

##Types of attributes
Why did we choose the ID to be an integer? It makes the most sense because we just need a non-negative real integer to track the IDs, and there is no need for precision because we will not run out of real numbers. We made name, email, and url attributes to be strings because strings are very easy to parse and identify. The descriptions are also strings because that is the most logical type to use and readable to users. Finally, the creation date attribute for the Project is of Date type to ensure consistency among the Date format. It's easy to write dates in different string formats like "mm-dd-yyyy" or "mm/dd/yyyy" or even "dd-mm-yyyy" if you like the Chinese way of recording dates. As evident, it will be hard to parse a creation date if there is no fixed format.

##Relationship Among The Models
All models are related to each other in some way. For example, a Project has multiple Contributors, which have company membership to some Companies. A Project also has one or more multiple language usage, which has one or more paradigms. For a more detailed explanation of our design, check out the [[Design]] page.

[UML](https://github.com/cs373gc-fall-2016/spartify/blob/master/OpenSourcery.pdf)