# ⚡ 실전 자바 고급편 (멀티스레드 · 동시성 · I/O · 네트워크 · 리플렉션)

> 인프런 백엔드 로드맵의 **「실전 자바 - 고급 1편 & 2편」** 핵심 내용을 모두 담아, 어렵게 느껴지는 **멀티스레드·동시성·네트워크 소켓·미니 웹 서버(WAS)·리플렉션**을 쉬운 비유와 **생략 없는 100% 실행 가능 Java 21 코드**로 정복하는 고급 강의 노트입니다.

---

## 🎯 이 강의를 끝내면 보이는 세상

1. **멀티스레드와 동시성**: 톰캣이 요청을 동시에 처리하는 원리, `volatile` · `synchronized` · `ReentrantLock` · `AtomicInteger(CAS)` · `ConcurrentHashMap` · 스레드 풀 · Java 21 가상 스레드까지 완벽히 이해합니다.
2. **I/O · 네트워크 · 미니 WAS**: 파일 버퍼 최적화, TCP 소켓 통신을 거쳐 **직접 브라우저로 접속되는 미니 웹 서버(WAS)**를 40줄로 구현해 봅니다.
3. **리플렉션 & 애노테이션**: 스프링의 `@Autowired`, `@GetMapping`, `@ComponentScan`이 내부적으로 어떻게 마법을 부리는지 코드로 직접 확인합니다!

---

## 🗺️ 전체 커리큘럼 & 학습 로드맵

```mermaid
flowchart TD
    A1["1강. 프로세스와 스레드<br/>(Thread · Runnable · join · interrupt)"] --> A2["2강. volatile과 메모리 가시성<br/>(CPU 캐시 vs RAM · JMM)"]
    A2 --> A3["3강. synchronized와 임계 영역<br/>(동시성 장애 재현 & 해결)"]
    A3 --> A4["4강. ReentrantLock & BlockingQueue<br/>(생산자-소비자 문제)"]
    A4 --> A5["5강. CAS와 AtomicInteger<br/>(락 없는 원자적 연산)"]
    A5 --> A6["6강. 동시성 컬렉션<br/>(ConcurrentHashMap 원리)"]
    A6 --> A7["7강. 스레드 풀 · Future · 가상 스레드<br/>(ExecutorService · Java 21)"]
    A7 --> A8["8강. 문자 인코딩과 I/O 최적화<br/>(UTF-8 · BufferedStream · Files)"]
    A8 --> A9["9강. TCP/IP 네트워크와 소켓<br/>(ServerSocket · Socket 통신)"]
    A9 --> A10["10강. 미니 HTTP 웹 서버(WAS) 구현<br/>(톰캣의 정체 파악!)"]
    A10 --> A11["11강. 리플렉션과 커스텀 애노테이션<br/>(스프링 마법의 원리!)"]
    A11 --> A12["부록. 동시성 종합 실습 & 고급 면접 Q&A"]
```

| 챕터 | 제목 | 핵심 키워드 | 🔥 심화 (Deep Dive) 키워드 |
| :--- | :--- | :--- | :--- |
| **1강** | [프로세스와 스레드](./01-thread-basics.md) | `Runnable`, `start()` vs `run()`, `join()`, `interrupt()` | 컨텍스트 스위칭 비용, 스레드 6가지 상태 |
| **2강** | [`volatile`과 메모리 가시성](./02-volatile-and-jmm.md) | CPU 캐시 vs 메인 메모리, `volatile` | JMM `happens-before`, `volatile`이 원자성을 못 지키는 이유 |
| **3강** | [`synchronized`와 임계 영역](./03-synchronized.md) | 동시 출금 Race Condition, 모니터 락 | 락 범위 최소화, 데드락(Deadlock) 예방 |
| **4강** | [`ReentrantLock` & `BlockingQueue`](./04-lock-and-blocking-queue.md) | `tryLock()`, 생산자-소비자, `ArrayBlockingQueue` | `wait/notify`의 한계 → `Condition` & `BlockingQueue` |
| **5강** | [CAS와 `AtomicInteger`](./05-cas-and-atomic.md) | Compare-And-Swap, 락 프리, `AtomicInteger` | CAS 스핀 락 동작 원리, Lock vs CAS 선택 기준 |
| **6강** | [동시성 컬렉션](./06-concurrent-collections.md) | `ConcurrentHashMap`, `CopyOnWriteArrayList` | 버킷 분할 락, `synchronizedMap`과 성능 차이 |
| **7강** | [스레드 풀 · `Future` · 가상 스레드](./07-executor-and-virtual-thread.md) | `ExecutorService`, `Callable`/`Future`, `CompletableFuture` | **Java 21 Virtual Threads** 원리와 주의점 |
| **8강** | [문자 인코딩과 I/O 최적화](./08-encoding-and-io.md) | UTF-8, `BufferedInputStream`, `Files` 유틸 | 시스템 콜 비용과 1바이트 읽기 vs 버퍼 읽기 100배 차이 |
| **9강** | [TCP/IP와 자바 소켓 프로그래밍](./09-network-and-socket.md) | IP/Port, TCP 3-Way Handshake, `ServerSocket` | 소켓 `try-with-resources`와 `setSoTimeout` 필수 이유 |
| **10강** | [미니 HTTP 웹 서버(WAS) 만들기](./10-mini-http-server.md) | HTTP 요청 파싱, 멀티스레드 미니 WAS | 미니 WAS → 톰캣 → 스프링 `DispatcherServlet` 진화 |
| **11강** | [리플렉션과 커스텀 애노테이션](./11-reflection-and-annotation.md) | `Class<?>`, `getDeclaredMethods()`, `@Retention` | 리플렉션 성능/보안 주의, 스프링 DI·MVC 내부 원리 |
| **부록** | [종합 실습 & 고급 면접 Q&A](./12-practice-and-interview.md) | 동시성 선착순 재고 차감 3종 대결 | 자바 고급(동시성·I/O·네트워크·리플렉션) 면접 15선 |

---

## 🛠️ 실습 환경
- **Java 21 (LTS)** 필수! (7강 **가상 스레드 Virtual Threads**가 Java 21 정식 기능입니다!)
- 기존 프로젝트에 **`adv01` ~ `adv11`** 패키지를 만들거나 새 순수 Java 21 프로젝트(`java-adv-study`)를 만들어 `main()`으로 바로 실행하세요!
