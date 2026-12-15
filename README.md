<div align="center">

# HARU CLUB WEBSITE

**사진모임 하루, 이야기 · Community Management Web Application**

회원과 운영진의 모임 활동을 하나의 웹 환경으로 연결하는 커뮤니티 관리 서비스.

**HTML5 · CSS3 · JavaScript · Firebase · GitHub Pages**

[프로젝트 개요](#프로젝트-개요) · [주요 기능](#주요-기능) · [기술-구성](#기술-구성) · [개발-현황](#개발-현황)

</div>

---

## 프로젝트 개요

사진모임의 일정, 참여 신청, 회원 가입 및 공지 관리 업무를 디지털화하기 위한 개인 개발 프로젝트입니다. 운영진의 반복 업무를 줄이고 회원에게 일관된 이용 경험을 제공하는 것을 목표로 합니다.

## 주요 기능

현재 소스에 구현된 화면 및 기능 범위입니다. 실제 서비스 동작과 접근 권한 검증은 별도로 진행합니다.

| 영역 | 기능 |
|---|---|
| Member | 회원가입 신청 및 로그인 |
| Schedule | 월간 캘린더, 모임 등록·상세·수정 |
| Participation | 참석자 및 대기자 관리 화면 |
| Administration | 가입 승인, 모임 개설 요청 및 회원 관리 |
| Communication | 공지사항 및 운영 규칙 |

## 기술 구성

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend services | Firebase Authentication / Cloud Firestore |
| Hosting | GitHub Pages |

```text
Browser UI
    ├── Member & schedule views
    ├── Administration views
    └── Authentication / data access
                └── Firebase
```

## Repository structure

```text
haru-club-website/
├── index.html           # 모임 일정 및 참석
├── admin.html           # 운영진 관리
├── login.html           # 로그인
├── signup.html          # 가입 신청
├── rules.html           # 공지 및 운영 규칙
├── css/
│   └── style.css
└── js/                  # 웹 애플리케이션 로직
```

## 개발 현황

| 항목 | 상태 |
|---|---|
| 기존 웹 애플리케이션 | 구현 |
| 후속 기능 및 사용성 개선 | 개발 계획 |
| 권한·데이터 일관성 및 회귀 테스트 | 추가 검증 필요 |
| 신규 운영 배포 | 승인 전 보류 |

기준 소스: [v0.60 개발 기준 커밋](https://github.com/ys090601/haru-club-website/tree/46465fbc32b7ac57322891877f247b0d864b3033). 실제 서비스 버전 또는 배포 완료를 의미하지 않습니다.

## Development approach

AI-assisted planning, UX design, implementation, quality review and iteration. AI는 개발을 지원하며 최종 판단과 운영 승인 책임은 프로젝트 운영자에게 있습니다.

> 이 저장소는 공개 소스 포트폴리오입니다. 실제 회원 정보, 인증정보, 내부 운영 문서 및 금융 자료는 포함하지 않습니다. 운영 환경을 연결하거나 실제 데이터를 사용하는 시험은 승인 후 수행합니다.

---

Developed by [ZEET0](https://github.com/ys090601/ZEET0)
