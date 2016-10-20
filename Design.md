#REST API
The REST API was design with two goals in mind. First, to expose the sites data in a convenient and useful way. Second, to be an API that would be easy to use when implementing the sites front end (using Angularjs). To that end, it was decided
that the API would return the data in JSON format as  it is standard and highly used data interchange format as well as being perfect for use in implementing an Angularjs front end.

The site has 4 main categories of data, Companies, Projects, Contributors, and Languages. The REST API exposes endpoints to get a list of all entries for each category as well as endpoints to get a specific entry for each category.

The specifis of the API itself are documented here : [http://docs.opensorcery.apiary.io/](http://docs.opensorcery.apiary.io/)