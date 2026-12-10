# 5강. CAS(Compare-And-Swap)와 원자적 연산 (`AtomicInteger`)

> **한 줄 요약**: 숫자 1 더하자고(`count++`) 매번 무거운 화장실 자물쇠(`synchronized`, `Lock`)를 걸고 풀면 아깝습니다! **CPU 하드웨어 명령어로 락 없이 한 방에 값을 안전하게 바꾸는 CAS 기술**과 자바의 **`AtomicInteger`**를 배웁니다!

---

## 1. CAS (Compare-And-Swap) 10초 이해!

### 🏷️ 일상 비유: "가격표가 아직 100원이면 101원으로 바꿔!"
- **락(Lock) 방식 (비관적)**: *"충돌 날지 모르니까 무조건 문부터 잠그고(`synchronized`) 작업할래!"*
- **CAS 방식 (낙관적 / 락-프리)**: 문 안 잠그고 일단 값을 읽은 뒤, CPU에게 딱 한 번에 묻습니다:
  > **"현재 메모리 값이 내가 아까 본 `0`과 아직 똑같다면(Compare) `1`로 바꿔줘(Swap)! 만약 그새 딴 놈이 바꿨으면 실패(`false`) 알려줘, 내가 다시 읽어서 재시도할게!"**
- CPU 하드웨어 자체가 이 "비교+교체"를 **절대 중간에 끼어들 수 없는 단 하나의 원자적(Atomic) 연산**으로 처리해 주므로, **락을 걸지 않고도 초고속으로 완벽한 동시성**을 보장합니다!

---

## 🧪 직접 따라 치는 실습: 일반 `int` vs `synchronized` vs `AtomicInteger` (10만 번 동시 증가 대결!)

> 📁 파일 위치: `adv05/AtomicMain.java`

```java
package adv05;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicMain {

    static class Counter {
        int normalCount = 0;                          // ❌ 스레드 불안전
        int syncCount = 0;                            // ✅ 락 사용 (안전)
        AtomicInteger atomicCount = new AtomicInteger(0); // ⭐ CAS 락-프리 (안전 + 빠름!)

        void incNormal() { normalCount++; }
        synchronized void incSync() { syncCount++; }
        void incAtomic() { atomicCount.incrementAndGet(); }
    }

    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();
        int threadCount = 10;
        int loopsPerThread = 10_000; // 기대값: 100,000!

        List<Thread> threads = new ArrayList<>();
        for (int i = 0; i < threadCount; i++) {
            Thread t = new Thread(() -> {
                for (int j = 0; j < loopsPerThread; j++) {
                    counter.incNormal();
                    counter.incSync();
                    counter.incAtomic();
                }
            });
            threads.add(t);
            t.start();
        }
        for (Thread t : threads) t.join();

        System.out.println("기대값        = " + (threadCount * loopsPerThread));
        System.out.println("❌ 일반 int   = " + counter.normalCount + " (데이터 유실 발생!)");
        System.out.println("✅ sync int   = " + counter.syncCount);
        System.out.println("⭐ AtomicInt  = " + counter.atomicCount.get());
    }
}
```
```text
기대값        = 100000
❌ 일반 int   = 41832 (데이터 유실 발생!)
✅ sync int   = 100000
⭐ AtomicInt  = 100000
```

---

## 🔥 2. 심화 (Deep Dive): CAS는 만능일까? (락 vs CAS 선택 기준!)

- CAS는 충돌이 나면 성공할 때까지 `while` 루프를 돌며 CPU를 계속 쓰는 **스핀 대기(Spin-wait)** 방식입니다.
- **따라서 실무 선택 기준이 아주 명확합니다**:
  - **⭐ CAS (`AtomicInteger`, `AtomicLong`, `AtomicReference`)**: 숫자 증가/감소, 상태 플래그 전환처럼 **나노초 만에 끝나는 초단기 연산** → 락보다 훨씬 빠름!
  - **🔒 락 (`synchronized` / `ReentrantLock`)**: DB 조회, 파일 쓰기, 여러 객체를 함께 수정하는 **시간이 좀 걸리는 복잡한 비즈니스 작업** → 스레드를 재워두는 락 방식이 CPU 낭비 없이 훨씬 유리!

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. **CAS**는 락을 걸지 않고 CPU 원자 명령어로 **"예상 값과 같으면 새 값으로 교체"**를 수행한다.
2. 단순 카운터, 시퀀스 ID 발급(`AtomicLong`)에는 `synchronized` 대신 **`AtomicInteger` / `AtomicLong`**이 실무 표준이다!

### 퀴즈
1. **Q1**: 1초씩 걸리는 외부 결제 API 호출 로직을 CAS 스핀 루프로 감싸면 어떤 문제가 생길까?
2. **Q2**: `AtomicInteger`에서 현재 값을 1 증가시키고 증가된 값을 반환하는 대표 메서드는?

<details>
<summary>정답 및 해설 보기</summary>

1. 기다리는 다른 스레드들이 잠들지 않고 1초 내내 `while` 루프를 미친 듯이 돌며 **CPU 사용률을 100%까지 태워버리는(Busy Waiting)** 문제가 발생합니다! 오래 걸리는 작업은 반드시 Lock을 써야 합니다.
2. **`incrementAndGet()`**입니다. (반대로 현재 값을 먼저 반환하고 1 증가시키는 건 `getAndIncrement()`!)

</details>

---
👉 다음 강의: [6강. 동시성 컬렉션 (`ConcurrentHashMap` & 친구들)](./06-concurrent-collections.md)
