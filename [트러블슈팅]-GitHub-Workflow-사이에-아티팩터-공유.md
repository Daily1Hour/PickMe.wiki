## 🎯 목표

1. 빌드 진행 후 배포 과정의 Workflow(워크플로어)가 너무 길어졌기 때문에 분리에 대한 욕구가 있다.
2. 빌드 결과를 전달해 줘야할 필요가 있다.
3. GitHub Actions에서는 데이터 저장 및 공유를 위해 Artifact를 지원한다.
   [워크플로에서 데이터 저장 및 공유](https://docs.github.com/ko/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow)
   - `actions/upload-artifact@v4`와 `actions/download-artifact@v4`를 사용해서 데이터를 넘겨줄 수 있다.
   - GitHub의 클라우드 인프라에 저장. 비용.
   - 웹에서 워크플로어 실행 후 업로드한 아티펙터를 직접 다운로드 받을 수 있다.
     [워크플로 아티팩트 다운로드](https://docs.github.com/ko/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/downloading-workflow-artifacts)

## ⚠️ 문제 발생

워크플로어 오류 `Error: Unable to find any artifacts for the associated workflow`

## 🔍 원인 분석

아티펙터 공유는 한 워크플로어 안에서 Job 사이에서 제공된다. &rarr;
별개의 워크플로어로 분리했을 경우 아티펙터를 다운로드 받을 수 없다.

## 🔧 해결 방법

다운로드 받을 워크플로어에서 curl 명령어를 통해 직접 아티펙터를 찾아 다운로드한다.

1. `https://api.github.com/repos/${{ github.repository }}/actions/runs` 으로 curl
   - 같은 레포지토리에서 실행되므로 repository 정보는 깃헙에서 제공되는걸 사용
2. [jq](https://jqlang.github.io/jq/)(json query 유틸리티)로 필요한 워크플로어의 가장 최근 ID를 캡처
3. 아티펙터 다운로드
