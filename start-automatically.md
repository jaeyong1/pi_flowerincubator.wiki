## run manually
pi@raspberrypi:~ $ python garden/pi_flowerincubator/flowerincubator.py


## run automatically when boot up as daemon
sudo nano /etc/profile

    python /home/pi/garden/pi_flowerincubator/flowerincubator.py &

## Check process

    ps -ef