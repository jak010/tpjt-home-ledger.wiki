# ACCOUNT BOOK
 - [가계부 목록조회](#가계부_목록조회)
 - [가계부 생성하기](#가계부_생성하기)
 - [가계부 상세보기](#가계부_상세보기)


## 가계부 목록조회
 - Method: GET
 - URL: `account/book`

### Request
 - None

### Response
 - `200`
    ```json
    {
        "summary": {
            "count": 3
        },
        "items": [
            {
                "reference_id": 1,
                "name": "first_account_book",
                "description": "first_account_book_description",
                "date_of_create": "2023-01-24T11:46:35.328462Z",
                "date_of_update": "2023-01-24T11:46:35.328502Z"
            }
        ]
    }
    ```
  - `400`, 멤버 정보를 찾을 수 없음
    

## 가계부 생성하기
 - Method: POST
 - URL: `account/book`

### Request
 - name: 가계부 명
    - max_length: 128
 - description: 가계부 설명
    - max_length: 256

### Response
 - `201`, 가계부 생성 성공
 - `400`, 멤버 정보를 찾을 수 없음


## 가계부 상세보기
 - Method: GET
 - URL: `account/book/:book_id`
 - Path Parmeter
   - book_id: 가계부 기본키(int)

### Request
 - None

### Response
- 200
    ```json
    {
        "account_book": {
            "reference_id": 1,
            "name": "first_account_book",
            "description": "first_account_book_description",
            "date_of_create": "2023-01-24T11:46:35.328462Z",
            "date_of_update": "2023-01-24T11:46:35.328502Z"
        },
        "historys": [
            {
                "reference_id": 2,
                "amount": 1000,
                "memo": "some",
                "date_of_create": "2023-01-24T13:27:16.670572Z",
                "date_of_update": "2023-01-24T13:27:16.670616Z"
            }
        ]
    }
    ```

      
