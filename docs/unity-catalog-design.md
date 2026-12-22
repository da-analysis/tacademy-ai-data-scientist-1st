# 지원사업 데이터 Unity Catalog 설계

- 관련 이슈: #12 (이 문서), #10 (원본 검증), #11 (문서 추출)
- 기준일: 2026-12-22
- 상태: Bronze·Silver 설계안 작성. Silver의 새 표 3개는 설계만 했고 만들지 않음. Gold는 구상 단계. Unity Catalog에는 빈 객체만 있고 데이터는 아직 넣지 않음.
- 건수 출처: 로컬 수집 DB(2026-12-21 기준). Unity Catalog에 적재된 건수가 아님.

## 1. 스키마와 담당자

| 층 | 스키마 | 담는 것 |
|---|---|---|
| Bronze | `bronze_api.support_program` | API 원문, 이전 판, 수집 기록, 첨부 목록·원본·읽은 글 |
| Silver | `silver.support_program` | 출처를 합친 29칸 통합 표와 보기 |
| Gold | `gold.support_program` | 검수된 조건, 앱 조회용 안내 (구상 단계) |

- 생성 담당자이자 소유자: 안예환 (@yehwan-ahh). 2026-12-21에 세 스키마를 만들어 생성 권한을 확인했다.
- 전기수 데이터는 그대로 두고, 새 스키마 안에서만 작업한다.

## 2. 구조 그림

점선은 아직 만들지 않았거나 확정하지 않은 부분이다.

```mermaid
flowchart LR
  SRC["공공 API 19개<br/>중소벤처24 수집 3개"] --> RAW
  subgraph B["Bronze"]
    RAW["bronze_raw<br/>원문"]
    HIS["bronze_raw_history<br/>이전 판"]
    IDX["attachment_index<br/>첨부 목록"]
    VOL[("raw_files<br/>첨부 원본 Volume")]
    TXT["attachment_text<br/>첨부에서 읽은 글"]
  end
  subgraph S["Silver"]
    UNI["silver_unified_catalog<br/>통합 공고 29칸"]
    OPEN(["silver_open_catalog<br/>마감 아닌 공고"])
    VER["silver_program_version<br/>공고 버전 (설계)"]
    SEN["silver_document_sentence<br/>추출 문장 (설계)"]
    CAN["silver_condition_candidate<br/>조건 후보 (설계)"]
  end
  subgraph G["Gold (구상 단계)"]
    CON["검수된 조건"]
    GUI["앱 조회용 안내"]
  end
  RAW -->|원문이 바뀌면| HIS
  RAW --> UNI --> OPEN
  RAW -.-> VER
  HIS -.-> VER
  VER -.->|API 값의 근거| CAN
  RAW --> IDX
  IDX -->|sha256| VOL
  IDX -->|sha256| TXT
  TXT -.->|"#11"| SEN -.-> CAN -.->|사람 검수| CON -.-> GUI
  OPEN -.-> GUI
```

## 3. 테이블 목록

### Bronze: `bronze_api.support_program`

| 객체 | 종류 | 핵심 키 | 추적에 쓰는 칸 | 건수 |
|---|---|---|---|---|
| `bronze_raw` | 표 | `source_key`, `record_id` | `payload_json`(원문·원문 URL), `raw_hash` | 57,304 |
| `bronze_raw_history` | 표 | `source_key`, `record_id`, `raw_hash` | 바뀌기 전 원문 | 9,437 |
| `ingest_runs` | 표 | `run_id` | 수집 회차별 결과 | 66 |
| `ingest_changes` | 표 | `run_id`, `source_key`, `record_id` | 신규·변경·사라짐 | 66,904 |
| `attachment_index` | 표 | `source_key`, `record_id`, `sha256` | 파일명, 내려받은 주소 | 17,600 |
| `raw_files` | Volume | 파일의 `sha256` | 첨부 원본 파일 | - |
| `attachment_text` | 표 | `sha256` | 첨부에서 읽은 글 | 13,778 |
| `form_structure` | 표 | `sha256`, `form_seq` | 신청 양식의 칸 구조 | 2,319 |

