# 부록. 동시성 종합 실습 & 자바 고급 면접 Q&A 15선

> **대단합니다!! 🎉** 이제 **자바 기본(OOP) → 자바 중급(API·예외·제네릭·컬렉션·스트림) → 자바 고급(멀티스레드·동시성·I/O·네트워크·미니 WAS·리플렉션)**까지 **자바 전체 로드맵을 완주**하셨습니다!

---

## 1. 🛠️ 종합 실습: 선착순 한정판 텀블러 10개에 100명이 동시 클릭! (`ReentrantLock` vs `AtomicInteger`)

실무 백엔드에서 가장 유명한 **"선착순 재고 차감 동시성 문제"**를 스레드 풀(`ExecutorService`)로 100명이 동시에 클릭하는 상황을 재현해 확인해 보세요!

```java
package adv12;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

public class LimitedStockMain {

    static class StockService {
        private final AtomicInteger stock = new AtomicInteger(10); // 한정판 재고 10개!

        public boolean buy() {
            // ✅ CAS 루프: 재고가 1 이상일 때만 원자적으로 1 차감! (음수 재고 0%!)
            while (true) {
                int current = stock.get();
                if (current <= 0) {
                    return false; // 품절!
                }
                if (stock.compareAndSet(current, current - 1)) {
                    return true;  // 구매 성공!
                }
            }
        }

        public int getRemaining() {
            return stock.get();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        StockService stockService = new StockService();
        int users = 100;
        AtomicInteger successCount = new AtomicInteger(0);
        CountDownLatch latch = new CountDownLatch(users); // 100명 전부 끝날 때까지 대기!

        try (ExecutorService es = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < users; i++) {
                es.submit(() -> {
                    try {
                        if (stockService.buy()) {
                            successCount.incrementAndGet();
                        }
                    } finally {
                        latch.countDown();
                    }
                });
            }
            latch.await();
        }

        System.out.println("동시 요청자 수 = " + users + "명");
        System.out.println("구매 성공자 수 = " + successCount.get() + "명 (정확히 10명!)");
        System.out.println("남은 재고      = " + stockService.getRemaining() + "개 (음수 없음!)");
    }
}
```
```text
동시 요청자 수 = 100명
구매 성공자 수 = 10명 (정확히 10명!)
남은 재고      = 0개 (음수 없음!)
```

---

## 2. 자바 고급 기술 면접 핵심 Q&A 15선

### Q1. 프로세스와 스레드의 메모리 공유 차이는?
> **모범 답안**: 프로세스는 OS로부터 독립된 메모리 공간을 할당받지만, 같은 프로세스 안의 스레드들은 **힙(Heap)과 메서드 영역을 공유**하고 **스택(Stack) 영역만 각자 독립적으로** 사용합니다.

### Q2. `thread.start()`와 `thread.run()`의 차이는?
> **모범 답안**: `start()`는 OS/JVM에 새 스레드와 독립 스택 생성을 요청한 뒤 그 새 스레드에서 `run()`을 실행하지만, `run()`을 직접 호출하면 새 스레드가 생성되지 않고 현재 호출한 스레드에서 일반 메서드처럼 실행됩니다.

### Q3. `volatile` 키워드는 무엇을 해결하고, 무엇을 해결하지 못하나요?
> **모범 답안**: CPU 코어별 캐시 때문에 생기는 **메모리 가시성 문제**와 명령어 재배치를 해결해 항상 메인 메모리에서 최신 값을 읽고 쓰게 합니다. 하지만 `count++` 같은 읽기-수정-쓰기 **복합 연산의 원자성**은 보장하지 못합니다.

### Q4. `synchronized`와 `ReentrantLock`의 차이점은?
> **모범 답안**: `synchronized`는 블록 종료 시 락을 자동 해제해 간편하지만 무한 대기·인터럽트 불가·공정성 설정 불가라는 한계가 있습니다. `ReentrantLock`은 `tryLock()`(타임아웃/즉시 포기), 인터럽트 응답, 공정성 설정, 다중 `Condition` 대기실 분리를 지원하며 반드시 `finally`에서 `unlock()`해야 합니다.

### Q5. 데드락(Deadlock)이 발생하는 이유와 가장 실용적인 예방 방법은?
> **모범 답안**: 두 개 이상의 스레드가 서로 상대방이 쥔 락을 기다리며 영원히 대기하는 상태입니다. 여러 락을 잡아야 할 때 **모든 스레드가 항상 동일한 순서(예: 리소스 ID 오름차순)**로 락을 획득하도록 강제하거나 `tryLock(timeout)`을 사용하면 예방할 수 있습니다.

### Q6. CAS(Compare-And-Swap)와 `AtomicInteger`의 동작 원리는?
> **모범 답안**: 락을 걸지 않고 CPU 하드웨어의 원자적 명령어를 사용해 **"현재 메모리 값이 예상 값과 일치할 때만 새 값으로 교체"**하고, 실패 시 성공할 때까지 재시도합니다. 단순 카운터·상태 전환 같은 초단기 연산에서 Lock보다 훨씬 빠릅니다.

