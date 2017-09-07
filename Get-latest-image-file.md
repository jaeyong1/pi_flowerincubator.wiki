사진이라는 단어가 있으면 FTP로 올려둔 사진중에서 가장 나중의 파일을 전송해주도록 한다.

````
// '사진'이란 단어가 포함되었을때 처리
else if( strpos($content, "사진") !== false )
{
	$dir = '../pictures';
	$files = scandir($dir);
	rsort($files);
	//echo "latest :".$files[0]."\n";
	$picurl = "http://jaeyong1.cafe24.com/garden/pictures/".$files[0];
	$pictext = "가장 최근사진을 불러옵니다. ". $files[0];
echo <<< EOD
    {
        "message": {        
        	  "text": "$pictext" , 
            "photo" : {
            	"url": "$picurl" ,
      				"width": 640,
      				"height": 480
            }
          
        }
    }    
EOD;
}
````