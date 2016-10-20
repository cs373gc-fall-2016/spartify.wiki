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