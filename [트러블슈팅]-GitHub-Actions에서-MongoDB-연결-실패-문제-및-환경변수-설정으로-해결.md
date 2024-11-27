## ⚠️ 문제 발생

로컬 환경에서 태그를 생성하고 이를 GitHub에 푸시하면, GitHub Actions가 빌드 및 Swagger 문서 생성을 수행하는 과정에서 MongoDB 연결 오류가 발생.

오류 메시지는 MongoDB SRV 레코드를 찾지 못한다는 내용이었음.

![화면 캡처 2024-11-27 235521](https://github.com/user-attachments/assets/e5c4e3ea-f135-474d-8f03-2ef94108c285)

## 🔍 원인 분석

### 1. Gradle 빌드 시 환경변수 설정
gradle-build.yml에 환경변수를 설정하여 빌드 단계에서 MongoDB URI 환경변수를 주입.

<img src="https://github.com/user-attachments/assets/47bd0401-2a4e-497f-bfe7-630876d961a7" alt="화면 캡처" width="500"/>

그러나 여전히 동일한 MongoDB 연결 오류 발생.

### 2. 운영체제 문제 확인
GitHub Actions가 사용하는 리눅스 환경에서 발생한 문제로 가정하고, 로컬(Windows) 및 Docker 리눅스 환경에서 테스트.

두 환경 모두 정상적으로 MongoDB 연결이 이루어져, 코드와 운영체제에는 문제가 없음을 확인.

### 3. 문제 원인 재분석
오류 로그를 다시 확인한 결과, 런타임 시점에 환경변수가 올바르게 주입되지 않았음을 파악.

빌드 시점이 아닌 런타임 시점에서 환경변수가 누락되어 MongoDB 연결 실패가 발생.

## 🔧 해결 방법

### 환경변수 주입 위치 수정

generate-swagger.yml 파일에서 서버 실행 직전에 환경변수를 설정.

<img src="https://github.com/user-attachments/assets/bc1b0587-7b60-4e5f-8e19-c700aa85750f" alt="화면 캡처" width="500"/>

런타임에 필요한 MongoDB URI와 관련 환경변수가 올바르게 주입되도록 수정.

문제 해결 및 MongoDB 연결 성공.

```