data_timezone_set 함수는 날짜 객체와 타임존 객체를 입력받아 날짜 객체의 타임존 값을 바꾸어 리턴하는 함수,
data_timezone_get 함수는 날짜 객체의 타임존 값을 타임존 객체로 리턴해주는 함수이다.

$datatime;
data_timezone_set($datatime, timezone_open("Asia/Seoul"));
$time=data_format($datatime, "Y/m/d H:i:s");
