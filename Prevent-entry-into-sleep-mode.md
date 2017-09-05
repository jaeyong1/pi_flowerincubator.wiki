````
pi@raspberrypi:~ $ su nano /etc/lightdm/lightdm.conf

    [SeatDefaults]
    xserver-command=X -s 0 -dpms

````
- find command from [SeatDeafaults]. And remove #, add option
