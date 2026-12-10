# 8강. 문자 인코딩과 자바 I/O 스트림 최적화

> **한 줄 요약**: 한글이 `???`로 깨지는 이유(**UTF-8 vs EUC-KR**)와, 파일을 1바이트씩 읽을 때보다 **버퍼(`BufferedStream`)로 한 번에 퍼 올릴 때 100배 빨라지는 원리**, 그리고 실무에서 가장 편한 **`Files` 유틸리티**를 익힙니다!

---

## 1. 문자 인코딩: 무조건 **UTF-8** 하나로 통일하라!

컴퓨터는 글자를 모르고 오직 **숫자(바이트: `0`과 `1`)**만 압니다. 글자를 숫자로 바꾸는 사전이 **문자 집합(Charset)**입니다!
- **ASCII**: 영어/숫자만 1바이트(128개) 표현.
- **EUC-KR / MS949**: 옛날 윈도우 한국어 전용(한글 2바이트) — 외국어·이모지 못 씀!
- **UTF-8 ⭐ (전 세계 현대 표준)**: 영어 1바이트, **한글 3바이트**, 이모지 4바이트! Java 18+부터는 기본 문자셋이 아예 UTF-8로 고정되었습니다!
- **글자가 깨지는 이유**: UTF-8(3바이트)로 저장한 한글을 EUC-KR(2바이트) 사전으로 읽으려니까 바이트가 어긋나서 `뷁???`처럼 깨지는 것!

---

## 2. 왜 1바이트씩 읽으면 느리고, 버퍼(`Buffered`)는 100배 빠를까?

### 🪣 일상 비유: 우물에서 물 퍼 오기
- **1바이트씩 읽기 (`FileInputStream.read()`)**: **티스푼**으로 우물(디스크)에 100만 번 왕복해서 물 1L 퍼 오기! (디스크/OS 시스템 콜을 100만 번 호출 → 극도로 느림!)
- **버퍼 읽기 (`BufferedInputStream` — 기본 8KB)**: **큰 양동이(8,192바이트)**로 딱 125번만 왕복해서 물 1L 퍼 오기! (**약 100배 이상 빠름!**)

---

## 🧪 직접 따라 치는 실습: 버퍼 유무 속도 비교 & 모던 `Files` API (1줄 파일 읽기/쓰기)

> 📁 파일 위치: `adv08/IoPerfMain.java`

```java
package adv08;

import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class IoPerfMain {
    public static void main(String[] args) throws IOException {
        Path tempFile = Path.of("temp-io-test.dat");
        int fileSize = 500_000; // 500KB 테스트 파일 생성

        // 1. 버퍼 없이 1바이트씩 쓰기 (느림!)
        long t1 = System.currentTimeMillis();
        try (FileOutputStream fos = new FileOutputStream(tempFile.toFile())) {
            for (int i = 0; i < fileSize; i++) fos.write(65);
        }
        System.out.println("1바이트씩 쓰기: " + (System.currentTimeMillis() - t1) + "ms");

        // 2. BufferedOutputStream으로 버퍼 모아서 쓰기 (초고속!)
        long t2 = System.currentTimeMillis();
        try (BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream(tempFile.toFile()))) {
            for (int i = 0; i < fileSize; i++) bos.write(65);
        }
        System.out.println("버퍼 모아서 쓰기: " + (System.currentTimeMillis() - t2) + "ms");

        // 3. ⭐ 현대 자바 실무 최강: Files.writeString / readString (단 1줄!)
        Path textFile = Path.of("beancafe-memo.txt");
        Files.writeString(textFile, "아메리카노 4,500원\n카페라떼 5,000원 ☕", StandardCharsets.UTF_8);
        String content = Files.readString(textFile, StandardCharsets.UTF_8);
        System.out.println("읽은 파일 내용:\n" + content);

        // 테스트 후 임시 파일 정리
        Files.deleteIfExists(tempFile);
        Files.deleteIfExists(textFile);
    }
}
```
```text
1바이트씩 쓰기: 350~800ms
버퍼 모아서 쓰기: 3~10ms (약 100배 차이!)
읽은 파일 내용:
아메리카노 4,500원
카페라떼 5,000원 ☕
```

---

## 🔥 3. 심화 (Deep Dive): I/O 스트림의 데코레이터 패턴 & 대용량 파일 주의!

1. **I/O의 객체 지향 설계 (데코레이터 패턴)**:
   - `new BufferedReader(new InputStreamReader(new FileInputStream(file), UTF_8))`처럼 기본 스트림을 보조 스트림(버퍼링, 문자 변환)으로 양파 껍질처럼 감싸 기능을 조합하는 구조가 바로 **데코레이터 패턴**입니다!
2. **대용량 파일(예: 10GB 로그) 주의**:
   - `Files.readString()`이나 `Files.readAllLines()`는 파일 전체를 한 번에 힙 메모리에 올리므로 대용량 파일에서 `OutOfMemoryError`가 터집니다!
   - 수백 MB 이상 대용량 파일은 **`Files.lines(path)` (스트림으로 1줄씩 읽기)**나 **`BufferedReader.readLine()`**으로 스트리밍 처리하세요!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 문자 인코딩은 전 세계 표준인 **`StandardCharsets.UTF_8`**로 통일한다 (한글 3바이트).
2. 디스크 I/O는 시스템 콜 비용이 크므로 반드시 **버퍼(`BufferedInputStream`/`BufferedReader`)**를 사용한다.
3. 소형 텍스트 파일 읽기/쓰기는 Java 11+의 **`Files.readString()` / `Files.writeString()`**이 가장 깔끔하다.

### 퀴즈
1. **Q1**: `"한글"` 2글자를 `UTF-8`로 인코딩하면 총 몇 바이트가 될까?
2. **Q2**: 5GB짜리 서버 로그 파일을 분석할 때 `Files.readAllLines()` 대신 `Files.lines()`를 써야 하는 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. **6바이트!** (`UTF-8`에서 한글 1글자는 3바이트입니다.)
2. `readAllLines()`는 5GB 전체를 힙 메모리에 한꺼번에 올려 `OutOfMemoryError`가 발생하지만, `Files.lines()`는 한 줄씩 스트림으로 읽어 메모리를 거의 쓰지 않습니다! (단, `try (Stream<String> lines = Files.lines(path))`로 반드시 닫아주세요!)

</details>

---
👉 다음 강의: [9강. TCP/IP 네트워크와 자바 소켓 프로그래밍](./09-network-and-socket.md)
