---
type: skill
area: Platform
level: senior
status: weak
current_score: 1
target_score: 3
priority: P1
review: 2026-07-03
tags:
  - senior
  - java-backend
  - platform
related:
---

  - "Linux Debugging"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]]"

  - "[[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]]"

  - "[[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]]"

  - "[[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]]"

  - "[[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]]"

  - "[[12_Observability_Production/Observability Master Map|Observability Master Map]]"

  - "Java HTTP Clients"

  - "[[09_System_Design/API Design|API Design]]"

  - "[[09_System_Design/System Design Master Map|System Design Master Map]]"

---

# Linux Networking TLS

## TL;DR

Linux networking debugging — это умение быстро пройти путь от application symptom до конкретного слоя: DNS, routing, firewall, socket, TCP handshake, TLS handshake, HTTP protocol, proxy/load balancer, container/Kubernetes network или Java truststore.

TLS — это не «просто HTTPS». Это отдельный слой поверх TCP, где ломаются SNI, certificate chain, hostname verification, truststore, client certificate, protocol version, cipher suites, ALPN, mTLS, time sync и intermediate CA.

На Senior-уровне важно не угадывать, а строить диагностику по слоям:

```text

DNS -> route -> port reachability -> TCP handshake -> TLS handshake -> HTTP request -> application behavior

```

Production-правило: сначала докажи, где именно обрыв. `curl -v`, `openssl s_client`, `ss`, `ip route`, `dig`, `tcpdump`, logs reverse proxy, Java `javax.net.debug` и метрики latency/error rate дают намного больше, чем «кажется, сертификат плохой».

---

## Mental model

Представь доставку письма через охраняемый бизнес-центр.

DNS — это справочник: по имени компании узнаём адрес здания.

Routing — это маршрут: по каким дорогам курьер должен ехать.

Firewall/security group — это шлагбаум: пустят ли машину к зданию.

TCP — это рукопожатие с охраной: SYN, SYN-ACK, ACK. Если рукопожатия нет, до разговора с компанией дело не дошло.

TLS — это проверка документов и создание защищённой переговорной: сервер показывает сертификат, клиент проверяет цепочку доверия и hostname, стороны договариваются о версии TLS, cipher suite, ключах и иногда клиент тоже показывает свой сертификат.

HTTP — это уже сам разговор: `GET /orders`, headers, body, status code.

Где метафора ломается как реальный production:

- DNS может отдавать разные IP в разных сетях из-за split-horizon DNS;

- route может быть правильный на host, но неправильный внутри container/network namespace;

- порт может быть открыт, но TLS может падать из-за SNI или certificate chain;

- `curl` на node может работать, а Java в container — нет, потому что у JVM другой CA truststore;

- TLS может проходить, но HTTP может падать из-за Host header, path rewrite, ALPN, mTLS policy или proxy;

- packet loss и MTU issues могут выглядеть как random timeout, а не как явная ошибка.

> [!warning] Senior-формулировка

> Linux networking/TLS debugging — это layered isolation. Нельзя начинать с Kubernetes Service или Java truststore, пока не понятно, ломается DNS, route, TCP, TLS или HTTP.

---

## Как это работает внутри

Типичный outbound request из Java backend к внешнему HTTPS API проходит несколько слоёв:

```mermaid
graph TD
  A["Java application"] --> B["DNS resolution"]
  B --> C["Network routing"]
  C --> D["TCP connection"]
  D --> E["TLS handshake"]
  E --> F["HTTP request"]
  F --> G["Remote service"]

  B --> B1["JVM DNS resolver"]
  B --> B2["OS resolver"]
  B --> B3["resolv.conf"]
  B --> B4["DNS server"]
  B --> B5["Resolved IP address"]

  C --> C1["Linux routing table"]
  C --> C2["Firewall"]
  C --> C3["NAT"]
  C --> C4["Proxy"]

  E --> E1["Certificate chain validation"]
  E --> E2["Hostname verification"]
  E --> E3["SNI"]
  E --> E4["Protocol negotiation"]
  E --> E5["Cipher negotiation"]
  E --> E6["Optional client certificate"]
```

Inbound request в Kubernetes обычно проходит ещё больше мест:

```mermaid

flowchart LR

  A[Client] --> B[DNS]

  B --> C[Load Balancer]

  C --> D[Ingress Controller]

  D --> E[Kubernetes Service]

  E --> F[EndpointSlice]

  F --> G[Pod IP]

  G --> H[Container port]

  H --> I[Spring Boot app]

```

> [!note] Версия и scope

> Заметка ориентирована на Linux backend/Kubernetes production debugging в 2026 году: `iproute2`, `ss`, `dig`, `curl`, `openssl s_client`, `tcpdump`, Java 17/21+, Spring Boot 3.x, Kubernetes, Ingress, service mesh и mTLS. Базовые принципы TCP/TLS стабильны, но конкретные cipher policies, CA stores и Java security defaults могут меняться при обновлении JDK/base image/дистрибутива.

---

## Layered debugging flow

Главный алгоритм:

```mermaid

flowchart TD

  A[Symptom: timeout / TLS error / 502 / connection refused] --> B{DNS resolves?}

  B -->|no| B1[Fix resolver/search domain/CoreDNS]

  B -->|yes| C{Route exists?}

  C -->|no| C1[Fix route/network namespace/VPC]

  C -->|yes| D{TCP port reachable?}

  D -->|no| D1[Firewall/Security Group/Service/Pod listener]

  D -->|yes| E{TLS handshake works?}

  E -->|no| E1[Cert/SNI/truststore/protocol/cipher/mTLS]

  E -->|yes| F{HTTP response valid?}

  F -->|no| F1[Host header/path/auth/proxy/app]

  F -->|yes| G[Look at app semantics, latency, retries]

```

| Layer | Проверка                         | Команды                                            | Типовые ошибки                                            |
| ----- | -------------------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| DNS   | Имя превращается в правильный IP | `dig`, `getent hosts`, `resolvectl`                | wrong DNS server, search domain, stale cache              |
| Route | Есть маршрут до IP               | `ip route get`, `ip addr`, `ip rule`               | wrong default gateway, wrong namespace, policy routing    |
| TCP   | Порт принимает соединение        | `nc -vz`, `telnet`, `curl --connect-timeout`, `ss` | firewall, listener absent, connection refused, timeout    |
| TLS   | Handshake и cert validation      | `openssl s_client`, `curl -v`                      | wrong SNI, expired cert, missing intermediate, unknown CA |
| HTTP  | Корректный request/response      | `curl -v`, `curl --http1.1`, `curl --http2`        | Host mismatch, path rewrite, auth, 4xx/5xx                |
| App   | Реальная бизнес-логика           | logs, traces, metrics                              | timeout budget, retries, dependency failure               |

