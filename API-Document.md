# my-board-back API

## **회원 기능**
### **로그인**
- **Endpoint:** `POST /login`  
- **Description:** 사용자 로그인.  
- **Request Body:**  
  ```json
  {
    "username": "string",
    "password": "string"
  }

### **로그아웃**
- **Endpoint:** `POST /logout`  
- **Description:** 사용자 로그아웃.  

### **간편 로그인(kakao API)**
- **Endpoint:** `POST /oauth2/authorization/kakao`
- **Description:** Kakao 계정으로 간편 로그인.

## **게시글 관리**
### **게시글 조회**
- **Endpoint:** `GET /api/articles`  
- **Description:** 게시글 목록 조회 (페이징, 정렬, 검색 가능).  
- **Query Parameters:**
 - **Query Parameters:**
  - `page` (optional): 페이지 번호 (기본값: 0).
  - `size` (optional): 페이지 크기 (기본값: 10).
  - `sort` (optional): 정렬 기준 (예: `createdAt,desc`).
  - `title` (optional): 제목 검색어.
  - `hashtag` (optional): 해시태그 검색어.
  - `author` (optional): 작성자 검색어.
  - `createdDate` (optional): 작성일 검색어 (예: `YYYY-MM-DD`).
 - `page` (optional): 페이지 번호 (기본값: 0).
  - `size` (optional): 페이지 크기 (기본값: 10).
  - `sort` (optional): 정렬 기준 (예: `createdAt,desc`).
  - `title` (optional): 제목 검색어.
  - `hashtag` (optional): 해시태그 검색어.
  - `author` (optional): 작성자 검색어.
  - `createdDate` (optional): 작성일 검색어 (예: `YYYY-MM-DD`).

### **게시글 상세 조회**
- **Endpoint:** `GET /api/articles/{articleId}`  
- **Description:** 특정 게시글 및 댓글 상세 조회.

### **해시태그 검색**
- **Endpoint:** `GET /api/search-hashtag`  
- **Description:** 해시태그만으로 게시글 검색.  
- **Query Parameters:**
  - `hashtag`: 검색할 해시태그.

### **게시글 등록**
- **Endpoint:** `POST /api/articles`  
- **Description:** 새로운 게시글 작성.

* 게시글 수정
PUT /api/articles/${id}

* 게시글 삭제
DELETE /api/articles/${id}

## 댓글(2차 댓글)
* 댓글 등록
POST /api/comments

* 댓글 삭제
DELETE /api/comments/${id}

