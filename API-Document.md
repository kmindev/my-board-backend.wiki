# my-board-back API

## 회원 기능
* 로그인
POST /login

* 로그아웃
POST /logout

* 간편 로그인(kakao API)
POST /oauth2/authorization/kakao

## 게시글
* 게시글 조회(페이징, 정렬[제목, 해시태그, 작성자, 작성일], 검색[제목, 본문, 작성자 id, 작성자 닉네임, 해시태그])
GET /api/articles

* 게시글 상세 조회(게시글, 댓글)
GET /api/articles/${articleId}

* 해시태그 전용 검색
GET /api/search-hashtag

* 게시글 등록
POST /api/articles

* 게시글 수정
PUT /api/articles/${articleId}

* 게시글 삭제
DELETE /api/articles/${articleId}

## 댓글(2차 댓글)
* 댓글 등록
POST /api/comments

* 댓글 삭제
DELETE /api/comments/${commentId}

