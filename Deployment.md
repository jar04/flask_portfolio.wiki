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

Our website will be updated every Friday using these commands:

-cd jar04-portfolio

-git pull

-sudo systemctl restart <service.name>

## Branching and Pull Requests
If you branch and want to combine back with the main repository, ask for a pull request so we can confirm your changes and make sure everything is functioning.
This is done by branching out,  using a certain commit where you want to pull from, then making the changes after branching out. Once you've branched out, you can then send the pull request and from there we can review the changes, make sure everything works and the code looks optimized for our site. After that, the changes will be made to the main repo, and the process can repeat.

Nginx and Service Config:
![Nginx and Service](https://i.ibb.co/19G3jpK/Screen-Shot-2021-12-16-at-11-57-54-AM.png)

## Verification
Our Scrum Master will be in charge of verifying we all have committed and pushed all of our code so it's ready for deploying.



