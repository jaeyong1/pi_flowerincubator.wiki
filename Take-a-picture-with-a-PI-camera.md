When the timer expires in the program, take a picture, save it as a file, and resize it.  
For more information about shell commands, see [Enable PI Camera](https://github.com/jaeyong1/pi_flowerincubator/wiki/Enable-PI-Camera)

프로그램에서 타이머가 만료되면 사진을 찍어 파일로 저장하고 리사이즈를 한다.  
쉘커맨드는 자세한 설명은 [Enable PI Camera](https://github.com/jaeyong1/pi_flowerincubator/wiki/Enable-PI-Camera)에 있다.

### Python code
````
import os;
import time
import datetime

def takepicture():
	curpath = os.getcwd()
	now = time.localtime()	
	s = "%04d-%02d-%02d_%02d-%02d-%02d" % (now.tm_year, now.tm_mon, now.tm_mday, now.tm_hour, now.tm_min, now.tm_sec)
	#print s
	shellcmd = "raspistill -o " + curpath + "/"+ s +".jpg"
	#print shellcmd
	print("take picture after 5 sec")
	os.system(shellcmd)
	
	print("resize image")
	#convert 2017-08-28_16-10-09.jpg -resize 1024 2017-08-28_16-10-09.jpg #width:1024
	resizecmd = "convert " + curpath + "/"+ s +".jpg -resize 1024 " + curpath + "/"+ s +".jpg"
	os.system(resizecmd)
	
````
