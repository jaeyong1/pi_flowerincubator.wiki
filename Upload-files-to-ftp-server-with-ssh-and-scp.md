It is the linux system command for uploading the pictures taken with the PI camera to the web server(cafe24.com) by FTP.
The file path of a photo file and the directory on the ftp server are as follows:

PI카메라로 찍은사진을 웹서버(cafe24.com)에 FTP로 접속해서 올리는 리눅스 시스템명령어 입니다.
사진파일경로와 서버의 디렉토리는 다음과 같습니다.

- image file: /home/pi/garden/image.jpg
- ftp directory path : /www/garden/pictures

[Linux system command]
````
# scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures
````
In this case, you have to type your password every time when you run it, but you can use sshpass to automate it.

이 경우 실행할때마다 비밀번호를 매번 쳐야하는데, 이를 쉘스크립트 자동화 하기 위해서 sshpass를 같이 사용합니다.


### Insetall the sshpass
````
# sudo apt-get install sshpass -y
````

# 1. Example of ssh and scp combination
````
  # sshpass -p qk***! scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures
````
# 2. Read password from file(For the purpose of hiding passwords from the command line)
  # sshpass -f /home/pi/garden/ftppassword.txt scp /home/pi/garden/image.jpg jaeyong1@jaeyong1.cafe24.com:www/garden/pictures

----