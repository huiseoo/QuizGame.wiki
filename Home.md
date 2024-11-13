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
# QuizServer.java 구현 상세

## 주요 클래스 설명

### QuizItem 클래스
* 목적: 개별 퀴즈 문항의 정보를 저장하고 관리
* 구성 요소:
  - number: 문제 번호
  - question: 문제 내용
  - answer: 정답
  - score: 배점

```java
public class QuizItem {
    private final int number;     // 문제 번호
    private final String question; // 문제 내용
    private final String answer;   // 정답
    private final int score;      // 배점

   ....
}
```

### Quiz 클래스
* 목적: 퀴즈 문항들의 컬렉션 관리 및 문제 선택 로직 처리
* 주요 기능: 랜덤 문제 선택, 사용된 문제 추적, 스레드 안전성 보장

```java
public class Quiz implements Cloneable {
    private final List<QuizItem> quizItems;
    private final Set<Integer> usedQuestions;
    private final Random random;

    public Quiz() {
        this.quizItems = new ArrayList<>();
        this.usedQuestions = new HashSet<>();
        this.random = new Random();
    }

    // 랜덤 문제 선택 메서드
    public QuizItem getRandomUnusedQuiz() {
        List<QuizItem> availableQuizzes = quizItems.stream()
                .filter(item -> !usedQuestions.contains(item.getNumber()))
                .collect(Collectors.toList());

        if (availableQuizzes.isEmpty()) {
            return null;
        }

        QuizItem selectedQuiz = availableQuizzes.get(random.nextInt(availableQuizzes.size()));
        usedQuestions.add(selectedQuiz.getNumber());
        return selectedQuiz;
    }
}
```

### ClientHandler 클래스
* 목적: 개별 클라이언트 연결의 관리 및 퀴즈 세션 진행
* 주요 기능: 클라이언트 통신, 퀴즈 진행 상태 관리, 점수 계산

```java
public class ClientHandler implements Runnable {
    private static final int MAX_QUIZ_COUNT = 5;
    private final Socket clientSocket;
    private final Quiz quiz;
    private QuizItem currentQuiz;
    private int totalScore = 0;
    private int quizCount = 0;

    // 클라이언트 메시지 처리
    private boolean processClientMessage(String message) throws IOException {
        switch (message.toLowerCase().trim()) {
            case "quiz":
                return handleQuizRequest();
            case "a": case "b": case "c": case "d":
                processAnswer(message.toLowerCase());
                return true;
            case "finish":
                sendMessage(String.format("Final Score: %d%nGoodbye!%n", totalScore));
                return false;
            default:
                sendMessage("Invalid input. Please type 'quiz' for a new question or 'finish' to exit");
                return true;
        }
    }
}
```
## 주요 설정 상수
```java
private static final Logger LOGGER = Logger.getLogger(QuizServer.class.getName());
private static final int THREAD_POOL_SIZE = 10;  // 최대 동시 접속자 수
private static final String CONFIG_FILE = "server_info.dat";  // 설정 파일 경로
```

## 퀴즈 초기화 예시
```java
private static Quiz initializeQuiz() {
    Quiz quiz = new Quiz();
    
    // 기본 문제 (10점)
    quiz.addQuizItem(new QuizItem(1,
        "What is the formula for transmission delay in Packet Switching? (L=bits, R=bits/sec)\n" +
        "a) L*R\nb) L/R\nc) R/L\nd) L+R",
        "b",
        10));
        
    // 고급 문제 (20점)
    quiz.addQuizItem(new QuizItem(11,
        "Given a subnet mask of 255.255.254.0 and an IP address of 192.168.5.130, " +
        "which of the following statements is correct?\n" +
        "a) The network can host 254 devices...\n" +
        "b) The network can host 510 devices...",
        "c",
        20));
    
    return quiz;
}
```

## 주요 동작 시나리오

1. 서버 시작
```java
public static void main(String[] args) {
    File configFile = new File(CONFIG_FILE);
    if (!configFile.exists()) {
        createDefaultConfigFile();  // 설정 파일이 없으면 생성
    }

    QuizServer server = new QuizServer();
    server.start();  // 서버 시작
}
```

