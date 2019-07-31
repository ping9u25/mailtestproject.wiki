[main.php]

<?
session_start();
If(!isset($_SESSION['userid'])) //세션이 존재하지 않을 때
{
	header ('Location: ./login.html');
}

echo "홈(로그인 성공)";
echo "<a href=logout.php>로그아웃</a>";

(여기에 alert를 만들어서(alert.php를 만들어야하나?) 로그인 성공시 결과 메시지 출력하기!!!)


?>

[login.html]

<html>
<head>
	<title>login page</title>
	<meta charset="utf-8">
	
</head>
<body>
	<form method="post" action="/login_check.php">
		<div>
			<label for="name">이름</label>
			<input type="text" name="name" placeholder="김힘찬"/>
		</div>
		<div>
			<label for="birth">생년월일</label>
			<input type="text" name="birth" placeholder=""/>
		</div>
		
		<div class="button">
			<button type="submit"> 조회 </button>
		</div>
	</form>
</body>
</html>

[register.php]
<?php
$id=$_POST['id'];//이런 식으로 보내고 id변수로 받기
$birth=$_POST['birth'];

if($id==NULL || $birth==NULL)
{ 
	echo "빈 칸을 모두 채워주세요";
	echo "<a href=login.html>back page</a>";
	exit();
}

$mysqli=mysqli_connect("localhost","root","12345","test2");

//$check="SELECT *from user_info WHERE userid='$id'";
$result=$mysqli->query($check);
if($result->num_rows==1)
{
	echo "중복된 id입니다.";
	echo "<a href=signUp.html>back page</a>";
	exit();
}
$signup=mysqli_query($mysqli, "INSERT INTO user_info(userid, userpw, name, email) VALUES ('$id', '$pw', '$name', '$email')");
if($signup){
echo "sign up success";
}
?>

[login_check.php]
<?php
session_start();
$id=$_POST['id'];
$pw=$_POST['pw'];
$mysqli=mysqli_connect("localhost","root","비밀번호","test2");

$check="SELECT * FROM user_info WHERE userid='$id'";
$result=$mysqli->query($check);
if($result->num_row==1){
	$row=$result->fetch_array(MYSQLI_ASSOC);
	if($row['userpw']==$pw){
		$_SESSION['userid']=$id;
		if(isset($_SESSION['userid']))
		{
			header('Location: ./main.php');
		}
		else{
			echo "세선 저장 실패";
		}
	}
	else{
		echo "wrong id or pw";
	}
}
else{
	echo " wrong id or pw";

}
?>

 https://wisetrue.tistory.com/28?category=748185



 

<?php
	echo "<script>alert(\"이렇게 띄우면 되잖아\");</script>";
?>

$flag=hello;
echo "<script>alert('{$flag}');</script>";


$val=ㄱㄴㄷ;
echo "<script>alert('안녕하세요 저는 {$val}입니다.');</script>";
//값을 적는방식

값을 받아와서 출력하는 방식
$msg='신규'.number_format($newcount).'건, 갱신'.number_format($upcount),'건, 총'.number_format($total_line).'건 등록되었습니다.';

echo "<script type=\"text/javascript\">alert('$msg');</script>";

echo"<script type=\"text/javascript\">alert(\"$msg\");history.go(-1);</script>";


	