### Silver: `silver.support_program`

| 객체 | 종류 | 핵심 키 | 추적에 쓰는 칸 | 건수 |
|---|---|---|---|---|
| `silver_unified_catalog` | 표 | `program_id` | `url`, `source_system`, `canonical_program_id`, `review_status` | 23,056 |
| `silver_region_skos` | 표 | 지역 이름 | 표준 지역 코드 | - |
| `silver_dedup_catalog` | 보기 | `program_id` | 합쳐진 중복 공고 제외 | 21,450 |
| `silver_korean_startup_catalog` | 보기 | `program_id` | 대표 공고만 | 21,447 |
| `silver_open_catalog` | 보기 | `program_id` | 대표 공고 중 마감되지 않은 것 | 10,664 |
| `silver_program_version` | 표 (**설계, 미생성**) | `source_key`, `record_id`, `raw_hash` | `program_id`, `source_url`, `is_current` | - |
| `silver_document_sentence` | 표 (**설계, 미생성**) | `sentence_id` | `sha256`, `page_no`, `paragraph_no` | - |
| `silver_condition_candidate` | 표 (**설계, 미생성**) | `candidate_id` | `program_id`, 근거 원문 또는 문장, `review_status` | - |

#### 새 Silver 표 3개의 칸 설계

**`silver_program_version`: 공고 버전.** 원문 1건의 판마다 1줄이다. `bronze_raw`의 현재 판과 `bronze_raw_history`의 이전 판을 합쳐 만든다.

| 칸 | 형식 | 설명 |
|---|---|---|
| `source_key` | STRING, 키 | 출처 (예: `bizinfo_15157820`) |
| `record_id` | STRING, 키 | 출처 안의 원본 번호 |
| `raw_hash` | STRING, 키 | 원문의 판을 구분하는 해시 |
| `program_id` | STRING | 이 원문이 들어간 Silver 공고 번호. 수집 범위에서 걸러진 원문이면 빈칸 |
| `source_url` | STRING | 공고 원문 페이지 주소 |
| `is_current` | BOOLEAN | 지금 `bronze_raw`에 있는 판이면 true |
| `replaced_in_run` | STRING | 새 판으로 바뀐 수집 회차. 현재 판이면 빈칸 |

- 정부24처럼 여러 원문을 공고 1건으로 합치면, 같은 `program_id`에 줄이 여러 개 생긴다. 그래서 원문을 모두 찾을 수 있다.
- 다른 출처의 중복 공고는 각자의 `program_id`를 유지하고, `silver_unified_catalog.canonical_program_id`로 대표 공고를 찾는다.

**`silver_document_sentence`: 문서 추출 문장.** 첨부 1개를 한 가지 방식으로 읽어 얻은 문장마다 1줄이다. #11의 추출 결과가 들어간다.

| 칸 | 형식 | 설명 |
|---|---|---|
| `sentence_id` | STRING, 키 | `{sha256}:{extractor}:{extractor_version}:{sentence_no}` |
| `sha256` | STRING | 첨부 파일 해시. `attachment_index`와 연결 |
| `extractor`, `extractor_version` | STRING | 추출 방식과 버전. 방식끼리 비교할 때 서로 덮어쓰지 않게 키에 포함 |
| `sentence_no` | INT | 문서 안 문장 순번 |
| `sentence_text` | STRING | 원문 그대로의 문장 |
| `page_no` | INT | 쪽 번호. 쪽을 알 수 없는 형식이면 빈칸 |
| `paragraph_no` | INT | 문단 순번. 쪽 번호가 없어도 위치를 찾을 수 있게 함께 기록 |
| `extracted_at` | TIMESTAMP | 추출 시각 |

**`silver_condition_candidate`: 조건 후보.** 공고 1건에서 뽑은 조건마다 1줄이다. 사람이 승인하기 전에는 앱에서 쓰지 않는다.

