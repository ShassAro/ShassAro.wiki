# Introduction
Celery is our chosen tool for scheduling tasks.
It has a lot of advantages: integration with a django project code, using django's DB for it's logging, etc..

# Celery python files
## celery.py
Used for defining the celery app itself. All pure-celery settings would be implemented in this python file.
## tasks.py
All of the tasks that are to be used in our code are to be written in this python file.