2. 클라이언트 연결 처리
```java
// ClientHandler 내부
@Override
public void run() {
    try {
        sendWelcomeMessage();
        handleClientCommunication();
    } catch (IOException e) {
        LOGGER.warning("Error handling client: " + e.getMessage());
    } finally {
        cleanup();  // 연결 종료 시 정리
    }
}
```
# 서버 관리 및 다중 스레드 처리

## 서버 관리 주요 컴포넌트

### ExecutorService를 이용한 스레드 풀 관리
* 목적: 다수의 클라이언트 연결을 효율적으로 처리
* 구현: `ExecutorService`를 사용한 고정 크기 스레드 풀

```java
public class QuizServer {
    private static final int THREAD_POOL_SIZE = 10;  // 최대 동시 접속자 수
    private final ExecutorService executorService;    // 스레드 풀
    private volatile boolean isRunning;               // 서버 상태 플래그

    public QuizServer() {
        this.executorService = Executors.newFixedThreadPool(THREAD_POOL_SIZE);
        this.isRunning = true;
    }
}
```

### 서버 시작 메서드 (start)
* 목적: 서버 소켓을 초기화하고 클라이언트 연결을 수락
* 특징: 
  - ServerSocket을 사용한 연결 수신
  - 각 클라이언트 연결을 별도 스레드에서 처리
  - 예외 상황 로깅 및 처리

```java
public void start() {
    try (ServerSocket serverSocket = new ServerSocket(config.getPort())) {
        LOGGER.info("Server started on port " + config.getPort());
        LOGGER.info("Waiting for clients...");

        while (isRunning) {
            try {
                // 새로운 클라이언트 연결 수락
                Socket clientSocket = serverSocket.accept();
                
                // 새로운 클라이언트 연결을 스레드 풀에 할당
                executorService.execute(new ClientHandler(clientSocket, quiz.clone()));
                LOGGER.info("New client connected: " + clientSocket.getInetAddress());
            } catch (IOException e) {
                LOGGER.log(Level.SEVERE, "Error accepting client connection", e);
            }
        }
    } catch (IOException e) {
        LOGGER.log(Level.SEVERE, "Server failed to start", e);
    } finally {
        shutdown();  // 서버 종료 시 정리 작업 수행
    }
}
```

### 서버 종료 메서드 (shutdown)
* 목적: 서버 리소스의 안전한 정리 및 종료
* 특징:
  - 스레드 풀의 정상 종료 시도
  - 타임아웃 후 강제 종료
  - 정리 과정 로깅

```java
public void shutdown() {
    isRunning = false;  // 서버 실행 상태 플래그 변경
    
    executorService.shutdown();  // 스레드 풀 정상 종료 시도
    try {
        // 60초 동안 실행 중인 작업 완료 대기
        if (!executorService.awaitTermination(60, TimeUnit.SECONDS)) {
            // 60초 후에도 종료되지 않은 작업 강제 종료
            executorService.shutdownNow();
        }
    } catch (InterruptedException e) {
        executorService.shutdownNow();
    }
    LOGGER.info("Server shutdown completed");
}
```

## 다중 스레드 처리

### 스레드 안전성 보장
* Quiz 클래스의 복제를 통한 독립적인 상태 관리
```java
public class Quiz implements Cloneable {
    // 스레드 안전을 위한 불변 컬렉션 사용
    private final List<QuizItem> quizItems;
    private final Set<Integer> usedQuestions;

    @Override
    public Quiz clone() {
        Quiz clonedQuiz = new Quiz();
        for (QuizItem item : quizItems) {
            clonedQuiz.addQuizItem(item);
        }
        return clonedQuiz;
    }
}
```

### ClientHandler의 독립적 실행
* 각 클라이언트 연결을 위한 별도 스레드 실행
```java
class ClientHandler implements Runnable {
    @Override
    public void run() {
        try {
            LOGGER.info("New client connected from: " + clientSocket.getInetAddress());
            sendWelcomeMessage();
            handleClientCommunication();
        } catch (IOException e) {
            LOGGER.log(Level.WARNING, "Error handling client connection", e);
        } finally {
            closeConnection();
        }
    }
}
```

