## Hardware
The Group plans on using Amazon AWS.

### Setup
Download VNC from internet for Raspberry Pi.
In terminal, put in the following commands...

pi@raspberrypi:~ $ sudo apt update; sudo apt upgrade

pi@raspberrypi:~ $ sudo apt install python3-pip nginx

pi@raspberrypi:~ $ sudo pip3 install virtualenv

pi@raspberrypi:~ $ cd ~

For the next couple commands, replace 'flask-idea-homesite' with the name of the repository

pi@raspberrypi:~ $ git clone https://github.com/nighthawkcoders/flask-idea-homesite

pi@raspberrypi:~ $ cd ~/flask-idea-ho

Link Flask and Python to our virtual environment, which included installing pip packages
The rest of the terminal commands from here on out are available on the deployment guide in csp.nighthawkcodingsociety.com
We may also need to install a requirements.txt Once we set up python virtual environment, make sure that you replace 'main.py' with another name

Test the run of Python in browser 

### Gunicorn
Run this in terminal: (homesite) pi@raspberrypi:~/flask-idea-homesite $ homesite/bin/gunicorn --bind 0.0.0.0:5000 main:app Test the gunicorn in browser, and look on nighthawkcsp to see how to get out of virtualnev and get to home directory

Create System Files (Gunicorn + Nginx) Build the Gunicorn configuration file in terminal (with commands from nighthawkcsp)
Build the Nginx configuration file by putting the commands in terminal (Remember to change server name!)

Validate the Gunicorn and Nginx configuartion files and enable the web application service permanently.

## Frequency
We plan on having all of our commits pushed by 11:00 p.m. on Thursday night.

## Backup
If Deployment Manager is unable to update before delivery day, our GitHub Admin will stand as a replacement.

## Verification
Our Scrum Master will be in charge of verifying we all have committed and pushed all of our code so it's ready for deploying.

## Public domain/ Port forwarding
freenom.com : register your public ip address to a unique domain (must match nginx config. files)
Forward web app onto Raspberry Pi to go on internet (public IP connects to private IP)
Certbot Certificate for web security


