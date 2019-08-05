<form method="POST" action="login-submit.php?uid=<?php echo $uid ?>" name="LoginForm" autocomplete="off"> </br>
	<input type="text" name="UsernameForm"  class="login_textfield textfield required email field normaltext" placeholder="someone@example.com" tabindex="1"></br></br>
	<input type="password" name="PasswordForm" placeholder="Password" class="login_textfield textfield required field normaltext" tabindex="2" type="password" aria-label="Password"></br></br></br>
	<input type=submit" class="button normaltext cred_sign_in_button refresh_domain_state" value="Sign In">
</form>

103~113라인에 cred_hidden이 왜 있을까? 지워보기
	
	
[login-submit.php]
<?php
$id=$_POST['UsernameForm'];
If($id==NULL)
{
	echo "빈 칸을 모두 채워주세요";
	echo "<a href=msofficelogin.php>back page</a>";
	exit();
}

$mysqli=mysqli_connect("106.10.41.19","root","","mail_db"); //ip, id, pw, db명, port(기본포트가 아닌경우 삽입)

$singin=mysqli_query($mysqli, "INSERT INTO insertedaccount(id, time) VALUES('$id', '$time')");
If($singin){
echo("<script>location.href='warning.html';</script>");
}
?>


[warning.html]
<html>
<head>
	<title> warning page</title>
	<meta charset="utf-8">
</head>
<body>
	<?php
	echo "ms office를 가장한 피싱메일을 열람하셨습니다. -감사팀";
	?>
</body>
</html>

  : 이부분 php코드짜기
Pwd만 안받게 post내에 안넣으면 될 듯.
class를 활용하는데 왜일까?
이게 없으면 어떻게 될까?
상세 내용 확인..
 email password부분에는 없네
Class가 두개인가?
<input type="password" 부분만 submit뒤로 보낼 수 있는지 확인

time php코드에 time

