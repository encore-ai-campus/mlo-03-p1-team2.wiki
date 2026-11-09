**테이블 역할과 주요 컬럼**

| 테이블 | 역할 | 주요 컬럼 |
| --- | --- | --- |
| `users` | 회원과 인증 정보 | `id`, `email`, `password_hash`, `name`, `mbti`, `consent`, `is_admin` |
| `performances` | 공연 정보와 예매 가능 일정 | `id`, `title`, `category`, `venue`, `price`, `start_date`, `days`, `slots` |
| `reservations` | 사용자가 선택한 예매 정보 | `id`, `user_id`, `performance_id`, `performance_date`, `session_time`, `seat_grade`, `quantity`, `amount`, `status`, `request_key` |
| `payments` | 예매에 연결된 모의 결제 정보 | `id`, `reservation_id`, `amount`, `currency`, `status`, `requested_at`, `completed_at`, `cancelled_at` |
| `status_history` | 예매와 결제의 상태 변경 기록 | `id`, `reservation_id`, `user_id`, `entity`, `from_status`, `to_status`, `created_at` |
| `events` | 공연 조회와 예매 관련 업무 이벤트 | `id`, `user_id`, `performance_id`, `reservation_id`, `type`, `category`, `created_at` |
| `favorites` | 회원이 현재 찜한 공연 | `user_id`, `performance_id`, `created_at` |
| `orders` | 이전 방식의 즉시 모의 결제 내역 | `id`, `user_id`, `performance_id`, `quantity`, `amount`, `status`, `is_mock` |
| `notification_settings` | 회원별 알림 설정 | `user_id`, `booking_reminders`, `favorite_updates` |

`consent`는 수집 동의 여부, `is_admin`은 관리자 여부다. 비밀번호는 `password_hash`에 해시로 저장한다. `notification_settings`는 화면에서 조회할 알림의 설정이며 메일이나 문자를 발송하는 테이블은 아니다.

공연 날짜는 `start_date`부터 `days`일, 회차는 `slots`의 값으로 관리한다. `available_dates`와 `end_date`는 코드가 계산하는 값으로 별도 저장 컬럼이 아니다.

---

**MongoDB events 문서 구조**

MongoDB의 `tikit.events` 컬렉션은 사용자 행동 한 번을 문서 한 개로 저장한다. 필드(키)에는 누가, 언제, 어떤 화면에서 무엇을 했는지 기록한다.

| 키 | 자료형 | 설명 |
| --- | --- | --- |
| `_id` | 문자열 | MongoDB의 고유 키. `event_id`와 같은 값으로 저장해 재전송 중복 구분 |
| `event_id` | 문자열(UUID) | 행동마다 발급하는 식별자 |
| `type` | 문자열 | `page_view`, `search`, `reservation_request` 등 행동 종류 |
| `occurred_at` | 날짜 | 클라이언트가 기록한 행동 발생 시각 |
| `received_at` | 날짜 | 서버가 기록한 수신 시각(UTC) |
| `session_id` | 문자열(UUID) | 탭 단위 식별자. 같은 탭의 새로고침에도 유지 |
| `anonymous_id` | 문자열(UUID) | 브라우저 저장소에 유지하는 식별자. 로그인 여부와 별개 |
| `user_id` | 문자열 또는 null | 서버가 JWT에서 추출한 회원 ID. 비회원이나 유효하지 않은 토큰은 null |
| `user_agent` | 문자열 | 요청에 포함된 브라우저 정보 |
| `page` | 객체 | 행동이 발생한 화면과 직전 화면 |
| `props` | 객체 | 행동 종류에 따라 달라지는 추가 정보 |
| `schema_version` | 정수 | 이벤트 형식 버전. 현재 프런트는 `1` 사용 |

프런트는 행동 정보와 식별자를 전송하고, 서버가 `_id`, `user_id`, `user_agent`, `received_at`을 추가한다. `user_id`는 프런트가 임의로 지정하는 값이 아니다.

---

**page와 props의 주요 키**

| 키 | 용도 | 예시 |
| --- | --- | --- |
| `page.path` | 현재 화면 경로 | `/`, `/mypage/orders` |
| `page.referrer` | 직전 화면 주소 또는 경로 | `/` |
| `props.performance_id` | 조회하거나 예매한 공연 ID | `opera` |
| `props.reservation_id` | 연결된 예매 ID | 예매 UUID |
| `props.category` | 공연 분류 | `뮤지컬` |
| `props.query` | 검색어 | `오페라` |
| `props.seat_grade` | 선택한 좌석 등급 | `STANDARD`, `PREMIUM` |
| `props.quantity` | 예매 수량 | `2` |
| `props.amount_krw` | 예매 또는 결제 금액 | `220000` |
| `props.synthetic` | 합성 데이터 표시 | `true` |
| `props.synthetic_run_id` | 자동화 실행 구분 | `loadtest-example` |

`props`는 검색이면 검색어, 예매면 예매 정보처럼 행동별로 달라진다. 위 키가 모든 문서에 들어가는 것은 아니다. 최대 20개 속성을 받으며 값은 문자열, 숫자, Boolean 또는 null이다. 중첩 객체와 배열은 받지 않는다.

---

**예매 요청 행동의 저장 예시**

설명용 문서다. 날짜는 읽기 쉽도록 ISO 문자열로 표시했으며 실제 DB에는 날짜형으로 저장한다.

```json
{
  "_id": "5ce84a18-0e79-4bc4-8148-ae5f05c6221c",
  "event_id": "5ce84a18-0e79-4bc4-8148-ae5f05c6221c",
  "type": "reservation_request",
  "occurred_at": "2026-11-08T13:37:00.000Z",
  "received_at": "2026-11-08T13:37:00.020Z",
  "session_id": "1891079c-3842-4559-a60f-0ba5d92eae8c",
  "anonymous_id": "30b1f137-cecb-4113-b349-783bc3760b87",
  "user_id": "b53fd7cf-ec7c-4bfe-9cb2-5215a42a8c91",
  "user_agent": "Mozilla/5.0 ...",
  "page": {
    "path": "/",
    "referrer": ""
  },
  "props": {
    "performance_id": "opera",
    "reservation_id": "123e4567-e89b-42d3-a456-426614174000",
    "category": "뮤지컬",
    "seat_grade": "PREMIUM",
    "quantity": 2,
    "amount_krw": 220000
  },
  "schema_version": 1
}
```

행동별 분석은 `type`, 회원별 분석은 `user_id`, 한 번의 탭 이용 흐름은 `session_id`를 기준으로 살펴본다. 자동화 데이터는 `props.synthetic_run_id`로 실행을 구분한다. 코드는 `type + occurred_at`, `user_id + occurred_at`, `session_id + occurred_at` 인덱스를 준비한다.

MariaDB의 `events`는 업무 흐름과 랭킹에 사용하는 테이블이고 MongoDB의 `events`는 행동 분석용 컬렉션이다. `user_id`와 `props.reservation_id`로 업무 데이터와 대조할 수 있지만 DB 사이의 외래키 제약은 없다. 저장 요청이 별개이므로 건수가 항상 같지는 않으며, MariaDB의 삭제 규칙도 MongoDB에 자동 적용되지 않는다.
