This code prevents the program running multiple times.
It is used to prevent accessing the PI camera at the same time, or prevent simultaneous access to the GPIO PIN or redundant FTP connection.

이 코드는 프로그램이 여러번 실행되는것을 방지합니다.
PI카메라에 동시에 접근하거나, GPIO PIN에 동시에 접근 또는 FTP 서버에 중복으로 접속 하는것을 막기 위해서 사용했습니다.


### Install the tendo
````
$ su
(YOUR PASSWORD)

# pip install tendo
````

### Add to the top of Python code
````
from tendo import singleton
me = singleton.SingleInstance()
````

### A message is output at the time of duplicate execution and terminated.
````
Another instance is already running, quitting.
````
