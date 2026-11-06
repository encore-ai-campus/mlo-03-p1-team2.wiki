# Project Structure

```text
mlo-03-p1-team2/
├── backend/                  # FastAPI 백엔드
│   ├── app/
│   │   ├── api/              # API 라우터 및 엔드포인트
│   │   ├── core/             # 설정 및 인증·보안
│   │   ├── db/               # DB 연결, 시드 데이터, 관리자 권한 부여
│   │   ├── models/           # SQLAlchemy 데이터 모델
│   │   ├── schemas/          # 요청·응답 스키마
│   │   └── main.py           # FastAPI 앱 진입점
│   ├── alembic/              # DB 마이그레이션
│   ├── tests/                # 백엔드 테스트 및 Postman 컬렉션
│   └── requirements.txt      # Python 의존성
├── frontend/                 # Vue 3 + Vite 프론트엔드
│   ├── src/
│   │   ├── api/              # API 클라이언트
│   │   ├── assets/           # 공통 스타일
│   │   ├── components/       # 공통·관리자·마이페이지 컴포넌트
│   │   ├── composables/      # 재사용 로직
│   │   ├── router/           # 화면 라우팅
│   │   ├── stores/           # 인증·찜 상태 관리
│   │   ├── utils/            # 공통 유틸리티 및 행동 이벤트 추적
│   │   ├── views/            # 페이지 화면
│   │   ├── App.vue           # 루트 컴포넌트
│   │   └── main.js           # Vue 앱 진입점
│   ├── nginx/templates/      # nginx 프록시 설정 템플릿
│   ├── tests/                # 프론트엔드 테스트
│   └── package.json          # JavaScript 의존성 및 실행 명령
├── docs/                     # 기능 명세, 설계, 인프라 및 개발 문서
├── syntheticData/            # 가상 사용자 프로필 생성
│   ├── generatePersonas.py   # 페르소나 기반 프로필 생성기
│   └── personaDataDesign.md  # 샘플 데이터 생성 설계
├── AGENTS.md                 # 프로젝트 에이전트 작업 지침
└── README.md                 # 프로젝트 소개
```

관련 문서: [백엔드](https://github.com/encore-ai-campus/mlo-03-p1-team2/blob/main/docs/backend.md) · [프론트엔드](https://github.com/encore-ai-campus/mlo-03-p1-team2/blob/main/docs/frontend.md) · [예매·결제](https://github.com/encore-ai-campus/mlo-03-p1-team2/blob/main/docs/booking.md) · [이벤트 추적](https://github.com/encore-ai-campus/mlo-03-p1-team2/blob/main/docs/eventTracking.md)
