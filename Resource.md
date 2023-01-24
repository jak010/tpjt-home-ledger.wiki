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