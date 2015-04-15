# Introduction
Celery is our chosen tool for scheduling tasks.<br />
It has a lot of advantages: integration with a django project code, using django's DB for it's logging, etc..

# Celery python files
## celery.py
Used for defining the celery app itself. All pure-celery settings would be implemented in this python file.<br />
## tasks.py
All of the tasks that are to be used in our code are to be written in this python file.<br />

# Celery Daemon Configurations
In order to make sure celery runs on every BL server we install, please follow the instructions found in the following link:
[http://docs.celeryproject.org/en/latest/tutorials/daemonizing.html#daemonizing](http://docs.celeryproject.org/en/latest/tutorials/daemonizing.html#daemonizing)<br />
Our chosen method is to use init scripts to create celeryd.<br />
These init files should be uploaded to git in the future.<br />

# Use Celery to Create a Task
## Create The Tasks's Code
The code that your task performs are to be written in the tasks.py file of the BL project.<br />

Example task:<br />
`
@shared_task<br />
def test_echo(str):<br />
    logger.info('Testing echo with string {0}'.format(str))<br />
    return 'The test task executed with argument "%s" ' % str<br />
`