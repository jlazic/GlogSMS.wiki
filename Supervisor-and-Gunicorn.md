In order to run GlogSMS you must use WSGI application server, you could run Django's development server _(python manage.py runserver)_, but because you could does not mean you should. I have tested and have great expiriences with Gunicorn WSGI server (<http://gunicorn.org/>). It's light on the resources, and relatively easy to implement. You have gunicorn installed, because it's one of dependencies inside requirements.txt file.

For gunicorn to run you will need some process monitoring for autostarting with OS, and for easier management. Here comes supervisord into play (<http://supervisord.org/>). Supervisord is a process control system that will take care not only for running and monitoring gunicorn, but also for running Celery Worker and Celery Beat.

Beside gunicorn, we will use Celery task queue (<http://www.celeryproject.org/>) for running background tasks.

First, install Supervisord

`sudo apt install supervisor`

Copy file from scripts directory _scripts/sms.conf_ to _/etc/supervisor/conf.d/sms.conf_ with command

`sudo cp -v scripts/sms.conf /etc/supervisor/conf.d/sms.conf`

Now you should edit _/etc/supervisor/conf.d/sms.conf_ file with your favorite text editor. Editing is pretty straightforward, mostly user and path information. Just follow comments inside sms.conf file.

Next step is to copy _scripts/gunicorn.sh_ and edit to suit your needs.

`cp -v scripts/gunicorn.sh .`

Open copyed gunicorn.sh in your favorite text editor, and edit user and path variables. Make sure that gunicorn.sh is executable by running

`chmod +x gunicorn.sh`

Now you are ready to fire up supervisor and hope for the best. Restart supervisord

`sudo service supervisor restart`

After restarting supervisor you can use _supervisorctl_ to manage it. Ie.

`sudo supervisorctl status`

will print status of running apps. If you have __STARTING_ status, just wait few seconds and you will see _RUNNING_ under status column. Of there are some problems take a look at log files in _celeryworker.log_ and _gunicorn.log_.

![](https://raw.githubusercontent.com/wiki/jlazic/GlogSMS/images/sms-supervisorctl-1.png)

If you ever need to stop, or restart both celery, and gunicorn you can do it with supervisorctl

`sudo supervisorctl restart sms:*` for restarting

`sudo supervisorctl stop sms:*` for stopping

`sudo supervisorctl start sms:*` for starting when stopped