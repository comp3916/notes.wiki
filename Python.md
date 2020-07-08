# Pip Set up

Occasionally, I have to work with brand new VMs. To set up Python tools follow the steps I

`sudo apt update
sudo apt install python3-pip`

pip3 install --help

To install a package with a version
`pip3 install scrapy==1.5`

To install packages from a requirements file
`pip3 install -r requirements.txt`

Upgrading a package
`pip3 install --upgrade package_name`

# Setting up Virtual Env
Install
`sudo apt install python3-venv`

Create a project using venv
`python3 -m venv kproject`

Activate the venv
`source kproject/bin/activate`

When done
`deactivate`



