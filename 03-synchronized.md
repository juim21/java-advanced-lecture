# 3강. 동기화(`synchronized`)와 임계 영역

> **한 줄 요약**: 잔액 1,000원짜리 계좌에서 두 스레드가 동시에 800원씩 출금하면, 둘 다 통과해서 잔액이 `-600원`이 되는 대참사가 터집니다! **한 번에 딱 한 스레드만 들어갈 수 있는 '화장실 열쇠(모니터 락)'**를 걸어주는 키워드가 **`synchronized`**입니다.

---

## 1. 동시성 장애(Race Condition)와 임계 영역(Critical Section)

### 🚽 일상 비유: 공용 화장실 열쇠 (Monitor Lock)
- **임계 영역(Critical Section)**: 여러 스레드가 동시에 들어가면 데이터가 망가지는 위험 구역 (예: `잔액 확인 → 출금 차감`).
- **모니터 락(Monitor Lock)**: 자바의 **모든 객체(인스턴스)는 자기만의 보이지 않는 자물쇠(열쇠 1개)**를 기본으로 갖고 태어납니다!
- **`synchronized` 메서드/블록**에 들어가려면 **그 객체의 열쇠를 먼저 획득**해야 하고, 다른 스레드는 열쇠가 반납될 때까지 문 앞에서 **`BLOCKED` 상태로 줄 서서 기다립니다!**
- *(보너스: `synchronized`는 락 획득·반납 시 자동으로 **메모리 가시성(`volatile` 효과)**까지 함께 해결해 줍니다!)*

---

## 🧪 직접 따라 치는 실습: 동시 출금 마이너스 통장 사고 재현 → `synchronized` 해결

> 📁 파일 위치: `adv03/BankSyncMain.java`

```java
package adv03;

public class BankSyncMain {

    static class BankAccount {
        private int balance;

        public BankAccount(int initialBalance) {
            this.balance = initialBalance;
        }

        // ✅ 실험: 여기서 synchronized를 지우고 실행해 보세요! 두 번 다 출금 성공해서 -600원 참사 발생!
        public synchronized boolean withdraw(int amount) throws InterruptedException {
            String name = Thread.currentThread().getName();
            System.out.println("[" + name + "] 출금 시도: " + amount + "원 (현재 잔액: " + balance + "원)");

            if (balance < amount) {
                System.out.println("[" + name + "] ❌ 잔액 부족으로 거절! (잔액: " + balance + "원)");
                return false;
            }

            Thread.sleep(300); // 실제 DB/검증 시간 시뮬레이션
            balance -= amount;
            System.out.println("[" + name + "] ✅ 출금 완료! (남은 잔액: " + balance + "원)");
            return true;
        }

        public synchronized int getBalance() {
            return balance;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        BankAccount account = new BankAccount(1000);

        Runnable withdrawTask = () -> {
            try {
                account.withdraw(800);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        Thread t1 = new Thread(withdrawTask, "고객-1");
        Thread t2 = new Thread(withdrawTask, "고객-2");

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("[최종 잔액] = " + account.getBalance() + "원");
    }
}
```
```text
[고객-1] 출금 시도: 800원 (현재 잔액: 1000원)
[고객-1] ✅ 출금 완료! (남은 잔액: 200원)
[고객-2] 출금 시도: 800원 (현재 잔액: 200원)
[고객-2] ❌ 잔액 부족으로 거절! (잔액: 200원)
[최종 잔액] = 200원
```

---

## 🔥 2. 심화 (Deep Dive): 락 범위 최소화 & 데드락(Deadlock) 주의!

### 2-1. 메서드 전체 대신 '진짜 위험한 줄'만 `synchronized (this)`로 감싸라!
- 출금 전에 2초 걸리는 영수증 로그 출력이나 외부 API 준비 작업까지 `synchronized` 메서드 안에 통째로 넣으면, **그 2초 동안 다른 모든 스레드가 줄 서서 멈춥니다!**
- **성능 최적화**: 꼭 보호해야 할 공유 변수 접근 구역(임계 영역)만 **`synchronized (this) { ... }` 코드 블록**으로 최소한만 감싸는 것이 실무 정석입니다!

### 2-2. ☠️ 데드락(Deadlock, 교착 상태)이란?
- 스레드 A는 **열쇠 1번**을 쥐고 **열쇠 2번**을 기다리고, 스레드 B는 **열쇠 2번**을 쥐고 **열쇠 1번**을 기다리면 **둘 다 영원히 멈춰 서버가 얼어붙습니다!**
- **예방 공식**: 여러 락을 잡아야 할 때는 모든 스레드가 **항상 똑같은 순서(예: 계좌 ID가 작은 것 → 큰 것)**로 락을 획득하게 통일하세요!

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. 여러 스레드가 공유 자원을 동시에 수정할 때 생기는 위험 구역을 **임계 영역**이라 한다.
2. **`synchronized`**는 객체의 모니터 락을 이용해 한 번에 딱 하나의 스레드만 진입하도록 보장한다.
3. 동시 처리 성능을 높이려면 `synchronized` **임계 영역 범위를 꼭 필요한 최소 줄로만 좁혀야** 한다.

### 퀴즈
1. **Q1 (O/X)**: 지역 변수(메서드 안에서 선언한 `int temp = 0;`)도 여러 스레드가 공유하므로 `synchronized`로 보호해야 한다.
2. **Q2**: `synchronized`로 보호된 임계 영역 안에 `balance` 변수가 있을 때, `volatile`도 추가로 붙여야 메모리 가시성이 보장될까?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: 지역 변수는 각 스레드만의 독립된 **스택 영역**에 따로 생기므로 절대 공유되지 않습니다!
2. **아니요!** `synchronized` 락을 얻고 반납하는 시점에 JVM이 자동으로 메인 메모리와 동기화하므로 `volatile`을 따로 붙이지 않아도 가시성이 보장됩니다!

</details>

---
👉 다음 강의: [4강. `ReentrantLock`과 생산자-소비자(`BlockingQueue`)](./04-lock-and-blocking-queue.md)