---

## Core Linux commands

### Interface and address

```bash

ip addr

ip -br addr

ip link

ip -s link

```

Что смотреть:

- есть ли нужный interface;

- поднят ли interface: `UP`, `LOWER_UP`;

- есть ли IP address;

- растут ли RX/TX errors/dropped;

- не внутри ли ты другого network namespace/container.

Пример:

```bash

ip -br addr



lo               UNKNOWN        127.0.0.1/8 ::1/128

eth0             UP             10.42.1.17/24 fe80::abcd/64

```

---

### Routing

```bash

ip route

ip route get 8.8.8.8

ip route get 10.20.30.40

ip rule

```

`ip route get` очень полезен, потому что показывает не просто таблицу маршрутов, а конкретное решение kernel для destination.

Пример:

```bash

ip route get 10.20.30.40

```

Ожидаемый output:

```text

10.20.30.40 via 10.42.1.1 dev eth0 src 10.42.1.17 uid 1000

```

Что это значит:

- destination: `10.20.30.40`;

- next hop: `10.42.1.1`;

- interface: `eth0`;

- source IP: `10.42.1.17`.

> [!tip] Senior-приём

> Если `curl` timeout-ится, но `ip route get host_ip` показывает странный interface/source IP, проблема может быть в route/policy routing, а не в HTTP/TLS.

---

### Listening sockets and connections

```bash

ss -lntp

ss -lnup

ss -antp

ss -tan state established

ss -tan state syn-sent

ss -tan state time-wait

```

| Команда                     | Что показывает                        |
| --------------------------- | ------------------------------------- |
| `ss -lntp`                  | TCP listeners with process            |
| `ss -lnup`                  | UDP listeners with process            |
| `ss -antp`                  | all TCP sockets with process          |
| `ss -tan state syn-sent`    | исходящие TCP connect, где нет ответа |
| `ss -tan state established` | установленные TCP connections         |
| `ss -tan state time-wait`   | TIME_WAIT sockets                     |

Примеры:

```bash

ss -lntp | grep 8080

```

Если приложение должно слушать `8080`, но listener нет — это не Kubernetes Service и не TLS. Приложение не слушает порт.

```bash

ss -tan state syn-sent

```

Если много `SYN-SENT`, host отправляет SYN, но не получает SYN-ACK. Часто это firewall, route, security group, network policy или remote service down.

---

### DNS

```bash

dig example.com

getent hosts example.com

resolvectl query example.com

cat /etc/resolv.conf

```

Разница:

| Команда                | Зачем                                                                      |
| ---------------------- | -------------------------------------------------------------------------- |
| `dig`                  | спрашивает DNS напрямую, удобно видеть answers/TTL/server                  |
| `getent hosts`         | ближе к тому, как libc resolver видит host, учитывает `/etc/nsswitch.conf` |
| `resolvectl query`     | полезно на systemd-resolved systems                                        |
| `cat /etc/resolv.conf` | показывает configured resolver/search domains                              |

В Kubernetes внутри Pod:

```bash

cat /etc/resolv.conf

nslookup kubernetes.default.svc.cluster.local

getent hosts orders-api.default.svc.cluster.local

```

Типовые проблемы:

- неправильный search domain;

- `ndots:5` даёт неожиданные DNS запросы и latency;

- CoreDNS overload;

- split-horizon DNS: внутри VPC одно значение, снаружи другое;

- Java DNS cache держит старый IP.

---

### Port reachability

```bash

nc -vz api.example.com 443

curl -v --connect-timeout 3 https://api.example.com/health

```

Разница между ошибками:

| Симптом                     | Обычно значит                                                         |
| --------------------------- | --------------------------------------------------------------------- |
| `Connection refused`        | destination reachable, но никто не слушает порт или actively rejected |
| `Connection timed out`      | SYN не получил ответ; firewall/drop/route/security group              |
| `No route to host`          | локальная route/network ошибка или ICMP unreachable                   |
| `Name or service not known` | DNS/name resolution failure                                           |
| `TLS handshake timeout`     | TCP есть, TLS negotiation зависает/ломается                           |

> [!warning] Важная разница

> `connection refused` часто лучше, чем timeout: ты дошёл до host, но порт закрыт. Timeout хуже для диагностики: packet может теряться на любом участке между client и server.

---

## TLS mental model

TLS handshake отвечает на вопросы:

1. С тем ли сервером я говорю?

2. Доверяю ли я цепочке сертификатов?

3. Совпадает ли hostname с сертификатом?

4. Договорились ли мы о версии TLS и cipher suite?

5. Нужен ли client certificate?

6. Если HTTP/2 — договорились ли через ALPN?

```mermaid

sequenceDiagram

  participant Client

  participant Server

  Client->>Server: ClientHello + SNI + supported TLS versions + ciphers + ALPN

  Server->>Client: ServerHello + selected version/cipher

  Server->>Client: Certificate chain

  Server->>Client: CertificateVerify / Finished

  Client->>Client: Verify chain, hostname, validity, policy

  opt mTLS

    Server->>Client: CertificateRequest

    Client->>Server: Client certificate

  end

  Client->>Server: Finished

  Client->>Server: HTTP request over encrypted channel

```

TLS может падать до HTTP. В этом случае backend server может вообще не увидеть request на application level.

---

## `curl -v` for HTTPS debugging

Базовая команда:

```bash

curl -v https://api.example.com/health

```

Что искать в output:

```text

* Trying 203.0.113.10:443...

* Connected to api.example.com (203.0.113.10) port 443

* ALPN: curl offers h2,http/1.1

* TLSv1.3 (OUT), TLS handshake, Client hello

* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384

* Server certificate:

*  subject: CN=api.example.com

*  start date: ...

*  expire date: ...

*  subjectAltName: host "api.example.com" matched cert's "api.example.com"

*  issuer: ...

*  SSL certificate verify ok.

> GET /health HTTP/2

> Host: api.example.com

< HTTP/2 200

```

Разбор:

