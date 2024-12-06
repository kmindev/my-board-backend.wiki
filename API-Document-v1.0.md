# my-board-backend API

## **회원 기능**
### **세션 기반 로그인**
- **Endpoint:** `POST /api/v1/auth/login`  
- **Description:** 사용자 로그인.  
- **Request Body:**  
  ```json
  {
    "username": "string",
    "password": "string"
  }

### **로그아웃**
- **Endpoint:** `POST /api/v1/auth/logout`  
- **Description:** 사용자 로그아웃.  

### **간편 로그인(kakao API)**
- **Endpoint:** `POST /oauth2/authorization/kakao`
- **Description:** Kakao 계정으로 간편 로그인.

## **게시글 관리**
### **게시글 조회**
- **Endpoint:** `GET /api/v1/articles`  
- **Description:** 게시글 목록 조회 (페이징, 정렬, 검색 가능).  
- **Query Parameters:**
  - `page` (optional): 페이지 번호
  - `size` (optional): 페이지 크기
  - `sort` (optional): 정렬 기준
  - `searchValue` (optional): 검색값
  - `searchType` (optional): 검색타입

### **게시글 상세 조회**
- **Endpoint:** `GET /api/v1/articles/{id}`  
- **Description:** 특정 게시글 및 댓글 상세 조회.

### **해시태그 검색**
- **Endpoint:** `GET /api/v1/search-hashtag`  
- **Description:** 해시태그만으로 게시글 검색.  
- **Query Parameters:**
  - `searchValue`: 검색할 해시태그

### **게시글 등록**
- **Endpoint:** `POST /api/v1/articles`  
- **Description:** 새로운 게시글 작성.
- **Requste Body:**
  ```json
  {
    "title": "string",
    "content": "string"
  }

### **게시글 수정**
- **Endpoint:** `PUT /api/v1/articles/${id}`
- **Description:** 게시글 수정.
- **Requste Body:**
  ```json
  {
    "title": "string",
    "content": "string"
  }

### **게시글 삭제**
- **Endpoint:** `DELETE /api/v1/articles/${id}`
- **Description:** 게시글 삭제.


## **댓글 관리(n차 댓글)**
### **댓글 등록**
- **Endpoint:** `POST /api/v1/comments`
- **Description:** 댓글 등록.
- **Requste Body:**
  ```json
  {
    "articleId": "long",
    "parentCommentId": "string",
    "content": "string"
  }

### ***댓글 삭제***
- **Endpoint:** `DELETE /api/v1/comments/${id}`
- **Description:** 댓글 삭제.

## **공통 응답 형식**
- **성공**
```json
{
  "resCode": 200, // HTTP 상태 코드 (2xx)
  "msg": "Success", // 응답 메시지
  "data": {} // 실제 데이터 (JSON 객체 또는 배열)
}
```

- **실패**
```json
{
  "resCode": 400, // HTTP 상태 코드 (4xx, 5xx)
  "msg": "Bad Request", // 오류 메시지
  "data": null // 추가 데이터 (필요한 경우 제공)
}
```


