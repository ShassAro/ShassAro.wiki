First install docker:
sudo apt-get install docker.io

Now edit: /etc/default/docker.io
and past the line:
DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock'

And restart the service:
service docker.io restart
