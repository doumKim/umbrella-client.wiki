# FULL-STACK

## 🧑🏽‍💻 김도움(팀장)

- `Software Requirement`

  - 서비스 기획
  - 와이어 프레임
  - 데이터베이스 스키마
  - 플로우 차트
  - API 문서
  - 프로젝트 Wiki 작성
  - Github 프로젝트, 이슈 관리 및 슬랙 연동
  - 서버 기본 세팅

- `OAuth`

  - 구글, 카카오, 네이버 인증 구현
  - Passport.js 이용하여 토큰 및 유저 정보 처리
  - JWT 이용하여 토큰 발급 및 passport-jwt strategy 이용하여 인증 검사 미들웨어 추가

- `Model`

  - Sequelize-typescript 이용해 모델 생성
  - 테이블 관계 정의
  - friends, schedule, sharedSchedule, todo, user, waitingFriend

- `Mysql`

  - 이벤트 스케줄러 이용하여 일자가 지난 스케줄 자동 삭제

- `Controller`

  - 인증

    - 소셜 로그인

  - 일정

    - 유저 일정 조회, 일정 생성, 일정 변경, 일정 공유, 친구가 공유한 일정 조회, 일정 삭제

  - 유저
    - 친구 추가를 위한 유저 검색, 유저 아이디 추가, 유저네임 변경, 유저 정보 조회, 친구 목록 조회, 친구 요청, 수락, 거절, 친구 삭제, 회원 탈퇴

- `Route`

  - auth, friend, schedule, user 분기처리

- `Schedule`
  - redux 구조, 패턴 제작
  - redux & redux-saga 이용하여 일정 state 중앙 관리
  - 일정 등록, 조회, 삭제, 공유, 공유 일정 조회 기능 추가
- `Deploy`
  - AWS EC2 인스턴스 생성 및 설정
  - AWS RDS - Mysql DB 생성 및 설정
  - AWS Router 53 도메인 설정

## 👨‍💻 김태원

- `Software Requirement`

  - 서비스 기획
  - API문서 작성
  - 데이터베이스 스키마
  - 프로젝트 Wiki 작성

- `Image upload`

  - multer와 multer-s3을 이용해 이미지 업로드 요청 API구현
  - AWS-s3의 이미지 업로드 셋팅 및 환경변수 설정

- `Real time update`

  - socket.io와 redux-saga를 이용해 친구페이지의 실시간 업데이트 구현

- `Push Alarm`
  - expo-pushnotification을 이용해 친구요청시 요청받는 유저에게 알람을 전달하는 기능 구현

<br />

# FRONT-END

## 👨🏼‍🎨 김병준

- `Software Requirement`

  - 서비스 기획
  - `UI/UX` 디자인(Figma)m
  - logo 및 Icon 일러스트 제작

- `Development Env setting`

  - `ESLint`, `Prettier` 적용
  - React native Stack, Tabs에서 로그인 여부에 따른 렌더링 흐름 짜기
  - 전체적인 디렉터리 구조짜기(`screens`, `containers`, `components`)
  - 컴포넌트 재사용을 위한 조건부 `Props` 설정

- `Get Weather`

  - `Openweatehrthemap`에서 날씨값 받아와 현재날씨, 일주일 날씨 띄우기
  - 날씨값에 따라 아이콘 변경 시키기
  - 작성한 Schedule의 Todo의 위치값과 날씨값 매칭시켜서 아이콘 띄우기

- `Map Picker`

  - `expo location` 을 이용한 현재 위치 받아오기
  - 현재위치를 기반으로 `MapView` 띄우기
  - `MapView`에서 검색 시, `Kakao Local API` 를 통한 주소목록 받아오기
  - android & IOS 모두 동작 되게 설정

- `TextInput`
  - 전체적인 Input태그에서 그에 맞는 유효성 검사 적용
  - 내 친구 검색 시 없을 경우 keyword 업데이트 시키기
