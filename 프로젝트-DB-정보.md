현재 프로젝트에서 사용하는 DB 정보
데이터베이스 이름 >>
hacker

nodejs 연동 사용자 이름 >>
id: hacker
pw: hacker
//사용자 생성을 위한 쿼리 (Debian 계열 Linux 서버에 설치되는 MySQL 기준):
`CREATE USER 'hacker'@'%' identified by 'hacker';`
`GRANT ALL PRIVILEGES ON hacker.* TO 'hacker'@'%'`
테이블 목록 (모든 테이블의 인코딩은 UTF-8 입니다)>>
member
post

테이블 내용 (member) >>
(컬럼명 – 자료형 – 옵션 – 설명)

id – varchar(20) – Primary Key, Not Null, Unique – 회원 아이디
pw – varchar(20) – Not Null – 회원 비밀번호
nick – varchar(20) – Not Null – 회원 닉네임

테이블 내용 (feed) >>
(컬럼명 – 자료형 – 옵션 – 설명)

feed_num – int – Primary Key, AUTO_INCREMENT – 게시물 고유번호
feed_file – varchar(200) – 없음 – 게시물 첨부파일경로
feed_type – int – Not Null – 게시물 종류
feed_title – varchar(50) – Not Null – 회원 닉네임
feed_text – varchar(5000) – Not Null – 회원 이메일 주소
feed_tag1 – varchar(100) – 없음 – 태그1
feed_tag2 – varchar(100) – 없음 – 태그2
feed_tag3 – varchar(100) – 없음 – 태그3
feed_tag4 – varchar(100) – 없음 – 태그4
feed_tag5 – varchar(100) – 없음 – 태그5
feed_nick – varchar(20) – NOT NULL – 작성자 닉네임
feed_time – datetime – DEFAULT current_timestamp – 작성시각

//생성을 위한 쿼리 (Debian 계열 Linux 서버에 설치되는 MySQL 기준):
`CREATE TABLE `member` (`
  ``id` varchar(20) NOT NULL,`
  ``pw` varchar(20) NOT NULL,`
  ``nick` varchar(20) NOT NULL,`
  `PRIMARY KEY (`id`),`
  `UNIQUE KEY `id` (`id`),`
  `KEY `nick_index` (`nick`),`
`) ENGINE=InnoDB DEFAULT CHARSET=utf8`

`CREATE TABLE post (`
  `post_num int AUTO_INCREMENT,`
  `post_file varchar(200),`
  `post_type int NOT NULL,`
  `post_title varchar(50) NOT NULL,`
  `post_text varchar(5000) NOT NULL,`
  `post_tag1 varchar(100),`
  `post_tag2 varchar(100),`
  `post_tag3 varchar(100),`
  `post_tag4 varchar(100),`
  `post_tag5 varchar(100),`
  `post_nick varchar(20) NOT NULL,`
  `post_time datetime DEFAULT current_timestamp,`
  `PRIMARY KEY(post_num),`
  `KEY `post_nick` (`post_nick`),`
  `FOREIGN KEY (post_nick) REFERENCES member (nick) ON DELETE CASCADE ON UPDATE CASCADE)`
 `DEFAULT CHARSET=utf8`