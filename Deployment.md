## Hardware
The Group plans on using Amazon AWS.

### Setup
Use the AWS management console, pull the GitHub Repository and upload our running site to the AWS(Amazon web services). Ensure that all policies for deployment after covered before uploading each week, includes: verification, feedback, bug testing/testing. Run a test on if we are able to make a change and still able to upload site afterwards, should be little to no difficulty.

## Public domain/ Port forwarding
freenom.com : register your public ip address to a unique domain (must match nginx config. files)
Forward web app onto Raspberry Pi to go on internet (public IP connects to private IP)
Certbot Certificate for web security

## Frequency
We plan on having all of our commits pushed by 11:00 p.m. on Thursday night.

## Backup
If Deployment Manager is unable to update before delivery day, our GitHub Admin will stand as a replacement.
*  Nathan
* Reem
* James
* Daniel

## ============= HOW TO UPDATE =============	
check deployment: http://dnhs-flask-portfolio.online/
- ensure instance is running
- log in to terminal
- Restart Services
	sudo systemctl start portfoliosite.service
	sudo systemctl enable portfoliosite.service
    sudo systemctl status portfoliosite.service
	sudo nginx -t
    sudo systemctl restart nginx
	
- test nginx serves the page	
	curl localhost
[NOTE: if AWS instance is restarted, may need to do the following updates]
- instance came up with a different IP: need to update GoDaddy.com DNS: 3.135.218.188
	Will go on to 	
	- find domain
	- manage DNS
	- modify record A to set to IP: 3.135.218.188
	- modify record CNAME to set to server name: ec2-3-135-218-188.us-east-2.compute.amazonaws.com
	
	
- Handle Updates
	- once changes are in GitHub
	- in terminal, navigate to the repo and pull changes
	
	cd ~/flask_portfolio
	git pull

## Nginx and Service Config:
![Nginx and Service](https://i.ibb.co/19G3jpK/Screen-Shot-2021-12-16-at-11-57-54-AM.png)

## Verification
Our Scrum Master will be in charge of verifying we all have committed and pushed all of our code so it's ready for deploying.



