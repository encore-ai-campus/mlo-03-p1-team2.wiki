# 핵심 DB 테이블 설계
## 1. 개요

예매 흐름을 구성하는 `reservations`, `payments`, `status_history`와 랭킹·취향 분석의 기반인 `events`, 판매 기준 정보인 `performances`를 핵심 테이블로 선정했다.

### DB 환경

| 항목 | 값 |
|---|---|
| DBMS | MariaDB 10.11 |
| 스토리지 엔진 | InnoDB |
| Collation | `utf8mb4_general_ci` |
| 격리 수준 | REPEATABLE-READ |
| 행동 로그 저장소 | MongoDB `events` |

### 테이블 요약

| 테이블 | 비즈니스 역할 | 핵심 설계 | 데이터 / 인덱스 크기 |
|---|---|---|---:|
| `reservations` | 예매의 기준 데이터 | 멱등 키, 스냅샷, 행 잠금 | 10.5 / 12.1MB |
| `payments` | 결제 상태와 금액 | 예매와 1:1, 시각 보존 | 5.4 / 3.5MB |
| `status_history` | 상태 변경 감사 기록 | 변경마다 행 추가 | 17.6 / 19.2MB |
| `events` | 랭킹·취향 분석 원천 | 커버링 복합 인덱스 | 45.7 / 77.4MB |
| `performances` | 공연·회차·가격 기준 정보 | 자연 키, JSON 회차 | 0.2 / 0.0MB |

### 테이블 관계

| 부모 | 자식 | 관계 | 삭제 규칙 |
|---|---|---|---|
| `users` | `reservations` | 1:N | CASCADE |
| `performances` | `reservations` | 1:N | RESTRICT |
| `reservations` | `payments` | 1:1 | CASCADE |
| `reservations` | `status_history` | 1:N | CASCADE |
| `users` | `status_history` | 1:N | CASCADE |
| `users` | `events` | 1:N | CASCADE |
| `performances` | `events` | 1:N | RESTRICT |
| `reservations` | `events` | 1:N | CASCADE |

## 2. 테이블별 설계

### 2.1 `reservations` — 예매

| 구분 | 대상 | 설정 | 설계 이유 |
|---|---|---|---|
| 멱등성 | `(user_id, request_key)` | 복합 UNIQUE | 재시도나 중복 클릭에도 예매가 1건만 생성된다. 사전 조회가 아닌 DB 제약으로 막아 동시 요청까지 처리한다. |
| 스냅샷 | `performance_title`, `category`, `venue`, `mbti`, `unit_price` | 의도적 비정규화 | 공연이나 회원 정보가 바뀌어도 예매 당시 내역을 유지한다. |
| 동시성 | 행 전체 | `SELECT ... FOR UPDATE` | 결제와 취소가 동시에 들어와도 상태가 한 번만 바뀐다. 잠금 읽기로 최신 커밋 상태를 기준으로 판단한다. |
| 장애 대응 | 트랜잭션 | 1213·1205 오류 시 최대 3회 재시도 | 데드락을 HTTP 500으로 노출하지 않는다. 동시성 시험의 500 오류가 45건에서 0건으로 줄었다. |
| 조회 | `user_id` | 인덱스 | 내 예매 목록을 조회한다. |
| 조회 | `performance_id`, `created_at` | 인덱스 | 공연별 조회와 시간 범위 조회·정렬에 사용한다. |
| 무결성 | `user_id` → `users` | `ON DELETE CASCADE` | 회원 탈퇴 시 예매도 함께 삭제한다. |
| 무결성 | `performance_id` → `performances` | `ON DELETE RESTRICT` | 예매가 있는 공연은 삭제할 수 없다. |

**상태 전이:** `REQUESTED` → `CONFIRMED` → `CANCELLED`, 또는 `REQUESTED` → `CANCELLED`

### 2.2 `payments` — 결제

| 구분 | 대상 | 설정 | 설계 이유 |
|---|---|---|---|
| 관계 | `reservation_id` | UNIQUE + FK | 예매 1건에 결제 1건만 존재하도록 DB에서 보장한다. |
| 분리 | 테이블 전체 | `reservations`와 별도 관리 | 예매 상태와 결제 상태를 각각 표현한다. |
| 정합성 | 상태 변경 | 예매와 같은 트랜잭션 | 예매만 확정되고 결제는 대기로 남는 불일치를 막는다. 부하 테스트 정합성 검증에서 불일치 0건을 확인했다. |
| 시각 보존 | `requested_at`, `completed_at`, `cancelled_at` | 단계별 컬럼, 완료·취소는 NULL 허용 | 취소 후에도 결제 완료 시각과 금액이 남아 정산·추적에 활용할 수 있다. |
| 무결성 | `reservation_id` | `ON DELETE CASCADE` | 부모 예매 없는 결제가 남지 않는다. |

**상태 전이:** `PENDING` → `COMPLETED` → `CANCELLED`, 또는 `PENDING` → `CANCELLED`

### 2.3 `status_history` — 상태 이력

