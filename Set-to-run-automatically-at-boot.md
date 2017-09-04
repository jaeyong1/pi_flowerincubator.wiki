## run manually
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py
  
   
  
[SOME PROBLEM IN HERE]/...
## run automatically when boot up as daemon
pi@raspberrypi:~ $ sudo nano /etc/profile <br>
add at last line<br>

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

>>> 문제점.. 부팅중 3번 실행됨

## Check process

    ps -ef