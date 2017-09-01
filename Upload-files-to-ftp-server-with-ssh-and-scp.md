It is the linux system command for uploading the pictures taken with the PI camera to the web server(cafe24.com) by FTP.
The file path of a photo file and the directory on the ftp server are as follows:

PI카메라로 찍은사진을 웹서버(cafe24.com)에 FTP로 접속해서 올리는 리눅스 시스템명령어 입니다.
사진파일경로와 서버의 디렉토리는 다음과 같습니다.

### Source. image file: /home/pi/garden/image.jpg
### Destination. ftp directory path : /www/garden/pictures

[시스템명령어]
````
# scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures
````
이 경우 실행할때마다 비밀번호를 매번 쳐야하는데, 이를 쉘스크립트 자동화 하기 위해서 sshpass를 같이 사용합니다.


### sshpass 설치 방법
````
# sudo apt-get install sshpass -y
````

# 1. 위 ssh명령어를 뒤에 붙여서 같이 씀
````
  # sshpass -p qk***! scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures
````
# 2. 비밀번호를 파일에서 읽음(명령어줄에서 숨기는 목적)
  # sshpass -f /home/pi/garden/ftppassword.txt scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures

----