# ACCOUNT BOOK HISTORY
- [가계부 내역 생성하기](#가계부_내역_생성하기)
- [가계부 내역 수정하기](#가계부-내역-수정하기)
- [가계부 내역 삭제하기](#가계부_내역_삭제하기)



## 가계부 내역 생성하기
- Method: `POST`
- URL: `account/book/:account_book_id/history`

### Request
 - None

### Response
 - `201`, 가계부 내역 생성 성공


## 가계부 내역 수정하기
- Method: `PUT`
- URL: `account/book/:account_book_id/history/:account_book_history_id`
- Path Parmeter
  - account_book_id: 가계부 pk
  - account_book_history_id: 가계부 내역 pk

### Request
 - `amount:int`, 금액
 - `memo:str`, 메모

### Response
 - 201, 가계부 내역 수정 성공 시


## 가계부 내역 삭제하기
- Method: `DELETE`
- URL: `account/book/:account_book_id/history/:account_book_history_id`
- Path Parmeter
  - account_book_id: 가계부 pk
  - account_book_history_id: 가계부 내역 pk

### Request
 - None

### Response
 - 200, 가계부 내역 삭제 성공 시 



