# Functional PKI Deployment Guide

_Note that this corresponds to Task 1 of Milestone 4_

[_PDF GUIDE_](https://github.com/user-attachments/files/16742204/milestone.4.solution.deployment.guide.pdf)

_For a statement on what security issues our solution addresses and an overview of our security solution, check out [this wiki page](https://github.com/RamseyW2004/cosc55project/wiki/Problem-and-Solution-Overview)._


***


Needed:
* VPC of your organization with two public subnets and at least one private subnet
* Two EC2 webservers, one in each public subnet
  * If you followed our cloud deployment guide, you created these with your auto scaling group

## Step 1: Deploy and Configure the Root CA
1. Launch an EC2 Ubuntu instance in a private subnet of the VPC of the organization. Choose a security group that will allow SSH. Choose your key-pair in order to SSH. This instance will be your Root CA, so name it accordingly.

> <img width="379" alt="Screenshot 2024-08-25 at 5 20 30 PM" src="https://github.com/user-attachments/assets/94ce3176-b33a-43ad-b055-218014a9d135">

2. SCP transfer your key-pair into one of your web servers

> <img width="1291" alt="Screenshot 2024-08-25 at 5 22 07 PM" src="https://github.com/user-attachments/assets/d761f44f-00f5-4dac-ae77-73fe470d5802">

3. SSH into that webserver

> <img width="1033" alt="Screenshot 2024-08-25 at 5 22 36 PM" src="https://github.com/user-attachments/assets/1ea62c60-8b64-4ec3-b92d-25527c1970dd">

4. SCP transfer your key-pair into the Root CA from the web server

> <img width="806" alt="Screenshot 2024-08-25 at 5 23 57 PM" src="https://github.com/user-attachments/assets/e56c1d74-8b88-460a-a680-926f46f4dc9e">

5. Do a general update as well as an SSL update on the web server

> <img width="456" alt="Screenshot 2024-08-25 at 5 24 21 PM" src="https://github.com/user-attachments/assets/4521baa0-f99a-4b93-ba78-27adaf6fb922">

6. SSH into the Root CA using its private IP

> <img width="493" alt="Screenshot 2024-08-25 at 5 24 40 PM" src="https://github.com/user-attachments/assets/8b87fc2f-49f4-4bd6-9ba0-bddb213586b9">

7. Do a general update as well as an SSL update on the Root CA

> <img width="491" alt="Screenshot 2024-08-25 at 5 25 04 PM" src="https://github.com/user-attachments/assets/c41f1ca7-4e22-4730-a2d5-f1a1bbd0281a">

8. Set up a working CA directory under the name of “demoCA” (or whatever the default name is in the SSL config file of your server). Log into the root user if needed.

> <img width="597" alt="Screenshot 2024-08-25 at 5 25 22 PM" src="https://github.com/user-attachments/assets/980906bb-81a4-42c1-b9fd-1aa1fd222928">

9. Configure permissions to allow openSSL to function (optional depending on the default permissions of your system)

> <img width="609" alt="Screenshot 2024-08-25 at 5 25 44 PM" src="https://github.com/user-attachments/assets/47ad8d12-c756-4199-bc24-694ca221e41e">

10. Generate the private key for the root CA. If prompted enter a passphrase that you can keep a secret. Make sure the permissions allow access

> <img width="621" alt="Screenshot 2024-08-25 at 5 26 04 PM" src="https://github.com/user-attachments/assets/3a676462-623c-44be-94c0-bc89c97a4cd1">
> <img width="618" alt="Screenshot 2024-08-25 at 5 26 29 PM" src="https://github.com/user-attachments/assets/e28dfa91-fe75-4b35-a0e2-fd5643136985">

11. Generate the root certificate. Enter the certificate details in as appropriate

> <img width="980" alt="Screenshot 2024-08-25 at 5 26 52 PM" src="https://github.com/user-attachments/assets/ae79ae19-9d22-4ebf-8514-4e8c388edd3b">

12. Update your openssl configuration to match your directory structure, root cert, and key as needed

> <img width="786" alt="Screenshot 2024-08-25 at 5 27 13 PM" src="https://github.com/user-attachments/assets/d5b25745-7abb-4896-ad78-c9c8a040fc0d">

  * (Note that after this, in our implementation, we added a new csr directory to demoCA, which is optional)

## Step 2: Issue certificates to the web servers with the CA
1. SSH into the first web server that you will be certifying
2. Generate a private key for the web server and a certificate signing request (CSR)

> <img width="527" alt="Screenshot 2024-08-25 at 5 28 41 PM" src="https://github.com/user-attachments/assets/43b52e92-a707-4375-ae8a-4d57273a60d7">

3. SCP the CSR into the root CA

> <img width="1340" alt="Screenshot 2024-08-25 at 5 29 19 PM" src="https://github.com/user-attachments/assets/e98a474a-f672-43e4-a74a-0cfb6d683b61">

4. SSH into the CA and sign the CSR, which will generate a certificate (enter in the passphrase from earlier)

> <img width="807" alt="Screenshot 2024-08-25 at 5 29 45 PM" src="https://github.com/user-attachments/assets/836594b6-9d49-47f8-9bac-9f8a0cfad41b">

5. Verify the certificate has been properly issue

> <img width="463" alt="Screenshot 2024-08-25 at 5 30 16 PM" src="https://github.com/user-attachments/assets/38fc1da0-f263-40a6-8202-b7868860dd91">

6. SCP the certificate back to the web server

> <img width="923" alt="Screenshot 2024-08-25 at 5 30 37 PM" src="https://github.com/user-attachments/assets/67dbcabb-b6bd-4ad9-9151-05f83ed416bc">

7. Repeat this process for the second web server (or for however many you are setting up)

## Step 3: Install the SSL certificate and the private key on the web servers
1. SSH to the first webserver
2. Make sure apache is installed and updated

> <img width="431" alt="Screenshot 2024-08-25 at 5 31 21 PM" src="https://github.com/user-attachments/assets/2d7ed73b-2684-4278-b05a-36ccc6a1abd1">

3. Edit the Apache SSL configuration (likely in /etc/apache2/sites-available/default-ssl.conf ) with the paths of your certificate and private key

> <img width="861" alt="Screenshot 2024-08-25 at 5 32 05 PM" src="https://github.com/user-attachments/assets/f0d6064d-f094-4609-beec-e5b587ca3e8a">

4. Enable the SSL module and SSL site configuration

> <img width="892" alt="Screenshot 2024-08-25 at 5 32 37 PM" src="https://github.com/user-attachments/assets/63c88e0d-a133-4915-b646-c3218f181206">
> <img width="882" alt="Screenshot 2024-08-25 at 5 32 58 PM" src="https://github.com/user-attachments/assets/8ae760f7-24c9-44c1-a014-782ce0a33d2f">

5. Restart apache. Verify that https is working by looking up the public ip in a web browser. It should give you a warning that the certificate is self-signed, which is ok for accessing from the internet (the PKI is only meant to ensure internal identity within the organization. To do otherwise would require a browser-recognized CA)

> <img width="735" alt="Screenshot 2024-08-25 at 5 33 21 PM" src="https://github.com/user-attachments/assets/80b79ce1-9229-4483-8d23-c8c7b7651795">

6. Configure the index page of your webserver to your organization’s needs (optional)
7. Repeat for the other web server

## Step 4: Trust the new certificates on each webserver
1. SCP each server’s certificate to the other (or to however many web servers you are using)

> <img width="1030" alt="Screenshot 2024-08-25 at 5 35 06 PM" src="https://github.com/user-attachments/assets/8163d56e-9994-4622-9454-fed5682978c5">
> <img width="1217" alt="Screenshot 2024-08-25 at 5 35 17 PM" src="https://github.com/user-attachments/assets/2028be0e-08e9-4a70-801e-31f763bae7fd">

2. Add the other server’s certificate to each of the web servers trusted certificates, and update the ca certificates. Restart Apache

> <img width="962" alt="Screenshot 2024-08-25 at 5 36 00 PM" src="https://github.com/user-attachments/assets/a0b81abb-5e30-4477-bfe0-16d5efccce21">
> <img width="964" alt="Screenshot 2024-08-25 at 5 35 35 PM" src="https://github.com/user-attachments/assets/219e5674-f145-4179-a3c9-e86c0dadd2ed">


## Step 5: Verify certificates are trusted and that the PKI is functional
1. If you named the common name of your certificate other than the IP of your webserver, edit your /etc/hosts file to associate the IP with the name you listed on the certificate. For example, for web server A:

> <img width="748" alt="Screenshot 2024-08-25 at 5 36 49 PM" src="https://github.com/user-attachments/assets/dca54f15-6ec3-4676-9aa0-66432b2ab6c1">

2. From another web server, run curl with the -v tag to confirm that the SSL certificate has been accepted by this web server as a legitimate signed certificate. The line "SSL Verify OK" is what you are looking for!

> <img width="435" alt="Screenshot 2024-08-25 at 5 37 20 PM" src="https://github.com/user-attachments/assets/1baac1ab-dbb1-4b77-9592-8a2b47d71ffd">
> <img width="351" alt="Screenshot 2024-08-25 at 5 38 05 PM" src="https://github.com/user-attachments/assets/17bc4131-67a0-430a-91fb-5d394a0529f5">
