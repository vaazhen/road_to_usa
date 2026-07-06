---
type: skill
area: Java Core
level: senior
status: weak
current_score: 1
target_score: 4
priority: P0
review: 2026-07-03
tags:
  - senior
  - java-backend
  - java-core
related:
---

# IO / NIO — тренажёр Senior-уровня

> Формат: **без готовых решений к вопросам**.

> Цель: не “знать классы `InputStream` и `Files`”, а понимать, где blocking I/O убивает throughput, где течёт file descriptor, почему charset ломает данные, как работают `Buffer/Channel/Selector`, и когда NIO реально нужен в backend.

---

## TL;DR

`java.io` — классическая stream-oriented модель: читаем/пишем байты или символы, часто blocking, удобно для простых файлов и потоков. `java.nio` добавляет buffer-oriented API, channels, selectors, paths/files и memory-mapped files: он нужен там, где важны контроль над буферами, файловая система, multiplexed network I/O, большие файлы и более тонкая работа с ресурсами.

---

## Mental model

Представь два способа разгрузки грузовика.

`java.io` — рабочий стоит у двери и передаёт коробки по одной через трубу: прочитал кусок → обработал → прочитал следующий. Это просто и надёжно, но если рабочий ждёт, пока коробка появится, он стоит заблокированным.

`java.nio` — у тебя есть складская зона (`Buffer`), погрузочные ворота (`Channel`) и диспетчер (`Selector`), который следит сразу за несколькими воротами и говорит, где появилось движение. Ты сам управляешь положением в буфере: куда писать, откуда читать, сколько уже заполнено, что осталось.

Где метафора ломается: NIO не означает “всегда быстрее”. Для обычного чтения небольшого файла `Files.readString` проще и часто достаточно. NIO даёт контроль и масштабируемость в конкретных сценариях, но требует дисциплины: `flip`, `clear`, `compact`, закрытие ресурсов, backpressure, charset, partial reads/writes.

---

## Как это работает внутри

### 1. `java.io`: byte streams и character streams

Базовые абстракции:

- `InputStream` / `OutputStream` — байты;

- `Reader` / `Writer` — символы;

- `InputStreamReader` / `OutputStreamWriter` — мост между bytes и chars через `Charset`;

- `BufferedInputStream` / `BufferedReader` — уменьшают количество системных вызовов за счёт буфера.

Ключевая мысль: если читаешь текст, ты обязан думать про encoding. Байты сами по себе не являются строкой.

---

### 2. Blocking I/O

В классическом blocking I/O поток может ждать:

- данные из socket;

- доступность файла/диска;

- завершение network read/write;

- flush на медленный destination;

- DNS/remote filesystem/pipe.

Production-риск: если на каждый connection/request держать отдельный platform thread, при медленном I/O можно получить сотни/тысячи blocked threads, высокий memory footprint и плохой latency.

---

### 3. `try-with-resources`

I/O resource должен закрываться детерминированно:

```java

import java.io.BufferedReader;

import java.io.IOException;

import java.nio.file.Files;

import java.nio.file.Path;



class Example {

    long countLines(Path path) throws IOException {

        try (BufferedReader reader = Files.newBufferedReader(path)) {

            return reader.lines().count();

        }

    }

}

```

Senior-нюанс: stream из `Files.lines(...)`, `Files.walk(...)`, `DirectoryStream` тоже часто держит открытый file descriptor. Его тоже нужно закрывать.

---

### 4. `java.nio.file`: `Path` и `Files`

`Path` — представление пути в файловой системе.

`Files` — статические операции: читать, писать, копировать, создавать директории, ходить по дереву, читать атрибуты.

Примеры задач:

- `Files.readString` — удобно, но опасно для больших файлов;

- `Files.lines` — lazy, но требует закрытия stream;

- `Files.walk` — lazy traversal, тоже требует закрытия;

- `Files.copy/move` — зависят от options;

- `Files.newBufferedReader/newBufferedWriter` — контроль charset и ресурсов.

---

### 5. NIO Buffer

`Buffer` — контейнер фиксированной ёмкости с состоянием:

- `capacity` — общий размер;

- `position` — текущая позиция чтения/записи;

- `limit` — граница доступной области;

- `mark` — запомненная позиция.

Основной цикл:

```java

buffer.clear();   // готовим буфер для записи в него

channel.read(buffer);

buffer.flip();    // готовим буфер для чтения из него

while (buffer.hasRemaining()) {

    buffer.get();

}

```

Главная ловушка: забытый `flip()` или неправильный `clear()/compact()`.

---

### 6. `ByteBuffer`: heap vs direct

