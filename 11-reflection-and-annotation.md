# 11강. 리플렉션(Reflection)과 커스텀 애노테이션

> **한 줄 요약**: 스프링은 도대체 어떻게 내가 `@GetMapping("/menu")`이나 `@Autowired`만 붙여놨는데 알아서 그 메서드를 찾아 실행해 줄까요? **실행 중(Runtime)에 클래스 내부의 메서드·필드·애노테이션을 X-레이처럼 들여다보고 동적으로 호출하는 기술 — 리플렉션(Reflection)**의 비밀을 직접 코드로 풀어봅니다!

---

## 1. 리플렉션(Reflection) & 커스텀 애노테이션 10초 이해

- **리플렉션**: 보통은 `controller.menu()`처럼 컴파일할 때 메서드 이름을 직접 적어 호출하지만, **리플렉션은 클래스 정보(`Class<?>`)를 통해 실행 중에 "이 클래스에 무슨 메서드가 있고, 어떤 애노테이션이 붙어 있지?"를 뒤져서 동적으로 `method.invoke(obj)`로 실행**할 수 있습니다!
- **커스텀 애노테이션 필수 설정 2가지**:
  1. `@Retention(RetentionPolicy.RUNTIME)`: **실행 시점(Runtime)까지 애노테이션 정보를 살려둬라!** *(이걸 안 붙이면 실행 시점에 사라져서 리플렉션이 못 읽음!)*
  2. `@Target(ElementType.METHOD)`: 이 애노테이션은 메서드 위에만 붙일 수 있다!

---

## 🧪 직접 따라 치는 실습: 나만의 초미니 `@MyGetMapping` 스프링 라우터 만들기!

> 📁 파일 위치: `adv11/MiniSpringReflectionMain.java`
> `if/else` 없이 **커스텀 `@MyGetMapping` 애노테이션 + 리플렉션**만으로 요청 URL에 맞는 메서드를 자동으로 찾아 실행해 봅시다!

```java
package adv11;

import java.lang.annotation.*;
import java.lang.reflect.Method;

public class MiniSpringReflectionMain {

    // 1. 나만의 @MyGetMapping 애노테이션 정의!
    @Retention(RetentionPolicy.RUNTIME) // ⭐ 실행 시점에도 리플렉션으로 읽을 수 있게 유지!
    @Target(ElementType.METHOD)         // 메서드 위에만 붙일 수 있음!
    @interface MyGetMapping {
        String value();
    }

    // 2. 평범한 컨트롤러 클래스에 애노테이션 부착!
    static class CafeController {
        @MyGetMapping("/menu")
        public String showMenu() {
            return "☕ 아메리카노 4,500원 / 카페라떼 5,000원";
        }

        @MyGetMapping("/order")
        public String orderCoffee() {
            return "✅ 주문이 정상 접수되었습니다!";
        }
    }

    // 3. 미니 스프링 DispatcherServlet: 리플렉션으로 애노테이션을 스캔해 자동 실행!
    static void dispatch(Object controller, String requestPath) throws Exception {
        Class<?> clazz = controller.getClass(); // 클래스 설계도(메타데이터) 획득!

        for (Method method : clazz.getDeclaredMethods()) {
            // @MyGetMapping 애노테이션이 붙어 있는지 검사!
            if (method.isAnnotationPresent(MyGetMapping.class)) {
                MyGetMapping mapping = method.getAnnotation(MyGetMapping.class);
                if (mapping.value().equals(requestPath)) {
                    // ⭐ 리플렉션으로 해당 메서드를 동적 호출!
                    Object result = method.invoke(controller);
                    System.out.println("요청 [" + requestPath + "] -> " + method.getName() + "() 실행 결과: " + result);
                    return;
                }
            }
        }
        System.out.println("요청 [" + requestPath + "] -> 404 Not Found!");
    }

    public static void main(String[] args) throws Exception {
        CafeController controller = new CafeController();

        dispatch(controller, "/menu");
        dispatch(controller, "/order");
        dispatch(controller, "/unknown");
    }
}
```
```text
요청 [/menu] -> showMenu() 실행 결과: ☕ 아메리카노 4,500원 / 카페라떼 5,000원
요청 [/order] -> orderCoffee() 실행 결과: ✅ 주문이 정상 접수되었습니다!
요청 [/unknown] -> 404 Not Found!
```
> 🤯 **아하 모먼트!**: 이제 스프링의 `@GetMapping`, `@Autowired`, `@PostConstruct`, JPA의 `@Entity`, JUnit의 `@Test`가 전부 **"런타임에 애노테이션을 리플렉션으로 스캔해서 실행하는 똑같은 원리"**라는 게 100% 보이시죠!!

---

## 🔥 2. 심화 (Deep Dive): 리플렉션의 위험성과 실무 주의점

리플렉션은 프레임워크·라이브러리를 만들 때는 최고의 마법이지만, **일반 비즈니스 로직에서는 함부로 쓰면 안 됩니다!**
1. **컴파일 타임 타입 체크 무력화**: 메서드 이름을 문자열로 호출(`getMethod("showMenu")`)하므로, 메서드 이름을 바꾸면 컴파일 에러가 안 나고 **실행 중에 `NoSuchMethodException` 장애가 터집니다!**
2. **캡슐화 파괴**: `field.setAccessible(true)`를 쓰면 `private` 필드까지 강제로 뚫고 수정할 수 있어 객체 지향 원칙이 깨집니다.
3. **성능 오버헤드**: 일반 메서드 호출보다 느립니다. (그래서 스프링도 서버가 켜질 때 딱 1번만 리플렉션으로 스캔해 캐싱해 두고, 실제 요청 처리 때는 빠르게 실행합니다!)

---

## ✅ 3. 핵심 요약 & 퀴즈

### 핵심 요약
1. **리플렉션**은 런타임에 클래스의 메서드·필드·애노테이션 정보를 조회하고 동적으로 실행하는 기술이다.
2. 커스텀 애노테이션을 리플렉션으로 읽으려면 반드시 **`@Retention(RetentionPolicy.RUNTIME)`**을 붙여야 한다.
3. 리플렉션은 스프링·JPA·JUnit 같은 **프레임워크·공통 인프라**에서만 제한적으로 사용하고, 일반 비즈니스 코드는 정적 타입 호출을 유지한다!

### 퀴즈
1. **Q1**: 커스텀 애노테이션에 `@Retention(RetentionPolicy.RUNTIME)`을 깜빡 안 붙이면 리플렉션(`isAnnotationPresent`)으로 조회했을 때 어떤 결과가 나올까?
2. **Q2**: JPA `@Entity`나 Jackson JSON 변환기가 `private` 필드에 값을 채워 넣을 수 있는 원리는?

<details>
<summary>정답 및 해설 보기</summary>

1. **`false`가 나옵니다!** `@Retention` 기본값은 `CLASS`라서 컴파일된 파일에는 남지만 JVM 런타임에는 로딩되지 않아 리플렉션이 볼 수 없습니다!
2. 리플렉션의 **`Field.setAccessible(true)`** 기능을 사용해 런타임에 `private` 접근 제어를 우회해 값을 주입하기 때문입니다.

</details>

---
👉 마지막 부록: [부록. 동시성 종합 실습 & 자바 고급 면접 Q&A 15선](./12-practice-and-interview.md)