| 칸 | 형식 | 설명 |
|---|---|---|
| `candidate_id` | STRING, 키 | 조건 후보 번호 |
| `program_id` | STRING | 어느 공고의 조건인지 |
| `condition_type` | STRING | 지원 대상, 제외 조건, 신청기간, 지역, 나이 등 |
| `value_json` | STRING | 비교할 수 있게 정리한 값 |
| `evidence_type` | STRING | `API_FIELD`(API 값) 또는 `DOCUMENT`(첨부 문장) |
| `source_key`, `record_id`, `raw_hash` | STRING | 근거가 API 값일 때: 원문의 판 |
| `payload_field` | STRING | 근거가 API 값일 때: 원문의 항목 이름 |
| `sentence_id` | STRING | 근거가 첨부일 때: 추출 문장 |
| `evidence_text` | STRING | 근거 원문 |
| `review_status` | STRING | `PENDING`(검수 전, 기본값), `APPROVED`, `REJECTED`, `NEEDS_RECHECK`(원문이 바뀜) |
| `reviewed_at`, `review_note` | TIMESTAMP, STRING | 검수 시각과 사유. 검수자 개인정보는 적지 않음 |

- `API_FIELD`면 원문의 판과 `payload_field`가, `DOCUMENT`면 `sentence_id`가 반드시 있어야 한다.
- 근거 원문이 새 판으로 바뀌면 `NEEDS_RECHECK`로 바꿔 다시 검수한다.

#### 추적 정보가 있는 곳

| 추적 정보 | 있는 곳 |
|---|---|
| 원문 URL | `silver_program_version.source_url`, 첨부는 `attachment_index.file_url` |
| 파일 해시 | `attachment_index.sha256`, `silver_document_sentence.sha256` |
| 문단 위치 | `silver_document_sentence.page_no`, `paragraph_no` |
| 검수 상태 | `silver_condition_candidate.review_status` |

### Gold: `gold.support_program` (구상 단계)

아래는 초안으로 만들어 둔 빈 객체다. 칸 구성은 바뀔 수 있다.

| 객체 | 종류 | 담을 것 |
|---|---|---|
| `program_condition` | 표 | 검수된 조건, 근거 위치, 검수 상태 |
| `program_guide` | 표 | 앱 조회용 안내 (공고당 1줄) |
| `form_guide` | 표 | 신청 양식 안내 |
| `v_program_trace` | 보기 | 공고 번호로 근거를 한 번에 조회 |

## 4. 공고 1건 역추적 예시

예시 공고: 기업마당 「[대전] 2026년 하반기 중소기업 구매조건 생산지원자금 지원 공고」

앱에 보이는 안내에서 원문 쪽으로 거꾸로 따라간다.

| 순서 | 찾는 곳 | 찾는 값 | 결과 | 상태 |
|---|---|---|---|---|
| 1 | Gold 앱 안내·검수 조건 | `program_id` | 앱 안내와 승인된 조건 | 구상 단계 |
| 2 | Silver 조건 후보·추출 문장 | `program_id`, `sha256` | 조건 후보의 `sentence_id`로 문장을, 문장의 `sha256`으로 첨부를 찾음 | 설계만 됨, #11 결과 대기 |
| 3 | `silver_unified_catalog` | `BIZ:PBLN_000000000124917` | 대전, 중소기업, 2026-07-27 ~ 2026-12-31. 정부24 `GOV:630000000678`이 같은 공고로 합쳐짐 | 로컬 DB에서 확인 |
| 4 | `bronze_raw` | `bizinfo_15157820` + `PBLN_000000000124917` | API 원문과 원문 URL. 표를 만들면 `silver_program_version`에서 판별 이력을 찾음 | 로컬 DB에서 확인 |
| 5 | `attachment_index` | 4번과 같은 키 | 공고문 `2026년 하반기 중소기업 구매조건 생산지원자금 지원 공고문.hwpx` | 저장소의 `attachments_index.csv`에서 확인 |
| 6 | `raw_files`, `attachment_text` | `71b739b9b098d0282c7a4a7a9a5becb22f25c529058b9eeb480bd66b0b47ef8e` | 첨부 원본과 읽은 글 | 파일 해시 대조는 #10 결과 대기 |

