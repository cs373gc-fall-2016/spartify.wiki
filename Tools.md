# Tools
In addition to the toolchain we used for the [front end ](https://github.com/cs373gc-fall-2016/spartify/wiki/Front-end) and the [back end](https://github.com/cs373gc-fall-2016/spartify/wiki/Back-end), we used several other technologies to get our site up and running.

## Git
 Everyone's favorite source control software. Well, almost everyone.

## GitHub
 Hosts our repo and this very wiki.

## Namecheap
 Allows us our .me domain at no cost to us.

# Toolchain

## Apiary
We used Apiary for documentation on the endpoints that users would hit when using OpenSourcery. Apiary provides and easy-to-write and easy-to-read platform for describing the nature of the requests required to bring the user the information they seek. Since our data will be scraped from at least the GitHub API and we won't have user accounts, most of these calls wind up being GET requests, as no user-mandated changes to the database should be made.

## AWS
Amazon Web Services is a powerful and robust platform for deploying web apps. Being college students, we don't exactly have the means to afford our own servers, much less set them up for the entire internet to access. Amazon has done all of that work for us with their automated app creating tool Elastic Beanstalk. Now we reap the benefits of having a backend accessible. Still more, Amazon provides a DNS service, Route 53, to direct users to our site. All it took was to add the domains Route 53 gave us to the list of domains recognized by our site on Namecheap.

## Flask


## PostgreSQL

## SQLAlchemy