## 리소스 관리

### 연결 정리
* 클라이언트 연결 종료 시 리소스 정리
```java
private void closeConnection() {
    try {
        if (in != null) in.close();
        if (out != null) out.close();
        if (clientSocket != null) clientSocket.close();
        LOGGER.info("Client disconnected: " + clientSocket.getInetAddress());
    } catch (IOException e) {
        LOGGER.log(Level.WARNING, "Error closing client connection", e);
    }
}
```

### 서버 설정 관리
* 설정 파일을 통한 서버 구성 관리
```java
public static void createDefaultConfigFile() {
    Properties props = new Properties();
    props.setProperty("host", "localhost");
    props.setProperty("port", "1234");

    try (FileOutputStream fos = new FileOutputStream(CONFIG_FILE)) {
        props.store(fos, "Quiz Server Configuration");
        LOGGER.info("Created default configuration file: " + CONFIG_FILE);
    } catch (IOException e) {
        LOGGER.severe("Failed to create configuration file: " + e.getMessage());
    }
}
```

## 주요 특징 요약

1. **다중 클라이언트 지원**
   - ExecutorService를 통한 효율적인 스레드 관리
   - 최대 10개의 동시 연결 처리 가능

2. **스레드 안전성**
   - 불변 객체 사용
   - 객체 복제를 통한 독립적 상태 관리
   - volatile 키워드를 통한 가시성 보장

3. **리소스 관리**
   - try-with-resources를 통한 자동 리소스 정리
   - 명시적인 연결 종료 처리
   - 로깅을 통한 상태 모니터링

# QuizClient.java 구현 상세

## 주요 클래스 및 구성요소

### QuizClient 클래스
* 목적: 퀴즈 서버와의 연결 및 사용자 상호작용 관리
* 주요 기능: 서버 연결, 사용자 입력 처리, 로깅

```java
public class QuizClient {
    private static final Logger LOGGER = Logger.getLogger(QuizClient.class.getName());
    private static final String CONFIG_FILE = "server_info.dat";
    private static final String DEFAULT_HOST = "localhost";
    private static final int DEFAULT_PORT = 1234;

    private Socket socket;           // 서버 연결용 소켓
    private BufferedReader in;       // 서버로부터 응답 읽기
    private PrintWriter out;         // 서버로 메시지 전송
}
```

### 로깅 시스템 설정
* 목적: 클라이언트 동작 상태 및 오류 추적
* 특징: 타임스탬프가 포함된 커스텀 로그 형식

```java
private void setupLogger() {
    Logger rootLogger = Logger.getLogger("");
    rootLogger.setLevel(Level.INFO);

    ConsoleHandler handler = new ConsoleHandler();
    handler.setFormatter(new SimpleFormatter() {
        @Override
        public String format(LogRecord record) {
            return String.format("[%1$tF %1$tT] %2$s%n",
                    new Date(record.getMillis()),
                    record.getMessage());
        }
    });
    rootLogger.addHandler(handler);
}
```

### 퀴즈 세션 시작
* 목적: 서버 연결 및 퀴즈 세션 진행
* 특징: 
  - UTF-8 인코딩 사용
  - 사용자 입력 처리
  - 서버 응답 처리

