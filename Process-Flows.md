프런트 요청부터 DB 저장과 응답까지, 주요 기능의 처리 순서를 정리했다.

---

**01. 공통 요청 처리**

![공통 요청 처리](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-01-request.png)

프런트에서 `/api/v1`로 요청하면 FastAPI가 입력과 인증을 확인하고 SQLAlchemy로 DB를 조회하거나 변경한다. 처리 결과는 JSON으로 반환해 화면에 반영한다.

---

**02. 로그인과 JWT 발급**

![로그인과 JWT 발급](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-02-login.png)

이메일로 회원을 조회하고 비밀번호 해시를 검증한다. 성공하면 JWT와 회원 정보를 반환하고, 프런트는 이후 인증 요청에 JWT를 첨부한다. 인증 실패는 401로 응답한다.

---

**03. 공연 목록 조회**

![공연 목록 조회](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-03-performances.png)

검색 조건에 맞는 공연을 조회하고 선택한 기준으로 정렬해 반환한다. 인기순은 MongoDB 행동 로그가 아닌 MariaDB의 구매 이벤트 수를 집계한다.

---

**04. 예매 요청**

![예매 요청과 결제 대기 생성](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-04-reservation.png)

공연 일정과 요청 키를 확인하고 서버 가격으로 금액을 계산한다. 예매와 결제 대기, 상태 이력 및 수집 동의 사용자의 업무 이벤트를 하나의 트랜잭션으로 저장한다. 같은 요청 키의 동일한 재요청은 기존 예매를 반환한다.

---

**05. 결제와 예매 취소**

![모의 결제와 예매 취소](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-05-payment.png)

사용자 소유의 예매를 조회하고 행 잠금으로 동시 변경을 제어한다. 결제 완료 시 예매를 확정하고, 취소 시 예매와 결제를 함께 취소한다. 변경 상태와 이력을 저장한 뒤 결과를 반환한다.

---

**06. 사용자 행동 로그 수집**

![사용자 행동 로그 수집](https://raw.githubusercontent.com/encore-ai-campus/mlo-03-p1-team2/main/docs/diagrams/sequence-06-tracking.png)

프런트가 행동 이벤트를 최대 10건씩 전송하면 서버가 사용자와 수신 시각을 추가해 MongoDB에 저장한다. 이벤트 ID로 중복 저장을 구분하고 신규 저장 수와 중복 수를 반환한다. 업무 거래와는 별도 요청이다.
