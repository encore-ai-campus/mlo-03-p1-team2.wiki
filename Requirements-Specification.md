# 요구사항 명세서

GitHub Issues #1~#20의 본문을 기준으로 Tikit의 기능·데이터·운영 요구사항을 정리한 문서다. 기준일: **2026-11-09**.

요구사항 ID는 명세 관리를 위해 부여했다. 완료 기준은 이슈의 작업 항목을 확인 가능한 조건으로 정리한 것이며, 테스트 통과 결과가 아니다. 이슈 종료·코드 구현·배포·실측 검증은 각각 구분한다.

## 회원·마이페이지

| ID | 요구사항 | 완료 기준 | 근거 이슈 |
| --- | --- | --- | --- |
| AUTH-01 | 회원가입 | 이름·이메일·비밀번호·MBTI 입력 검증, 중복 이메일 거절, 비밀번호 해시와 회원정보의 MariaDB 저장 | [#9](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/9) |
| AUTH-02 | 로그인 | 회원정보 조회·비밀번호 검증 후 인증 토큰 발급, 잘못된 계정·비밀번호 요청 거절 | [#7](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/7) |
| AUTH-03 | 회원정보 수정 | 로그인한 사용자의 정보 수정 및 저장 결과 재조회 | [#12](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/12) |
| AUTH-04 | 비밀번호 변경 | 현재 비밀번호 확인 후 새 비밀번호 저장·로그인 확인 | [#12](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/12) |
| AUTH-05 | 회원 탈퇴 | 삭제 동의·최종 확인 후 계정 삭제, 관련 업무 데이터 정리 확인 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| MY-01 | 예매 내역 통합 | 마이티킷을 마이페이지 예매 내역으로 통합하고 예매·결제 상태 조회 | [#12](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/12), [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| MY-02 | 찜 목록 연동 | 공연 하트와 마이페이지 찜 목록 연동, 찜 해제 결과 반영 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| MY-03 | MBTI 취향 리포트 | 실제 저장된 조회·찜·예매 기록을 집계하여 리포트 제공 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |

이슈 #7·#9의 ‘ID’는 현재 구현에서 로그인 식별자로 사용하는 **이메일**로 해석한다. 별도 사용자 지정 로그인 ID 필드를 추가한 것으로 설명하지 않는다. 회원 데이터의 내부 PK와도 구분한다.

## 공연·예매·모의 결제

| ID | 요구사항 | 완료 기준 | 근거 이슈 |
| --- | --- | --- | --- |
| PERF-01 | 공연 등록 | 공연명·분류·장소·기간·가격 등 입력 검증 후 MariaDB 저장, 잘못된 입력 거절 | [#1](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/1) |
| PERF-02 | 공연 목록·상세 조회 | 저장된 공연의 목록과 상세정보 제공 | [#10](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/10) |
| PERF-03 | 공연 검색 | 공연명·장소명 기준 검색 결과 제공 | [#10](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/10) |
| PERF-04 | 공연 수정·삭제 | 관리 기능의 수정 결과 반영 및 삭제 정책에 따른 처리 | [#10](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/10) |
| PERF-05 | 공연 샘플 데이터 | 다양한 공연을 시연할 수 있는 SEED 데이터 저장·조회 | [#13](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/13) |
| BOOK-01 | 공연 예매 | 공연·날짜·회차·좌석 등급·수량을 선택하여 예매 저장 및 내역 조회 | [#1](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/1), [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |
| BOOK-02 | 모의 결제 | 실제 금전 이동 없이 결제 금액·시각·상태 저장 및 예매 상태 반영 | [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |
| BOOK-03 | 결제 내역 조회 | 로그인 사용자의 결제 금액·시각·상태 조회 | [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |
| BOOK-04 | 예매 취소 | 예매 취소와 결제 상태 변경 및 변경 결과 조회 | [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |

좌석은 현재 코드의 **일반석·프리미엄석 등급과 수량 선택** 범위다. 이슈 #1의 ‘좌석 정보 등록(등급, 가격)’을 개별 좌석 번호·좌석 배치도·재고·선점 구현으로 확대하지 않는다. 현재 관리 입력은 공연 기본 가격을 받고 프리미엄 추가금은 공통 규칙으로 계산하므로, 등급별 가격을 공연마다 별도 등록하는 계약인지에는 추가 합의가 필요하다.

실제 PG 결제·환불·티켓 발급은 이 명세의 모의 결제 범위에 포함하지 않는다. 공연 SEED 데이터는 시연용이며 이슈 #13의 향후 외부 API 도입 계획을 현재 완료 기능으로 취급하지 않는다.

## 사용자 행동·가상 데이터

| ID | 요구사항 | 완료 기준 | 근거 이슈 |
| --- | --- | --- | --- |
| DATA-01 | 공통 행동 이벤트 구조 | 이벤트 종류·발생 시각·사용자 식별 정보 등을 담는 수집 형식 정의 | [#4](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/4) |
| DATA-02 | 서비스 전반의 행동 수집 | 가입·로그인, 공연 조회·검색·좌석 관련 행동, 예매·결제·취소 이벤트의 전송 경로 확인 | [#4](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/4) |
| DATA-03 | MongoDB 저장·오류 처리 | 수집 이벤트의 MongoDB 저장, 이벤트 유형·사용자·시각 조회 및 저장 실패 처리 확인 | [#4](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/4) |
| DATA-04 | 페르소나 생성 | 약 100명의 기본정보·MBTI·선호 공연 분류를 포함하는 가상 프로필 생성 | [#3](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/3) |
| DATA-05 | 가상 데이터 DB 반영 | 생성 프로필을 서비스 계정·실행 결과와 연결하고 DB 반영 여부 대조 | [#3](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/3) |
| DATA-06 | 생성 규칙 문서화 | 데이터 구조·생성 방법·실행 및 확인 절차를 Markdown으로 관리 | [#3](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/3) |

프로필 생성기는 파일을 만들고 가입·행동 실행기가 실제 DB 데이터를 만든다. 프로필이 존재한다는 사실만으로 가입·예매·로그가 저장되었다고 판단하지 않는다. 이슈 #3의 최초 약 100명 요구와 이후 프로필 300명 확장은 구분한다.

‘좌석 관련 이벤트’는 현재 구현에서 예매 시작·요청 등의 속성에 포함된 `seat_grade`·`quantity`를 확인하는 방식이다. 별도 좌석 클릭 이벤트나 개별 좌석 선택 시스템이 있다고 단정하지 않는다. 업무 이벤트와 행동 로그의 이름·저장 시점이 달라 건수 일치를 완료 기준으로 삼지 않는다.

## 화면·인프라·관측

| ID | 요구사항 | 완료 기준 | 근거 이슈 |
| --- | --- | --- | --- |
| UI-01 | 공통 UI 정리 | 회원·공연·예매·결제 화면의 색상·폰트·버튼·입력창·레이아웃 및 공통 컴포넌트 정리 | [#2](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/2) |
| UI-02 | 마이페이지 정리 | 예매 내역의 ‘내 데이터’ 영역과 메뉴의 ‘준비 중’ 표시 제거, 취향 리포트 글자·중복 요약 정리 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| UI-03 | 홈 화면 정리 | 헤더 우측 정렬·카테고리 글자 확대·‘전체보기’ 버튼 제거 확인 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| INFRA-01 | 서버 네트워크 계획 | 서버 역할별 IP·담당자 배정 및 네트워크 정보 문서화 | [#11](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/11) |
| INFRA-02 | 프록시·웹·WAS 구성 | 프록시 3대·Nginx 2대·FastAPI 2대 구성과 대상 간 통신 확인 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5), [#17](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/17) |
| INFRA-03 | MariaDB 클러스터 구성 | MariaDB 3대의 클러스터 참여·동기화 상태와 접속 확인 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5) |
| INFRA-04 | MongoDB 구성 | 이벤트 로그 저장용 MongoDB 1대 구성·서비스 연결 확인 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5) |
| INFRA-05 | HTTPS | 인증서 적용, 443 접속, HTTP→HTTPS 전환 및 인증서·통신 확인 | [#20](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/20) |
| OBS-01 | 모니터링·로그 환경 | Grafana·Prometheus·Alloy·Loki 구성, 실제 로그·메트릭 수집 경로와 대시보드 조회 확인 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5), [#18](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/18) |

이슈 #17은 프록시 1대·Nginx 2대의 기초 연결 작업, #5는 전체 서버 구성 범위다. 서로 다른 범위의 작업을 대체 요구로 해석하지 않는다. 클러스터 구축 요구를 물리 호스트 장애·프록시 장애까지 포함하는 자동 무중단 보장으로 확대하지 않는다.

이슈 #5의 ‘모니터링 구성 요소 각 1대’ 표현과 서버별 Alloy 수집 에이전트 배치는 구분이 필요하다. 요구사항은 수집·저장·조회 경로를 확인하는 것으로 정리하고, 전체 아키텍처의 실제 배치는 담당자 확인 후 확정한다.

## 검증·문서와 이슈 추적

| ID | 요구사항 | 완료 기준 | 근거 이슈 |
| --- | --- | --- | --- |
| TEST-01 | 서비스 통합 검증·시연 | 회원, 공연 조회·검색, 예매·결제·취소, MongoDB 로그 저장을 확인하고 오류·결과·시연 흐름 정리 | [#15](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/15) |
| DOC-01 | 설계·실행 문서 | README·WBS·요구사항·ERD·아키텍처·API 명세 작성 | [#6](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/6) |
| DOC-02 | README·위키 역할 분리 | README를 요약하고 ERD·주요 프로시저 등 상세 문서를 Wiki와 연결, WBS 최신화 | [#16](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/16), [#19](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/19) |

조회 시점에 **#15·#16은 열림**, 나머지 #1~#20 이슈는 닫힘 상태였다. 이슈 상태는 업무 추적 정보이며 위 완료 기준을 검증한 증거로 대체하지 않는다. 이 문서 작성 과정에서는 업무·DB API에 쓰기 요청을 보내거나 기능 테스트를 다시 실행하지 않았다.

기존 코드에는 요청 키에 의한 중복 예매 방지, 예매·결제 트랜잭션, JWT 권한 검사 등이 있고 별도의 부하 테스트 기록도 있다. 이를 이슈 본문에 명시되지 않은 새로운 성능 보장이나 무중단 요구사항으로 소급하지 않는다. 수치 기준이 필요하면 실행 조건·지표·통과 기준을 별도로 합의한다.

원본 이슈가 변경되거나 신규 요구가 추가되면 해당 항목과 완료 기준을 함께 갱신한다. 범위가 불명확한 항목은 구현 완료로 표시하기보다 위 해석·확인 사항을 먼저 확정한다.
