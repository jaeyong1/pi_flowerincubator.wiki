Use wireless LAN(WiFi) to connect to the Internet in the house.  
It is more convenient to change places than to use wired LAN.  
무선 WiFi를 사용하여 인터넷에 연결할 수 있도록 설정한다.  
유선랜을 이용하는것보다 장소변경이 자유롭다.  

Setting example)
- AP SSID : jaeyong-2.4G
- PASSWORD : 12345678
````
$ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf


ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="jaeyong-2.4G"
    psk="12345678"
    key_mgmt=WPA-PSK
}

````
