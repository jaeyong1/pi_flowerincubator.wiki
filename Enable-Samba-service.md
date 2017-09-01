## step 1. install samba
pi@raspberrypi:~ $ sudo apt-get install samba samba-common-bin

## step 2. add pi user
pi@raspberrypi:~ $ sudo smbpasswd -a pi

## step 3. add config for pi user
pi@raspberrypi:~ $ sudo vi /etc/samba/smb.conf

    [pi] 
    comment = pi 
    folder path=/home/pi 
    valid user = pi 
    writable = yes 
    browseable = yes

## step 4. samba restart
pi@raspberrypi:~ $ service smbd restart

## access example
user id : pi <br>
password : you has inputted on step 2. <br>

    \\192.168.0.9\
    \\192.168.0.9\pi\garden\pi_flowerincubator