```java
public void startQuiz() {
    ServerConfigLoader config = loadServerConfig();

    try {
        // 서버 연결 시도
        LOGGER.info("Connecting to server at " + config.getHost() + ":" + config.getPort());
        socket = new Socket(config.getHost(), config.getPort());
        LOGGER.info("Connected to quiz server");

        // 입출력 스트림 초기화 (UTF-8 사용)
        in = new BufferedReader(new InputStreamReader(socket.getInputStream(), "UTF-8"));
        out = new PrintWriter(new OutputStreamWriter(socket.getOutputStream(), "UTF-8"), true);

        // 사용자 입력을 위한 Scanner
        Scanner scanner = new Scanner(System.in);

        String serverMessage;
        // 메인 통신 루프
        while ((serverMessage = in.readLine()) != null) {
            // 서버 메시지 접두사 제거
            if (serverMessage.startsWith("Server> ")) {
                serverMessage = serverMessage.substring(8);
            }

            // 서버 메시지 출력
            System.out.println(serverMessage);

            // 세션 종료 조건 체크
            if (serverMessage.startsWith("Final Score:") ||
                    serverMessage.contains("Goodbye!")) {
                break;
            }

            // 사용자 입력 처리
            if (serverMessage.contains("(a/b/c/d)") ||
                    serverMessage.contains("Commands:") ||
                    serverMessage.contains("Type 'quiz'")) {
                String userResponse = scanner.nextLine();
                out.println(userResponse);
            }
        }
    } catch (UnknownHostException e) {
        LOGGER.severe("Server not found: " + config.getHost());
    } catch (IOException e) {
        LOGGER.severe("Error connecting to server: " + e.getMessage());
    } finally {
        cleanup();
    }
}
```

### 리소스 정리
* 목적: 연결 종료 시 리소스의 안전한 정리
* 처리: 입출력 스트림 및 소켓 연결 종료

```java
private void cleanup() {
    try {
        if (in != null)
            in.close();
        if (out != null)
            out.close();
        if (socket != null)
            socket.close();
        LOGGER.info("Disconnected from quiz server");
    } catch (IOException e) {
        LOGGER.warning("Error during cleanup: " + e.getMessage());
    }
}
```

## 서버 설정 로딩
* 목적: 서버 연결 정보 관리
* 특징: 설정 파일이 없는 경우 기본값 사용

```java
private ServerConfigLoader loadServerConfig() {
    return new ServerConfigLoader();
}
```

## 예외 처리 시나리오

1. **서버 연결 실패**
```java
catch (UnknownHostException e) {
    LOGGER.severe("Server not found: " + config.getHost());
} catch (IOException e) {
    LOGGER.severe("Error connecting to server: " + e.getMessage());
}
```

2. **통신 중 오류**
```java
try {
    // 서버로부터 메시지 수신
    serverMessage = in.readLine();
} catch (IOException e) {
    LOGGER.severe("Error reading from server: " + e.getMessage());
    break;
}
```

## 사용자 상호작용 처리

### 입력 처리
```java
if (serverMessage.contains("(a/b/c/d)") ||            // 답안 입력
    serverMessage.contains("Commands:") ||             // 명령어 입력
    serverMessage.contains("Type 'quiz'")) {          // 퀴즈 시작
    String userResponse = scanner.nextLine();
    out.println(userResponse);                        // 서버로 전송
}
```

### 세션 종료 처리
```java
if (serverMessage.startsWith("Final Score:") ||      // 최종 점수 표시
    serverMessage.contains("Goodbye!")) {            // 종료 메시지
    break;                                          // 세션 종료
}
```

## 주요 특징 요약

1. **인코딩 관리**
   - UTF-8 인코딩을 사용하여 다국어 지원
   - 입출력 스트림의 일관된 인코딩 처리

2. **사용자 경험**
   - 명확한 프롬프트 제공
   - 서버 응답의 적절한 포맷팅
   - 직관적인 명령어 시스템

3. **오류 처리**
   - 상세한 예외 로깅
   - 사용자 친화적인 오류 메시지
   - 안전한 리소스 정리

4. **설정 관리**
   - 유연한 서버 설정 시스템
   - 기본값을 통한 안정성 보장
   - 설정 파일 자동 생성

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

Network Security

데이터 전송

UTF-8 인코딩 사용으로 문자 깨짐 방지
입출력 스트림 버퍼링으로 데이터 무결성 보장


연결 관리

타임아웃 설정으로 좀비 연결 방지
적절한 연결 종료 처리



Resource Protection

메모리 관리

스레드 풀 사용으로 리소스 사용량 제한
주기적인 가비지 컬렉션 고려


파일 시스템

설정 파일 접근 권한 관리
로그 파일 사이즈 제한