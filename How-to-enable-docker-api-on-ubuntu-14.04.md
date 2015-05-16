First install docker:
wget -qO- https://get.docker.io/gpg | sudo apt-key add - <br>
sudo sh -c "echo deb http://get.docker.io/ubuntu docker main > /etc/apt/sources.list.d/docker.list" <br>
sudo apt-get update <br>
sudo apt-get install lxc-docker <br>
<br>
Now edit: /etc/default/docker <br>
and past the line:<br>
DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock' <br>
<br>
And restart the service: <br>
service docker restart

<br>
Now intall web sockets to enable noVNC access:<br>
cd /opt<br>
sudo git clone git://github.com/kanaka/noVNC<br>
chown -R YOUR_USER:root /opt/noVNC
