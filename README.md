# WeCall B2B

식품 유통사의 회수 요청 분석·영향 추적·대응 관리 서비스.
CSV 등록부터 원문 검토·조건 승인·대상 판정·증거 보완·대응 작업·종료까지 핵심 흐름을 구현했습니다. 텍스트 PDF 원본 보관과 원문 수정 이력, 로컬 AI 조건 추출·사람 검토 화면을 제공합니다. 현재는 단일 기업의 개발 MVP이며 실제 업무 인수·운영 준비는 별도입니다. OCR과 배포는 보류합니다.

## 김지원의 기여

- 텍스트 PDF 원본과 수정 이력을 함께 보관하도록 구현했습니다. 원문이 바뀌면 담당자가 조건을 다시 검토하고 오래된 초안을 철회할 수 있도록 연결했습니다. [원문 이력 구현](https://github.com/xixvivji/WeCall/commit/05a4fc85e91d5da2f527514de686b392dc56bdf4)
- 조건을 저장한 뒤 판정 화면에서 다시 조회해 입력값이 유지되는지 테스트했습니다. 원문 수정 전후의 재검토 흐름을 시나리오로 기록했습니다. [조건 재검토 검증](https://github.com/xixvivji/WeCall/blob/b3b55c7262eb898cab2cf21270c70125b3dcef8e/docs/validation/source-revalidation-2026-09-18.md)

![회수 업무의 흐름을 둘러보는 WeCall 샘플 체험 메인 화면](<docs/images/service-home.webp>)

## 프로젝트 문서

- [프로젝트 개요와 현재 범위](docs/overview.md)
- [기능 보완 설계·우선순위·완성도 기준](docs/design/product-roadmap.md)
- [통합 기획안 원문 (2026-09-09)](docs/product-plan-2026-09-09.md)
- [MVP 요구사항·완료 기준](docs/mvp-requirements.md)
- [현재 구성도](docs/design/architecture.md)
- [파일·데이터 관리 초안](docs/design/file-data-policy.md)
- [검증·시연 시나리오](docs/validation/demo-scenarios.md)
- [실무 검증 자료 준비 양식](docs/validation/materials-checklist.md)

## 협업 규칙

[Git Flow·커밋 메시지 규칙](CONTRIBUTING.md)을 따릅니다. 개발 통합 브랜치는 `develop`, 커밋 형식은 `feat : 한글 내용`입니다.

## 구성

- `backend/`: Java 21, Spring Boot 3.5.16, Gradle Wrapper 8.7
- `ai/`: Python 3.12, FastAPI, uv (의존성 버전은 uv.lock으로 고정)
- DB: PostgreSQL 17.6 · Flyway · Spring JDBC
- `frontend/`: Vue 3 · TypeScript · Vite
- 파일 저장소: 로컬 전용 디렉터리 구현; 운영 저장소·배포 환경은 추후 결정; 개발 모델은 로컬 qwen3:4b-instruct

Spring Boot는 업무 로직·조건 판정·승인·데이터 저장을 맡고, FastAPI는 로컬 모델의 제한된 조건 추출·근거 반환을 담당합니다. 상품 후보 비교는 미구현 제안입니다. 두 서버 간 조건 추출 호출과 로컬 모델을 연결했습니다. 기본값은 disabled이며 로컬 실행 도구에서 활성화합니다.

## 설계·샘플 데이터

- [구현 ERD](docs/design/erd.md)
- [회수 사건·조건 승인·판정 API](docs/design/recall-api.md)
- [입고 증거 보완·재판정 API](docs/design/evidence-api.md)
- [대응 작업·처리 증빙 API](docs/design/task-api.md)
- [사건 종료 점검·승인·재개 API](docs/design/closure-api.md)
- [로컬 AI 실행·지원 범위·평가](docs/design/local-ai.md)
- [PDF 원본 보관·원문 수정 이력](docs/design/source-pdf.md)
- [원문 변경 후 조건·판정 재검토](docs/design/source-revalidation.md)
- [FastAPI 조건 추출 연동·모의 시연](docs/design/ai-extraction-api.md)
- [Vue 업무 화면·실행 방법·조회 API](docs/design/frontend-workspace.md)
- [AI 데이터 처리 경계와 미구현 보안 통제](docs/design/ai-data-boundary.md)
- [로그인·계정·역할별 권한](docs/design/auth-api.md)
- [합성 회수 사건·CSV·정답표](samples/recall-001/README.md)
- 샘플 검증: `python3 scripts/validate_sample.py`

[CSV 등록 API·DB 실행 가이드](docs/design/csv-import.md)에 요청 예시와 입력 제약을 정리했습니다.

## 로컬 실행

Java 21, Docker와 uv가 필요합니다. 첫 실행 전 [계정 설정](docs/design/auth-api.md)을 따라 `.env`를 준비하세요. Gradle은 별도 설치하지 않아도 됩니다.

### 백엔드

```sh
set -a
source .env
set +a
docker compose up -d postgres
cd backend
./gradlew bootRun
```

상태 확인: http://localhost:8080/actuator/health

### AI 서버 (별도 터미널)

```sh
set -a
source .env
set +a
cd ai
uv sync --locked
uv run uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

상태 확인: http://localhost:8000/health

API 문서: http://localhost:8000/docs

uv가 필요한 Python 3.12 환경을 준비합니다. 최초 실행 시 인터넷 연결이 필요합니다.

### 프론트엔드 (별도 터미널)

Node.js 24를 사용합니다. 백엔드 실행 후 저장소 루트에서:

```sh
cd frontend
npm ci
npm run dev
```

`http://127.0.0.1:5173/`에서 기존 계정으로 로그인합니다. 사건 검색·등록, CSV 업로드, 조건 작성·승인, 영향 조회, 대응 작업과 종료 점검을 사용할 수 있습니다. 입고 증거 등록·비교·승인·재판정과 검토자용 계정 생성·목록·비활성화·변경 이력과 본인 비밀번호 변경 화면도 제공합니다. 보안 설정 변경 시 기존 세션은 다음 요청부터 차단됩니다. 사건의 AI 조건 추출 탭에서 초안을 검토하고 원본·수정 이력 탭에서 PDF 다운로드와 원문 버전 비교·수정을 할 수 있습니다.

## 회수 흐름 시연

백엔드 실행 후 별도 터미널의 저장소 루트에서 `python3 scripts/demo_recall.py`를 실행하면 합성 사건을 새로 등록·승인·판정하고 정답 합계를 검사합니다. 증거 승인 전후까지 확인하려면 `python3 scripts/demo_recall.py --with-evidence`를 사용합니다. `--with-tasks`를 추가하면 담당자 배정·증빙 검토·작업 완료까지 시연합니다.

종료 차단 및 종료·재개 시연은 `python3 scripts/demo_closure.py`로 실행합니다. 두 종류의 별도 합성 사건을 생성합니다.

## 검증

```sh
cd backend
./gradlew test bootJar
```

```sh
cd ai
uv run --locked pytest
```

인증·CSRF는 적용되어 있습니다. 운영 배포 설정은 아직 없으며 현재는 로컬 개발용입니다.
API 키와 비밀번호는 Git에 올리지 않습니다. `.env` 파일은 Git에서 제외됩니다.

업무 대시보드 메뉴에서 진행 중·확인 필요·미판정 사건과 내 할 일을 확인할 수 있습니다. 검토자는 전체 작업 및 재배정 필요 작업을 찾아 기존 작업 상세에서 담당자를 변경할 수 있습니다. [대시보드 API와 집계 기준](docs/design/workspace-api.md)

사건의 영향 조회에서 선택한 판정의 재고·출고 CSV를 다운로드할 수 있습니다. 판정·조건·데이터 ID를 포함하며, 연결 미확인 수량은 확인 필요 수량의 일부로 표시합니다.

데이터 관리의 준비 상태 점검에서 버전별 등록 건수, 제조번호·소비기한 누락 입고, 미연결·부분 연결 출고와 상세 기록을 확인할 수 있습니다. 원본을 변경하지 않는 조회 기능입니다.

사건 상세의 판정 비교에서 두 저장 판정의 수량 증감과 입고·재고·출고 기록별 변화를 확인할 수 있습니다. 데이터 버전 차이와 한쪽에만 있는 기록을 구분해 표시합니다.

검토자는 검토 대기함에서 조건 승인·입고 증거·작업 증빙의 대기 항목을 모아 보고 해당 검토 화면으로 바로 이동할 수 있습니다.

새 CSV 등록은 파일명·SHA-256·바이트 크기·행수·등록자를 기록합니다. 데이터 준비 상태 화면에서 출처를 확인하고, 증거 보완 버전은 기준 데이터와 승인 증거를 따라갈 수 있습니다. 원본 CSV 파일 자체 보관은 아직 제공하지 않습니다.


새 입고 증거·작업 증빙에 PDF/PNG/JPEG 파일을 최대 5개(파일당 10 MiB) 첨부할 수 있습니다. 기본 저장 위치는 `~/.wecall/attachments`이며 `WECALL_ATTACHMENT_DIR`로 변경합니다. 인증 후 다운로드하며 원본 크기·해시를 확인합니다. 증빙 이미지 OCR·바이너리 미리보기는 제공하지 않습니다. 사건 원문 PDF의 텍스트 미리보기는 별도 제공됩니다. Clamd 검사 어댑터를 추가했으며 기본 합성 개발 모드는 미검사입니다. 실제 엔진은 별도로 구성합니다. [검사 설정](docs/design/attachment-scanning.md) [첨부 API와 로컬 복구 절차](docs/design/attachments-api.md)

## 자동 검증과 업무 검증 기록

[CI 실행 범위·확인 방법](docs/validation/ci.md) · [최근 원문 이력 검증 결과](docs/validation/source-history-2026-09-17.md). 푸시·PR마다 백엔드 테스트, 프론트 빌드, 브라우저 및 HTTP 업무 흐름을 검사합니다. 배포는 수행하지 않습니다.

사건 상세의 **업무 이력** 탭에서 조건 승인·입고 증거 검토·작업 변경·증빙 검토·종료/재개 기록을 시간순으로 조회할 수 있습니다. [조회 범위와 API](docs/design/case-history-api.md)

데이터 관리에서 빈 CSV 양식 5종 ZIP과 항목별 작성 안내를 제공합니다. 등록 오류는 파일·행·항목별 표에서 확인하고 수정할 수 있습니다. [CSV 작성·수정 안내](docs/validation/csv-authoring-guide.md)

- [사건별 대응 결과 보고서·인쇄 안내](docs/design/case-report-api.md)

- [백엔드 MVP 인수·프론트/AI 후속 작업](docs/validation/backend-handoff.md)

개발·시연 범위의 완료 근거와 운영 전 남은 항목은 [MVP 마무리 기록](docs/validation/mvp-completion-2026-09-18.md)을 참고하세요.

로그인 없이 `/#/demo`에서 [합성 샘플 단계별 체험](docs/design/guided-demo.md)을 시작할 수 있습니다. 해당 체험은 실제 AI 실행·업무 데이터 수정 없이 진행됩니다.
