# System requirements
 Host or VM with Ubuntu 18.0.4 installed

# Installation
Log in via (SSH) Shell:

add apt-key for omd labs

`curl -s "https://labs.consol.de/repo/stable/RPM-GPG-KEY" | sudo apt-key add -`

then add the REPO:

`sudo su -c '"deb http://labs.consol.de/repo/stable/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/labs-consol-stable.list'`

and refresh apt sources:

`sudo apt-get update`

Next step is the installation:

`sudo apt-get install -y omd`

After successful omd installation we have to install php-curl, which is needed for the check_shelly.
 
`sudo apt-get install php-curl `

