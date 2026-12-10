# 4강. `ReentrantLock`과 생산자-소비자 (`BlockingQueue`)

> **한 줄 요약**: `synchronized`는 "열쇠 나올 때까지 무한정 기다려야 하는" 한계가 있습니다! 타임아웃·취소가 가능한 고급 자물쇠 **`ReentrantLock`**과, 실무에서 생산자-소비자 문제를 단 몇 줄로 해결하는 **`BlockingQueue`**를 마스터합니다.

---

## 1. `synchronized`의 2가지 한계 → `ReentrantLock`으로 해결!

| 비교 항목 | `synchronized` | `ReentrantLock` ⭐ |
| :--- | :--- | :--- |
| **대기 시간 제한** | ❌ 열쇠 나올 때까지 **무한 대기** (`interrupt`도 안 먹힘!) | ✅ **`tryLock(1, TimeUnit.SECONDS)`** — 1초 기다려보고 안 되면 포기 가능! |
| **공정성(줄 서기)** | ❌ 운 좋은 스레드가 새치기 가능 | ✅ `new ReentrantLock(true)` — 먼저 온 순서대로 공정하게 획득! |
| **열쇠 반납** | 블록 끝나면 자동 반납 | ⚠️ **반드시 `try { ... } finally { lock.unlock(); }` 수동 반납!** |

```java
private final Lock lock = new ReentrantLock();

public boolean tryWithdraw(int amount) {
    if (!lock.tryLock()) { // 열쇠가 사용 중이면 기다리지 않고 즉시 포기!
        System.out.println("이미 처리 중인 요청입니다. 잠시 후 다시 시도해 주세요!");
        return false;
    }
    try {
        // 임계 영역 작업
        return true;
    } finally {
        lock.unlock(); // ⭐ 예외가 터져도 무조건 열쇠 반납! (안 하면 영구 잠금!)
    }
}
```

---

## 2. 생산자-소비자 문제와 구원투수: `BlockingQueue`

### 🍣 일상 비유: 회전초밥 레일 (최대 3접시)
- **생산자(요리사 스레드)**: 초밥을 만들어 레일(`Queue`)에 올림. **레일이 꽉 차면(3접시) 빈 자리 날 때까지 알아서 대기!**
- **소비자(손님 스레드)**: 레일에서 초밥을 꺼내 먹음. **레일이 비어 있으면(0접시) 새 초밥 올라올 때까지 알아서 대기!**

옛날엔 이걸 `wait()` / `notify()`로 100줄씩 어렵게 짰지만, 현대 자바에서는 **`ArrayBlockingQueue`** 하나만 쓰면 **스레드 안전 + 가득 참/비어 있음 자동 대기가 단 1줄로 끝납니다!**

---

## 🧪 직접 따라 치는 실습: `ArrayBlockingQueue`로 카페 주문 대기열 만들기

> 📁 파일 위치: `adv04/BlockingQueueMain.java`

```java
package adv04;

import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class BlockingQueueMain {

    public static void main(String[] args) throws InterruptedException {
        // ✅ 최대 2잔까지만 올려둘 수 있는 픽업대(BlockingQueue)!
        BlockingQueue<String> pickupDesk = new ArrayBlockingQueue<>(2);

        // 생산자(바리스타): 커피 4잔을 만들어 픽업대에 올림
        Thread barista = new Thread(() -> {
            try {
                for (int i = 1; i <= 4; i++) {
                    String coffee = "아메리카노 #" + i;
                    System.out.println("[바리스타] 제조 완료 -> 픽업대 올리기 시도: " + coffee);
                    pickupDesk.put(coffee); // 2잔 꽉 차 있으면 손님이 가져갈 때까지 자동 대기!
                    System.out.println("[바리스타] ✅ 픽업대 배치 완료: " + coffee + " (현재 " + pickupDesk.size() + "잔)");
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        // 소비자(손님): 0.6초마다 픽업대에서 1잔씩 수령
        Thread customer = new Thread(() -> {
            try {
                for (int i = 1; i <= 4; i++) {
                    Thread.sleep(600);
                    String coffee = pickupDesk.take(); // 비어 있으면 바리스타가 올릴 때까지 자동 대기!
                    System.out.println("  [손님] ☕ 수령 완료: " + coffee);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        barista.start();
        customer.start();
        barista.join();
        customer.join();
        System.out.println("오늘의 모든 커피 주문 처리 완료!");
    }
}
```

---

## 🔥 3. 심화 (Deep Dive): 왜 `wait()`/`notify()` 대신 `BlockingQueue`를 쓸까?

- 옛날 `Object.wait()` / `notify()`는 **생산자 대기실과 소비자 대기실이 1개로 합쳐져** 있었습니다!
  - 그래서 생산자가 소비자를 깨우려고 `notify()`를 불렀는데, 엉뚱하게 **또 다른 생산자가 깨어나서 바로 다시 잠드는 비효율(스레드 기아 현상)**이 발생했습니다!
- **`ReentrantLock`의 `Condition`**은 대기실을 **`producerCond` / `consumerCond` 두 방으로 분리**해, 생산자는 정확히 소비자만, 소비자는 정확히 생산자만 깨웁니다!
- 그리고 우리가 방금 쓴 **`ArrayBlockingQueue` 내부가 바로 `ReentrantLock` + 2개의 `Condition`으로 완벽하게 구현**되어 있기 때문에, 실무에서는 직접 구현하지 말고 `BlockingQueue`를 가져다 쓰면 됩니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. **`ReentrantLock`**은 `tryLock()`(대기 포기/타임아웃)과 공정성 옵션을 제공하며, 반드시 **`finally { lock.unlock(); }`**으로 반납한다.
2. 생산자-소비자 문제는 실무에서 **`BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`)**의 `put()`/`take()`로 깔끔하게 해결한다.

### 퀴즈
1. **Q1**: `ReentrantLock`을 사용할 때 `lock.unlock()`을 `finally` 블록 안에 넣지 않으면 어떤 치명적 사고가 발생하는가?
2. **Q2**: `BlockingQueue`가 가득 찬 상태에서 생산자가 `put()`을 호출하면 에러가 날까, 대기할까?

<details>
<summary>정답 및 해설 보기</summary>

1. 임계 영역 실행 중 예외가 발생했을 때 락이 영원히 반납되지 않아, **이후 들어오는 모든 스레드가 영구 대기(서비스 마비)** 상태에 빠집니다!
2. 에러가 나지 않고, **소비자가 요소를 꺼내 빈 공간이 생길 때까지 스레드가 자동으로 대기(`WAITING`)**합니다! *(즉시 `false`를 받고 싶으면 `offer()`를 사용합니다.)*

</details>

---
👉 다음 강의: [5강. CAS(Compare-And-Swap)와 원자적 연산(`AtomicInteger`)](./05-cas-and-atomic.md)
