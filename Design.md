#REST API
The REST API was design with two goals in mind. First, to expose the site's data in a convenient and useful way. Second, to be an API that would be easy to use when implementing the site's front end (using Angularjs). To that end, it was decided
that the API would return the data in JSON format as it is a standard and highly used data interchange format as well as being perfect for use in implementing an Angularjs front end.

The site has 4 main categories of data: Companies, Projects, Contributors, and Languages. The REST API exposes endpoints to get a list of all entries for each category as well as endpoints to get a specific entry for each category.

#Major design choices
It should be noted that in our data model, Projects, Contributors, Companies, Languages, are all related. Projects are related to companies, contributors, and languages. Contributors are related to Companies and Projects, and so on. In fact many of these relationships are many-to-many relationships. This is a sufficient explanation of the data model to explain the various design decisions, but the full documentation of the data model and its relationships can be found on the [[Models]] page if more detail if desired.

The first major design choice was whether an entry for a specific item (project, contributor, company, language) should  include how it's related to the other categories in addition to its own attributes, or if it should just include its own attributes without the relationships. We ultimately decided that the utility of the API would be expanded if the relationships were included as one could imagine someone query for a project and then be interested in who contributed to that project. Including the relationships would also make implementing the Angularjs front end much easier.

Once we decided we would include the relationships we encountered the next major design decision. Should a project include its contributors, and languages as nested JSON items with all their data, or just include some reference to them such as an ID. The nested choice is problematic as Contributors are related to Projects and Companies as well and thus would include those relationships as nested items. This would quickly lead to circlular references which would be a nightmare to parse let alone construct. Thus we decided we would uniquely identify each data item with an ID (except for languages which are uniquely identified by name) and include a list of IDs as way to show relationships. Thus a project's
JSON representation includes lists of IDs for contributors, and a list of names for languages. Similar lists are constructed for entries for a contributor, a company, and a language. Thus if someone queries for a project they can use the list of contributor IDs to query for the data of each contributor (Our API uses the IDs to query for a single entry).

Those were the two major design decisions we encountered when creating the API. The rest of the design was fairly standard
RESTful API design. It should be noted that we did not need the data to be modifiable through the API and thus the API only supports GET requests.

For specifics of the API, consult our documentation here : [http://docs.opensorcery.apiary.io/](http://docs.opensorcery.apiary.io/)