Heap buffer:

```java

ByteBuffer.allocate(1024)

```

Direct buffer:

```java

ByteBuffer.allocateDirect(1024)

```

Direct buffer может уменьшить копирование между JVM heap и native I/O, но:

- выделяется дороже;

- освобождается не как обычный heap object;

- может давить на native memory;

- требует мониторинга, если используется массово.

---

### 7. Channel

`Channel` — соединение с источником/приёмником I/O.

Примеры:

- `FileChannel`;

- `SocketChannel`;

- `ServerSocketChannel`;

- `DatagramChannel`.

Каналы работают с `ByteBuffer`, а не с массивом/строкой напрямую.

---

### 8. Partial read / partial write

NIO read/write не обязаны прочитать/записать всё сразу.

Senior обязан помнить:

```java

int read = channel.read(buffer);

int written = channel.write(buffer);

```

Эти методы могут обработать только часть данных. Код обязан учитывать `while (buffer.hasRemaining())` для записи и корректную обработку `-1` для EOF.

---

### 9. Selector

`Selector` позволяет одному потоку мониторить несколько non-blocking channels.

Ключевые элементы:

- `SelectableChannel`;

- `configureBlocking(false)`;

- `SelectionKey.OP_ACCEPT`;

- `SelectionKey.OP_READ`;

- `SelectionKey.OP_WRITE`;

- `selector.select()`;

- selected keys loop.

Senior-нюанс: `Selector` — не “просто быстрее”, а другая модель concurrency. Ты перестаёшь блокировать поток на каждом соединении, но платишь сложностью state management, partial reads/writes и backpressure.

---

### 10. Async I/O vs Non-blocking I/O

Не путать:

- **blocking I/O** — поток ждёт результат;

- **non-blocking I/O** — вызов возвращает сразу, даже если данных нет;

- **asynchronous I/O** — операция запускается, результат приходит позже через callback/future/completion handler.

В Java есть `AsynchronousFileChannel` и `AsynchronousSocketChannel`, но в enterprise backend чаще встречается abstraction на уровне Netty/Reactor/Tomcat/Undertow/Servlet container.

---

### 11. Virtual Threads и I/O

Virtual threads меняют economics blocking I/O: блокирующий код становится дешевле по потокам, но это не отменяет:

- лимиты socket/file descriptors;

- DB connection pool;

- remote service latency;

- throughput external systems;

- memory pressure;

- backpressure;

- timeout/retry/cancellation.

Нельзя отвечать “теперь NIO не нужен”. Правильный ответ: virtual threads уменьшают цену blocking style, но не отменяют необходимости понимать I/O bottlenecks.

---

### 12. Serialization

`java.io.Serializable` — legacy-механизм, который часто опасен для untrusted input.

В modern backend лучше предпочитать:

- JSON/CBOR/Protobuf/Avro;

- explicit schema;

- allowlist validation;

- serial filters, если Java serialization неизбежна.

---

## Senior answer (30-60 секунд на собесе)

Собери ответ сам по этой структуре:

1. Раздели `java.io` и `java.nio` по моделям: stream-oriented vs buffer/channel-oriented.

2. Объясни byte streams vs character streams и роль `Charset`.

3. Назови главные NIO primitives: `Buffer`, `Channel`, `Selector`, `Path`, `Files`.

4. Объясни, почему NIO не всегда быстрее.

5. Укажи production-риски: resource leaks, blocking threads, wrong charset, reading whole file into memory, partial writes, direct buffer native memory, unclosed `Files.lines/walk`.

6. Объясни, когда выбрать простой `Files`/`BufferedReader`, а когда `FileChannel`/NIO/Netty.

7. Свяжи тему с observability: file descriptors, blocked threads, latency, throughput, GC/native memory.

---

## Production case

Сценарий для самостоятельного разбора:

> В сервисе импорта CSV после релиза выросла память, latency и количество открытых file descriptors. В коде использовали `Files.lines(path)` внутри метода, возвращали stream выше по стеку и не закрывали его. На тестах всё проходило, в production после нескольких тысяч импортов pod падал или получал `Too many open files`.

Разбери сам:

1. Почему unit tests не поймали проблему?

2. Как `Files.lines` держит ресурс?

3. Где должен быть `try-with-resources`?

4. Какие метрики/команды покажут leak file descriptors?

5. Как воспроизвести локально?

6. Как переписать API, чтобы caller не мог забыть закрыть stream?

7. Что делать, если нужно lazy processing?

8. Как добавить regression test?

9. Что добавить в code review checklist?

10. Как объяснить это на postmortem?

---