### Q7. `HashMap`, `Collections.synchronizedMap`, `ConcurrentHashMap`의 차이는?
> **모범 답안**: `HashMap`은 스레드 불안전해 멀티스레드에서 데이터가 유실/파괴됩니다. `synchronizedMap`은 전체 Map에 단일 락을 걸어 동시성 병목이 큽니다. **`ConcurrentHashMap`**은 읽기에는 락을 걸지 않고 쓰기 시 **버킷 단위 분할 락 + CAS**를 사용해 안전성과 높은 동시 처리량을 모두 잡습니다.

### Q8. `CopyOnWriteArrayList`는 언제 사용해야 하나요?
> **모범 답안**: 쓰기(`add`/`remove`)가 발생할 때마다 내부 배열 전체를 새로 복사하므로 쓰기가 잦으면 매우 느리지만, 읽기는 락 없이 초고속으로 안전하게 동작합니다. 따라서 **구독자 목록, 설정 화이트리스트처럼 읽기가 99%이고 수정이 극히 드문 경우**에 최적입니다.

### Q9. 실무에서 `Executors.newFixedThreadPool()`을 그대로 쓸 때 주의해야 할 점은?
> **모범 답안**: 내부 작업 대기열(`LinkedBlockingQueue`)의 최대 크기가 무한대(`Integer.MAX_VALUE`)여서, 갑작스러운 트래픽 폭주 시 대기열에 작업이 무한정 쌓여 `OutOfMemoryError`로 서버가 죽을 수 있습니다. 운영에서는 큐 크기를 제한한 `ThreadPoolExecutor`를 직접 구성하는 것이 안전합니다.

### Q10. Java 21 가상 스레드(Virtual Thread)는 기존 스레드와 무엇이 다른가요?
> **모범 답안**: 기존 플랫폼 스레드는 OS 스레드와 1:1 매핑되어 무겁지만, 가상 스레드는 JVM이 관리하는 초경량 스레드(M:N 매핑)입니다. DB나 네트워크 같은 블로킹 I/O 대기를 만나면 OS 캐리어 스레드에서 자동으로 언마운트(Unmount)되어 다른 가상 스레드에 CPU를 양보하므로, 메모리 부담 없이 수만 개의 동시 I/O 요청을 처리할 수 있습니다.

### Q11. `BufferedInputStream`이 일반 `FileInputStream`보다 100배 빠른 이유는?
> **모범 답안**: 1바이트씩 읽으면 매 바이트마다 OS 시스템 콜과 디스크 I/O가 발생하지만, 버퍼 스트림은 한 번의 시스템 콜로 8KB(기본값)씩 메모리에 한꺼번에 퍼 올려두고 메모리에서 읽어 시스템 콜 호출 횟수를 수천 분의 1로 줄이기 때문입니다.

### Q12. 대용량 파일(수 GB)을 읽을 때 `Files.readAllLines()` 대신 무엇을 써야 하나요?
> **모범 답안**: `readAllLines()`는 파일 전체를 힙 메모리에 올려 `OutOfMemoryError`를 유발하므로, 한 줄씩 지연 스트리밍하는 **`Files.lines(path)`** (`try-with-resources`로 닫기!) 또는 **`BufferedReader.readLine()`**을 사용해야 합니다.

### Q13. 실무 네트워크 통신에서 Connect Timeout과 Read Timeout이 필수인 이유는?
> **모범 답안**: 외부 서버 장애나 네트워크 단절 시 타임아웃이 없으면 스레드가 영원히 대기 상태에 묶여 스레드 풀이 고갈되고, 결과적으로 외부 장애가 우리 서비스 전체 마비로 번지는 **장애 전파(Cascading Failure)**가 발생하기 때문입니다.

### Q14. 리플렉션(Reflection)은 스프링에서 어떻게 활용되며, 일반 비즈니스 코드에서 피해야 하는 이유는?
> **모범 답안**: 스프링은 `@Component`, `@Autowired`, `@GetMapping` 등을 런타임에 스캔해 빈을 생성하고 의존성을 주입·라우팅하는 데 리플렉션을 활용합니다. 하지만 컴파일 타임 타입 안전성이 깨지고 `private` 캡슐화를 우회하며 성능 오버헤드가 있으므로, 일반 비즈니스 로직에서는 사용하지 않습니다.

### Q15. 커스텀 애노테이션을 런타임 리플렉션으로 읽으려면 반드시 붙여야 하는 메타 애노테이션은?
> **모범 답안**: **`@Retention(RetentionPolicy.RUNTIME)`**입니다. 기본값은 `CLASS`라서 붙이지 않으면 JVM 실행 시점에 애노테이션 정보가 유지되지 않습니다.

---

## 🎓 자바 3단계 완주! 이제 스프링 트랙으로 쭉 이어가세요!
- 🌱 **[스프링 기본편 (핵심 원리)](https://juim21.github.io/spring-core-lecture/)**
- 🚀 **[스프링 실전 중급편 (MVC · JPA · 트랜잭션)](https://juim21.github.io/spring-intermediate-lecture/)**
- 🏠 **[DevStudy 메인 학습 포털](https://juim21.github.io/)**
