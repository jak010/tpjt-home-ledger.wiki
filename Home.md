# README.md

- `SUBJECT`: 본인의 소비/내역을 관리하자

## 개발 노트
- Project Layout은 src layout 구조를 적용함  
    - django project 내부로부터 test를 분리하기 위함    
- `HTTP POST` 및 `PUT` 요청의 Content-type은 `form-data`

### 인증 관련
 - login API를 통해 얻은 `access_token`을 `request header`에 삽입하여 인증함
    - Key: `access-token`
    - Value: `/api/login`의 `access_token`    

### API Lists
- Count: 14
- Pefix URL: `^api/`

#### 인증 관련 
- [x] `POST` 로그인, `login`
- [x] `DELETE` 로그아웃, `logout`
#### 사용자 관련
- [x] `POST` 사용자 생성하기, `member`
#### 가계부 관련
- [x] `GET` 가계부 목록조회: `account/book`
- [x] `POST` 가계부 생성하기: `acoount/book`
- [x] `GET`  가계부 상세보기: `account/book/:book_id`
- [ ] `PUT` 가계부 수정하기:  `account/book/:book_id`
- [ ] `DELETE` 가계부 삭제하기: `account/book/:book_id`
#### 가계부 내역 관련 
- [ ] `GET` 가계부 내역 조회하기: `account/book/:account_book_id/history`
- [x] `POST` 가계부 내역 생성하기: `account/book/:account_book_id/history`
- [x] `DELETE` 가계부 내역 삭제하기: `account/book/account_book_id/history/:account_book_history_id`
- [x] `PUT` 가계부 내역 수정하기: `account/book/:account_book_id/history/:account_book_history_id`
- [ ] `GET` 가계부 내역 삭제 항목 조회 `account/book/:account_book_id/history/:account_book_history_id/remove`
- [ ] `PUT` 가계부 내역 복원하기 `account/book/:account_book_id/history/:account_book_history_id/restore`
