Intall web sockets to enable noVNC access:<br>
cd /opt<br>
sudo git clone git://github.com/kanaka/noVNC<br>
chown -R YOUR_USER:root /opt/noVNC
<br><br>
Install redis (via yum or apt) <br>
For ubuntu: sudo apt-get install redis-server; sudo service redis-server restart; redis-cli ping <br>
You should receive a "PONG" message".
<br><br>
pip install django-websocket-redis django djangorestframework django-cors-headers django-filter jsonfield<br>
pip install docker-py==1.0.0<br>
<br>
<br>
COMPLETE SERVER DEPLOYMENT
<br>