## Что упускают на Middle, но обязаны знать на Senior

1. **`Files.readAllBytes/readString` опасны для больших файлов**

   Они удобны, но могут загрузить весь файл в heap и убить pod по memory limit.

2. **`Stream<String>` из `Files.lines` — это ресурс**

   Это не обычный in-memory stream. Он держит reader/file descriptor и должен закрываться.

3. **NIO Buffer — state machine**

   `position/limit/capacity`, `flip/clear/compact` — это не детали, а основа корректности.

4. **Partial write/read — нормальное поведение**

   Особенно в socket/channel code. Нельзя предполагать, что один write отправил всё.

5. **Direct buffers живут не только в heap**

   Можно иметь нормальный heap usage, но страдать от native memory pressure.

6. **Charset bugs — production data corruption**

   Если код использует default charset, поведение может отличаться на разных машинах/контейнерах/legacy environments.

7. **Blocking I/O диагностируется через threads и latency**

   Нужно уметь читать thread dump: `WAITING`, `TIMED_WAITING`, socket read, file read, blocked pool.

---

## Типичные ошибки и антипаттерны

### 1. Чтение большого файла целиком

```java

import java.io.IOException;

import java.nio.file.Files;

import java.nio.file.Path;



class Example {

    String load(Path path) throws IOException {

        return Files.readString(path);

    }

}

```

Почему опасно:

- весь файл попадает в память;

- можно получить OOM;

- плохо для больших CSV/log/import files;

- нет backpressure.

---

### 2. `Files.lines` без закрытия

```java

import java.io.IOException;

import java.nio.file.Files;

import java.nio.file.Path;

import java.util.stream.Stream;



class Example {

    Stream<String> lines(Path path) throws IOException {

        return Files.lines(path); // caller может забыть close()

    }

}

```

Почему опасно:

- stream держит открытый reader;

- утечка file descriptors;

- ошибка проявляется не сразу.

---

### 3. Default charset

```java

import java.io.FileReader;

import java.io.IOException;

import java.nio.file.Path;



class Example {

    String read(Path path) throws IOException {

        try (FileReader reader = new FileReader(path.toFile())) {

            return String.valueOf((char) reader.read());

        }

    }

}

```

Почему опасно:

- default charset зависит от окружения;

- возможна порча кириллицы/спецсимволов;

- лучше явно указывать `StandardCharsets.UTF_8`.

---

### 4. Забытый `flip()`

```java

import java.nio.ByteBuffer;

import java.nio.channels.FileChannel;



class Example {

    void broken(FileChannel channel) throws Exception {

        ByteBuffer buffer = ByteBuffer.allocate(1024);

        channel.read(buffer);

        // buffer.flip(); // забыли

        while (buffer.hasRemaining()) {

            buffer.get();

        }

    }

}

```

Почему ломается:

- после read position стоит в конце записанных данных;

- без `flip` limit остаётся capacity;

- чтение идёт не по тому диапазону.

---

### 5. Предположение, что write записал всё

```java

import java.nio.ByteBuffer;

import java.nio.channels.SocketChannel;



class Example {

    void send(SocketChannel channel, ByteBuffer buffer) throws Exception {

        channel.write(buffer); // может записать только часть

    }

}

```

Почему опасно:

- данные могут уйти частично;

- протокол ломается;

- баг проявляется под нагрузкой/медленной сетью.

---

### 6. `ObjectInputStream` на untrusted input

```java

import java.io.ObjectInputStream;

import java.net.Socket;



class Example {

    Object read(Socket socket) throws Exception {

        try (ObjectInputStream in = new ObjectInputStream(socket.getInputStream())) {

            return in.readObject();

        }

    }

}

```

Почему опасно:

- deserialization untrusted data — отдельный класс security-risk;

- нужны filters/allowlist или другой формат данных.

---

## Практика руками

### Задача 1 — большой файл без OOM

Сгенерируй файл 1–2 GB или меньше, если машина слабая.

Сделай 3 реализации подсчёта строк:

1. `Files.readAllLines`;

2. `Files.lines` с `try-with-resources`;

3. `BufferedReader`.

Результат:

- peak memory;

- время;

- что падает/не падает;

- какой вариант защитишь в production.

---

### Задача 2 — charset bug

Создай файл с кириллицей и emoji в UTF-8.

Прочитай его:

1. через default charset;

2. через `StandardCharsets.UTF_8`;

3. через неправильный charset.

Результат:

- как выглядит испорченный текст;

- почему default charset опасен;

- где это ломает интеграции.

---

### Задача 3 — ByteBuffer state machine

Напиши мини-программу:

1. `allocate(8)`;

