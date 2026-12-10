# 1강. 프로세스와 스레드 생성 · 생명주기

> **한 줄 요약**: **프로세스**는 실행 중인 프로그램(카페 가게 1개), **스레드**는 그 안에서 실제로 코드를 실행하는 일꾼(직원 여러 명)입니다! 스레드를 만들고 제어하는 핵심 메서드(`start`, `join`, `interrupt`)를 익힙니다.

---

## 1. 프로세스(Process) vs 스레드(Thread)

### ☕ 일상 비유: 카페 가게와 직원들
- **프로세스**: 독립된 카페 건물 1채 (운영체제로부터 메모리 공간을 따로 받음 — 서로 침범 불가)
- **스레드**: 그 카페 안에서 일하는 직원 여러 명!
  - **공유하는 공간**: 주방(힙 영역)과 레시피 벽(메서드 영역)을 같이 씀 → 그래서 2~3강의 동시성 문제가 생김!
  - **따로 쓰는 공간**: 각 직원의 개인 작업대(**스택 영역**)는 스레드마다 독립적으로 가짐!

---

## 2. 스레드 생성 정석: `Runnable` + `start()` (⚠️ `run()` 직접 호출 금지!)

- `Thread`를 직접 상속(`extends Thread`)하기보다 **`Runnable` 인터페이스를 구현(또는 람다)**해 `new Thread(runnable)`에 넘기는 것이 정석입니다! (자바는 단일 상속만 가능하므로!)
- **⚠️ 절대 주의**: `thread.run()`을 직접 부르면 새 스레드가 안 생기고 그냥 `main` 스레드가 실행해 버립니다! 반드시 **`thread.start()`**를 호출해야 새 스레드 스택이 만들어집니다!

### 스레드 제어 핵심 메서드 3개
1. `Thread.sleep(1000)`: 현재 스레드를 1초 동안 재움 (`TIMED_WAITING`).
2. `t.join()`: `main` 스레드가 **작업 스레드 `t`가 끝날 때까지 기다림!** (`join()` 없으면 계산 끝나기도 전에 `main`이 먼저 종료!)
3. `t.interrupt()`: 자고(`sleep`) 있는 스레드를 **즉시 깨워서 작업 중단 신호**를 보냄!

---

## 🧪 직접 따라 치는 실습: 두 스레드로 1~100 합계 나눠 계산하고 `join()`으로 합치기

> 📁 파일 위치: `adv01/ThreadBasicMain.java`

```java
package adv01;

public class ThreadBasicMain {

    static class SumTask implements Runnable {
        private final int start;
        private final int end;
        private int result = 0;

        public SumTask(int start, int end) {
            this.start = start;
            this.end = end;
        }

        @Override
        public void run() {
            String name = Thread.currentThread().getName();
            System.out.println("[" + name + "] 계산 시작: " + start + " ~ " + end);
            int sum = 0;
            for (int i = start; i <= end; i++) {
                sum += i;
            }
            this.result = sum;
            System.out.println("[" + name + "] 계산 완료: " + result);
        }

        public int getResult() {
            return result;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        SumTask task1 = new SumTask(1, 50);
        SumTask task2 = new SumTask(51, 100);

        Thread t1 = new Thread(task1, "worker-1");
        Thread t2 = new Thread(task2, "worker-2");

        // ✅ 반드시 start() 호출! (run() 직접 호출 금지!)
        t1.start();
        t2.start();

        // ✅ 두 작업 스레드가 끝날 때까지 main 스레드 대기!
        t1.join();
        t2.join();

        int total = task1.getResult() + task2.getResult();
        System.out.println("[main] 최종 합계 = " + total); // 5050!
    }
}
```
```text
[worker-1] 계산 시작: 1 ~ 50
[worker-2] 계산 시작: 51 ~ 100
[worker-1] 계산 완료: 1275
[worker-2] 계산 완료: 3775
[main] 최종 합계 = 5050
```

---

## 🔥 3. 심화 (Deep Dive): 컨텍스트 스위칭 비용 & 스레드 6가지 상태

### 3-1. 스레드는 많으면 무조건 빠를까? (컨텍스트 스위칭!)
- CPU 코어가 8개인데 스레드를 1,000개 만들면, OS가 0.001초마다 스레드를 번갈아 교체(**Context Switching**)하느라 진짜 일보다 **작업대 정리·교체 시간**이 더 커져 오히려 느려집니다!
- **실무 공식**:
  - **CPU 집중 작업(암호화/영상 인코딩)**: CPU 코어 수 + 1 개가 최적
  - **I/O 대기 작업(DB/외부 API 호출)**: 대기 시간이 기므로 코어 수보다 훨씬 많은 스레드(또는 7강의 **가상 스레드**)가 유리!

### 3-2. 스레드 6가지 상태 (`Thread.State`)
`NEW`(생성) → `RUNNABLE`(실행 중/대기) ↔ `TIMED_WAITING`(`sleep`)/`WAITING`(`join`)/`BLOCKED`(락 대기) → `TERMINATED`(종료)

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 프로세스는 독립된 메모리, 스레드는 **힙/메서드 영역은 공유하고 스택 영역만 각자 사용**한다.
2. 스레드 실행은 반드시 `run()`이 아니라 **`start()`**를 호출한다.
3. 다른 스레드가 끝날 때까지 결과를 기다릴 때는 **`join()`**을 사용한다.

### 퀴즈
1. **Q1**: `t1.start()` 대신 `t1.run()`을 호출하면 어떤 일이 벌어지는가?
2. **Q2**: 데몬 스레드(`t.setDaemon(true)`)는 일반(사용자) 스레드가 모두 종료되면 어떻게 되는가?

<details>
<summary>정답 및 해설 보기</summary>

1. 새 스레드가 생성되지 않고, 현재 코드를 실행 중인 **`main` 스레드가 그냥 일반 메서드처럼 `run()`을 실행**합니다.
2. 데몬 스레드는 보조 역할(예: GC, 자동 저장)이므로, **모든 사용자 스레드가 끝나면 데몬 스레드 작업이 남았더라도 JVM이 즉시 종료**됩니다!

</details>

---
👉 다음 강의: [2강. `volatile`과 메모리 가시성 (JMM)](./02-volatile-and-jmm.md)
