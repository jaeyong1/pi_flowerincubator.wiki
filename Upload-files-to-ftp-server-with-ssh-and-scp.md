It is the system command for uploading the pictures taken with the PI camera to the web server(cafe24.com) by FTP.

PI카메라로 찍은사진을 웹서버(cafe24.com)에 FTP로 접속해서 올리는 시스템명령어 입니다.

----
이미지파일을 FTP 서버로 올리기 위해서..
To send image file to my FTP server(jaeyong1.cafe24.com) use ssh

# Source file: /home/pi/garden/image.jpg
# Destination : /www/garden/pictures

[명령어]
# scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures

하지만 비밀번호를 매번 쳐야하는데, 이를 자동화 하기 위해서 sshpass를 같이 사용
[sshpass 설치]
# sudo apt-get install sshpass -y

1. 위 ssh명령어를 뒤에 붙여서 같이 씀
  # sshpass -p qk***! scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures

2. 비밀번호를 파일에서 읽음(명령어줄에서 숨기는 목적)
  # sshpass -f /home/pi/garden/ftppassword.txt scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures

----