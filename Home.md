# Network Quiz Application

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Features](#features)
4. [Installation Guide](#installation-guide)
5. [Usage Guide](#usage-guide)
6. [Class Documentation](#class-documentation)
7. [Protocol Specification](#protocol-specification)
8. [Contributing](#contributing)

## Project Overview
Network Quiz Application은 Java 소켓 프로그래밍을 활용한 클라이언트-서버 구조의 네트워크 퀴즈 시스템입니다. 컴퓨터 네트워킹 지식을 테스트하기 위한 대화형 퀴즈를 제공합니다.

## System Architecture
### 서버 구조
```
QuizServer
├── ClientHandler (클라이언트 연결 관리)
├── Quiz (퀴즈 문제 관리)
├── QuizItem (개별 퀴즈 문제)
└── ServerConfig (서버 설정 관리)
```

### 클라이언트 구조
```
QuizClient
└── ServerConfigLoader (서버 연결 설정 관리)
```

## Features
### 서버 기능
- 멀티스레드 지원 (동시 최대 10명 접속 가능)
- 자동 설정 파일 생성
- UTF-8 인코딩 지원
- 커스텀 로깅 시스템
- 랜덤 퀴즈 문제 선택
- 세션별 점수 관리

### 클라이언트 기능
- 자동 서버 연결
- 대화형 인터페이스
- 실시간 점수 확인
- 세션 관리 (최대 5문제)

## Installation Guide
1. 소스 코드 다운로드
```bash
git clone [repository-url]
```

2. 컴파일
```bash
javac QuizServer.java
javac QuizClient.java
```

3. 서버 실행
```bash
java QuizServer
```

4. 클라이언트 실행
```bash
java QuizClient
```

## Usage Guide
### 서버 측
1. 서버 시작 시 자동으로 `server_info.dat` 설정 파일 생성
2. 기본 포트(1234)로 서버 시작
3. 클라이언트 연결 대기

### 클라이언트 측
1. 서버 접속
2. 다음 명령어로 퀴즈 진행:
   - `quiz`: 새로운 문제 요청
   - `a/b/c/d`: 답안 선택
   - `finish`: 종료

## Class Documentation

### QuizServer.java
- `QuizServer`: 메인 서버 클래스
  - 주요 메서드:
    - `start()`: 서버 시작
    - `shutdown()`: 서버 종료
    - `initializeQuiz()`: 퀴즈 초기화

- `ClientHandler`: 클라이언트 세션 관리
  - 주요 메서드:
    - `handleClientCommunication()`: 클라이언트 통신 처리
    - `processClientMessage()`: 클라이언트 메시지 처리

### QuizClient.java
- 주요 메서드:
  - `startQuiz()`: 퀴즈 세션 시작
  - `cleanup()`: 리소스 정리
  - `setupLogger()`: 로깅 설정

## Protocol Specification
### 클라이언트 → 서버
- `quiz`: 새로운 문제 요청
- `a/b/c/d`: 답안 제출
- `finish`: 세션 종료

### 서버 → 클라이언트
- `Server> Welcome to the Network Quiz Server!`: 환영 메시지
- `Server> Quiz N/5`: 문제 번호
- `Server> [문제 내용]`: 퀴즈 내용
- `Server> Correct!/Incorrect.`: 답안 결과
- `Server> Final Score: N`: 최종 점수

## Contributing
1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

이 문서는 지속적으로 업데이트됩니다.