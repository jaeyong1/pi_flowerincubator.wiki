## start manually
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py


http://www.rasplay.org/?p=4854

## start automatically when boot up
pi@raspberrypi:~ $ sudo nano /etc/profile <br>
add at last line<br>

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

## Restart when process dead
### 1. make script
- run "ps -ef" to check currently running application

### 2. if not exist, start program
````
#!/bin/bash 
http="`ps -ef | grep flowerincubator.py | grep -v grep | wc -l`"
if [ "$http" -eq "0" ] ; then
	echo "program not in running, start"
	python /home/pi/garden/pi_flowerincubator/flowerincubator.py &
fi
````

### 3. every 10 minute run by crabtab(linux util)
### 4. start crabtab when boot up

==> If an application suddenly dies, it can be restarted