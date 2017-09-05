### 1. First, upgrade apt-get to the latest version.
먼저 apt-get을 최신 버전으로 업데이트, 업그레이드 합니다.
````
sudo apt-get update
sudo apt-get upgrade
````

### 2. Runs raspberry pi settings and turns camera use on.  
라즈베리파이 설정에서 카메라 사용을 enable로 바꿉니다.
````
pi@raspberrypi:~ $ sudo raspi-config
-> 5 Interface Options 
-> P1 Camera 
-> Enable Camera
-> Reboot
````

### 3. After reboot, you can use raspistill and raspivid commands for using pi camera.  
재부팅 후 raspistill 또는 raspivid 명령어로 카메라를 사용합니다.  

Take a picture after default delay time(5sec) and save to image.jpg
사진 촬영(기본값:5초 후 촬영)후 image.jpg로 저장
````
raspistill -o image.jpg
````

Recording the movie after default delay time(5sec) and save to video.h264
동영상 촬영(기본값:5초간 촬영) video.h264로 저장.
````
raspivid -o video.h264
````

### Options
주로 사용하는 명령어

````
-o, --output    : Output filename <filename> (-o 저장할 파일이름)
-t, --timeout   : Time (in ms) before takes picture and shuts down (if not specified, set to 5s) 촬영전 대기시간, 기본값5초,단위 ms)

-w. -h -> 사진 크기 세팅(w 넓이, h 높이)
-q -> 사진 파일 품질 조정(0~100)
-d -> demo 모드
-k -> keypress 모드(엔터 누르면 촬영)
-s -> signal 모드(신호가 들어오면 촬영)
-br -> 밝기 조정(0~100)
````

Resize the picture
````
sudo apt-get install imagemagick
````
Example
````
convert example.png -resize 200×100 example.png
convert example.png -resize 200 example.png    => width only
````