| Строка                         | Что доказывает                         |
| ------------------------------ | -------------------------------------- |
| `Trying IP:443`                | DNS дал IP, curl пытается TCP connect  |
| `Connected`                    | TCP connect успешен                    |
| `Client hello`                 | начался TLS handshake                  |
| `SSL connection using TLSv1.3` | TLS negotiation успешен                |
| `subjectAltName matched`       | hostname verification успешен          |
| `SSL certificate verify ok`    | trust chain успешна                    |
| `> GET`                        | только теперь пошёл HTTP request       |
| `< HTTP/2 200`                 | application/proxy вернул HTTP response |

Полезные варианты:

```bash

curl -v --connect-timeout 3 --max-time 10 https://api.example.com/health

curl -vk https://api.example.com/health

curl -v --http1.1 https://api.example.com/health

curl -v --http2 https://api.example.com/health

curl -v --resolve api.example.com:443:203.0.113.10 https://api.example.com/health

curl -v --cacert ./ca.pem https://api.example.com/health

curl -v --cert ./client.crt --key ./client.key https://api.example.com/secure

```

> [!danger] `-k` / `--insecure`

> `curl -k` полезен только как diagnostic isolation: если с `-k` работает, а без `-k` нет, проблема в certificate validation/trust/hostname. В production-коде отключать verification нельзя.

---

## `openssl s_client`

`openssl s_client` — основной инструмент для TLS handshake и certificate chain debugging.

Базово:

```bash

openssl s_client -connect api.example.com:443 -servername api.example.com

```

Почему важен `-servername`:

- это SNI;

- без SNI сервер/ingress может отдать default certificate;

- default cert часто не совпадает с hostname;

- многие TLS endpoints используют SNI для выбора certificate/backend.

С просмотром цепочки:

```bash

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts

```

Проверка конкретного CA:

```bash

openssl s_client \

  -connect api.example.com:443 \

  -servername api.example.com \

  -CAfile ./ca.pem \

  -verify_return_error

```

Проверка TLS version:

```bash

openssl s_client -connect api.example.com:443 -servername api.example.com -tls1_2

openssl s_client -connect api.example.com:443 -servername api.example.com -tls1_3

```

Что смотреть:

```text

CONNECTED(00000003)

depth=2 C = US, O = Example Root CA

verify return:1

depth=1 C = US, O = Example Intermediate CA

verify return:1

depth=0 CN = api.example.com

verify return:1

---

SSL handshake has read ... bytes and written ... bytes

Verification: OK

---

New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384

Verify return code: 0 (ok)

```

| Output                                   | Значение                                          |
| ---------------------------------------- | ------------------------------------------------- |
| `Verify return code: 0 (ok)`             | chain validation successful                       |
| `unable to get local issuer certificate` | client не знает issuer/intermediate/root          |
| `certificate has expired`                | cert expired                                      |
| `self signed certificate`                | chain не доверена                                 |
| `wrong version number`                   | часто подключились TLS-клиентом к plain HTTP port |
| `no peer certificate available`          | server не предъявил certificate                   |
| `handshake failure`                      | protocol/cipher/mTLS/SNI/policy mismatch          |

---

## Certificate chain

TLS certificate validation обычно проверяет:

- certificate validity period: `notBefore`, `notAfter`;

- chain from leaf to trusted root;

- hostname в `subjectAltName`;

- key usage / extended key usage;

- signature algorithms;

- revocation policy, если включена;

- system/JVM truststore.

```mermaid

flowchart TD

  A[Leaf certificate: api.example.com] --> B[Intermediate CA]

  B --> C[Root CA]

  C --> D[Client truststore]



  E[Client verifies] --> E1[Time validity]

  E --> E2[Signature chain]

  E --> E3[Hostname SAN]

  E --> E4[Key usage]

  E --> E5[Trusted root]

```

Посмотреть сертификат:

```bash

echo | openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null \

  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

```

Сохранить chain:

```bash

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null > chain.txt

```

Проверить локально:

```bash

openssl verify -CAfile root-ca.pem -untrusted intermediate.pem leaf.pem

```

> [!warning] Intermediate CA

> Очень частая production-проблема: сервер отдаёт leaf certificate, но не отдаёт intermediate. В браузере может «работать» из-за cached intermediate, а Java/curl в container падают.

---

## Hostname verification and SNI

Важно различать два разных механизма:

| Механизм              | Что делает                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| SNI                   | Клиент в ClientHello говорит, какой hostname он хочет. Сервер выбирает certificate/virtual host. |
| Hostname verification | Клиент проверяет, что certificate подходит для hostname.                                         |

Пример проблемы:

```bash

openssl s_client -connect 203.0.113.10:443

```

Может вернуть default certificate.

Правильно:

```bash

openssl s_client -connect 203.0.113.10:443 -servername api.example.com

```

Для `curl`, если нужно обойти DNS, но сохранить hostname/SNI:

```bash

curl -v --resolve api.example.com:443:203.0.113.10 https://api.example.com/health

```

Плохо:

```bash

curl -v https://203.0.113.10/health

```

Почему плохо:

- SNI будет IP или отсутствовать;

- Host header будет IP;

- certificate SAN может не содержать IP;

- ingress может отправить на default backend.

---

## Java TLS model

В Java TLS обычно реализован через JSSE.

```mermaid

flowchart TD

  A[Java HTTP client] --> B[JSSE]

  B --> C[TrustManager]

  B --> D[KeyManager]

  C --> E[Truststore]

  D --> F[Keystore]

  B --> G[TLS protocol/cipher policy]

  B --> H[Hostname verifier]

```

| Компонент        | За что отвечает                                           |
| ---------------- | --------------------------------------------------------- |
| Truststore       | кому доверяем как CA/server issuer                        |
| Keystore         | какой client certificate/private key предъявляем при mTLS |
| TrustManager     | проверяет certificate chain                               |
| KeyManager       | выбирает client cert                                      |
| HostnameVerifier | проверяет hostname против SAN                             |
| `java.security`  | disabled algorithms, protocol/cipher policy               |

Частые JVM properties:

```bash

-Djavax.net.ssl.trustStore=/etc/ssl/my-truststore.p12

-Djavax.net.ssl.trustStorePassword=changeit

-Djavax.net.ssl.trustStoreType=PKCS12

-Djavax.net.ssl.keyStore=/etc/ssl/client-keystore.p12

-Djavax.net.ssl.keyStorePassword=changeit

-Djavax.net.ssl.keyStoreType=PKCS12

-Djavax.net.debug=ssl,handshake

```