| 구분 | 대상 | 설정 | 설계 이유 |
|---|---|---|---|
| 감사 추적 | 행 단위 기록 | 변경마다 INSERT | 현재 상태만으로 알 수 없는 변경 과정과 시점을 남긴다. |
| 공통 구조 | `entity` | `reservation` / `payment` | 두 상태 흐름을 한 테이블로 관리한다. |
| 전이 표현 | `from_status`, `to_status` | `from_status` NULL 허용 | NULL은 최초 생성을 뜻한다. |
| 중복 방지 | 애플리케이션 로직 | 같은 상태 재요청 시 기록 생략 | 재시도해도 이력이 늘지 않는다. |
| 조회 | `reservation_id` | 인덱스 | 예매 단위 타임라인을 조회한다. |
| 조회 | `user_id` | FK 인덱스 | 회원 단위 삭제·조회와 FK 검사에 사용한다. |
| 무결성 | `reservation_id`, `user_id` | `ON DELETE CASCADE` | 부모 데이터가 삭제되면 이력도 함께 삭제한다. |

### 2.4 `events` — 행동 집계

| 구분 | 대상 | 설정 | 설계 이유 |
|---|---|---|---|
| 집계 최적화 | `(type, performance_id)` | 커버링 복합 인덱스 | 랭킹 쿼리를 테이블 본문 없이 인덱스만으로 처리한다. |
| 인덱스 정리 | 기존 `ix_events_type` | 삭제 | 복합 인덱스와 선두 컬럼이 같아 쓰기 비용만 늘린다. |
| 비로그인 행동 | `user_id` | NULL 허용 | 비회원의 공연 조회도 인기 집계에 포함한다. |
| 분석 편의 | `mbti`, `category` | 비정규화 | JOIN 없이 MBTI·카테고리 취향을 집계한다. |
| 예매 연결 | `reservation_id` | NULL 허용 FK + 인덱스 | 예매 관련 이벤트만 예매와 연결한다. |
| 회원 삭제 | `user_id` | `ON DELETE CASCADE` | 탈퇴 회원의 행동 기록을 함께 삭제한다. |
| 공연 삭제 | `performance_id` | `ON DELETE RESTRICT` | DB에서 삭제를 막고, 관리자 삭제 로직이 이벤트를 먼저 정리한다. |
| 저장소 분리 | MongoDB `events` | 별도 저장 | MariaDB는 서비스 집계용 관계형 데이터, MongoDB는 유연한 구조의 상세 행동 로그를 담당한다. |

**복합 인덱스 적용 효과 (100 VU)**

| 지표 | 적용 전 | 적용 후 |
|---|---:|---:|
| 랭킹 API p95 | 121ms | 70ms |
| 공연 목록 API p95 | 121ms | 104ms |
| MariaDB 최대 CPU | 42% | 16% |

### 2.5 `performances` — 공연 기준 정보

| 구분 | 대상 | 설정 | 설계 이유 |
|---|---|---|---|
| 기본 키 | `id` | 슬러그 `VARCHAR(50)` | `acoustic-lounge`처럼 사람이 읽을 수 있어 URL과 연동 데이터에 쓰기 좋다. |
| 조회 | `category` | 인덱스 | 카테고리별 공연 목록을 조회한다. |
| 회차 | `slots` | JSON + `json_valid` CHECK | 공연별 회차를 별도 테이블 없이 저장한다. 선택 회차의 유효성은 예매 시 애플리케이션이 검증한다. |
| 기간 | `start_date`, `days` | 시작일 + 일수 | 기간을 간단히 저장하고, 화면 문구는 `date_label`로 분리한다. |
| 가격 | `price` | 정수(원) | 소수 오차 없이 금액을 다룬다. 예매 시점 값은 `unit_price`에 복사한다. |
| 보호 | 참조 FK | `reservations`·`events`에서 `RESTRICT` | 거래 기록이 있는 공연의 실수 삭제를 막는다. |

## 3. 현재 설계의 한계와 개선 방향

| 항목 | 현재 상태 | 영향 | 개선 방향 |
|---|---|---|---|
| 좌석 재고 | 재고·잔여석 컬럼 없음 | 예매 수를 제한할 수 없어 초과 예매가 가능하다. | 회차·등급별 재고 테이블과 잠금 차감 |
| UUID 기본 키 | `VARCHAR(36)` 무작위 UUID | 클러스터드 인덱스에 무작위로 삽입되고, 모든 보조 인덱스에 36자 PK가 포함된다. | UUIDv7 또는 `BINARY(16)` 검토 |
| 중복 인덱스 | `ix_reservations_user_id` | 복합 UNIQUE의 선두 컬럼과 겹친다. | 삭제 검토 |
| 상태값 검증 | `status`에 CHECK 없음 | 잘못된 값 차단을 애플리케이션에만 의존한다. | ENUM 또는 CHECK 제약 추가 |
| 시간대 | 시간대 없는 `DATETIME`에 UTC 저장 | 조회 도구에 따라 KST로 오해할 수 있다. | UTC 저장 규칙 문서화 |
| 탈퇴 시 이력 | 예매·결제·이력까지 CASCADE | 탈퇴하면 거래 기록도 사라진다. | 실제 결제 도입 시 보관 의무를 검토해 익명화로 전환 |

## 4. 참고 자료

- 모델 정의: `backend/app/models/`
- 예매 트랜잭션 처리: `backend/app/api/routes/reservations.py`
- 복합 인덱스 마이그레이션: `backend/alembic/versions/0005_events_type_performance_index.py`
- 부하 테스트 결과: `docs/loadTestResult_claude_full3.md`, `docs/loadTestResult_claude_rankindex.md`, `docs/loadTestResult_claude_full4.md`