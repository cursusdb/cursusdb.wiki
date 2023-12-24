Check if you have option

`grep DefaultTimeoutStopSec /etc/systemd/system.conf`

You should see

`#DefaultTimeoutStopSec=90s`

Let's change it to 2 minutes for this example

`sudo nano /etc/systemd/system.conf`

Uncomment and change to 120s
![Screenshot from 2023-12-24 02-41-54](https://github.com/cursusdb/cursusdb/assets/102377168/3176fb7c-12db-4e8e-9a40-e348f09c9514)

Save and you're done.