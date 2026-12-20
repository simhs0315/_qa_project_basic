# QA Automation Project

## 프로젝트 소개

Python, Selenium, pytest, Postman, Newman, GitHub Actions, Jenkins를 활용한 **Web UI 및 API 테스트 자동화 프로젝트**입니다.

Web UI 테스트는 SauceDemo를 대상으로 로그인부터 장바구니 상품 검증까지 자동화하고 있으며, POM(Page Object Model)과 pytest를 적용하여 테스트 구조를 개선했습니다.

API 테스트는 JSONPlaceholder를 대상으로 정상 및 예외 응답을 검증하고, Postman Collection과 Newman CLI를 활용하여 자동 실행 및 HTML 테스트 리포트 생성을 구현했습니다.

GitHub Actions를 활용하여 GitHub 저장소에 Push할 때 Web UI 및 API 테스트가 자동으로 실행되도록 CI 환경을 구축했습니다.

또한 Jenkins를 활용하여 Windows 기반 CI 실행 환경을 구축하고, Jenkinsfile 기반 Pipeline을 통해 동일한 Web UI 및 API 테스트를 실행하도록 구성했습니다.

---

## 현재 구현

### Web UI 테스트 자동화

- Selenium 기반 Web UI 자동화
- 로그인 / 장바구니 테스트 자동화
- Explicit Wait 적용
- POM(Page Object Model) 구조 적용
- pytest 테스트 프레임워크 적용
- Fixture / conftest.py를 이용한 WebDriver 관리
- Parametrize를 이용한 반복 테스트
- pytest-html을 이용한 HTML 테스트 리포트 생성
- Headless Chrome 기반 CI 테스트 실행

### API 테스트 자동화

- Postman을 활용한 REST API 테스트
- GET / POST / PUT 요청 검증
- 정상 및 예외 응답 테스트
- HTTP Status Code 및 Response Body 검증
- Postman Test Script를 이용한 Assertion 작성
- Postman Collection JSON 파일 관리
- Newman CLI 기반 API 테스트 자동 실행
- PowerShell 실행 스크립트 구성
- Newman HTML 테스트 리포트 생성
- Exit Code 기반 테스트 성공 / 실패 판별

### GitHub Actions CI 자동화

- GitHub Actions Workflow 구축
- GitHub Push 이벤트 기반 자동 실행
- Ubuntu Runner 기반 테스트 실행
- Python / Node.js 실행 환경 구성
- Selenium + pytest Web UI 테스트 자동 실행
- Postman + Newman API 테스트 자동 실행
- CI 성공 / 실패 상태 확인
- Exit Code 기반 실패 감지 검증
- HTML Report 및 Artifact 업로드 실습 완료

### Jenkins CI 자동화

- Java JDK 21 및 Jenkins 실행 환경 구성
- Windows Service 기반 Jenkins 실행
- Jenkins Plugin 설치 및 의존성 오류 해결
- GitHub Repository 연동
- Jenkinsfile 기반 Declarative Pipeline 구성
- Windows 기반 테스트 실행 환경 구성
- Jenkins 실행 환경의 PATH 설정
- Python / Node.js / npm / Newman 실행 환경 검증
- requirements.txt 기반 Python 라이브러리 설치
- Selenium + pytest Web UI 테스트 자동 실행
- Postman + Newman API 테스트 자동 실행
- Console Output 기반 실행 결과 확인
- Exit Code 기반 실패 감지 및 정상 복구 검증

---

## 프로젝트 구조

```text
_qa_project_basic/
│
├─ .github/
│  └─ workflows/
│     └─ ci.yml
│
├─ pytest_pom_pages/
│  ├─ pytest_login_page.py
│  ├─ pytest_inventory_page.py
│  └─ pytest_cart_page.py
│
├─ pytest_pom_tests/
│  ├─ conftest.py
│  ├─ parametrize_test.py
│  ├─ test_pytest_cart_pom.py
│  └─ test_pytest_google.py
│
├─ api_tests/
│  └─ JSONPlaceholder API Test.postman_collection.json
│
├─ scripts/
│  └─ run-newman.ps1
│
├─ reports/
│  ├─ report.html
│  └─ newman-report.html
│
├─ Jenkinsfile
├─ requirements.txt
├─ .gitignore
└─ README.md
```

*기존 학습용 파일 및 폴더는 구조 설명에서 일부 생략했습니다. reports 폴더의 HTML 파일은 로컬 실행 시 생성되며 Git 관리 대상에서 제외됩니다.*

