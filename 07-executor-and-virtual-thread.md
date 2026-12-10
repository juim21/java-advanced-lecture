# 7강. 스레드 풀(`ExecutorService`), `Future` & Java 21 가상 스레드

> **한 줄 요약**: 요청이 올 때마다 `new Thread()`를 만들면 스레드 생성 비용(메모리 1MB + OS 호출) 때문에 서버가 뻗습니다! **미리 스레드를 뽑아 재사용하는 `ExecutorService`(스레드 풀)**와 **Java 21의 혁명적인 '가상 스레드(Virtual Threads)'**를 직접 체험합니다!

---

## 1. 스레드 풀(`ExecutorService`)과 `Callable` / `Future`

### 🚕 일상 비유: 택시 회사(스레드 풀)와 주문 영수증(`Future`)
- **`ExecutorService` (스레드 풀)**: 손님 올 때마다 자동차 공장에서 택시를 새로 뽑지 않고, **미리 택시 10대를 대기시켜 두고(풀)** 손님 태우고 돌아오면 다음 손님을 태움!
- **`Callable<T>`**: `Runnable`과 똑같지만 **결과값(`T`)을 `return`할 수 있고 체크 예외도 던질 수 있음!**
- **`Future<T>`**: 작업을 맡기자마자 바로 돌려받는 **'주문 영수증(교환권)'**! 나중에 `future.get()`을 부르면 완성된 결과물을 꺼내 줍니다! (아직 안 끝났으면 끝날 때까지 대기)

---

## 🧪 직접 따라 치는 실습: 스레드 풀 병렬 호출(`Future`) & Java 21 가상 스레드 체험!

> 📁 파일 위치: `adv07/ExecutorAndVirtualThreadMain.java`

```java
package adv07;

import java.util.concurrent.*;

public class ExecutorAndVirtualThreadMain {

    // 1초 걸리는 외부 API 호출 시뮬레이션
    static String callExternalApi(String apiName) throws InterruptedException {
        Thread.sleep(1000);
        return apiName + " 응답 완료 (스레드: " + Thread.currentThread() + ")";
    }

    public static void main(String[] args) throws Exception {
        // === 1. 고정 크기 스레드 풀 (ExecutorService + Future) ===
        long start = System.currentTimeMillis();
        // ✅ Java 19+: ExecutorService가 AutoCloseable 구현 -> try-with-resources로 자동 shutdown!
        try (ExecutorService es = Executors.newFixedThreadPool(2)) {
            // 두 작업을 동시에 던지고 '영수증(Future)'만 즉시 받음!
            Future<String> f1 = es.submit(() -> callExternalApi("회원 API"));
            Future<String> f2 = es.submit(() -> callExternalApi("할인 API"));

            // 결과 수령: 각 1초짜리 작업 2개가 병렬로 돌아서 총 2초가 아니라 '1초' 만에 끝남!
            System.out.println(f1.get());
            System.out.println(f2.get());
        }
        System.out.println("병렬 실행 총 소요 시간: " + (System.currentTimeMillis() - start) + "ms\n");

        // === 2. ⭐ Java 21 혁명: 가상 스레드(Virtual Threads) 1,000개 동시 실행! ===
        long vStart = System.currentTimeMillis();
        try (ExecutorService vEs = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 1_000; i++) {
                vEs.submit(() -> {
                    Thread.sleep(500); // I/O 대기 0.5초 시뮬레이션!
                    return "OK";
                });
            }
        } // 1,000개가 전부 끝날 때까지 자동 대기!
        System.out.println("가상 스레드 1,000개 동시 0.5초 대기 -> 총 소요 시간: "
                + (System.currentTimeMillis() - vStart) + "ms!");
    }
}
```
```text
회원 API 응답 완료 (스레드: Thread[pool-1-thread-1,5,main])
할인 API 응답 완료 (스레드: Thread[pool-1-thread-2,5,main])
병렬 실행 총 소요 시간: 1012ms

가상 스레드 1,000개 동시 0.5초 대기 -> 총 소요 시간: 530ms!
```
> 🤯 **충격적인 결과**: 일반 OS 스레드 1,000개를 만들면 메모리가 1GB 가까이 들지만, **Java 21 가상 스레드 1,000개는 단 몇 MB 메모리로 0.5초 만에 1,000개 I/O 대기를 한 번에 끝내버립니다!**

