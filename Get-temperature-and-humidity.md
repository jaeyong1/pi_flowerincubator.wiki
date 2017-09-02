### Sensor Information
Sensor : [DHT22 Temperature-Humidity Sensor](http://www.waveshare.com/wiki/DHT22_Temperature-Humidity_Sensor)  
Shopping at : [Eleparts](http://eleparts.co.kr/EPXHLWDP)  
![sensor](http://eleparts.co.kr/data/shopimages/EPX/HLW/DP/1701131631277bb8f6a53168e64a21312.jpg)  


### How to connect DHT22 and Raspberry PI
![pi-GPIO-22](http://www.uugear.com/wordpress/wp-content/uploads/2015/09/gpio_pins.jpg)  


### 1. Get WiringPi from GIT
````
$ git clone git://git.drogon.net/wiringPi
````  

### 2. build wiringPi(library)
````
$ cd wiringPi/
$ ./build
````

### 3. make c file and write codes with editor what you want to use
````
vi dht.c
````
````
/*
* dht.c:
* read temperature and humidity from DHT11 or DHT22 sensor
* by http://webnautes.tistory.com
*
* update : modified output data to wrapping for python code.  http://yongslab.com

 */
 
#include <wiringPi.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
 
#define MAX_TIMINGS    85
#define DHT_PIN        3    /* GPIO-22 */
 
int data[5] = { 0, 0, 0, 0, 0 };
 
int read_dht_data()
{
    uint8_t laststate    = HIGH;
    uint8_t counter        = 0;
    uint8_t j            = 0, i;
 
    data[0] = data[1] = data[2] = data[3] = data[4] = 0;
 
    /* pull pin down for 18 milliseconds */
    pinMode( DHT_PIN, OUTPUT );
    digitalWrite( DHT_PIN, LOW );
    delay( 18 );
 
    /* prepare to read the pin */
    pinMode( DHT_PIN, INPUT );
 
    /* detect change and read data */
    for ( i = 0; i < MAX_TIMINGS; i++ )
    {
        counter = 0;
        while ( digitalRead( DHT_PIN ) == laststate )
        {
            counter++;
            delayMicroseconds( 1 );
            if ( counter == 255 )
            {
                break;
            }
        }
        laststate = digitalRead( DHT_PIN );
 
        if ( counter == 255 )
            break;
 
        /* ignore first 3 transitions */
        if ( (i >= 4) && (i % 2 == 0) )
        {
            /* shove each bit into the storage bytes */
            data[j / 8] <<= 1;
            if ( counter > 16 )
                data[j / 8] |= 1;
            j++;
        }
    }
 
    /*
     * check we read 40 bits (8bit x 5 ) + verify checksum in the last byte
     * print it out if data is good
     */
    if ( (j >= 40) &&
         (data[4] == ( (data[0] + data[1] + data[2] + data[3]) & 0xFF) ) )
    {
        float h = (float)((data[0] << 8) + data[1]) / 10;
        if ( h > 100 )
        {
            h = data[0];    // for DHT11
        }
        float c = (float)(((data[2] & 0x7F) << 8) + data[3]) / 10;
        if ( c > 125 )
        {
            c = data[2];    // for DHT11
        }
        if ( data[2] & 0x80 )
        {
            c = -c;
        }
        float f = c * 1.8f + 32;
       // printf( "Humidity = %.1f %% Temperature = %.1f *C (%.1f *F)\n", h, c, f );
        printf( "OK. Humidity = %.1f %% Temperature = %.1f *C\n", h, c );
        return 1;
    }else  {
        printf( "Data not good, retry\n" );
        return 0;
    }
}
 
int main( void )
{
    //printf( "Raspberry Pi DHT11/DHT22 temperature/humidity test\n" );
 
    if ( wiringPiSetup() == -1 )
        exit( 1 );
 
 		int failedcount = 0;
    while (read_dht_data()!=1)
    {
       delay( 1000 ); /* wait 2 seconds before next read */
       failedcount++;
       if(failedcount>=15)
       {
       		printf("Failed\n");
       		return(0);
       }
    }
    //}
 
    return(0);
}
````

### 4. build my c codes with wiringPi library
````
$ gcc dht.c -o dht.lib -lwiringPi
````
### 5. Test run you library
- Because 1-wire communication is not stable, it can fail several times to read the value. If dht.lib fails to read the value, it retries, and if it reads successfully, the program ends.  
- 1-wire는 안정성이 좋지않기때문에, 값을 읽는데 몇번의 실패를 할 수 있다. dht.lib는 값을 읽는것에 실패할경우 재시도를 하고, 성공적으로 읽으면 프로그램이 끝난다.
````
$ ./dht.lib
Data not good, retry
Data not good, retry
Data not good, retry
Data not good, retry
OK. Humidity = 51.7 % Temperature = 28.6 *C

````
### 6. copy dht.lib to your python path
````
$ cp dht.lib ~/garden/pi_flowerincubator/
````

### 7. Python code to get humidity and temperature data
- Python code to wrapping the dht.lib(c library)
````
import subprocess

def get_humidity_temperature(returnlst):
	curpath = os.getcwd()
	batcmd= "." + curpath + "/dht.lib"
	resultbat = subprocess.check_output(batcmd, shell=True)
	#print("----\n" + resultbat + "------")
	lstbat = resultbat.split('\n')
	for i in range (0, len(lstbat)):
		if "Failed" in lstbat[i]:
			return False
		if "OK." in lstbat[i]:
			#print("Found : " + lstbat[i])
			lstchar = lstbat[i].split(' ')
			returnlst[0] = lstchar[3] # humidity
			returnlst[1] = lstchar[7] # temperature
			print("[dht] humidity = " + returnlst[0] + " %")
			print("[dht] temperature = " + returnlst[1] + " *C")
			return True
````
- use it
````
def main():
	lst=["",""]
	if (get_humidity_temperature(lst) == True):		
		print("[main] humidity = " + lst[0])
		print("[main] temperature = " + lst[1])
````

### 8. Printed values that humidity and temperature
````
$ python getht.py
[dht] humidity = 51.7 %
[dht] temperature = 28.6 *C
[main] humidity = 51.7
[main] temperature = 28.6
````
  
  
### Reference site
**Wiring PI**  
http://wiringpi.com/download-and-install/  
**C code for DHT22 Sensor**  
http://www.uugear.com/portfolio/read-dht1122-temperature-humidity-sensor-from-raspberry-pi/  
  