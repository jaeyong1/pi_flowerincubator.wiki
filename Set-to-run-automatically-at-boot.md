## Start manually
명령어를 입력하여 시작하는 방법
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py


## Start automatically when boot up
부팅과정중에 등록하여 시작하는 방법
pi@raspberrypi:~ $ sudo nano /etc/profile <br>
add at last line<br>

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

## Restart when program terminated
프로그램이 불시에 종료되었을때, 다시 실행시켜주는 방법

### 1. Make script : If there is no process, restart it.
````
$ vi pscheck_run.sh
````
````
#!/bin/bash 
http="`ps -ef | grep flowerincubator.py | grep -v grep | wc -l`"
if [ "$http" -eq "0" ] ; then
	echo "program not in running, start"
	python /home/pi/garden/pi_flowerincubator/flowerincubator.py &
fi
````
- first, run "ps -ef" to check currently running application
- use "grep" for filtering
- use "grep -v" for filtering (invert matching)
- use "wc -l" to count
- if returned "0", start program

### 3. every 5 minutes, run script by cron(linux util)
- edit scheduler
````
 $ crontab -e
````
- add command in first line
````
*/5 * * * * /home/pi/garden/pi_flowerincubator/pscheck_run.sh
````

### 4. check cron daemon is running
- get process id and kill it
````
pi@raspberrypi:~ $ ps -ef | grep cron
root       379     1  0 13:38 ?        00:00:00 /usr/sbin/cron -f
pi        1605  1586  0 13:42 pts/0    00:00:00 grep --color=auto cron

pi@raspberrypi:~ $ ps -ef | grep flower
pi        1143  1022  1 13:39 tty1     00:00:02 python /home/pi/garden/pi_flowerincubator/flowerincubator.py
pi        1611  1586  0 13:42 pts/0    00:00:00 grep --color=auto flower
````
- kill process (at 13:42)
````
pi@raspberrypi:~ $ kill 1143

pi@raspberrypi:~ $ ps -ef | grep flower
pi        1613  1586  0 13:42 pts/0    00:00:00 grep --color=auto flower

````
- Every 5 mins, script is runned by cron (restarted at 13:45)
````
pi@raspberrypi:~ $ ps -ef | grep flower
pi        1637     1  0 13:45 ?        00:00:02 python /home/pi/garden/pi_flowerincubator/flowerincubator.py
pi        1693  1586  0 13:49 pts/0    00:00:00 grep --color=auto flower
pi@raspberrypi:~ $
````