Для Java 17/21 лучше предпочитать PKCS12:

```bash

keytool -importcert \

  -alias example-ca \

  -file ca.pem \

  -keystore truststore.p12 \

  -storetype PKCS12

```

Проверка truststore:

```bash

keytool -list -v -keystore truststore.p12 -storetype PKCS12

```

> [!danger] Senior Java TLS point

> `curl` использует OS/curl CA store, а Java использует JVM truststore. Поэтому «curl работает, Java нет» часто означает не network issue, а Java truststore/hostname/protocol policy issue.

---

## Java TLS debug

Включить debug:

```bash

JAVA_TOOL_OPTIONS="-Djavax.net.debug=ssl,handshake" java -jar app.jar

```

В Kubernetes:

```yaml

env:

  - name: JAVA_TOOL_OPTIONS

    value: "-Djavax.net.debug=ssl,handshake"

```

Что искать:

| Debug output                               | Возможный смысл                              |
| ------------------------------------------ | -------------------------------------------- |
| `ClientHello`                              | Java дошла до TLS handshake                  |
| `server_name`                              | SNI отправляется                             |
| `Certificate chain`                        | сервер прислал certificate                   |
| `PKIX path building failed`                | Java не доверяет chain                       |
| `No subject alternative DNS name matching` | hostname не совпал с SAN                     |
| `Received fatal alert: handshake_failure`  | server отверг negotiation/client cert/cipher |
| `No available authentication scheme`       | mTLS/client cert issue                       |
| `Remote host terminated the handshake`     | server/proxy разорвал handshake              |

Типовая ошибка:

```text

javax.net.ssl.SSLHandshakeException: PKIX path building failed:

sun.security.provider.certpath.SunCertPathBuilderException:

unable to find valid certification path to requested target

```

Значит:

- server certificate chain не ведёт к trusted CA в JVM truststore;

- missing intermediate;

- private CA не импортирован;

- Java image имеет старый/не тот cacerts;

- приложение использует custom truststore без нужного CA.

---

## Linux vs container vs Kubernetes network namespace

То, что работает на node, не обязано работать в container.

```mermaid

flowchart TD

  A[Host namespace] --> B[Container namespace]

  B --> C[Pod network namespace]

  C --> D[CNI]

  D --> E[Kubernetes Service routing]

  D --> F[NetworkPolicy]

```

Сравнивай из правильного места:

```bash

# На node

curl -v https://api.example.com/health



# Из Pod

kubectl exec deploy/orders-api -- curl -v https://api.example.com/health



# Из временного debug Pod

kubectl run netshoot --rm -it --image=nicolaka/netshoot -- bash

```

Внутри Pod проверь:

```bash

ip addr

ip route

cat /etc/resolv.conf

getent hosts api.example.com

curl -v https://api.example.com/health

openssl s_client -connect api.example.com:443 -servername api.example.com

```

> [!tip] Senior-приём

> Всегда проверяй из того же network namespace и того же runtime окружения, где падает приложение. Host-level `curl` может быть ложноположительным.

---

## TCP states for debugging

```bash

ss -tan

```

| State        | Что значит                           | Типичный вывод                    |
| ------------ | ------------------------------------ | --------------------------------- |
| `LISTEN`     | локальный процесс слушает порт       | server side OK at socket level    |
| `SYN-SENT`   | отправили SYN, ждём SYN-ACK          | remote/firewall/drop/route issue  |
| `SYN-RECV`   | получили SYN, отправили SYN-ACK      | possible backlog/load issue       |
| `ESTAB`      | connection established               | TCP OK                            |
| `FIN-WAIT-*` | graceful close in progress           | normal or slow close              |
| `TIME-WAIT`  | connection recently closed           | normal, but high count can matter |
| `CLOSE-WAIT` | remote closed, app не закрыла socket | application leak                  |

Найти много `CLOSE-WAIT`:

```bash

ss -tan state close-wait | wc -l

```

Много `CLOSE-WAIT` обычно значит: remote закрыл соединение, но локальное приложение не закрыло socket. Это часто bug в application/client pool.

Много `TIME-WAIT` не всегда проблема. Это нормальная часть TCP lifecycle, но при коротких соединениях и высокой RPS может указывать на отсутствие connection reuse/keep-alive.

---

## Packet capture with tcpdump

`tcpdump` нужен, когда logs и curl недостаточны.

Базово:

```bash

sudo tcpdump -i any host api.example.com

```

По IP/port:

```bash

sudo tcpdump -i any host 203.0.113.10 and port 443

```

Сохранить в pcap:

```bash

sudo tcpdump -i any -w capture.pcap host 203.0.113.10 and port 443

```

Только SYN/SYN-ACK:

```bash

sudo tcpdump -i any 'tcp[tcpflags] & (tcp-syn) != 0 and host 203.0.113.10'

```

DNS:

```bash

sudo tcpdump -i any port 53

```

Что можно увидеть:

| Packet pattern                     | Вывод                                     |
| ---------------------------------- | ----------------------------------------- |
| SYN уходит, SYN-ACK не приходит    | remote drop/firewall/route/security group |
| SYN, SYN-ACK, ACK есть             | TCP connected                             |
| TLS ClientHello уходит, ответа нет | TLS/proxy/firewall middlebox issue        |
| TLS Alert приходит                 | TLS policy/cert/client cert issue         |
| RST от remote                      | remote actively rejects/close             |
| ICMP fragmentation needed          | MTU/path MTU issue                        |

> [!warning] TLS payload encrypted

> `tcpdump` покажет handshake metadata, TCP behavior и packet-level проблемы, но application HTTP body внутри TLS не увидишь без key logging/termination point.

---

## MTU and fragmentation issues

MTU issues часто выглядят как random timeout: маленький request работает, большой — висит.

Проверка path MTU:

```bash

ping -M do -s 1472 api.example.com

ping -M do -s 1400 api.example.com

```

Для IPv4 Ethernet часто:

```text

1500 MTU - 20 IP header - 8 ICMP header = 1472 payload

```

Симптомы:

- TCP connect проходит;

- TLS handshake может зависать на больших certificate chains;

- маленький `curl` работает, большой upload/download ломается;

- внутри overlay network/Kubernetes хуже, чем на host;

- VPN/VXLAN/Geneve уменьшают effective MTU.

Проверки:

```bash

ip link show

tracepath api.example.com

```

