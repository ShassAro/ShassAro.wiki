A script for the scavage cron job exists under: Bl_project/Bl/scripts/scavager_for_cron.py
</br>
This script should be configured through a cron job in the system. This is the cron job file I've created in our development environment:
</br>

`* * * * * root /home/shay/virtualEnv/bin/python /home/shay/Documents/ShassAro/Bl_project/Bl/scripts/scavager_for_cron.py >> /var/log/scavager.log`

</br>
The python path mentioned here should point to the python executable for the Bl project, and the script path should be revised as well.