#REST API
The REST API was design with two goals in mind. First, to expose the sites data in a convenient and useful way. Second, to be an API that would be easy to use when implementing the sites front end (using Angularjs). To that end, it was decided
that the API would return the data in JSON format as  it is standard and highly used data interchange format as well as being perfect for use in implementing an Angularjs front end.

The site has 4 main categories of data, Companies, Projects, Contributors, and Languages. The REST API exposes endpoints to get a list of all entries for each category as well as endpoints to get a specific entry for each category.

#Major design choices
It should be noted that in our data model, Projects, Contributors, Companies, Languages, are all related. Projects are related to companies, contributors, and languages. Contributors are related to Companies and Projects. Etc. In fact many of these relationships are many-to-many relationships. This is a sufficent explanation of the data model to explain the various design decisions, but the full documentation of the data model and its relationships can be on the [[Models]] page if more detail is desired.

The first major design choice was whether an entry for a project would

The specifis of the API itself are documented here : [http://docs.opensorcery.apiary.io/](http://docs.opensorcery.apiary.io/)