---

## 테스트 실행

프로젝트 루트 디렉터리에서 실행합니다.

### 1. Web UI 테스트 실행

Python 라이브러리 설치:

```powershell
python -m pip install -r requirements.txt
```

전체 pytest 테스트 실행:

```powershell
python -m pytest .\pytest_pom_tests\ -v
```

장바구니 테스트만 실행:

```powershell
python -m pytest .\pytest_pom_tests\test_pytest_cart_pom.py -v
```

HTML Report 생성:

```powershell
python -m pytest .\pytest_pom_tests\ -v --html=.\reports\report.html --self-contained-html
```

### 2. API 테스트 실행

Node.js 및 Newman, Newman HTML Reporter 설치가 필요합니다.

```powershell
npm install -g newman newman-reporter-html
```

Newman CLI 직접 실행:

```powershell
newman run "api_tests/JSONPlaceholder API Test.postman_collection.json"
```

PowerShell 실행 스크립트:

```powershell
.\scripts\run-newman.ps1
```

스크립트는 다음 작업을 수행합니다.

1. Postman Collection JSON 파일 경로 설정
2. Newman을 통한 API 테스트 실행
3. CLI 및 HTML 리포트 생성
4. Exit Code에 따른 성공 / 실패 결과 반환

### 3. 테스트 리포트

- Web UI: `reports/report.html`
- API: `reports/newman-report.html`

리포트 파일은 실행 시 생성되며 Git 관리 대상에서 제외됩니다.

---

## API 테스트 실행 결과

JSONPlaceholder API Collection 기준:

| 항목 | 결과 |
|---|---|
| Requests | 5 |
| Test Scripts | 5 |
| Assertions | 24 |
| Failed Assertions | 0 |

검증 항목에는 HTTP 상태 코드, 응답 데이터, 필수 속성, 데이터 타입 및 예외 응답이 포함됩니다.

*위 결과는 프로젝트 개발 과정에서 확인한 실행 결과입니다.*

---

## GitHub Actions CI 자동화

### 1. CI 구성

GitHub Actions를 활용하여 GitHub 저장소에 Push할 때 Web UI 및 API 테스트가 자동 실행되도록 구성했습니다.

**실행 환경**

- GitHub-hosted Ubuntu Runner
- Python 3.13
- Node.js 22
- Selenium + pytest
- Postman + Newman

**Workflow 파일:** `.github/workflows/ci.yml`

### 2. CI 자동 실행 흐름

```text
GitHub Repository
        ↓
Git Push
        ↓
GitHub Actions Workflow
        ↓
Checkout Repository
        ↓
Python 환경 구성
        ↓
Python 라이브러리 설치
        ↓
Selenium + pytest Web UI Test
        ↓
Node.js 환경 구성
        ↓
Newman 설치
        ↓
Postman Collection API Test
        ↓
PASS / FAIL 확인
```

### 3. CI 테스트 실행 결과

| 테스트 | 실행 결과 |
|---|---|
| Web UI (Selenium + pytest) | 1 Passed / 0 Failed |
| API (Postman + Newman) | 5 Requests / 24 Assertions / 0 Failed |
| GitHub Actions Workflow | Success |

GitHub Actions의 Ubuntu Runner에서 Selenium Headless Chrome 테스트와 Newman API 테스트가 정상 실행되는 것을 확인했습니다.

### 4. CI 실패 감지 검증

GitHub Actions가 실행 명령어의 실패를 정상적으로 감지하는지 확인하기 위해 `exit 1` 명령어를 임시로 추가했습니다.

**검증 결과**

1. 정상 Workflow 실행 → Success
2. `exit 1` 명령어 실행 → Failure
3. 실패 로그에서 Exit Code 1 확인
4. 임시 실패 코드 제거
5. Workflow 재실행 → Success

이를 통해 GitHub Actions의 Exit Code 기반 실패 감지 및 정상 복구를 검증했습니다.

*해당 실습은 실제 테스트 Assertion 실패가 아닌 명령어 실패 감지 검증입니다.*

### 5. HTML Report 및 Artifact 실습

GitHub Actions에서 다음 기능을 구현하고 검증했습니다.

- pytest HTML Report 생성
- Newman HTML Report 생성
- `actions/upload-artifact@v4`를 이용한 리포트 업로드
- GitHub Actions에서 Artifact ZIP 다운로드
- Web UI / API HTML 리포트 확인

**현재 Workflow에서는 HTML 리포트 생성 및 Artifact 업로드 기능을 제외하고, 테스트 실행 및 PASS/FAIL 확인 기능만 유지하고 있습니다.**

