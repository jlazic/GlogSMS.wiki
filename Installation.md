First you will need Linux box, development and testing is done on Ubuntu 14.04, but any Linux capable of running Python 2.7 will suffice. Python and database (sqlite, mysql or postgresql) are only mandatory software requirements, other requirements are optional:

* gunicorn
* supervisord
* virtualenv
* rabittmq
* apache/nginx

### Setup python environment

Install python and python development libs

`sudo apt install python python-dev`

Now that you have python, you should install setuptools (https://pypi.python.org/pypi/setuptools) and  pip (https://pypi.python.org/pypi/pip)

`curl https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py | sudo python -`

and pip

`curl https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py | python -`

Now that you have functional pip, use it to install virtualenv, and virtualenvwrapper

    sudo pip install virtualenv
    sudo pip install virtualenvwrapper

Virtualenv enables us to create isolated python environment, where every environment has it's own set of python libraries. Virtuelenvwrapper is set of bash scripts that make work with virtualenv more enjoyable. From now on all instalations will run under "normal" user account, and not with sudo/root.

Create directory to store your virtualenv's

`mkdir ~/.virtualenvs`

and add these line so end of your ~/.bashrc

    export WORKON_HOME=~/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh

