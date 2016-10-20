#Amazon Web Services (AWS)

The project is hosted by Amazon Web Services, specifically its running on EC2 instance virtual machine running Ubuntu Server 14.04. We chose Amazon Web Services as it has a free hosting option.

Amazon has its own tutorial [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-instance_linux.html) for setting up an account and creating an EC2 instance so we'll not repeat that here. The only note is that this documentation concerns an Ubuntu 14.04 instance so it has only been verified to work with that choice of OS. In addition, the EC2 instance must have port 80 publicly accessible, this is done through the Security Groups setting of the EC2 instance. Changing Security Group settings are documented [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html#adding-security-group-rule).

# Setting up the environment
Once the instance is created, several dependencies need to be installed to the OS.
First, install the Apache WebServer:
```
$ sudo apt-get update
$ sudo apt-get install apache2
$ sudo apt-get install libapache2-mod-wsgi
```

Next, install pip and python flask libraries:
```
$ sudo apt-get install python-pip
$ sudo pip install flask
$ sudo pip install flask_sqlalchemy
$ sudo pip install flask_script
```

Next we'll install the database
Setup:
PostgreSQL needs to be installed.  Apparantly you can use http://postgresapp.com/ if your using mac OS X.
Installation instructions for Ubuntu ared below and I would expect that the experience would be fairly similar for other linux
distributions. If your using windows well then your on your on figuring out how to install it.

The following instructions will setup PostgresSQl for Ubuntu:
```
$ sudo apt-get update
$ sudo apt-get install postgresql postgresql-contrib
```
Change every instance of 'md5' to 'trust in the following config file:
```
$ sudo vim /etc/postgresql/9.5/main/pg_hba.conf
```
Then restart the psql server:
```
$sudo /etc/init.d/postgresql restart
```

Create a super user(I recommend an empty password, its not secure but should be fine for a dev environment):
```
$ sudo -u postgres createuser --superuser $USER
$ sudo -u postgres psql
postgres=# \password $USER
```

Create database named 'opensourcery' on linux this can be done as follows:
```
$ sudo -u postgres createdb opensourcery
```

next, execute the following (the dump file is in the repo):
```
$ psql opensourcery < dump.sql
```

That will import the data to the database and the database is now setup.

On ubuntu you need to install the following:
```
$ sudo apt-get update
$ sudo apt-get install python-psycopg2
```

Then use pip to install psycog libary:
```
pip install psycopg2
```

Also load the requirements file.
```
$sudo pip install flask
$sudo pip install flask_sqlalchemy
$sudo pip install flask_script
```

These are the dependencies needed to run the application