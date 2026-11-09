**기능 요구사항**

| 구분 | 요구사항 | 관련 이슈 |
| --- | --- | --- |
| 회원가입·로그인 | 입력 검증, 비밀번호 해시 저장, 인증 토큰 발급 | [#7](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/7), [#9](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/9) |
| 회원정보 | 정보 수정·비밀번호 변경 | [#12](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/12) |
| 회원 탈퇴 | 삭제 동의·최종 확인 후 계정 삭제 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| 공연 관리 | 공연 정보 등록·수정·삭제 | [#1](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/1), [#10](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/10) |
| 공연 조회 | 목록·상세 조회, 공연명·장소명 검색 | [#10](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/10) |
| 공연 데이터 | 시연용 공연 SEED 데이터 저장 | [#13](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/13) |
| 예매 | 날짜·회차·좌석 등급·수량 선택 및 내역 조회 | [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |
| 모의 결제·취소 | 결제 금액·시각·상태 저장, 취소 시 상태 변경 | [#8](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/8) |
| 마이페이지 | 예매·결제 내역 통합 조회 | [#12](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/12), [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| 찜·취향 리포트 | 찜 목록·해제 연동, 조회·찜·예매 기반 MBTI 리포트 | [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |
| UI | 공통 디자인·컴포넌트 통일, 홈·마이페이지 개선 | [#2](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/2), [#14](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/14) |


**데이터·운영 요구사항**

| 구분 | 요구사항 | 관련 이슈 |
| --- | --- | --- |
| 행동 로그 | 회원·공연·예매·결제 이벤트와 사용자·시각을 MongoDB에 저장 | [#4](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/4) |
| 가상 데이터 | 약 100명 페르소나 생성, DB 반영 및 생성 방법 문서화 | [#3](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/3) |
| 네트워크 | 서버 역할별 IP·담당자 배정 및 문서화 | [#11](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/11) |
| 서비스 서버 | 프록시 3대·Nginx 2대·FastAPI 2대 구성·통신 확인 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5), [#17](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/17) |
| DB | MariaDB 3대 클러스터·MongoDB 1대 구성 | [#5](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/5) |
| HTTPS | 인증서 적용, 443 접속·HTTP 리다이렉트 확인 | [#20](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/20) |
| 모니터링 | Alloy·Prometheus·Loki·Grafana 구성, 로그·메트릭·대시보드 확인 | [#18](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/18) |
| 검증 | 주요 기능·로그 저장 통합 테스트 및 결과 시연 | [#15](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/15) |
| 문서 | README·WBS·요구사항·ERD·아키텍처·API 정리, 상세 내용 Wiki 분리 | [#6](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/6), [#16](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/16), [#19](https://github.com/encore-ai-campus/mlo-03-p1-team2/issues/19) |
