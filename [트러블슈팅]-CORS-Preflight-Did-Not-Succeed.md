## ⚠️ 문제 발생

[Daily1Hour/PickMe#35](https://github.com/Daily1Hour/PickMe/issues/35)

## 🔍 원인 분석

1. *Preflight*(사전요청) [mdn docs](https://developer.mozilla.org/ko/docs/Glossary/Preflight_request)  
   HTTP 요청이 발생할 때, 서버가 이를 허용할지 확인하기 위해 브라우저가 **OPTIONS** 요청을 먼저 보내는 과정
2. CORS 정책은 브라우저에서만 동작하기 때문에 Postman, cURL에서는 문제가 보이지 않음
3. 서버에서 JWT 인터셉터를 위해 preHandle함수를 오버로딩 함. [JWTInterceptor.java#L19-L56](https://github.com/Daily1Hour/PickMe-Records-Service/blob/2dd2ac10faffa793251bd42074c8f49682ec14db/src/main/java/pickme/record/config/security/JWTInterceptor.java#L19-L56)
4. OPTIONS 요청도 인터셉터를 통과
5. OPTIONS 요청에는 최소한의 헤더만 포함 &rarr; 인증 검사를 거치지 말아야함
6. 3-5 과정을 통해 인터셉터에서 OPTIONS 요청의 미권한 에러가 발생하고 이어지는 요청까지 거부됨

## 🔧 해결 방법

OPTIONS 요청은 인터셉터를 지나가게 설정
```java
@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
    // OPTIONS 요청은 인증 처리 생략
    if ("OPTIONS".equalsIgnoreCase(request.getMethod())) {
        return true;
    }

    // ...
}
```