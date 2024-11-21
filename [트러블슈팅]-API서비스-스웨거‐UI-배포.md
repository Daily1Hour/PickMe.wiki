## ✅ 시도해본 과정

1. Spring 앱을 GitHub에 푸쉬
2. GitHub Actions(깃헙 액션)으로 워크플로어 작동
3. 깃헙 Runner에서 graddle 빌드
4. 잠시 서버 실행 (10초) &rarr; Swagger(스웨거) UI 서버 작동
5. 그동안 실행되고 있는 서버에서 api-docs.yaml (openapi) 다운로드
    - 스프링에서 springdoc-openapi-starter-webmvc-ui 패키지로 스웨거 서버를 열어준다.
    - 하지만, 미리 openapi 명세서를 뽑는 기능 없음 &rarr; 서버 실행 후 다운로드
6. gh-pages에 openapi와 정적 html 배포
    - gh-pages는 정적 웹사이트 호스팅만 가능하다.
    - 명세서만으로는 정적 호스팅을 할 수 없기 때문에 정적 웹페이지도 추가

## ⚠️ 문제점

스웨거 UI로 API 테스트를 할 수 없다.

-   만들어진 openapi 명세서는 러너에서 잠시 서버가 동작하고 있는 동안에 뽑은 것.
-   스웨거 UI에서 API 요청을 받아줄 서버가 없다.

## 💡 생각하고 있는 방법

어쨋든, API를 제공할 서버가 필요하다.  
그러나 깃헙 페이지는 정적 웹페이지 호스팅이라 불가.

1. AWS에 서비스 배포
2. openapi에 실제 API 제공 서버 기록

    ```yaml
    servers:
        - url: http://api.server
    ```

3. 깃헙 페이지로 배포
   실제 배포를 하기 전에 API 명세서 공유 목적으로 스웨거 UI를 생각한 거라  
   개발 과정에서 API 제공하는 서버를 구할 방법이 있으면 좋겠는데... 🤔
