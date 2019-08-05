CREATE DATABASE mail_db default CHARACTER SET UTF8;
show databases;

CREATE TABLE insertedaccount
(
no INT(10) AUTO_INCREMENT,
id VARCHAR(32) PRIMARY KEY NOT NULL,
time INT(12)
)

DESC mail_db; //테이블 구조 확인 

--------------------------------------
mail_db안에 insertedaccount 테이블 생성
AUTO_INCREMENT 자동 인덱스 증가

Time 생성하는 쿼리 짜기

(10) 없어도됨?