# T아카데미 AI 데이터 사이언티스트 1기

기업 연계 프로젝트의 코드, 조사 결과, 실험 기록을 함께 관리하는 공개 저장소입니다. 프로젝트의 세부 범위와 데이터 접근 조건은 멘토링에서 확인하며, 확정된 내용부터 문서에 반영합니다.

## 협업 흐름

1. **Issue를 만듭니다.** 기능, 버그, 리서치, 질문 중 알맞은 템플릿을 고르고 완료 기준과 참고 자료를 적습니다.
2. **Issue별 브랜치를 만듭니다.** `main`을 최신 상태로 받은 뒤 `issue-12-data-validation`처럼 번호와 작업을 이름에 넣습니다.
3. **작은 단위로 작업하고 PR을 엽니다.** PR 본문에 `Closes #12`를 적고 변경 내용, 실행·검증 결과, 리뷰가 필요한 부분을 설명합니다.
4. **리뷰 뒤 `main`에 합칩니다.** 수정 요청을 반영하고, 합친 뒤에는 다음 작업 전에 `main`을 다시 동기화합니다.

Issue → 브랜치 → PR → 리뷰 → 병합 순서로 진행합니다. 작업자가 여러 명이면 Issue의 담당자와 완료 기준을 먼저 정해 중복 작업을 줄입니다.

커밋 제목은 `[#12][Add] 공고 날짜 검증`처럼 이슈 번호와 변경 종류를 적습니다. 변경 종류는 `Add`, `Fix`, `Change`, `Improve` 중에서 고릅니다. PR 리뷰에서는 코드의 목적, 데이터·조건의 근거, 재현 방법을 확인합니다.

## 작업 원칙

- 코드와 문서의 근거가 되는 공식 출처, 확인일, 실행 방법을 함께 남깁니다.
- 데이터/API 이용 조건과 실제 응답을 확인하기 전에는 사용 가능하다고 단정하지 않습니다.
- 공개 저장소에 개인정보, API 키, 비밀번호, 원본 대용량 데이터, 모델 파일을 올리지 않습니다.
- 분석 결과에는 입력 데이터 버전, 기준일, 재현 방법을 기록합니다.
- LLM이 만든 설명은 검증 가능한 데이터와 코드의 결과에 연결합니다.

## 폴더 구성

| 경로 | 용도 |
| --- | --- |
| `docs/` | 조사 내용, 데이터 명세, 설계와 결정 기록 |
| `notebooks/` | 탐색과 실습 노트북 |
| `src/` | 재사용할 데이터 처리·검증 코드 |
| `tests/` | 핵심 규칙과 데이터 품질 검사 |

폴더는 실제 파일이 생길 때 추가합니다. 노트북에서 검증된 로직은 필요에 따라 `src/`로 옮깁니다.

## 참여자

| 구분 | 이름 | GitHub |
| --- | --- | --- |
| 멘토 | 이상열 | [@syleeie2310](https://github.com/syleeie2310) |
| 멘티 | 박세환 | [@komy1122](https://github.com/komy1122) |
| 멘티 | 김인수 | [@insooalphalab](https://github.com/insooalphalab) |
| 멘티 | 윤지석 | [@yjs-hub-1](https://github.com/yjs-hub-1) |
| 멘티 | 안예환 | [@yehwan-ahh](https://github.com/yehwan-ahh) |

## 참고

- [Issue 목록](https://github.com/da-analysis/tacademy-ai-data-scientist-1st/issues)
- [PR 목록](https://github.com/da-analysis/tacademy-ai-data-scientist-1st/pulls)
- [기존 협업 방식 참고 저장소](https://github.com/da-analysis/asac_10_dataanalysis)

## Contributors

*syleeie*, *insooalphalab*, *yehwan-ahh*, *yjs-hub-1*, *komy1122* 

