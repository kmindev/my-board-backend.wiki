

```
2025-07-24T14:23:47.826+09:00 DEBUG 17284 --- [nio-8080-exec-1] o.s.security.web.FilterChainProxy        : Securing GET /oauth2/authorization/kakao
2025-07-24T14:23:47.877+09:00 DEBUG 17284 --- [nio-8080-exec-1] o.s.s.web.DefaultRedirectStrategy        : Redirecting to https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=2e9c95d18b689d822920bcdcf842de48&state=EYwz6pqTOk71nArmgH8Q5A3kiWBMUPkonfqPAhoE9eo%3D&redirect_uri=http://localhost:8080/api/login/oauth2/code/kakao
2025-07-24T14:23:49.528+09:00 DEBUG 17284 --- [nio-8080-exec-2] o.s.security.web.FilterChainProxy        : Securing GET /oauth2/authorization/kakao
2025-07-24T14:23:49.529+09:00 DEBUG 17284 --- [nio-8080-exec-2] o.s.s.web.DefaultRedirectStrategy        : Redirecting to https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=2e9c95d18b689d822920bcdcf842de48&state=cCV3pxuFiJeJSNqmSavyNruwFDgPG0kf0npbmgtxLmk%3D&redirect_uri=http://localhost:8080/api/login/oauth2/code/kakao
2025-07-24T14:23:49.636+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.security.web.FilterChainProxy        : Securing GET /login/oauth2/code/kakao?code=opXUjjBpiUtHKmtTHIWJYs2Nsd-y6Nwjfa_Y1hv4MXjLt4dmLBtzzQAAAAQKFwYuAAABmDrjSkXE017PSiBv1Q&state=cCV3pxuFiJeJSNqmSavyNruwFDgPG0kf0npbmgtxLmk%3D
2025-07-24T14:23:49.652+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : HTTP POST https://kauth.kakao.com/oauth/token
2025-07-24T14:23:49.654+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Accept=[application/json, application/*+json]
2025-07-24T14:23:49.654+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Writing [{grant_type=[authorization_code], code=[opXUjjBpiUtHKmtTHIWJYs2Nsd-y6Nwjfa_Y1hv4MXjLt4dmLBtzzQAAAAQKFwYuAAABmDrjSkXE017PSiBv1Q], redirect_uri=[http://localhost:8080/api/login/oauth2/code/kakao], client_id=[2e9c95d18b689d822920bcdcf842de48], client_secret=[hgITAAo2oTj7kiv8yNG9K4rrhDwU9fQD]}] as "application/x-www-form-urlencoded;charset=UTF-8"
2025-07-24T14:23:49.818+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Response 200 OK
2025-07-24T14:23:49.819+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Reading to [org.springframework.security.oauth2.core.endpoint.OAuth2AccessTokenResponse] as "application/json;charset=UTF-8"
2025-07-24T14:23:49.835+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : HTTP GET https://kapi.kakao.com/v2/user/me
2025-07-24T14:23:49.836+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Accept=[application/json, application/yaml, application/*+json]
2025-07-24T14:23:49.903+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Response 200 OK
2025-07-24T14:23:49.904+09:00 DEBUG 17284 --- [nio-8080-exec-3] o.s.web.client.RestTemplate              : Reading to [java.util.Map<java.lang.String, java.lang.Object>]
Hibernate: 
    select
        ua1_0.user_id,
        ua1_0.created_at,
        ua1_0.created_by,
        ua1_0.email,
        ua1_0.memo,
        ua1_0.modified_at,
        ua1_0.modified_by,
        ua1_0.nickname,
        ua1_0.role,
        ua1_0.social_id,
        ua1_0.social_provider,
        ua1_0.user_password 
    from
        user_account ua1_0 
    where
        ua1_0.user_id=?
Hibernate: 
    select
        ua1_0.user_id,
        ua1_0.created_at,
        ua1_0.created_by,
        ua1_0.email,
        ua1_0.memo,
        ua1_0.modified_at,
        ua1_0.modified_by,
        ua1_0.nickname,
        ua1_0.role,
        ua1_0.social_id,
        ua1_0.social_provider,
        ua1_0.user_password 
    from
        user_account ua1_0 
    where
        ua1_0.user_id=?
Hibernate: 
    insert 
    into
        user_account
        (created_at, created_by, email, memo, modified_at, modified_by, nickname, role, social_id, social_provider, user_password, user_id) 
    values
        (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
2025-07-24T14:23:50.021+09:00 DEBUG 17284 --- [nio-8080-exec-3] .s.ChangeSessionIdAuthenticationStrategy : Changed session id from 1780C6159A36DB825A9378A4AE1E4F33
2025-07-24T14:23:50.025+09:00 DEBUG 17284 --- [nio-8080-exec-3] w.c.HttpSessionSecurityContextRepository : Stored SecurityContextImpl [Authentication=OAuth2AuthenticationToken [Principal=BoardUserDetails[userId=kakao_3910095442, userPassword=e7084750-3b79-49ef-85cf-182de74f29cb, email=null, nickname=강경민, memo=null, socialProvider=kakao, socialId=3910095442, authorities=[ROLE_USER], oAuth2Attributes={nickname=강경민}], Credentials=[PROTECTED], Authenticated=true, Details=WebAuthenticationDetails [RemoteIpAddress=0:0:0:0:0:0:0:1, SessionId=1780C6159A36DB825A9378A4AE1E4F33], Granted Authorities=[ROLE_USER]]] to HttpSession [org.apache.catalina.session.StandardSessionFacade@1f287eed]
2025-07-24T14:23:50.026+09:00 DEBUG 17284 --- [nio-8080-exec-3] .s.o.c.w.OAuth2LoginAuthenticationFilter : Set SecurityContextHolder to OAuth2AuthenticationToken [Principal=BoardUserDetails[userId=kakao_3910095442, userPassword=e7084750-3b79-49ef-85cf-182de74f29cb, email=null, nickname=강경민, memo=null, socialProvider=kakao, socialId=3910095442, authorities=[ROLE_USER], oAuth2Attributes={nickname=강경민}], Credentials=[PROTECTED], Authenticated=true, Details=WebAuthenticationDetails [RemoteIpAddress=0:0:0:0:0:0:0:1, SessionId=1780C6159A36DB825A9378A4AE1E4F33], Granted Authorities=[ROLE_USER]]
2025-07-24T14:23:50.026+09:00 DEBUG 17284 --- [nio-8080-exec-3] c.b.s.o.h.Oauth2AuthSuccessHandler       : [Authentication Succeed] Username: kakao_3910095442
```


참고 자료
- https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#kakaologin
