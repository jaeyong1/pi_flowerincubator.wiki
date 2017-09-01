This code prevents the program from running multiple times.
It is used to access the PI camera at the same time, or prevent simultaneous access to the GPIO PIN or redundant FTP connection.

### Install the tendo
````
$ su
(YOUR PASSWORD)

# pip install tendo
````

Add to###  the top of Python code
````
from tendo import singleton
me = singleton.SingleInstance()
````