Production fix:

- согласовать MTU между nodes/CNI/VPN/cloud network;

- включить MSS clamping на gateway, если нужно;

- проверить CNI docs и cloud load balancer behavior.

---

## Proxies and environment variables

В Linux/container окружении HTTP-клиенты могут автоматически использовать proxy:

```bash

env | grep -i proxy

```

Типовые переменные:

```text

HTTP_PROXY

HTTPS_PROXY

NO_PROXY

http_proxy

https_proxy

no_proxy

```

Для Kubernetes часто критичен `NO_PROXY`:

```text

NO_PROXY=localhost,127.0.0.1,.svc,.cluster.local,10.0.0.0/8,192.168.0.0/16

```

Проблема: приложение пытается ходить к internal service через corporate proxy.

Проверка:

```bash

curl -v https://orders-api.default.svc.cluster.local

curl -v --noproxy '*' https://orders-api.default.svc.cluster.local

```

> [!warning] Java nuance

> Java не всегда ведёт себя как curl с proxy env vars. Многие Java clients используют JVM properties, application config или собственную proxy-конфигурацию.

---

## HTTP/2, ALPN and TLS

HTTP/2 поверх TLS обычно договаривается через ALPN.

Проверить:

```bash

curl -v --http2 https://api.example.com/health

openssl s_client -connect api.example.com:443 -servername api.example.com -alpn h2

```

Симптомы:

- HTTP/1.1 работает, HTTP/2 нет;

- gRPC ломается, REST работает;

- Ingress/load balancer не поддерживает h2 upstream/downstream как ожидается;

- ALPN negotiation не выбирает `h2`;

- TLS termination переводит HTTP/2 client side в HTTP/1.1 upstream.

Для gRPC особенно важно:

- HTTP/2;

- correct ALPN;

- no broken proxy buffering;

- правильные timeouts;

- keepalive settings;

- max message size.

---

## mTLS debugging

mTLS = mutual TLS: server проверяет client certificate, а client проверяет server certificate.

```mermaid

sequenceDiagram

  participant Client

  participant Server

  Client->>Server: ClientHello + SNI

  Server->>Client: Server certificate

  Server->>Client: CertificateRequest

  Client->>Server: Client certificate

  Client->>Server: CertificateVerify

  Server->>Server: Verify client cert against trusted CA/policy

  Server->>Client: Finished or TLS alert

```

Проверка через curl:

```bash

curl -v \

  --cert ./client.crt \

  --key ./client.key \

  --cacert ./server-ca.pem \

  https://mtls.example.com/secure

```

Проверка через OpenSSL:

```bash

openssl s_client \

  -connect mtls.example.com:443 \

  -servername mtls.example.com \

  -cert ./client.crt \

  -key ./client.key \

  -CAfile ./server-ca.pem \

  -state -msg

```

Типовые ошибки:

| Ошибка                                  | Вероятная причина                           |
| --------------------------------------- | ------------------------------------------- |
| server asks for cert, client sends none | client cert not configured                  |
| `bad certificate`                       | cert not trusted / wrong EKU / expired      |
| `unknown ca`                            | server не доверяет client cert issuer       |
| `handshake_failure`                     | policy/cipher/protocol/client cert mismatch |
| works with curl, fails in Java          | keystore/key password/alias/chain issue     |

Java mTLS properties:

```bash

-Djavax.net.ssl.keyStore=/etc/tls/client.p12

-Djavax.net.ssl.keyStorePassword=changeit

-Djavax.net.ssl.keyStoreType=PKCS12

-Djavax.net.ssl.trustStore=/etc/tls/truststore.p12

-Djavax.net.ssl.trustStorePassword=changeit

-Djavax.net.debug=ssl,handshake

```

---

## Common TLS errors

| Error                                    | Где видно         | Частая причина                  | Что проверить                       |
| ---------------------------------------- | ----------------- | ------------------------------- | ----------------------------------- |
| `PKIX path building failed`              | Java              | CA/intermediate не в truststore | chain, truststore, custom CA        |
| `certificate has expired`                | curl/OpenSSL/Java | expired cert                    | `openssl x509 -dates`               |
| `hostname mismatch`                      | curl/Java         | SAN не содержит hostname        | SAN, SNI, URL hostname              |
| `unable to get local issuer certificate` | OpenSSL/curl      | missing CA/intermediate         | chain, CA bundle                    |
| `wrong version number`                   | OpenSSL           | TLS to non-TLS port             | port/protocol/Ingress backend       |
| `handshake_failure`                      | Java/OpenSSL      | cipher/protocol/mTLS policy     | TLS version, cert, server logs      |
| `no shared cipher`                       | server/OpenSSL    | cipher mismatch                 | security policy/JDK/OpenSSL version |
| `unknown ca`                             | server/client     | peer cert signed by unknown CA  | trust config both sides             |
| `bad certificate`                        | server/client     | invalid client/server cert      | EKU, expiry, chain                  |
| `Remote host terminated the handshake`   | Java              | server/proxy closed             | server logs, SNI, mTLS, protocol    |

---

## Ingress / Load Balancer TLS termination

TLS может завершаться в разных местах:

```mermaid

flowchart LR

  A[Client] -->|TLS| B[Cloud Load Balancer]

  B -->|HTTP or TLS| C[Ingress Controller]

  C -->|HTTP or TLS| D[Service]

  D --> E[Pod]

```

Варианты:

| Pattern           | Что происходит                           | Риски                                    |
| ----------------- | ---------------------------------------- | ---------------------------------------- |
| TLS at LB         | LB terminates TLS, Ingress receives HTTP | lost client cert unless forwarded safely |
| TLS at Ingress    | Ingress terminates TLS                   | cert/SNI/Ingress config issues           |
| TLS passthrough   | TLS goes to backend Pod                  | harder routing/observability             |
| Re-encrypt        | TLS client->Ingress and Ingress->backend | two separate TLS configs                 |
| Service mesh mTLS | sidecars handle mTLS                     | app may see plaintext locally            |

Debug questions:

- Где именно TLS termination?

- Кто владеет certificate?

- Кто проверяет client certificate?

- Какой Host/SNI приходит?

- Есть ли re-encryption upstream?

- Что видит application: HTTP или HTTPS?

- Есть ли `X-Forwarded-Proto` / `Forwarded` headers?

---

## Production debugging playbooks

### 1. DNS failure

Symptom:

