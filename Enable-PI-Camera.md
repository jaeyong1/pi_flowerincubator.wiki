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

사진 촬영(기본값:5초 후 촬영) - image.jpg로 저장됩니다.
````
raspistill -o image.jpg
````

동영상 촬영(기본값:5초간 촬영) - video.h264로 저장됩니다.
````
raspivid -o video.h264
````

주로 사용하는 명령어
````
-o 파일명 -> 파일명으로 저장
-t 시간 -> 시간 후에 촬영(단위 ms, 기본 5초)
-w. -h -> 사진 크기 세팅(w 넓이, h 높이)
-q -> 사진 파일 품질 조정(0~100)
-d -> demo 모드
-k -> keypress 모드(엔터 누르면 촬영)
-s -> signal 모드(신호가 들어오면 촬영)
-br -> 밝기 조정(0~100)
````

리사이즈를 위해서 ..
````
sudo apt-get install imagemagick
````
Example
````
convert example.png -resize 200×100 example.png
convert example.png -resize 200 example.png (가로만 설정)
````