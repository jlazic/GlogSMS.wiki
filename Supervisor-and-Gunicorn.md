In order to run GlogSMS you must use WSGI application server, you could run Django's development server _(python manage.py runserver)_, but because you could does not mean you should. I have tested and have great expiriences with Gunicorn WSGI server (<http://gunicorn.org/>). It's light on the resources, and relatively easy to implement. You have gunicorn installed, because it's one of dependencies inside requirements.txt file.

For gunicorn to run you will need some process monitoring for autostarting with OS, and for easier management. Here comes supervisord into play (<http://supervisord.org/>). Supervisord is a process control system that will take care not only for running and monitoring gunicorn, but also for running Celery Worker and Celery Beat.

First, install Supervisord

`sudo apt install supervisor`

Copy file from scripts directory _scripts/sms.conf_ to _/etc/supervisor/conf.d/sms.conf_ with command

`sudo cp -v scripts/sms.conf /etc/supervisor/conf.d/sms.conf`

Now you should edit _/etc/supervisor/conf.d/sms.conf_ file with your favorite text editor. Editing is pretty straightforward, mostly user and path information. Just follow comments inside sms.conf file.