2. `put` несколько байт;

3. печатай `position/limit/capacity`;

4. вызови `flip`;

5. читай байты;

6. вызови `clear`;

7. повтори с `compact`.

Результат:

- таблица состояний buffer;

- объяснение `flip/clear/compact`.

---

### Задача 4 — FileChannel copy

Реализуй копирование файла через:

1. `Files.copy`;

2. `FileChannel` + `ByteBuffer`;

3. `transferTo/transferFrom`.

Результат:

- сравнение кода;

- где меньше кода;

- где больше контроля;

- какие edge cases.

---

### Задача 5 — partial write simulation

Сделай wrapper вокруг channel/output, который пишет только N байт за вызов.

Результат:

- докажи, что один `write` не гарантирует полную запись;

- исправь через loop `while (buffer.hasRemaining())`;

- опиши, как это ломает network protocol.

---

### Задача 6 — file descriptor leak

Напиши код, который много раз вызывает `Files.lines(path)` без закрытия.

На Linux/WSL проверь:

```bash

lsof -p <pid>

```

На Windows используй:

```powershell

Get-Process -Id <pid> | Select-Object HandleCount

```

или Sysinternals Process Explorer.

Результат:

- рост handles/file descriptors;

- исправление через try-with-resources;

- вывод как для incident report.

---

### Задача 7 — mini non-blocking echo server

Сделай простой `Selector`-based echo server:

- `ServerSocketChannel`;

- `configureBlocking(false)`;

- `Selector`;

- `OP_ACCEPT`;

- `OP_READ`;

- `ByteBuffer`.

Результат:

- объясни event loop;

- покажи, где partial reads/writes;

- почему код сложнее blocking server.

---

### Задача 8 — blocked threads

Сделай server/client, где read блокируется.

Сними thread dump:

```bash

jcmd <pid> Thread.print

```

Результат:

- найди threads на socket read;

- объясни, почему thread pool забился;

- предложи варианты фикса: timeout, pool limits, virtual threads, async/non-blocking, backpressure.

---

## Interview questions

1. Чем `InputStream` отличается от `Reader`?

2. Почему байты нельзя бездумно превращать в `String`?

3. Что такое `Charset` и почему default charset опасен?

4. Чем `BufferedInputStream` отличается от `FileInputStream`?

5. Почему `Files.readAllBytes` может быть production bug?

6. Почему `Files.lines` нужно закрывать?

7. Что такое `Path` и чем он отличается от старого `File`?

8. Что такое `Buffer` в NIO?

9. Объясни `position`, `limit`, `capacity`.

10. Для чего нужен `flip()`?

11. Чем `clear()` отличается от `compact()`?

12. Что такое `Channel`?

13. Чем `Channel` отличается от `Stream`?

14. Что такое `FileChannel`?

15. Когда нужен `MappedByteBuffer`?

16. Что такое direct buffer?

17. Почему direct buffers могут давить на native memory?

18. Что такое partial read/write?

19. Почему один `SocketChannel.write` не гарантирует отправку всех данных?

20. Что такое `Selector`?

21. Чем non-blocking I/O отличается от asynchronous I/O?

22. Почему NIO не всегда быстрее classic IO?

23. Как virtual threads меняют разговор про blocking I/O?

24. Что будет, если не закрывать `InputStream`/`Channel`?

25. Как диагностировать file descriptor leak?

26. Как диагностировать blocked I/O threads?

27. Почему Java serialization опасна для untrusted input?

28. Когда `Files.copy` лучше ручного `FileChannel`?

29. Когда streaming processing лучше чтения файла целиком?

30. Как бы ты спроектировал импорт большого CSV в Spring-сервисе?

---

## Follow-up вопросы с подвохом

1. Если `Files.lines` возвращает Stream, почему это не обычный безопасный Stream?

2. Если NIO “non-blocking”, почему код всё равно может тормозить?

3. Можно ли использовать `parallelStream` для чтения одного большого файла быстрее?

4. Почему `BufferedReader.lines()` может быть опасен при возврате наружу?

5. Почему `flush()` не равен `fsync()`?

6. Что будет, если забыть `flip()` после `read(buffer)`?

7. Почему `ByteBuffer.clear()` не очищает данные физически?

8. Можно ли шарить один `ByteBuffer` между потоками?

9. Почему `MappedByteBuffer` может быть сложен с освобождением файла на Windows?

10. Почему file descriptor leak может выглядеть как network bug?

11. Почему direct buffer leak может не отображаться как heap leak?

12. Какой bottleneck останется, даже если перейти на virtual threads?

13. Почему `ObjectInputStream` на входе от клиента — red flag?

