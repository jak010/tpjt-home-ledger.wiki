# Authenticate

- [로그인](#로그인)
- [로그아웃](#로그아웃)

# 로그인
- `Method`: GET
- `URL` : /api/login

## Request
 - email, 사용자 이메일
 - password, 사용자 패스워드

## Response

- 200, 로그인 성공 시
    ```json
    {
        "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.",
        "expire_time": 1674646391,
        "iat_time": 1674732791
    }
    ```

# 로그아웃
- Method: DELETE
- URL : /api/logout

## Request
- None

## Response
- 200, 로그아웃 성공 시 


