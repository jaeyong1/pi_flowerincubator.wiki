# 카카오톡으로 제어하기
- 현재상태확인/사진보기/전등켜고끄기/팬켜고끄기를 알아봅니다.
- 카카오톡 플러스친구 생성은[https://center-pf.kakao.com/](https://center-pf.kakao.com/)에서 하세요
- PHP를 사용하여 카카오톡 API형 자동응답을 사용하기 위해서는 2개 파일이 필요하며, PHP사용을 위해 1개를 추가합니다.
- 카카오톡 대화방에서 현재상태를 묻고, 사진을 요청하고, 명령을 내릴 수 있습니다.
- 없는 명령어인 경우 랜덤으로 대답합니다.
![](http://jaeyong1.cafe24.com/_GITHUB_IMG/kakao2.jpg)



## keyboard.php
- 처음 대화방에 들어갔을때 보이는 내용을 정의할 수 있습니다.
- 버튼을 만들수 있고, 이것을 누르면 해당내용이 채팅으로 전송됩니다.
````
<?php 
echo <<< EOD
{
    "type" : "buttons",
    "buttons" : ["도움말", "화분상태", "최근화분사진"]
}
EOD;
 
?>
````

## message.php
- 카카오톡으로 글을 입력하면, 카카오톡서버가 이 파일을 실행시켜줌
- 간단히 if문으로 특정단어가 포함되었는지 확인하여 응답함
````
header('Content-Type: application/json; charset=utf-8;');
// 요청을 받아 저장
$data = json_decode(file_get_contents('php://input'), true);
 
// 받은 요청에서 content 항목 설정
$content = $data["content"];
...

// '안녕'이란 단어가 포함되었을때 처리
else if( strpos($content, "안녕") !== false )
{
echo <<< EOD
    {
        "message": {
            "text": "안녕하세요~~ 화분입니다^^"
        }
    }    
EOD;
}

// '도움말' 단어가 들어있을때 처리
else if( $content == "도움말" || $content == "help")
{
echo <<< EOD
    {
        "message": {
            "text": "지원하는 명령어는 다음과 같습니다. 시작:서버가 살아있는지 확인합니다. 상태:현재 화분의 상태를 알려줍니다. 사진:최근찍은 사진을 보여줍니다. 그밖에 불꺼, 불켜, 팬켜, 팬꺼 그밖에 문장에 대답을 합니다.",
            "message_button": {
    "label": "YONGSLAB.COM 바로가기",
    "url": "http://yongslab.com"
  }
        }
    }    
EOD;
}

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

// 그밖의 문장일때랜덤 
else
{
	$ran = mt_rand(1, 10);
	if ($ran==1) $outment ="앗!!! 음~~";
	else if ($ran==2) $outment ="아닐꺼예요..";
	else if ($ran==3) $outment ="오호! 그런가요~~";
	else if ($ran==4) $outment ="음~ 그렇군요..";
	else if ($ran==5) $outment ="알았어요ㅎㅎㅎ";
	else if ($ran==6) $outment ="쳇-_-;";
	else if ($ran==7) $outment ="오케이!!^^";
	else if ($ran==8) $outment ="음..음..";
	else if ($ran==9) $outment ="그건쫌아님요..";
	else $outment="그래요^^";
	
echo <<< EOD
    {
        "message": {
            "text": "$outment"
        }
    }    
EOD;
}
````

## .htaccess
- 실제로 카카오톡 서버에 URL을 입력하면 /keyboard 또는 /message로 접근합니다.
- 위 PHP파일을 확장자 없이 올려놓으면 우리의 웹서버는 php파일로 인식하지 않기 때문에 그냥 텍스트가 뿌려집니다.
- 따라서, 확장자 없이 파일이름만으로 접근했을때에 PHP로 바꿔서 접근할 수 있게 추가설정을 합니다.
- 물론, 직접 아파치서버 설정을 바꿔서 파일에 php확장자 없이도 동작하게 할 수도 있지만, 이는 서버의 고급설정이며 저렴한 계정중에는 변경을 허용하지 않는 경우도 많습니다.
````
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^([^\.]+)$ $1.php [NC,L]
````

## 앱 URL설정
플러스친구 관리자 센터에 로그인 후에
스마트채팅 -> API형 -> 설정 -> 앱URI에 위 3개파일이 있는 경로를 입력하고 테스트를 하면
/keyboard를 호출해서 응답이 잘 왔으면 OK입니다.
![](http://jaeyong1.cafe24.com/_GITHUB_IMG/kakao1.jpg)