14. Почему `InputStream.available()` нельзя использовать как размер всего stream?

15. Как отличить slow disk, slow network и slow consumer?

---

## Шпаргалка на 30 секунд

- `InputStream/OutputStream` = bytes; `Reader/Writer` = chars через `Charset`.

- Всегда закрывай I/O resources: `try-with-resources`.

- `Files.lines/walk` держат ресурс — закрывать обязательно.

- `Files.readAllBytes/readString` опасны для больших файлов.

- NIO = `Buffer + Channel + Selector + Path/Files`.

- `Buffer`: `position/limit/capacity`, после записи нужен `flip`.

- `write/read` могут быть partial.

- Direct buffers живут в native memory, не только в heap.

- Non-blocking ≠ async; virtual threads ≠ отмена I/O bottlenecks.

---

## Что почитать дальше

1. [Oracle Java 21 — `java.io` package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/package-summary.html)

   Карта classic I/O: streams, readers/writers, buffering, serialization warning.

2. [Oracle Java 21 — `java.nio` package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/package-summary.html)

   Главная карта NIO: buffers, charsets, channels, selectors, path/files.

3. [Oracle Java 21 — `java.nio.channels`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/package-summary.html)

   Channels, selectors, non-blocking multiplexed I/O.

4. [Oracle Java 21 — `Files`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html)

   Все операции с файлами: read/write/copy/walk/lines/newBufferedReader.

5. [Oracle Java 21 — `ByteBuffer`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/ByteBuffer.html)

   Нужно руками пройти `position/limit/capacity`, `flip`, `clear`, `compact`, direct buffers.

6. [Oracle Secure Coding Guidelines — Serialization and Deserialization](https://www.oracle.com/java/technologies/javase/seccodeguide.html)

   Почему Java serialization на untrusted input опасна.

7. `Java Network Programming`, Elliotte Rusty Harold — для socket/network I/O.

   Читать выборочно: streams, sockets, buffering, timeouts.

8. `Netty in Action` — если хочешь понять, как production frameworks используют event loop и channels.

   Это уже не Java Core, но полезно для backend/networking/System Design.

---

## Недостающие смежные темы

- Charsets and Encoding — отдельный граф, потому что encoding bugs часто выглядят как data corruption.

- ByteBuffer Deep Dive — `flip/compact/slice/duplicate/direct/mapped`.

- Files API — `Path`, `Files.walk`, `Files.lines`, attributes, copy/move options.

- File Descriptor Leaks — production-debugging тема: lsof, handles, limits.

- Selectors and Non-blocking IO — отдельная Senior-тема, если идти в Netty/Reactor.

- Virtual Threads and Blocking IO — как Java 21 меняет модель blocking style.

- Java Serialization Security — legacy, filters, allowlists, why not for untrusted input.

- Backpressure — связь I/O, consumers, queues, network и overload.

- Netty Event Loop — если нужна глубина для highload/network/system design.

---

## Критерии закрытия темы

- [ ] Могу объяснить byte stream vs character stream.

- [ ] Могу объяснить, зачем нужен `Charset`.

- [ ] Могу безопасно читать большой файл без OOM.

- [ ] Могу объяснить, почему `Files.lines` нужно закрывать.

- [ ] Могу объяснить `Buffer position/limit/capacity`.

- [ ] Могу руками показать `flip/clear/compact`.

- [ ] Могу объяснить `Channel` vs `Stream`.

- [ ] Могу объяснить partial read/write.

- [ ] Могу объяснить direct buffer и native memory.

- [ ] Могу объяснить Selector/event loop на базовом уровне.

- [ ] Могу отличить blocking/non-blocking/async.

- [ ] Могу диагностировать file descriptor leak.

- [ ] Могу диагностировать blocked I/O threads.

- [ ] Могу объяснить, как virtual threads меняют blocking I/O.

- [ ] Могу ответить на 25+ вопросов выше без подглядывания.

---

## Самооценка

| Критерий | 0 | 1 | 2 | 3 | 4 | 5 |

|---|---:|---:|---:|---:|---:|---:|

| Classic IO | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Charset / text IO | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Files API | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Buffer/Channel | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Selector / non-blocking | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Production debugging | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

| Готов к Senior follow-up | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Связанные темы

- [[03_Java_Core/Java Core Master Map|Java Core Master Map]]

- Charsets and Encoding

- ByteBuffer Deep Dive

- Files API

- File Descriptor Leaks

- Selectors and Non-blocking IO

- Virtual Threads and Blocking IO

- Java Serialization Security

- Backpressure

- Netty Event Loop
