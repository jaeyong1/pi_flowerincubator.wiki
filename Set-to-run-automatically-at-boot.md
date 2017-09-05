## Start manually
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py


## Start automatically when boot up
pi@raspberrypi:~ $ sudo nano /etc/profile <br>
add at last line<br>

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

## Restart when process dead
### 1. make script
- run "ps -ef" to check currently running application

### 2. Make script : If there is no process, restart it.
- pscheck_run.sh
````
#!/bin/bash 
http="`ps -ef | grep flowerincubator.py | grep -v grep | wc -l`"
if [ "$http" -eq "0" ] ; then
	echo "program not in running, start"
	python /home/pi/garden/pi_flowerincubator/flowerincubator.py &
fi
````

### 3. every 5 minutes, run script by crabtab(linux util)
- edit scheduler
````
 $ crontab -e
````
- add command in first line
````
*/5 * * * * /home/pi/garden/pi_flowerincubator/pscheck_run.sh
````

### 4. start crabtab when boot up
````

````
==> If an application suddenly dies, it can be restarted