---

## Jenkins CI 자동화

### 1. CI 구성

Jenkins를 활용하여 Windows 기반 CI 실행 환경을 구축했습니다.

GitHub Repository에 저장된 Jenkinsfile을 기반으로 Pipeline을 실행하며, 기존 Selenium 및 Newman 테스트를 Jenkins 환경에서도 실행하도록 구성했습니다.

**실행 환경**

- Windows
- Jenkins 2.580.2
- Eclipse Temurin JDK 21
- Python 3.14.3
- Node.js 24.22.0
- npm 11.19.1
- Newman 6.2.3
- Selenium + pytest
- Git

**Pipeline 설정 파일:** `Jenkinsfile`

**Pipeline Job 이름:** `QA-CI`

### 2. Jenkins Pipeline 실행 흐름

```text
Jenkins Build 실행
        ↓
GitHub Repository 연동
        ↓
Jenkinsfile 조회
        ↓
Checkout Repository
        ↓
Python / Node.js / npm / Newman 환경 확인
        ↓
Python 라이브러리 설치
        ↓
Selenium + pytest Web UI Test
        ↓
Newman API Test
        ↓
Console Output 확인
        ↓
SUCCESS / FAILURE
```

### 3. Jenkins Pipeline 실행 방법

1. Jenkins 서비스 실행
2. 브라우저에서 `http://localhost:8080` 접속
3. Jenkins 로그인
4. `QA-CI` Pipeline Job 선택
5. Build Now(지금 빌드) 실행
6. Build History에서 실행 결과 선택
7. Console Output에서 테스트 결과 확인

현재 Jenkins Pipeline은 수동 Build 방식으로 실행하도록 구성했습니다.

### 4. Jenkins 테스트 실행 결과

| 테스트 | 실행 결과 |
|---|---|
| GitHub Repository Checkout | Success |
| 실행 환경 확인 | Success |
| Python 라이브러리 설치 | Success |
| Web UI (Selenium + pytest) | 1 Passed / 0 Failed |
| API (Postman + Newman) | 5 Requests / 24 Assertions / 0 Failed |
| Jenkins Pipeline | Success |

Jenkins의 Windows 실행 환경에서 기존 Web UI 및 API 자동화 테스트를 실행하고, Console Output을 통해 테스트 결과를 확인했습니다.

### 5. Jenkins 실패 감지 검증

Jenkins Pipeline이 실행 명령어의 실패를 정상적으로 감지하는지 확인하기 위해 임시 실패 Stage를 추가했습니다.

```groovy
stage('Verify CI Failure Detection') {
    steps {
        bat 'exit /b 1'
    }
}
```

**검증 결과**

1. 정상 Pipeline 실행 → SUCCESS
2. 임시 실패 Stage 추가
3. `exit /b 1` 명령어 실행 → FAILURE
4. Console Output에서 Exit Code 1 확인
5. 임시 실패 Stage 제거
6. Pipeline 재실행 → SUCCESS

이를 통해 Jenkins의 Exit Code 기반 실패 감지 및 정상 복구를 검증했습니다.

*해당 실습은 실제 테스트 Assertion 실패가 아닌 명령어 실패 감지 검증입니다.*

### 6. Jenkins 환경 구성 및 트러블슈팅

| 발생 문제 | 원인 및 해결 방법 |
|---|---|
| Java 명령어 인식 실패 | JDK 설치 경로 확인 및 JAVA_HOME / PATH 설정 |
| Jenkins Plugin 설치 실패 | 업데이트 사이트 연결 오류 확인 및 누락된 의존성 Plugin 재설치 |
| Git Plugin 로딩 실패 | 누락된 의존성 Plugin 설치 및 Jenkins 재시작 |
| Pipeline Plugin 로딩 실패 | Pipeline 관련 의존성 Plugin 설치 |
| Jenkins에서 Python 명령어 인식 실패 | Jenkins 실행 환경과 사용자 환경의 PATH 차이 확인 및 Pipeline 환경변수 설정 |
| Newman 실행 환경 확인 | Newman 설치 경로 확인 및 Jenkins Pipeline PATH 설정 |

Jenkins가 Windows Service로 실행될 때 일반 사용자 터미널과 실행 환경 및 환경변수가 다를 수 있음을 확인하고, Pipeline 실행 환경을 별도로 구성했습니다.

### 7. Jenkins 테스트 결과 확인

