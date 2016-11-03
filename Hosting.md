#Amazon Web Services (AWS)

The project is hosted by Amazon Web Services, specifically its running on EC2 instance virtual machine running Ubuntu Server 14.04. We chose Amazon Web Services as it has a free hosting option.

Amazon has its own tutorial [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-instance_linux.html) for setting up an account and creating an EC2 instance so we'll not repeat that here. The only note is that this documentation concerns an Ubuntu 14.04 instance so it has only been verified to work with that choice of OS. In addition, the EC2 instance must have port 80 publicly accessible, this is done through the Security Groups setting of the EC2 instance. Changing Security Group settings are documented [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html#adding-security-group-rule).

## Setting up the environment
Once the instance is created, several dependencies need to be installed to the OS.
First, install the Apache WebServer:
```
$ sudo apt-get update
$ sudo apt-get install apache2
$ sudo apt-get install libapache2-mod-wsgi
```

Next, install git:
```
$ sudo apt-get install git
```

Next, install pip and python flask libraries:
```
$ sudo apt-get install python-pip
$ sudo pip install flask
$ sudo pip install flask_sqlalchemy
$ sudo pip install flask_script
```

Next we'll install the database
```
$ sudo apt-get update
$ sudo apt-get install postgresql postgresql-contrib
```
Change every instance of 'md5' to 'trust in the following config file:
```
$ sudo sed -i s/md5/trust/ /etc/postgresql/9.5/main/pg_hba.conf
```
Then restart the psql server:
```
$sudo /etc/init.d/postgresql restart
```

Create a super user:
```
$ sudo -u postgres createuser --superuser $USER
$ sudo -u postgres psql
postgres=# \password $USER
```

Create database named 'opensourcery':
```
$ sudo -u postgres createdb opensourcery
```

Create 'www-data' user and give it access to the opensourcery database:
```
$ sudo -u postgres createuser www-data
$ psql opensourcery
opensourcery# GRANT SELECT ON ALL TABLES IN SCHEMA public TO "www-data";
opensourcery#\q
```
Next, install psycopg2 libary:
```
$ sudo apt-get update
$ sudo apt-get install python-psycopg2
```

These are the dependencies needed to run the application.

Next we need to configure the apache webserver so work with flask. Open the configuration file located at `/etc/apache2/sites-enabled/000-default.conf`, add the following block just after the `DocumentRoot /var/www/html` line:
```
WSGIDaemonProcess flaskapp threads=5
WSGIScriptAlias / /var/www/html/flaskapp/flaskapp.wsgi

<Directory flaskapp>
    WSGIProcessGroup flaskapp
    WSGIApplicationGroup %{GLOBAL}
    Order deny,allow
    Allow from all
</Directory>
```
Then restart the apache webserver:
```
sudo apachectl restart
```
This finishes the environment configuration.

## Clone Repo and load SQL dump file
Create a directory `flaskapp` and clone the repository to the directory to it.
```
$ mdkir ~/flaskapp
$ git clone https://github.com/cs373gc-fall-2016/spartify ~/flaskapp
```

Next create a symbolic link from the apache webserver to the directory:
```
$ sudo ln -sT ~/flaskapp /var/www/html/flaskapp
```

Next, load the dump file:
```
$ cd ~/flaskapp
$ psql opensourcery < dump.sql
```

Finally restart the apache webserver again:
```
sudo apachectl restart
```

This finishes the setup. The website should now be accessible though the EC2 instance's public domain name.

# Getting Our Domain Name
After [registering for an account on namecheap.com](https://www.namecheap.com/), we simply followed the site's instructions for registering our domain. Afterward, we configured the DNS to point to our AWS servers with their [domain management interface](https://ap.www.namecheap.com/).