연결 순서: `program_id` → `source_key` + `record_id` + `raw_hash` → `sha256` → `sentence_id`

**현재 한계와 해결안**: 지금의 Silver 통합 표에는 원본 키와 `raw_hash`가 없어서, 어느 판의 원문에서 나온 값인지 확정할 수 없다. `silver_program_version`을 만들면 `program_id`로 원문과 판을 모두 찾을 수 있다.

## 5. 권한

### 역할별 필요한 권한과 현재 상태

| 역할 | Bronze | Silver | Gold | 현재 실제 권한 |
|---|---|---|---|---|
| 수집 | 읽기·쓰기 | 읽기·쓰기 | - | 세 층 모두 읽기·쓰기 가능 |
| 검수 | 읽기 | 읽기·쓰기 | 읽기·쓰기 | 세 층 모두 읽기·쓰기 가능 |
| 앱 | - | 읽기 | 읽기 | 미확인 |

- 세 카탈로그 모두 `account users`에 `ALL PRIVILEGES`가 있고 `support_program` 스키마가 이를 물려받는다. **스키마를 나눠도 접근은 격리되지 않는다.**
- 프로젝트 기간에는 이 상태를 유지하고, 역할별 권한은 따로 나누지 않기로 했다 (2026-12-21).
- 실제 사용자 정보는 시범 데이터에 넣지 않는다. 일부 API 원문에는 담당자 이름·이메일이 있으므로 Silver로 옮길 때 제외한다.

### 미확인 권한

| 항목 | 이유 | 확인 방법 |
|---|---|---|
| 카탈로그 전체 권한 목록 | 관리 권한이 없어 본인 관련 권한만 보임 | 카탈로그 관리자에게 요청 |
| 앱 서비스 주체의 Silver·Gold 읽기 | 앱을 아직 배포하지 않음 | 배포 뒤 앱 계정으로 조회 |
| 팀원별 실제 생성·조회 | 팀원이 직접 실행해 보지 않음 | 각자 계정으로 조회, 시험 표 생성·삭제 |
| Volume 파일 올리기·읽기 | Volume은 만들었지만 파일은 올리지 않음 | 시험 파일 1개로 확인 |

## 6. #10, #11과 연결

두 이슈 모두 진행 중이라 결과는 아직 반영하지 않았다. 결과가 나오면 아래 자리에 넣는다.

| 이슈 | 받을 결과 | 들어갈 곳 | 이어 주는 키 |
|---|---|---|---|
| #10 원본 검증 | 파일별 일치·불일치·누락·접근 불가 | `attachment_index`에 검증 상태 칸 추가 (제안) | `source_key`, `record_id`, `sha256` |
| #11 문서 추출 | 추출 문장, 페이지·문단 위치, 추출 방식·버전 | `silver_document_sentence` | `sha256` |
| #11 사람 검수 | 지원 대상·제외 조건·신청기간의 정답 여부 | `silver_condition_candidate`의 `review_status` | `program_id`, `sentence_id` |

- #10에서 일치로 확인된 파일만 #11의 추출 대상으로 쓴다.
- #11에서 자동으로 뽑은 문장은 검수 전까지 조건 후보로만 둔다.
- #10은 `attachments_index.csv` 16,208행을 기준으로 한다. 이 문서의 17,600은 로컬 DB의 `attachment_index` 건수라 기준이 다르다. 적재 전에 차이를 확인한다.

결과 문서 (예정): `docs/bronze-attachments-validation.md` (#10), `docs/document-parsing-pilot.md` (#11)

## 참고 자료

- [Unity Catalog 객체 구조](https://docs.databricks.com/aws/en/data-governance/unity-catalog/securable-objects)
- [Volume](https://docs.databricks.com/aws/en/volumes/volume-files)
- [권한 모델](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/permissions-concepts)
