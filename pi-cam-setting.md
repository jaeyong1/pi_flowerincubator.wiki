1. 우선 라즈베리 파이를 최신 버전으로 업그레이드 해줍니다.
sudo apt-get update
sudo apt-get upgrade

2. 라즈베리 파이 설정으로 가서 카메라 사용을 enable로 바꿔줍니다.
 (1) 터미널에서 sudo raspi-config 를 입력합니다.
sudo raspi-config

 (2) Raspi-config 화면에서 5번 Enable Camera 선택합니다.

 (3) Enable을 선택하고 설정창을 나옵니다.(설정 완료후 reboot 해줍니다.)


3. 재부팅 후 raspistill / raspivid 명령어로 카메라를 사용해 봅시다.
사진 촬영(5초 후 촬영) - image.jpg로 저장됩니다.
raspistill -o image.jpg

동영상 촬영(5초간 촬영) - video.h264로 저장됩니다.
raspivid -o video.h264

주로 사용하는 명령어
-o 파일명 -> 파일명으로 저장
-t 시간 -> 시간 후에 촬영(단위 ms, 기본 5초)
-w. -h -> 사진 크기 세팅(w 넓이, h 높이)
-q -> 사진 파일 품질 조정(0~100)
-d -> demo 모드
-k -> keypress 모드(엔터 누르면 촬영)
-s -> signal 모드(신호가 들어오면 촬영)
-br -> 밝기 조정(0~100)