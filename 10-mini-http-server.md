# 10강. 내 손으로 만드는 미니 HTTP 웹 서버 (WAS)

> **한 줄 요약**: 스프링 부트 안에 들어있는 거대한 **톰캣(WAS)**도 알고 보면 **`ServerSocket` + 스레드 풀(`ExecutorService`) + HTTP 규격 문자열 출력**의 조합입니다! 단 50줄로 **진짜 크롬/사파리 브라우저에서 접속되는 미니 웹 서버**를 직접 만들어 봅시다!

---

## 1. HTTP 웹 서버의 정체는 결국 'TCP 소켓 + 약속된 문자열'!

브라우저가 `http://localhost:8080/menu`에 접속하면, 실제로는 9강에서 본 TCP 소켓으로 아래와 같은 **평범한 텍스트**를 보냅니다!
```text
GET /menu HTTP/1.1
Host: localhost:8080
```
그럼 우리 서버가 TCP 소켓으로 아래 **약속된 HTTP 응답 텍스트**를 써서 돌려주면, 브라우저가 예쁜 웹페이지로 그려줍니다!
```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<h1>☕ BeanCafe 미니 웹 서버!</h1>
```

---

## 🧪 직접 따라 치는 실습: 50줄로 만드는 멀티스레드 미니 웹 서버(WAS)!

> 📁 파일 위치: `adv10/MiniHttpServerMain.java`
> 실행(▶)한 뒤, **크롬/사파리 브라우저에서 `http://localhost:8080/menu`와 `http://localhost:8080/hello`에 직접 접속해 보세요!!** (종료는 IntelliJ 빨간 네모 ■ 클릭)

```java
package adv10;

import java.io.*;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class MiniHttpServerMain {
    private static final int PORT = 8080;

    public static void main(String[] args) throws IOException {
        // ✅ 7강에서 배운 스레드 풀(또는 가상 스레드)로 여러 브라우저 요청을 동시 처리!
        ExecutorService es = Executors.newFixedThreadPool(10);

        try (ServerSocket serverSocket = new ServerSocket(PORT)) {
            System.out.println("🚀 미니 HTTP 웹 서버 시작! 브라우저에서 http://localhost:" + PORT + "/menu 접속해 보세요!");

            while (true) {
                Socket socket = serverSocket.accept(); // 손님 접속 수락!
                es.submit(() -> handleRequest(socket)); // 스레드 풀에 요청 처리 위임!
            }
        }
    }

    private static void handleRequest(Socket socket) {
        try (socket;
             BufferedReader reader = new BufferedReader(new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
             PrintWriter writer = new PrintWriter(socket.getOutputStream(), false, StandardCharsets.UTF_8)) {

            // 1. HTTP 요청 첫 줄 읽기 (예: "GET /menu HTTP/1.1")
            String requestLine = reader.readLine();
            if (requestLine == null || requestLine.isBlank()) return;
            System.out.println("[" + Thread.currentThread().getName() + "] 요청: " + requestLine);

            // 2. 경로(URL)에 따라 간단한 라우팅!
            String body;
            String status = "200 OK";
            if (requestLine.startsWith("GET /menu")) {
                body = "<h1>☕ BeanCafe 메뉴판</h1><ul><li>아메리카노 - 4,500원</li><li>카페라떼 - 5,000원</li></ul>";
            } else if (requestLine.startsWith("GET /hello")) {
                body = "<h1>👋 안녕하세요! 내가 직접 만든 Java WAS입니다!</h1>";
            } else {
                status = "404 Not Found";
                body = "<h1>404 페이지를 찾을 수 없습니다.</h1><p><a href='/menu'>메뉴판으로 이동</a></p>";
            }

            // 3. HTTP 응답 규격대로 텍스트 전송!
            int contentLength = body.getBytes(StandardCharsets.UTF_8).length;
            writer.println("HTTP/1.1 " + status);
            writer.println("Content-Type: text/html; charset=UTF-8");
            writer.println("Content-Length: " + contentLength);
            writer.println(); // 헤더와 본문을 구분하는 필수 빈 줄!
            writer.println(body);
            writer.flush();
        } catch (IOException e) {
            System.out.println("요청 처리 오류: " + e.getMessage());
        }
    }
}
```

---

## 🔥 2. 심화 (Deep Dive): 지금 만든 50줄 서버가 곧 '톰캣 + 스프링 MVC'의 원형!

방금 작성한 코드와 스프링 중급 2강(`DispatcherServlet`)을 나란히 비교해 보세요!
1. `ServerSocket` + `ExecutorService` → **내장 톰캣(WAS)의 본체!**
2. `if (requestLine.startsWith("GET /menu"))` → **스프링의 `HandlerMapping` (`@GetMapping("/menu")`)!**
   - URL이 100개 늘어나면 `if/else`가 지옥이 되죠? 그래서 다음 **11강(리플렉션 & 애노테이션)**을 이용해 `@GetMapping`이 붙은 메서드를 **자동으로 찾아 실행**하게 진화시킨 것이 바로 **스프링 MVC**입니다!

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. 웹 서버(WAS)는 본질적으로 **`ServerSocket` + 스레드 풀 + HTTP 규격 텍스트 파싱/응답**으로 이루어진 프로그램이다.
2. HTTP 응답에서는 헤더와 본문(Body) 사이에 **반드시 빈 줄 1줄**이 들어가야 브라우저가 정상적으로 해석한다.
3. URL이 늘어날 때마다 `if/else` 라우팅을 고치는 불편함을 해결하기 위해 **리플렉션 + 애노테이션(스프링 MVC)**이 탄생했다!

### 퀴즈
1. **Q1**: `MiniHttpServerMain`에서 `es.submit(...)` 스레드 풀 없이 `while (true)` 안에서 바로 `handleRequest(socket)`을 호출하면 어떤 문제가 생길까?
2. **Q2**: `Content-Length`를 계산할 때 `body.length()`(글자 수) 대신 `body.getBytes(UTF_8).length`(바이트 수)를 써야 하는 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. 손님 1명의 요청이 5초 걸리는 동안 **다른 모든 손님이 아무 응답도 못 받고 줄 서서 멈추는(단일 스레드 블로킹)** 문제가 발생합니다!
2. HTTP의 `Content-Length`는 글자 수가 아니라 **바이트(Byte) 길이** 기준이며, UTF-8에서 한글 1글자는 3바이트이므로 `body.length()`를 쓰면 한글 본문이 뒤쪽에서 잘려버립니다!

</details>

---
👉 다음 강의: [11강. 리플렉션(Reflection)과 커스텀 애노테이션](./11-reflection-and-annotation.md)
