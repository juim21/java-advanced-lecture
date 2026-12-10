# 9강. TCP/IP 네트워크와 자바 소켓 프로그래밍

> **한 줄 요약**: HTTP, DB 연결(JDBC), Redis, 톰캣이 데이터를 주고받는 바닥에는 전부 **TCP/IP 소켓(Socket)**이 있습니다! IP·포트의 개념을 익히고, 자바 `ServerSocket`과 `Socket`으로 **실제 메시지를 주고받는 에코 서버·클라이언트**를 직접 만들어 봅니다.

---

## 1. 네트워크 3대 핵심 개념 (10초 비유!)

- **IP 주소 (`127.0.0.1` = `localhost`)**: 아파트 건물 주소 (어떤 컴퓨터인가?)
- **포트 번호 (`8080`, `3306`)**: 아파트 동·호수 (그 컴퓨터 안의 어떤 프로그램인가? — 웹 8080, MySQL 3306)
- **TCP 3-Way Handshake**: 전화 통화 연결 확인!
  1. 클라이언트: *"여보세요? (`SYN`)"*
  2. 서버: *"네, 잘 들립니다! (`SYN-ACK`)"*
  3. 클라이언트: *"그럼 이제 주문 보낼게요! (`ACK`)"* → 연결 성립 후 데이터 유실 없이 순서대로 전달!

---

## 🧪 직접 따라 치는 실습: 한 파일에서 실행하는 TCP 에코 서버 & 클라이언트!

> 📁 파일 위치: `adv09/TcpEchoMain.java`
> 서버 스레드와 클라이언트를 한 파일에서 바로 실행해 TCP 소켓 통신을 눈으로 확인해 보세요!

```java
package adv09;

import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;

public class TcpEchoMain {
    private static final int PORT = 12345;

    public static void main(String[] args) throws Exception {
        // 1. 서버 스레드 시작 (12345 포트에서 손님 접속 대기!)
        Thread serverThread = new Thread(() -> {
            try (ServerSocket serverSocket = new ServerSocket(PORT)) {
                System.out.println("[서버] 포트 " + PORT + " 오픈! 클라이언트 접속 대기 중...");

                // 손님이 접속(3-Way Handshake 완료)하면 전용 Socket 반환!
                try (Socket clientSocket = serverSocket.accept();
                     DataInputStream in = new DataInputStream(clientSocket.getInputStream());
                     DataOutputStream out = new DataOutputStream(clientSocket.getOutputStream())) {

                    String received = in.readUTF(); // 클라이언트가 보낸 문자열 수신!
                    System.out.println("[서버] 수신 메시지: " + received);

                    out.writeUTF("Echo 응답: " + received + " (확인 완료!)"); // 다시 응답 전송!
                }
            } catch (IOException e) {
                e.printStackTrace();
            }
        });
        serverThread.start();
        Thread.sleep(200); // 서버 포트 열릴 때까지 잠시 대기

        // 2. 클라이언트 접속 및 메시지 전송!
        try (Socket socket = new Socket("localhost", PORT);
             DataOutputStream out = new DataOutputStream(socket.getOutputStream());
             DataInputStream in = new DataInputStream(socket.getInputStream())) {

            socket.setSoTimeout(3000); // ✅ 실무 필수: 3초 응답 없으면 타임아웃 예외!
            String msg = "아이스 아메리카노 1잔 주문합니다!";
            System.out.println("[클라이언트] 전송: " + msg);
            out.writeUTF(msg);

            String response = in.readUTF();
            System.out.println("[클라이언트] 수신: " + response);
        }
        serverThread.join();
    }
}
```
```text
[서버] 포트 12345 오픈! 클라이언트 접속 대기 중...
[클라이언트] 전송: 아이스 아메리카노 1잔 주문합니다!
[서버] 수신 메시지: 아이스 아메리카노 1잔 주문합니다!
[클라이언트] 수신: Echo 응답: 아이스 아메리카노 1잔 주문합니다! (확인 완료!)
```

---

## 🔥 2. 심화 (Deep Dive): 실무 백엔드 장애 1순위 — '타임아웃(Timeout) 미설정'!

- **연결 타임아웃(`connectTimeout`)**: 상대 서버가 꺼져 있거나 방화벽에 막혔을 때 몇 초 만에 포기할지!
- **읽기 타임아웃(`socket.setSoTimeout()` / `readTimeout`)**: 연결은 됐는데 상대 서버가 장애로 응답을 안 줄 때 몇 초 만에 끊을지!
- **💥 타임아웃을 안 걸면 벌어지는 대참사**:
  - 외부 결제 서버가 응답을 안 주고 멈추면, 우리 톰캣 스레드 200개가 **전부 영원히 응답 대기 상태에 걸려버려 우리 서비스 전체가 마비(장애 전파)**됩니다!
  - 그래서 실무에서 `RestClient`, `WebClient`, DB 커넥션을 설정할 때는 **항상 `connectTimeout`(1~3초)과 `readTimeout`(3~10초)**을 반드시 걸어둡니다!

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. **IP**는 컴퓨터 주소, **Port**는 그 컴퓨터 안의 프로그램 번호다.
2. `ServerSocket.accept()`로 클라이언트 연결을 수락하고, 반환된 `Socket`의 `InputStream`/`OutputStream`으로 데이터를 주고받는다.
3. 실무 네트워크 통신에서는 반드시 **`try-with-resources` 자원 해제**와 **연결/읽기 타임아웃**을 설정한다!

### 퀴즈
1. **Q1**: `ServerSocket`과 `Socket`의 역할 차이는 무엇인가?
2. **Q2**: 외부 API 호출 시 `readTimeout`을 설정하지 않으면 어떤 장애로 이어질 수 있는가?

<details>
<summary>정답 및 해설 보기</summary>

1. `ServerSocket`은 특정 포트에서 **클라이언트의 접속 요청을 기다리는 문지기(대기)** 역할이고, 접속이 수락(`accept`)되면 실제 데이터를 주고받는 **전용 통신 통로가 `Socket`**입니다.
2. 외부 서버가 응답 없이 멈췄을 때 우리 서버의 **스레드 풀 스레드가 전부 대기 상태로 고갈되어 전체 서비스가 마비되는 장애 전파**가 발생합니다!

</details>

---
👉 다음 강의: [10강. 내 손으로 만드는 미니 HTTP 웹 서버 (WAS)](./10-mini-http-server.md)
