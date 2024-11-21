![cicd drawio](https://github.com/user-attachments/assets/4f408d03-6336-4211-8ce1-bbb9d3978c09)

## 🧑‍💻 소스 코드 관리 (SCM)

- **.gitmessage**
  커밋 메시지 관리를 주석으로 제공
- **.gitconfig**
  디폴트 브랜치를 develop으로 설정
- 자동 스크립트 추가
  - setup.ps1 : 윈도우용
  - setup.zsh : 리눅스용

## 🔨 빌드 워크플로어

- [graddle-build](https://github.com/Daily1Hour/PickMe/blob/spring-workflow/.github/workflows/gradle-build.yml)
- [vite-build](https://github.com/Daily1Hour/PickMe/blob/vite-workflow/.github/workflows/vite-build.yml)

1. PR이 열리면 워크플로어를 작동해서 빌드 성공을 확인
2. 빌드 결과는 아티펙터로 저장해서 다른 워크플로어에서 사용할 수 있게 준비

## 🌳 Git Flow 전략

- main 브랜치: 프로덕션 상태 유지
- develop, issue- 브랜치: 개발 작업

main 브랜치를 보호하고 PR을 통해 리뷰어의 승인을 통해 병합하는 규칙을 설정

1. 깃헙 Rulesets에 main 브랜치 보호 설정
   [Main-Rule](https://github.com/Daily1Hour/PickMe/blob/main/.github/rulesets/Main-Rule.json)
2. PR 요청시 리뷰어 자동 할당 워크플로어 작성
   [auto-assign](https://github.com/Daily1Hour/PickMe/blob/main/.github/workflows/auto-assign.yml)
