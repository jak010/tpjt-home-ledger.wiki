# Member
- id: 사용자 pk
- email: 사용자 이메일
- password: 사용자 패스워드
- is_active: 계정 활성화 여부
- last_login: 마지막 로그인 시간
- date_of_create : 생성일
- date_of_update: 수정일

# Member Session
- session_id: 세션 id
- token: jwt 토큰
- expire_time: 토큰 만료시간
- iat_time : 토큰 발급시간

# AccountBook
- reference_id: 가계부 pk
- name: 가계부 명
- description: 가계부 설명
- date_of_create: 생성일
- date_of_update: 수정일
 

# AccountBookHistory
- reference_id: 가계부 내역 pk
- amount: 금액
- memo: 설명
- is_active : 가계부 삭제여부
- date_of_create: 생성일
- date_of_update: 수정일
- account_book_id: fk

# SQL

```sql
CREATE TABLE `member_session` (
  `session_id` char(32) NOT NULL,
  `token` longtext NOT NULL,
  `expire_time` int(10) unsigned NOT NULL,
  `iat_time` int(10) unsigned NOT NULL,
  `member_id` bigint(20) NOT NULL,
  PRIMARY KEY (`session_id`),  
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


show create table account_book ;

CREATE TABLE `account_book` (
  `reference_id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(128) NOT NULL,
  `description` varchar(256) NOT NULL,
  `author_id` bigint(20) DEFAULT NULL,
  `date_of_create` datetime(6) NOT NULL,
  `date_of_update` datetime(6) NOT NULL,
  PRIMARY KEY (`reference_id`),
  UNIQUE KEY `author_id` (`author_id`),  
) ENGINE=InnoDB DEFAULT CHARSET=utf8



CREATE TABLE `accountbook` (
  `reference_id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(128) NOT NULL,
  `description` varchar(256) NOT NULL,
  `author_id` bigint(20) DEFAULT NULL,
  `date_of_create` datetime(6) NOT NULL,
  `date_of_update` datetime(6) NOT NULL,
  PRIMARY KEY (`reference_id`),
) ENGINE=InnoDB DEFAULT CHARSET=utf8


CREATE TABLE `accountbook_history` (
  `date_of_create` datetime(6) NOT NULL,
  `reference_id` int(11) NOT NULL AUTO_INCREMENT,
  `is_active` tinyint(1) NOT NULL,
  `memo` varchar(128) NOT NULL,
  `amount` int(10) unsigned NOT NULL,
  `account_book_id` int(11) DEFAULT NULL,
  `date_of_update` datetime(6) NOT NULL,
  PRIMARY KEY (`reference_id`),
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```