```text

java.net.UnknownHostException: api.example.com

curl: (6) Could not resolve host: api.example.com

```

Проверки:

```bash

cat /etc/resolv.conf

getent hosts api.example.com

dig api.example.com

resolvectl query api.example.com

```

В Kubernetes:

```bash

kubectl exec deploy/orders-api -- cat /etc/resolv.conf

kubectl exec deploy/orders-api -- getent hosts api.example.com

kubectl logs -n kube-system deploy/coredns

```

Типовые причины:

- CoreDNS unavailable/overloaded;

- wrong DNS server;

- wrong search domain;

- corporate DNS недоступен из cluster;

- Java DNS cache stale;

- typo in hostname.

---

### 2. TCP timeout

Symptom:

```text

java.net.SocketTimeoutException: Connect timed out

curl: (28) Failed to connect ... Connection timed out

```

Проверки:

```bash

ip route get 203.0.113.10

ss -tan state syn-sent

curl -v --connect-timeout 3 https://api.example.com/health

sudo tcpdump -i any host 203.0.113.10 and port 443

```

Если SYN уходит, но SYN-ACK не возвращается:

- firewall drop;

- cloud security group;

- Kubernetes NetworkPolicy;

- route/NAT issue;

- remote service down;

- wrong IP from DNS.

---

### 3. Connection refused

Symptom:

```text

java.net.ConnectException: Connection refused

curl: (7) Failed to connect ... Connection refused

```

Проверки на server side:

```bash

ss -lntp | grep 8080

curl -v http://127.0.0.1:8080/actuator/health

```

В Kubernetes:

```bash

kubectl get svc,endpointslices,pods -l app=orders-api

kubectl describe svc orders-api

kubectl get pod -l app=orders-api -o wide

kubectl logs deploy/orders-api

```

Причины:

- приложение не слушает порт;

- Service `targetPort` не совпадает с container port;

- Pod не Ready;

- Ingress отправляет на неправильный service/port;

- process crashed.

---

### 4. TLS trust failure in Java only

Symptom:

```text

javax.net.ssl.SSLHandshakeException: PKIX path building failed

```

Проверки:

```bash

curl -v https://api.example.com/health

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts

keytool -list -keystore $JAVA_HOME/lib/security/cacerts | grep -i example

```

Java debug:

```bash

JAVA_TOOL_OPTIONS="-Djavax.net.debug=ssl,handshake" java -jar app.jar

```

Root directions:

- import private CA into JVM truststore;

- mount correct truststore into container;

- include intermediate CA on server;

- update base image/JDK CA bundle;

- avoid overriding default truststore with incomplete custom truststore.

---

### 5. SNI/certificate mismatch

Symptom:

```text

SSL: no alternative certificate subject name matches target host name

No subject alternative DNS name matching api.example.com found

```

Проверки:

```bash

openssl s_client -connect api.example.com:443 -showcerts

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts

curl -v --resolve api.example.com:443:203.0.113.10 https://api.example.com/health

```

Если без `-servername` cert один, а с `-servername` другой — endpoint зависит от SNI.

Fix:

- использовать URL с правильным hostname;

- не ходить по IP вместо DNS name;

- настроить SNI in custom client;

- исправить Ingress TLS hosts/secret mapping;

- добавить SAN в certificate.

---

## Senior answer (30-60 секунд на собесе)

Linux networking/TLS debugging я делаю послойно. Сначала проверяю DNS: `dig` или `getent hosts`. Потом route: `ip route get`. Потом TCP connectivity: `curl -v`, `nc`, `ss`, при необходимости `tcpdump`, чтобы понять, есть ли SYN/SYN-ACK или connection refused/timeout.

Если TCP работает, перехожу к TLS: `curl -v` и `openssl s_client -connect host:443 -servername host -showcerts`. Проверяю SNI, certificate chain, expiry, SAN/hostname, TLS version, cipher, ALPN и mTLS client certificate. Для Java отдельно проверяю JVM truststore/keystore и включаю `-Djavax.net.debug=ssl,handshake`, потому что curl может использовать OS CA store, а Java — свой truststore.

Главное — не смешивать уровни. DNS failure, TCP timeout, TLS handshake failure и HTTP 502 — это разные классы проблем с разными владельцами и разными fix-ами.

---

## Production case

Симптом: после перевода `payments-api` на новый корпоративный CA Java-сервис `orders-api` начал падать при вызове HTTPS endpoint. Внутри Pod `curl https://payments.company.local/health` возвращал `200`, но приложение на Spring Boot падало:

```text

javax.net.ssl.SSLHandshakeException: PKIX path building failed:

sun.security.provider.certpath.SunCertPathBuilderException:

unable to find valid certification path to requested target

```

Первичная ошибка команды: решили, что «сеть работает, потому что curl работает», и начали искать проблему в бизнес-коде.

Диагностика:

```bash

kubectl exec deploy/orders-api -- curl -v https://payments.company.local/health

kubectl exec deploy/orders-api -- openssl s_client \

  -connect payments.company.local:443 \

  -servername payments.company.local \

  -showcerts

```

`curl` проходил, потому что container image имел обновлённый OS CA bundle. Но Java-приложение запускалось с custom truststore:

```yaml

env:

  - name: JAVA_TOOL_OPTIONS

    value: >-

      -Djavax.net.ssl.trustStore=/etc/java/truststore/custom.p12

      -Djavax.net.ssl.trustStorePassword=changeit

      -Djavax.net.ssl.trustStoreType=PKCS12

```

Проверили truststore:

```bash

kubectl exec deploy/orders-api -- keytool -list \

  -keystore /etc/java/truststore/custom.p12 \

  -storetype PKCS12

```

Root cause: custom Java truststore был создан год назад и содержал старый corporate root CA, но не содержал новый intermediate CA. OS CA store был обновлён, JVM custom truststore — нет.

Fix:

```bash

keytool -importcert \

  -alias company-new-intermediate \

  -file company-new-intermediate.pem \

  -keystore custom.p12 \

  -storetype PKCS12

```

После обновления Kubernetes Secret с truststore сделали rollout:

```bash

kubectl rollout restart deployment/orders-api

kubectl rollout status deployment/orders-api --timeout=5m

```

Что добавили после инцидента:

- runbook: при TLS issue сравнивать `curl`, `openssl` и Java truststore;

- alert на срок действия certificates;

- CI check truststore contents;

- отказ от полного override JVM truststore там, где достаточно добавить CA к default;

