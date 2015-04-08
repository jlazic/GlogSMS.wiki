First you will need Linux box, development and testing is done on Ubuntu 14.04, but any Linux capable of running Python 2.7 will suffice. Python, database (sqlite, mysql or postgresql) and rabbitmq are only mandatory software requirements, other requirements are optional.

### Preparing python environment

Install python, python development libs and libxml dependencies. Build-essential meta package will install all tools needed for compiling libxml and optionally postgresql connector for python.

`sudo apt install python python-dev libxml2-dev libxslt1-dev lib32z1-dev build-essential`

Now that you have python, you should install setuptools (<https://pypi.python.org/pypi/setuptools>) and  pip (<https://pypi.python.org/pypi/pip>)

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

Run this, or logoff, and logon again to apply new settings in BASH

`source ~/.bashrc`

#### Create virtualenv

Using virtualenvwrapper create new virtual environment. You can call it whatever you like, I will use "sms"

`mkvirtualenv sms`

This will create new virtual environment, and activate it for you. You will notice that you PS1 prompt has been prepended with "(sms)", this is indicator that you are now in virtualenv environment. Feel free to be amazed with the fact that now you have independent python environment, ie.

    (sms)josip@ubuntu:~$ which python
    /home/josip/.virtualenvs/sms/bin/python

From now run all command inside this virtualenv. You can exit virtualenvironment using `deactivate` command, and activate it againg using `workon sms` command. You can read more about using virtualenv here: <http://virtualenv.readthedocs.org/en/latest/>

### Download code

You can either use git (<http://git-scm.com/>) or download code in zip archive.

#### git (right) way

First install git

`sudo apt install git`

than create dir where you will place code

`mkdir ~/sites/sms`

position yourself in that dir

`cd ~/sites/`

and finally, clone git repo

`git clone https://github.com/jlazic/glog-sms-gateway.git sms/`

#### zip (wrong) way

Download repo from here (<https://github.com/jlazic/glog-sms-gateway>) as .zip archive, unzip content from archive to ~/sites/sms.

### Configuration

At this point you should have fully functional virtualenv, and downloaded glog project in ~/sites/sms. It's time to install all requirements with pip. Ensure that you are inside virtualenv (run `workon sms`), and that you are inside ~/sites/sms (run `cd ~/sites/sms`).

`pip install -r requirements.txt`

If everything goes OK, you will see message "Successfully installed Django...".

This project is built using Django Web Framework (<https://www.djangoproject.com/>), people familiar with this framework will recognize next few commands. First is to copy example settings and edit them to your needs.

`cp -v project/example_local_settings.py project/local_settings.py`

You can view content of this file here: <https://github.com/jlazic/glog-sms-gateway/blob/master/project/example_local_settings.py>.
Settings in local_settings.py override those set in settings.py, and if you need to change something you are encouraged to override it in local_settings.py. This way future updates will not overwrite your custom changes.
You can take a peek in settings.py to see what can be overridden. Like Gandalf said to cpt. Kirk: "Use the source, young Padawan".

When you finish editing local_settings.py you can run Django command

`python manage.py syncdb`

If you get error _ImportError: No module named debug_toolbar_ I would take a guess and say that you have _DEBUG = True_ in local_settings.py. Now you can either set DEBUG var to False, or install development dependencies using command

`pip install -r requirements-dev.txt` 

This will create tables inside database, and ask you to create initial user. This user will have Superuser permissions. If you need more superusers you can create them either using manage.py command `python manage.py createsuperuser --username=jim --email=jim@domain.com`, or via Admin interface. More on this topic is covered in Django's documentation: <https://docs.djangoproject.com/en/1.8/topics/auth/default/>.

Now you can run Django integrated development server

`python manage.py runserver 0.0.0.0:8000`

instead of _0.0.0.0:8000_ you can use real IP or 127.0.0.1, even different port. Again, if you want to know more head for Django documentation <https://docs.djangoproject.com/en/1.8/ref/django-admin/#runserver-port-or-address-port>.

Now open http://your.ip.address:8000/ and you should be presented with login form, here you can login with superadmin user created few steps back.

![Login form](https://raw.githubusercontent.com/jlazic/glog-sms-gateway/gh-pages/wiki/images/sms-login-form.png)