- Build History를 통한 빌드 이력 확인
- Console Output을 통한 실행 로그 확인
- Pipeline Stage별 실행 결과 확인
- pytest 테스트 성공 / 실패 확인
- Newman Request 및 Assertion 결과 확인
- Exit Code 기반 Pipeline 성공 / 실패 확인

현재 Jenkins Pipeline은 테스트 실행 및 성공 / 실패 판별을 중심으로 구성했으며, 별도의 HTML Report 생성 및 Artifact 저장 기능은 적용하지 않았습니다.

---

## GitHub Actions와 Jenkins 비교

동일한 Web UI 및 API 자동화 테스트를 두 가지 CI 도구에서 실행하고, 실행 환경 및 설정 방식의 차이를 확인했습니다.

| 구분 | GitHub Actions | Jenkins |
|---|---|---|
| CI 도구 | GitHub 제공 CI 서비스 | 독립형 CI 자동화 서버 |
| 설정 파일 | ci.yml | Jenkinsfile |
| 작성 언어 | YAML | Groovy 기반 DSL |
| 실습 실행 환경 | Ubuntu | Windows |
| 실행 주체 | GitHub-hosted Runner | 로컬 Jenkins |
| 실습 실행 방식 | Git Push 기반 자동 실행 | 수동 Build |
| 실행 환경 관리 | Workflow 기반 환경 구성 | Jenkins 및 로컬 환경 구성 |
| 확장 방식 | GitHub Actions | Jenkins Plugins |
| Web UI 테스트 | Selenium + pytest | Selenium + pytest |
| API 테스트 | Postman + Newman | Postman + Newman |
| 실행 로그 | Actions Log | Console Output |
| 성공 / 실패 판별 | Exit Code | Exit Code |
| HTML Report 저장 | Artifact 업로드 실습 완료 | 미적용 |
| 서버 관리 | GitHub에서 관리 | 사용자 직접 관리 |

GitHub Actions와 Jenkins는 실행 환경과 Pipeline 설정 방식은 다르지만, 동일한 자동화 테스트를 실행하고 테스트 성공 / 실패를 판별할 수 있다는 공통점이 있습니다.

GitHub Actions는 GitHub-hosted Runner를 사용하여 별도의 로컬 서버 없이 CI를 실행할 수 있으며, Jenkins는 직접 구축한 실행 환경을 기반으로 Pipeline을 구성하고 관리할 수 있습니다.

---

## 현재 진행 상태

### Web UI 테스트 자동화

- [x] Selenium Web UI 자동화 완료
- [x] POM 및 pytest 적용 완료
- [x] Fixture / Parametrize 적용 완료
- [x] Explicit Wait 적용 완료
- [x] pytest HTML Report 구현 완료

### API 테스트 자동화

- [x] Postman API 테스트 작성 완료
- [x] Postman Collection 관리 완료
- [x] Newman CLI 자동 실행 구현 완료
- [x] PowerShell 실행 스크립트 구성 완료
- [x] Newman HTML Report 구현 완료
- [x] Exit Code 기반 성공 / 실패 판별 완료

### GitHub Actions CI 자동화

- [x] GitHub Repository 업로드 완료
- [x] GitHub Actions Workflow 구축 완료
- [x] Git Push 기반 CI 자동 실행 완료
- [x] Selenium + pytest 자동 실행 완료
- [x] Newman API 테스트 자동 실행 완료
- [x] HTML Report / Artifact 실습 완료
- [x] CI 실패 감지 및 정상 복구 검증 완료

### Jenkins CI 자동화

- [x] Java JDK 및 Jenkins 설치 완료
- [x] Jenkins Plugin 및 실행 환경 구성 완료
- [x] GitHub Repository 연동 완료
- [x] Jenkinsfile 기반 Pipeline 구축 완료
- [x] Selenium + pytest 자동 실행 완료
- [x] Newman API 테스트 자동 실행 완료
- [x] Console Output 기반 테스트 결과 확인 완료
- [x] CI 실패 감지 및 정상 복구 검증 완료
- [x] GitHub Actions와 Jenkins 비교 완료

---

## 다음 단계

실무형 QA 테스트 설계 및 자동화 적용

- API 명세서 및 요구사항 분석
- 명세 기반 Test Case 설계
- 정상 / 예외 / 경계값 테스트
- 기대결과 및 실제결과 비교
- 결함 분석 및 Bug Report 작성
- 자동화 대상 Test Case 선정
- API 테스트 자동화 및 CI 연계
- 최종 테스트 결과 문서화