- smoke test, который делает реальный HTTPS call из Java, а не только `curl`;

- documentation: кто владеет corporate CA и как проходит rotation.

---

## Что упускают на Middle, но обязаны знать на Senior

1. `curl works` не доказывает, что Java работает. Разные CA stores, SNI behavior, HTTP client settings, proxy settings и TLS policies.

2. `connection refused` и `timeout` — разные симптомы. Refused обычно значит destination reachable, но порт закрыт/rejected. Timeout значит packet drop/no answer.

3. SNI и hostname verification — не одно и то же. SNI выбирает certificate на server side; hostname verification проверяет certificate на client side.

4. Missing intermediate CA может ломать Java/container, даже если браузер работает из-за cache.

5. TCP success не значит TLS success, а TLS success не значит HTTP success.

6. В Kubernetes проверять надо из Pod network namespace, а не только с node или laptop.

7. mTLS требует две trust-модели: client trusts server и server trusts client.

8. `-k`/disable verification — diagnostic shortcut, не production fix.

9. ALPN/HTTP2 важен для gRPC и может ломаться на proxy/Ingress/LB.

10. MTU/path MTU проблемы часто выглядят как random TLS timeout, особенно в overlay/VPN/cloud network.

---

## Типичные ошибки и антипаттерны

### 1. Диагностировать HTTPS без SNI

Плохо:

```bash

openssl s_client -connect api.example.com:443

```

Лучше:

```bash

openssl s_client -connect api.example.com:443 -servername api.example.com

```

Почему: без SNI сервер может вернуть default certificate.

---

### 2. Проверять IP вместо hostname

Плохо:

```bash

curl -v https://203.0.113.10/health

```

Лучше:

```bash

curl -v --resolve api.example.com:443:203.0.113.10 https://api.example.com/health

```

Почему: hostname нужен для SNI, Host header и certificate SAN verification.

---

### 3. Лечить TLS через `-k`

Плохо:

```bash

curl -k https://api.example.com

```

Как production fix — недопустимо.

Нормальная диагностика:

```bash

curl -v https://api.example.com

curl -vk https://api.example.com

openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts

```

Если `-k` помогает, проблема почти точно в trust/hostname/cert validation.

---

### 4. Считать, что Java использует системный CA bundle

Плохо: обновить `/etc/ssl/certs`, но приложение использует custom truststore.

Проверить:

```bash

ps aux | grep java | grep trustStore

printenv | grep JAVA_TOOL_OPTIONS

keytool -list -keystore /path/to/truststore.p12 -storetype PKCS12

```

---

### 5. Debug из неправильного места

Плохо:

```bash

curl -v https://api.example.com

# с ноутбука разработчика

```

Лучше:

```bash

kubectl exec deploy/orders-api -- curl -v https://api.example.com

```

Ещё лучше — из того же image/container, если там есть tools, или через debug container.

---

### 6. Игнорировать proxy env

Плохо:

```bash

curl -v https://internal-service.default.svc.cluster.local

```

И не проверить, что request ушёл через proxy.

Лучше:

```bash

env | grep -i proxy

curl -v --noproxy '*' https://internal-service.default.svc.cluster.local

```

---

### 7. Смешивать TLS termination points

Плохо: менять certificate в backend Pod, когда TLS terminating на Ingress.

Проверить:

```bash

kubectl describe ingress app

kubectl get secret tls-secret -o yaml

kubectl logs deploy/ingress-nginx-controller -n ingress-nginx

```

Вопросы:

- TLS terminates at LB, Ingress or Pod?

- есть ли re-encryption?

- кто предъявляет certificate client-у?

---

## Практика руками

1. Подними локальный HTTPS server с self-signed certificate и проверь `curl`, `curl -k`, `openssl s_client`. Проверяемый результат: без trusted CA validation падает, с `-k` проходит.

2. Создай CA, подпиши server certificate с SAN `api.local`, добавь CA в truststore и проверь Java HTTP client. Проверяемый результат: Java проходит только после импорта CA.

3. Проверь разницу SNI: настроить nginx с двумя server blocks и разными certificates. Проверяемый результат: `openssl s_client` без `-servername` и с `-servername` возвращает разные certs.

4. В Docker container проверь `curl` и Java against same endpoint. Проверяемый результат: можно воспроизвести ситуацию `curl works, Java fails`, если JVM truststore неполный.

5. В Kubernetes запусти debug Pod и проверь DNS, route, curl, openssl до Service и внешнего endpoint. Проверяемый результат: диагностика идёт из cluster network namespace.

6. Сломай Service `targetPort` и покажи разницу между `connection refused`, `endpoints empty`, `readiness false` и `TLS error`.

7. Настрой mTLS server и проверь `curl` без client cert и с client cert. Проверяемый результат: без cert handshake или request падает, с cert проходит.

8. Используй `tcpdump` для наблюдения SYN/SYN-ACK и TLS ClientHello. Проверяемый результат: видно, где заканчивается TCP и начинается TLS.

---

## Interview questions

1. Как ты диагностируешь `Connection timed out` при вызове HTTPS API из Java-сервиса?

2. Чем `connection refused` отличается от `timeout`?

3. Почему `curl` может работать, а Java — падать с `PKIX path building failed`?

4. Что такое SNI и зачем он нужен?

5. Чем SNI отличается от hostname verification?

6. Как проверить certificate chain через OpenSSL?

7. Что значит `unable to get local issuer certificate`?

8. Почему missing intermediate CA может ломать production?

9. Как включить TLS debug в Java?

10. Как debug-ить mTLS?

11. Что такое ALPN и почему он важен для HTTP/2/gRPC?

12. Как проверить, где заканчивается TLS: на LB, Ingress или Pod?

13. Почему `curl -k` нельзя считать fix-ом?

14. Как проверить route до endpoint в Linux?

15. Когда нужен `tcpdump`?

16. Как MTU issue может выглядеть как TLS timeout?

17. Что такое `CLOSE-WAIT` и почему это может быть application bug?

18. Как proxy variables могут ломать internal service calls?

19. Чем truststore отличается от keystore?

20. Как безопасно обновлять corporate CA для Java сервисов?

---

## 50 follow-up questions

1. Что делает `ip route get`?

2. Почему `ip route` недостаточно, а `ip route get` полезнее?

3. Как проверить, какой process слушает port?

4. Что означает `SYN-SENT` в `ss`?