---

## 🔥 2. 심화 (Deep Dive): Java 21 가상 스레드 원리 & 실무 `ThreadPoolExecutor` 주의점

### 2-1. 가상 스레드(Virtual Thread)는 어떻게 수만 개를 띄워도 가벼울까?
- **기존 플랫폼 스레드**: 자바 스레드 1개 = OS 커널 스레드 1개 (1:1 매핑, 무거움). DB 응답 기다리는 동안 OS 스레드가 멍하니 놀음!
- **Java 21 가상 스레드**: JVM이 직접 관리하는 초경량 스레드(메모리 수 KB!). 가상 스레드가 `sleep`이나 DB/네트워크 I/O 대기를 만나면 **OS 캐리어 스레드에서 잠시 내려와서(Unmount) 다른 가상 스레드에게 CPU를 양보**합니다!
- **스프링 부트 3.2+ 적용법**: `application.yml`에 **`spring.threads.virtual.enabled: true`** 딱 한 줄!
- *(주의: Java 21~23에서는 가상 스레드 안에서 오래 걸리는 `synchronized` 블록을 잡으면 캐리어 스레드에 고정되는 Pinning 이슈가 있어 `ReentrantLock` 사용이 권장됩니다. Java 24에서 Pinning도 해결!)*

### 2-2. 실무 스레드 풀 생성 주의 (`Executors.newFixedThreadPool`의 함정!)
- `Executors.newFixedThreadPool(10)`의 내부 작업 대기열(`LinkedBlockingQueue`) 크기가 **무한대(`Integer.MAX_VALUE`)**입니다!
- 트래픽이 폭발하면 대기열에 작업이 수백만 개 쌓이다가 **`OutOfMemoryError`**로 서버가 죽을 수 있습니다!
- 그래서 실무 운영 서버에서는 대기열 크기를 명시적으로 제한한 **`new ThreadPoolExecutor(core, max, keepAlive, unit, new ArrayBlockingQueue<>(100))`** (또는 스프링의 `ThreadPoolTaskExecutor`)를 사용합니다.

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. 실무에서는 `new Thread()` 대신 스레드를 재사용하는 **`ExecutorService`(스레드 풀)**를 사용한다.
2. 결과값이 필요한 비동기 작업은 **`Callable` + `Future`**(또는 비동기 체이닝 **`CompletableFuture`**)를 쓴다.
3. **Java 21 가상 스레드**는 I/O 대기 작업에서 초경량으로 수만 개의 동시 요청을 처리할 수 있다.

### 퀴즈
1. **Q1**: `Future<String> f1 = es.submit(...); f1.get(); Future<String> f2 = es.submit(...); f2.get();`처럼 작성하면 1초짜리 작업 2개가 총 몇 초 걸릴까?
2. **Q2**: `Runnable`과 `Callable`의 가장 큰 차이점 2가지는?

<details>
<summary>정답 및 해설 보기</summary>

1. **2초!** `f1.get()`을 바로 호출해서 첫 번째 작업이 끝날 때까지 기다린 뒤에야 `f2`를 제출했기 때문에 직렬 실행이 됩니다! **먼저 `submit()`을 다 던져두고, 나중에 `get()`을 모아서 호출**해야 병렬 실행(1초)이 됩니다!
2. `Callable`은 ① **반환값(`T`)**을 돌려줄 수 있고, ② **체크 예외(`throws Exception`)**를 메서드 밖으로 던질 수 있습니다.

</details>

---
👉 다음 강의: [8강. 문자 인코딩과 자바 I/O 스트림 최적화](./08-encoding-and-io.md)
