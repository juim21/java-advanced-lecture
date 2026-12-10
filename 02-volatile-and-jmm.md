# 2강. `volatile`과 메모리 가시성 (자바 메모리 모델)

> **한 줄 요약**: 멀티스레드에서 한 스레드가 바꾼 변수 값을 다른 스레드가 **영원히 못 보고 무한 루프에 빠지는 현상**을 **메모리 가시성 문제**라고 합니다! **`volatile`** 한 단어로 CPU 캐시 대신 메인 메모리(RAM)에서 직접 최신 값을 읽고 쓰게 해결합니다.

---

## 1. 메모리 가시성(Memory Visibility) 문제가 왜 터질까?

### 🏫 일상 비유: 개인 메모장(CPU 캐시) vs 공용 칠판(메인 메모리 RAM)
컴퓨터 CPU 코어는 메인 메모리(RAM)까지 매번 다녀오면 느리기 때문에, 각 코어 옆에 초고속 **개인 메모장(CPU 캐시 메모리)**을 두고 변수 값을 복사해 둡니다!

```mermaid
flowchart TB
    subgraph C1["CPU 코어 1 (main 스레드)"]
        L1["개인 메모장(캐시)<br/>runFlag = false (수정함!)"]
    end
    subgraph C2["CPU 코어 2 (work 스레드)"]
        L2["개인 메모장(캐시)<br/>runFlag = true (옛날 값만 계속 봄! 💥)"]
    end
    RAM["공용 칠판 (메인 메모리 RAM)<br/>runFlag"]
    L1 -.->|"언제 반영될지 모름"| RAM
    L2 -.->|"계속 자기 캐시만 읽음"| RAM
```

- `main` 스레드가 `runFlag = false`로 바꿨는데 **자기 메모장(캐시)에만 적고** 칠판(RAM)에 바로 안 옮겼거나,
- `work` 스레드가 **자기 메모장(캐시)에 적어둔 옛날 값 `true`만 계속 보면서** `while (runFlag)` 루프를 영원히 빠져나오지 못합니다!

### ✅ 해결책: `volatile` 키워드!
```java
volatile boolean runFlag = true;
```
- **`volatile`**을 붙이면: *"캐시 메모장 쓰지 말고, **쓸 때도 읽을 때도 무조건 공용 칠판(메인 메모리 RAM)에 직접 접근해!**"*라고 CPU에게 강제합니다!

---

## 🧪 직접 따라 치는 실습: `volatile` 없을 때 무한 대기 vs 있을 때 즉시 종료

> 📁 파일 위치: `adv02/VolatileMain.java`
> 먼저 `volatile`을 **붙인 상태**로 실행해 1초 뒤 깔끔하게 끝나는 걸 본 뒤, `volatile` 단어를 **잠깐 지우고** 다시 실행해 보세요! (무한 루프에 빠지면 IntelliJ 빨간 네모 정지 버튼(■)으로 끄세요!)

```java
package adv02;

public class VolatileMain {

    static class StoppableTask implements Runnable {
        // ✅ 실험: 여기서 volatile을 지우고 실행하면 work 스레드가 영원히 안 끝날 수 있음!
        volatile boolean runFlag = true;

        @Override
        public void run() {
            System.out.println("[work] 작업 시작!");
            while (runFlag) {
                // runFlag가 false로 바뀔 때까지 바쁘게 대기
            }
            System.out.println("[work] runFlag=false 감지 -> 작업 정상 종료!");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        StoppableTask task = new StoppableTask();
        Thread worker = new Thread(task, "work");
        worker.start();

        Thread.sleep(1000); // 1초 대기
        System.out.println("[main] runFlag를 false로 변경합니다!");
        task.runFlag = false;
        System.out.println("[main] 종료 명령 완료!");
    }
}
```
```text
[work] 작업 시작!
[main] runFlag를 false로 변경합니다!
[main] 종료 명령 완료!
[work] runFlag=false 감지 -> 작업 정상 종료!
```

---

## 🔥 3. 심화 (Deep Dive): JMM `happens-before`와 `volatile`이 못 지키는 것!

### 3-1. `volatile`의 숨은 힘: 자바 메모리 모델(JMM) `happens-before`
- 스레드 A가 `volatile` 변수에 **쓰기(Write) 직전에 수정한 다른 일반 변수들의 값**도, 스레드 B가 그 `volatile` 변수를 **읽는(Read) 순간 함께 최신 값으로 보이게** 보장해 줍니다! (컴파일러/CPU의 명령어 순서 재배치도 금지!)

### 3-2. ⚠️ 치명적 주의: `volatile`은 `count++` 동시성(원자성)은 못 지킨다!
- `count++`는 한 줄 같지만 실제로는 **① 읽기(`count`) → ② 더하기(`+1`) → ③ 쓰기(`count =`)** 3단계입니다!
- 두 스레드가 동시에 칠판에서 `0`을 읽고 각자 `1`로 덮어쓰면, 2번 더했는데 결과가 `1`이 됩니다!
- **공식**:
  - **단순 1개 스레드 쓰기 + 다른 스레드 읽기(종료 플래그 등)** → **`volatile`**로 충분!
  - **여러 스레드가 동시에 읽고 수정(`count++`, 계좌 출금)** → **3강 `synchronized` / 5강 `AtomicInteger`** 필수!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 멀티코어 환경에서는 CPU 캐시 때문에 한 스레드의 변경이 다른 스레드에 안 보이는 **메모리 가시성 문제**가 발생한다.
2. **`volatile`**은 캐시를 건너뛰고 항상 **메인 메모리(RAM)**에서 최신 값을 읽고 쓰게 보장한다.
3. `volatile`은 가시성만 보장할 뿐 **`count++` 같은 복합 연산의 원자성은 보장하지 못한다.**

### 퀴즈
1. **Q1 (O/X)**: `volatile int count = 0;`에 10개 스레드가 동시에 `count++`를 1,000번씩 실행하면 무조건 `10000`이 된다.
2. **Q2**: `volatile`을 모든 변수에 다 붙이면 좋지 않을까? 왜 꼭 필요한 공유 변수에만 붙일까?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: `count++`는 읽기→더하기→쓰기의 3단계 복합 연산이므로 `volatile`만으로는 동시성 유실이 발생합니다!
2. CPU 고속 캐시를 포기하고 매번 상대적으로 느린 **메인 메모리(RAM)에 직접 접근**해야 하므로 성능이 떨어지기 때문입니다.

</details>

---
👉 다음 강의: [3강. 동기화(`synchronized`)와 임계 영역](./03-synchronized.md)
