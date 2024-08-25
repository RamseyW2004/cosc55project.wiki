### General
* Keep track of your IPs! It is very easy to forget where you are in a terminal, and you don't want to accidentally set up a CA directory in the webserver...
* Remember where you put files in the CA! If you are using relative paths, then run the commands from the right starting point. It may be easier for you to write down the absolute paths to the files you create on a piece of paper, and reference that. 
* Use absolute paths where possible in commands, it makes your life easier

### Certificate information
* When generating the root certificate and CSRs, make sure you are consistent with the information you enter. Even a small difference in locale, organization name, etc will cause SSL to generate an error when checking the certificates against each other. Only the common name should be different
* For ease of use, make the common name the name the name of your domain, or of your IP if not using a domain. Otherwise you will have to edit the /etc/hosts file on all the webservers.

### Subnets
* To connect to a private subnet, you will have to first SSH into an EC2 instance in a public subnet. You can have a separate Bastion Host instance for this purpose, but you can also just use your webservers.
* To SSH into a private subnet, you use the private IP of the server

### Configuration
* SSL will look for certain files in certain places depending on how you configure the ssl configuration file in /etc/ssl, so review that if you are having trouble signing certificates
* In addition to SSL configuration, there is also apache SSL configuration. Make sure for each webserver you specify where the certificate is in that file, which can be in different places depending on your operating system
* You will likely have to enable certain SSL apache modules to allow HTTPS to run smoothly. Do not skip this step!

 