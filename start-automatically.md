## run manually
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py


## run automatically when boot up as daemon
pi@raspberrypi:~ $ sudo nano /etc/profile
add last line

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

## Check process

    ps -ef