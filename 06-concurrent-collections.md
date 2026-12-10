# 6강. 동시성 컬렉션 (`ConcurrentHashMap`)

> **한 줄 요약**: 평범한 `ArrayList`, `HashMap`, `HashSet`은 멀티스레드에서 동시에 `add()`/`put()`하면 데이터가 증발하거나 에러가 터집니다! **분할 락과 CAS로 안전성과 속도 두 마리 토끼를 잡은 동시성 컬렉션**을 익힙니다.

---

## 1. 일반 컬렉션 vs `synchronized` 래퍼 vs 동시성 컬렉션

### 🏪 일상 비유: 대형 마트 계산대
- **일반 `HashMap`**: 계산대 규칙 없음 → 손님 2명이 동시에 같은 칸에 물건을 넣다가 **데이터 증발 & 배열 깨짐! 💥**
- **`Collections.synchronizedMap`**: 마트 **입구 문 자체를 잠가서** 한 번에 손님 1명만 입장! 안전하지만 100명 몰리면 극심한 병목! 🐢
- **`ConcurrentHashMap` ⭐**: 계산대(버킷)마다 **따로따로 작은 자물쇠 + CAS**를 걸어, **서로 다른 키를 다루는 손님 100명이 동시에 쌩쌩 통과!** ⚡

---

## 🧪 직접 따라 치는 실습: `HashMap` 동시성 파괴 재현 vs `ConcurrentHashMap` 완벽 방어

> 📁 파일 위치: `adv06/ConcurrentMapMain.java`

```java
package adv06;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentMapMain {

    public static void main(String[] args) throws InterruptedException {
        Map<Integer, String> unsafeMap = new HashMap<>();
        Map<Integer, String> safeMap = new ConcurrentHashMap<>();

        int threadCount = 10;
        int itemsPerThread = 2_000; // 기대 크기: 20,000!

        List<Thread> threads = new ArrayList<>();
        for (int t = 0; t < threadCount; t++) {
            final int threadId = t;
            Thread worker = new Thread(() -> {
                for (int i = 0; i < itemsPerThread; i++) {
                    int key = threadId * itemsPerThread + i;
                    unsafeMap.put(key, "val-" + key);
                    safeMap.put(key, "val-" + key);
                }
            });
            threads.add(worker);
            worker.start();
        }
        for (Thread w : threads) w.join();

        System.out.println("기대 크기             = " + (threadCount * itemsPerThread));
        System.out.println("❌ HashMap 크기       = " + unsafeMap.size() + " (유실되거나 꼬임!)");
        System.out.println("⭐ ConcurrentHashMap  = " + safeMap.size());
    }
}
```
```text
기대 크기             = 20000
❌ HashMap 크기       = 17942 (유실되거나 꼬임!)
⭐ ConcurrentHashMap  = 20000
```

---

## 🔥 2. 심화 (Deep Dive): 실무 동시성 컬렉션 선택 치트시트 & 주의점!

| 일반 컬렉션 | 멀티스레드 대안 ⭐ | 특징 |
| :--- | :--- | :--- |
| `HashMap` | **`ConcurrentHashMap`** | 버킷별 CAS + 세밀한 락 (읽기는 락 없음!) — **실무 1순위!** |
| `HashSet` | **`ConcurrentHashMap.newKeySet()`** | `ConcurrentHashMap` 기반의 스레드 안전 `Set` |
| `ArrayList` | **`CopyOnWriteArrayList`** | **읽기가 99%이고 쓰기가 극히 드물 때** (쓸 때마다 배열 전체 복사 → 읽기는 락 없이 초고속!) |
| `ArrayDeque` | **`ConcurrentLinkedQueue`** / **`BlockingQueue`** | 스레드 안전 대기열 (4강 참고!) |

> ⚠️ **`ConcurrentHashMap` 쓸 때도 조심할 복합 연산!**
> `if (!map.containsKey(k)) map.put(k, v);`처럼 **2줄로 나누면 그 틈에 다른 스레드가 끼어들 수 있습니다!**
> 반드시 원자적 메서드인 **`map.putIfAbsent(k, v)`** 또는 **`map.compute(k, (key, oldVal) -> ...)`** 한 줄로 처리하세요!

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. 멀티스레드 환경에서 공유 `Map`은 무조건 **`ConcurrentHashMap`**을 사용한다.
2. `ConcurrentHashMap`은 전체 락이 아니라 **버킷 단위 분할 락 + CAS**로 높은 동시 처리량을 보장한다.
3. 조회 후 수정 같은 2단계 연산은 **`compute()` / `putIfAbsent()`** 같은 원자적 메서드를 쓴다.

### 퀴즈
1. **Q1**: `CopyOnWriteArrayList`는 **읽기가 많을 때** 유리할까, **쓰기(`add`)가 초당 10만 번씩 일어날 때** 유리할까?
2. **Q2**: `ConcurrentHashMap`에 `null` Key나 `null` Value를 `put`할 수 있을까?

<details>
<summary>정답 및 해설 보기</summary>

1. **읽기가 압도적으로 많고 쓰기가 드물 때** 유리합니다! 쓸 때마다 내부 배열 전체를 새로 복사하기 때문에 쓰기가 잦으면 성능이 크게 떨어집니다.
2. **불가능합니다 (`NullPointerException` 발생)!** 멀티스레드에서 `get(key)`가 `null`을 반환했을 때 "키가 없는 건지, 값이 원래 `null`인 건지" 모호해지는 동시성 버그를 막기 위해 의도적으로 `null`을 금지합니다.

</details>

---
👉 다음 강의: [7강. 스레드 풀(`ExecutorService`), `Future` & Java 21 가상 스레드](./07-executor-and-virtual-thread.md)
