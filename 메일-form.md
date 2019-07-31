https://developer.mozilla.org/ko/docs/Learn/Server-side/First_steps/Client-Server_overview

https://www2.microstrategy.com/producthelp/10.10/WebUser/WebHelp/Lang_1042/Content/Importing_data_from_a_URL.htm

https://jay-ji.tistory.com/19
Webserver and http(a primer)

웹브라우저는 hyper text transport protocol을 사용하여 웹서버와 통신을 한다.
웹 페이지의 링크를 클릭하거나, form을 전송하거나, 검색을 시작하거나 할 때 웹 브라우저는 http request를 서버에 보낸다.





apache module
https://httpd.apache.org/docs/2.2/ko/mod/mod_log_config.html#formats
https://d2.naver.com/helloworld/3585246

LogFormat "%h %l %u %t \"%r\" %>s %b %D \"%{Referer}i\" \"%{User-Agent}i\"" combined CustomLog "| /~<del>/apache/bin/rotatelogs -l /</del>~/logs/apache/access.log.%Y%m%d 86400" combined env=!nolog-request 

123.123.123.123 - - [12/Apr/2018:17:03:50 +0900] "GET /api/aaaa HTTP/1.1" 200 34 1468 "https://m.naver.com" "Mozilla/5.0 (iPhone; CPU iPhone OS 11_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Mobile/15E216 NAVER(inapp; search; 580; 8.6.3; 7)" 

원격 호스트 ip주소(요청자) / 요청 시간/ get메서드 사용하고,api/aaaa/경로에 http/1.1의 프로토콜로 요청 / http상태코드/ http헤더를 제외한 전송 바이트 수/ 요청을 처리하는데 걸린 시간/ referrer

https://github.com/pentestgeek/phishing-frenzy-templates/commit/74b369b9739d23fb3ed96364cef7861517f7a19e


