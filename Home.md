README.md


1. 고객은 이메일과 비밀번호 입력을 통해서 회원 가입을 할 수 있습니다. 
2. 고객은 회원 가입이후, 로그인과 로그아웃을 할 수 있습니다. 
3.


## Resource

MEMBER
- email
- password
- is_active
- last_login
- date_of_create
- date_of_update

AccountBook
- account_book_id
- account_book_name
- account_book_description
- create_at: 생성일
- update_at: 수정일
 

AccountBookHistory
- AccountBook_id
- amount: 금액
- description: 설명
- create_at: 생성일
- update_at: 수정일
- is_active : 가계부 삭제여부


## SPEC

인증 관리
- POST, session,  로그인
- DELETE, session, 로그아웃

멤버 관리
- POST, members/signup, 회원가입

가계부 CRUD
- POST, accounts/account_id/book, 가계부 등록
- PUT, accounts/account_id/book, 가계부 수정
- DELETE, accounts/account_id/book/book_id, 가계부 삭제 (SOFT DELETE)

- GET, accounts/account_id/book, 가계부 목록조회
- GET, accounts/account_id/book/book_id, 가계부 상세조회

- POST, account/account_id/book/book_id/restore, 가계부 복원하기