5. Что означает `CLOSE-WAIT`?

6. Почему много `TIME-WAIT` не всегда проблема?

7. Чем `dig` отличается от `getent hosts`?

8. Почему Java DNS cache может держать старый IP?

9. Что такое split-horizon DNS?

10. Что такое `ndots` в Kubernetes `/etc/resolv.conf`?

11. Как CoreDNS может влиять на latency?

12. Что значит `connection refused`?

13. Что значит `connection timed out`?

14. Почему timeout сложнее диагностировать, чем refused?

15. Как tcpdump показывает TCP handshake?

16. Как увидеть TLS ClientHello?

17. Почему TLS payload не виден в tcpdump?

18. Что такое SNI?

19. Что будет, если не передать SNI?

20. Что такое SAN в сертификате?

21. Почему CN уже недостаточно как основной механизм hostname matching?

22. Что такое certificate chain?

23. Что такое intermediate CA?

24. Почему браузер может доверять cert, а Java нет?

25. Где Java хранит default truststore?

26. Чем truststore отличается от keystore?

27. Что такое PKCS12?

28. Что делает `keytool -importcert`?

29. Почему custom truststore может сломать доверие к публичным CA?

30. Что значит `PKIX path building failed`?

31. Как включить `javax.net.debug`?

32. Почему debug TLS logs нельзя постоянно держать включёнными в prod?

33. Что такое mTLS?

34. Кто проверяет client certificate при mTLS?

35. Что такое Extended Key Usage?

36. Почему server certificate и client certificate имеют разные usage expectations?

37. Что такое ALPN?

38. Почему gRPC требует HTTP/2?

39. Как проверить HTTP/2 через curl?

40. Что такое TLS termination?

41. Чем TLS passthrough отличается от TLS termination?

42. Что такое re-encryption?

43. Как Ingress выбирает TLS certificate?

44. Почему Host header важен?

45. Почему URL по IP может ломать TLS?

46. Что такое `NO_PROXY`?

47. Почему corporate proxy может ломать Kubernetes internal traffic?

48. Как MTU влияет на TLS handshake?

49. Как отличить network issue от application issue?

50. Как объяснить весь путь HTTPS request от Java client до remote server?

---

## Шпаргалка на 30 секунд

- Debug по слоям: DNS → route → TCP → TLS → HTTP → app.

- `ip route get <ip>` показывает реальное routing decision.

- `ss -lntp` показывает listeners, `ss -tan state syn-sent` показывает connect timeout candidates.

- `curl -v` показывает DNS/TCP/TLS/HTTP в одном выводе.

- `openssl s_client -connect host:443 -servername host -showcerts` — главный TLS debug.

- SNI выбирает certificate; hostname verification проверяет certificate.

- `curl works, Java fails` часто значит JVM truststore/keystore/protocol issue.

- `-k` только для диагностики, не fix.

- mTLS = server cert + client cert, две стороны trust.

- В Kubernetes проверяй из Pod/debug container, не только с laptop/node.

---

## Что почитать дальше

1. [Linux man-pages — ip(8)](https://man7.org/linux/man-pages/man8/ip.8.html) — официальный reference по `ip`, interfaces, routes и network objects.

2. [Linux man-pages — tcpdump(1)](https://man7.org/linux/man-pages/man1/tcpdump.1.html) — reference по packet capture и фильтрам.

3. [OpenSSL Docs — openssl-s_client](https://docs.openssl.org/3.0/man1/openssl-s_client/) — официальный manual по TLS client diagnostic tool.

4. [OpenSSL Docs — verify](https://docs.openssl.org/1.1.1/man1/verify/) — проверка certificate chains.

5. [Everything curl — Verbose](https://ec.haxx.se/usingcurl/verbose/index.html) — как читать `curl -v`.

6. [curl docs — SSL CA Certificates](https://curl.se/docs/sslcerts.html) — как curl проверяет TLS certificates и CA store.

7. [Everything curl — Verifying server certificates](https://everything.curl.dev/usingcurl/tls/verify.html) — понятное объяснение certificate verification.

8. [Oracle Java 21 — JSSE Reference Guide](https://docs.oracle.com/en/java/javase/21/security/java-secure-socket-extension-jsse-reference-guide.html) — официальный Java TLS/SSL reference.

9. [Oracle JDK 21 Release Notes — javax.net.debug logging](https://www.oracle.com/java/technologies/javase/21all-relnotes.html) — изменения в TLS debug logging behavior.

10. [Kubernetes Docs — Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) — диагностика Kubernetes Service networking.

11. [Kubernetes Docs — Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/) — debug containers и troubleshooting внутри Pod.

12. [Kubernetes Docs — DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) — DNS model внутри Kubernetes.

13. [Spring Boot Docs — SSL](https://docs.spring.io/spring-boot/reference/features/ssl.html) — SSL bundles и TLS config в Spring Boot.

14. [Spring Boot Docs — RestClient / WebClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html) — HTTP clients и production integration context.

---

## Недостающие смежные темы

- Linux Debugging — CPU, memory, disk, process, systemd, logs и базовая диагностика host.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Debugging|Kubernetes Debugging]] — Pod/Service/Ingress/Event/Probe debugging в cluster.

- [[11_Docker_Kubernetes_DevOps/Kubernetes Deployment Service Ingress|Kubernetes Deployment Service Ingress]] — связь Service/EndpointSlice/Ingress/TLS termination.

- [[11_Docker_Kubernetes_DevOps/Docker Production Images|Docker Production Images]] — CA certificates, non-root images, distroless, debug strategy.

- [[06_Spring_Enterprise/Spring Boot Autoconfiguration|Spring Boot Autoconfiguration]] — как property source и SSL bundles влияют на HTTP clients.

- [[06_Spring_Enterprise/Spring Security JWT OAuth2 OIDC|Spring Security JWT OAuth2 OIDC]] — JWKS endpoints, OAuth2 metadata, TLS trust, mTLS with identity provider.

- Java HTTP Clients — RestTemplate, RestClient, WebClient, Apache HttpClient, timeouts, pool, TLS.

- [[12_Observability_Production/Observability Master Map|Observability Master Map]] — metrics/logs/traces для network/TLS failures.

- [[09_System_Design/API Design|API Design]] — HTTP semantics, status codes, headers, idempotency.

- [[09_System_Design/System Design Master Map|System Design Master Map]] — reliability, retries, timeouts, degradation и dependency calls.
