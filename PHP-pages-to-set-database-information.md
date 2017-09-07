## how to access the DB (PHP)

### db_config.php
- You need to contact your server administrator for this information.
- 이 정보는 서버관리자에게 문의해야 합니다.
````
<?php
$mysql_hostname = 'localhost';
$mysql_username = 'MYSQL_ACCESSID';
$mysql_password = 'MYSQL_PASSWORD';
$mysql_database = 'DATABASE_NAME';
$mysql_port = '3306';
$mysql_charset = 'utf8';
?>
````

### Write information into DB
- set_garden_now.php
````
<?php

include 'db_config.php';


//1. get mysql connection
$connect = @mysql_connect($mysql_hostname.':'.$mysql_port, $mysql_username, $mysql_password); 

if(!$connect){
	echo '[연결실패] : '.mysql_error().'<br>'; 
	die('MySQL 서버에 연결할 수 없습니다.');
} 
//2. Select database
@mysql_select_db($mysql_database, $connect) or die('DB 선택 실패');

//3. Select character set
mysql_query(' SET NAMES '.$mysql_charset);

//4. query for db update 
$query = 'UPDATE  tb_remote_garden_now SET tm=now(), lamp = '.$lamp.', fan ='.$fan.', humidity ='.$humidity.', temperature='.$temperature;
echo '$query = '. $query .'<br>';

//5. execute query
$result = mysql_query($query);

// print
//echo 'query='.$query.'<br>';
if ($result)
{
	echo 'result ok';
}
else
{
	echo 'result failed';
}
?>
````
