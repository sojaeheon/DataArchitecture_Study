# 10. 분산 시스템의 실패와 시간

> 분산 시스템에서는 응답이 없다는 사실만으로 상대 노드가 실패했는지, 느린지, 요청을 이미 처리했는지 확정할 수 없다.

## 🎯 학습 목표

- 단일 시스템과 분산 시스템의 실패 차이를 설명한다.
- Network Timeout이 만드는 결과의 불확실성을 이해한다.
- Wall Clock과 Monotonic Clock의 용도를 구분한다.
- Vector Clock으로 인과관계를 표현하는 방식을 이해한다.
- Lease, Leader Election, Fencing Token의 관계를 설명한다.

## 🌩️ 분산 시스템의 기본 가정

단일 컴퓨터는 Hardware가 정상이라면 같은 연산이 대체로 같은 결과를 낸다. Hardware가 완전히 고장 나면 시스템 전체가 중단돼 상태가 비교적 명확하다.

분산 시스템은 일부 노드와 Network만 실패하는 **부분 장애**가 발생한다.

- 요청이 목적지에 도착하지 않을 수 있다.
- 요청은 도착했지만 응답이 유실될 수 있다.
- 노드가 멈춘 것이 아니라 매우 느릴 수 있다.
- 한 관찰자에게는 장애로 보이지만 다른 관찰자에게는 정상일 수 있다.
- 중단된 Process가 나중에 다시 동작할 수 있다.

따라서 시스템은 항상 일부 구성 요소가 실패할 수 있다고 가정하고 설계해야 한다.

## 🧨 장애의 연쇄

작은 외부 장애가 내부 Queue와 Disk를 통해 전체 서비스 장애로 확대될 수 있다.

```mermaid
flowchart LR
    S[외부 저장소 장애] --> Q1[수집기 Queue 증가]
    Q1 --> D1[수집기 Disk 부족]
    D1 --> R[상위 Client 요청 거부]
    R --> Q2[Client Queue 증가]
    Q2 --> D2[Client Disk 부족]
    D2 --> O[전체 서비스 장애]
```

의존 서비스가 멈췄을 때 무제한 Queue와 무제한 재시도는 복구를 돕지 않고 장애를 증폭한다.

필요한 보호 장치:

- Queue 크기와 Disk 사용량 제한
- Backpressure와 Load Shedding
- Circuit Breaker
- Deadline을 포함한 제한된 재시도
- 핵심 경로와 부가 기능의 장애 격리

## 🌐 신뢰할 수 없는 Network

일반적인 Data Center와 Internet은 비동기 Packet Network다. 전용 회선처럼 최대 지연 시간을 보장하지 않는다.

요청 후 응답이 없으면 다음 경우를 구분하기 어렵다.

1. 요청 Packet이 유실됐다.
2. 요청이 Queue에서 대기 중이다.
3. 서버 Process가 멈췄다.
4. 서버가 요청을 처리했다.
5. 응답 Packet만 유실됐다.
6. 응답이 아직 Network에 있다.

Timeout은 실패의 증명이 아니라 **기다리기를 중단하는 Client의 결정**이다.

## ⏱️ Timeout 설계

### 너무 짧은 Timeout

- 느리지만 정상인 요청을 실패로 판단한다.
- 재시도가 원래 요청과 겹쳐 부하가 증가한다.
- Leader Election에서 살아 있는 노드를 중복 Leader로 만들 수 있다.

### 너무 긴 Timeout

- 사용자 응답과 장애 복구가 늦어진다.
- Thread, Connection, Memory 같은 자원을 오래 점유한다.
- 장애 노드로 계속 요청을 보낼 수 있다.

### 실무 원칙

- 실제 응답 시간의 p95, p99 분포를 측정한다.
- 연결 Timeout과 요청 Timeout을 구분한다.
- 여러 하위 호출을 포함하는 전체 Deadline을 전달한다.
- Exponential Backoff와 Jitter로 재시도 동기화를 피한다.
- 작업의 멱등성을 확인하고 재시도한다.
- Server가 이미 처리했을 가능성을 전제로 결과를 설계한다.

```text
retry delay = min(max_delay, base × 2^attempt) + random_jitter
```

자동 Timeout 조정은 관측된 분포 변화에 대응할 수 있지만 장애 시 늘어난 지연을 정상으로 학습하지 않도록 상한과 정책이 필요하다.

## 🔌 TCP와 UDP

- TCP는 순서, 재전송, 흐름 제어를 제공하지만 Application 요청이 한 번만 실행됐다는 의미는 아니다.
- UDP는 낮은 Overhead가 필요한 음성·영상 등에 사용되지만 유실과 순서 처리를 Application이 다뤄야 한다.
- TCP의 Backpressure와 Congestion Control도 Sender 측 지연을 만들 수 있다.

Transport Protocol의 신뢰성과 업무 연산의 정확히 한 번 실행은 서로 다른 문제다.

## 🧪 장애 주입과 신뢰성 검증

운영 장애가 발생하기 전에 Network 지연, Packet Loss, Process 중단, Disk 부족을 의도적으로 주입해 시스템의 반응을 확인할 수 있다.

검증 항목:

- Timeout과 재시도가 예상대로 동작하는가?
- Queue와 Disk가 제한 범위 안에 있는가?
- 장애 노드가 Routing에서 제거되는가?
- 부분 기능 장애가 전체 서비스로 확산되는가?
- 복구 후 중복 처리와 데이터 손상이 없는가?

실험은 영향 범위, 중단 조건, 관측 지표, Rollback 방법을 준비한 뒤 작은 환경부터 수행한다.

## 🕰️ 분산 시스템의 Clock

시간은 Timeout, Cache 만료, Job Scheduling, Rate Limit, Log 분석, Transaction 순서에 사용된다. 하지만 서로 다른 컴퓨터의 Clock은 완전히 같지 않다.

### Wall Clock

날짜와 현재 시각을 표현한다.

- Unix Timestamp와 Calendar 시간에 사용한다.
- NTP 보정이나 관리 작업으로 앞으로 또는 뒤로 이동할 수 있다.
- 서로 다른 노드의 Timestamp를 정확한 Event 순서로 사용하기 어렵다.

### Monotonic Clock

경과 시간을 측정하기 위한 Clock이다.

- 같은 Process 안에서 Timeout과 Duration 측정에 적합하다.
- 값이 한 방향으로 증가한다.
- 절대 시각으로 변환하거나 다른 노드 값과 직접 비교하지 않는다.

| 용도 | 적합한 Clock |
| --- | --- |
| 로그에 실제 시각 기록 | Wall Clock |
| 요청 처리 시간 측정 | Monotonic Clock |
| Cache 만료 대기 시간 | Monotonic Clock |
| 서로 다른 노드 Event 순서 | 물리 Clock만으로 부족 |

## ⚠️ Wall Clock이 틀리는 원인

- 컴퓨터의 Quartz Clock Drift
- NTP 서버 접근 실패 또는 설정 오류
- Network 지연으로 인한 보정 오차
- Leap Second 처리
- Virtual Machine 정지와 재개
- 신뢰할 수 없는 장치에서 전달된 Timestamp

LWW가 Wall Clock Timestamp만 비교하면 나중에 발생한 쓰기가 더 작은 시각을 가져 폐기될 수 있다. Timestamp만으로 동시 쓰기와 인과 순서를 구분할 수도 없다.

## 🔗 인과관계와 Vector Clock

Vector Clock은 각 노드가 관찰한 Event 수를 Vector로 표현한다.

```text
Node A: [2, 0, 0]
Node B가 A의 Event 수신 후 생성: [2, 1, 0]
Node C가 독립적으로 생성:       [0, 0, 1]
```

### 갱신 방법

1. 각 노드는 자신의 원소를 증가시킨다.
2. 메시지에 현재 Vector를 포함한다.
3. 수신 노드는 각 원소의 최댓값으로 병합한다.
4. 자신의 원소를 증가시킨다.

### 비교

- 모든 원소가 작거나 같고 하나 이상 작으면 이전 Event다.
- 모든 원소가 크거나 같고 하나 이상 크면 이후 Event다.
- 일부는 크고 일부는 작으면 두 Event는 동시적이다.

Vector Clock은 정확한 Wall Clock 없이 인과 순서와 동시성을 구분하지만 노드나 Writer 수가 커지면 Metadata 관리 비용이 증가한다.

## 📐 시간의 불확실성 구간

물리 시간을 하나의 정확한 값이 아니라 `가장 이른 시각`과 `가장 늦은 시각`의 구간으로 표현할 수 있다.

```text
[earliest, latest]
```

두 구간이 겹치지 않으면 Event 순서를 확정할 수 있고, 겹치면 순서가 불확실하다. GPS, Atomic Clock, NTP, Network Round Trip 등의 오차를 구간에 반영한다.

Google Spanner의 TrueTime은 이런 불확실성 API를 사용해 Transaction Timestamp와 외부 일관성을 제공한다. 핵심은 Clock이 완벽하다고 가정하는 것이 아니라 **오차 범위를 시스템 설계에 노출하는 것**이다.

## ⏸️ Process Pause

Process는 자신이 인식하지 못한 채 긴 시간 멈출 수 있다.

- JVM의 Stop-the-world GC
- Virtual Machine의 Suspend와 Live Migration
- CPU 자원 경쟁
- Memory Pressure와 Paging
- Disk 또는 Network I/O 대기
- Laptop이나 모바일 장치 절전

Process가 다시 실행될 때 자신이 여전히 Leader이고 Lease가 유효하다고 잘못 판단할 수 있다.

## 🔑 Lease의 위험

Lease는 일정 시간 동안 Resource 소유권을 부여한다. Process가 Lease 만료 전에 갱신했다고 생각해도 갱신 직후 긴 Pause가 발생할 수 있다.

```mermaid
sequenceDiagram
    participant A as Old Leader
    participant L as Lock Service
    participant B as New Leader
    participant S as Storage
    A->>L: Lease 획득
    Note over A: 긴 Process Pause
    L->>B: 만료 후 새 Lease
    B->>S: Write
    Note over A: 실행 재개
    A->>S: 오래된 권한으로 Write
```

Clock 확인만으로는 Pause 중 Lease 만료를 안전하게 막을 수 없다.

## 🚧 Fencing Token

Lock Service가 Lease를 발급할 때마다 단조 증가하는 Token을 함께 준다.

```text
Old Leader token = 33
New Leader token = 34
```

Storage는 지금까지 본 Token보다 작은 요청을 거부한다.

```mermaid
flowchart LR
    O[Old Leader token 33] --> S[(Storage)]
    N[New Leader token 34] --> S
    S -->|34 기록 후| R[33 요청 거부]
```

Fencing이 효과를 가지려면 Lock Service만 Token을 발급해서는 부족하다. 실제 데이터를 변경하는 Storage나 외부 시스템이 Token을 검증해야 한다.

## 🗳️ Leader Election과 Coordination

ZooKeeper 같은 Coordination Service는 순차·임시 Node를 이용해 Leader를 선출할 수 있다.

- 참여자는 순차 Node를 만든다.
- 가장 작은 번호의 Node가 Leader가 된다.
- 각 참여자는 바로 앞 Node만 감시해 알림 폭주를 줄인다.
- Session이 만료되면 임시 Node가 제거되고 다음 후보가 Leader가 된다.

Leader Election은 한 명을 선택하는 과정이고, 오래된 Leader의 쓰기를 막는 것은 Fencing의 역할이다. 두 기능을 함께 설계해야 한다.

## 🧱 견고한 분산 시스템의 구성 요소

- **Quorum:** 여러 노드의 응답을 통해 단일 장애에 의존하지 않는다.
- **Leader와 Lock:** 변경 권한을 조정한다.
- **Fencing Token:** 오래된 소유자의 작업을 거부한다.
- **Checksum과 검증:** 전송 및 저장 데이터 손상을 감지한다.
- **입력 검증:** 잘못된 요청이 전체 시스템으로 퍼지지 않게 한다.
- **다중 시간 소스:** Clock 오차를 감시하고 불확실성을 고려한다.
- **제한된 Queue와 Backpressure:** 의존성 장애의 연쇄를 막는다.
- **관측성과 장애 실험:** 실패 경로가 실제로 작동하는지 검증한다.

## ✅ 설계 점검표

- [ ] 응답이 없을 때 요청 성공 여부가 불확실함을 처리하는가?
- [ ] 재시도할 작업이 멱등하거나 중복 제거가 가능한가?
- [ ] Queue와 Disk 사용량에 명시적인 한도가 있는가?
- [ ] Duration에 Wall Clock이 아닌 Monotonic Clock을 사용하는가?
- [ ] 노드 간 Timestamp를 절대적인 순서로 가정하지 않는가?
- [ ] Process Pause가 Timeout과 Lease에 미치는 영향을 고려했는가?
- [ ] 실제 Resource가 Fencing Token을 검증하는가?
- [ ] Network 지연과 부분 장애를 주입해 복구를 시험했는가?

## ❓ 확인 문제

1. Timeout만으로 상대 노드가 실패했다고 확정할 수 없는 이유는 무엇인가?
2. 무제한 재시도와 Queue가 장애를 확대하는 과정은 무엇인가?
3. 처리 시간을 Wall Clock으로 측정하면 어떤 문제가 생길 수 있는가?
4. Vector Clock은 동시 Event를 어떻게 판별하는가?
5. Lease가 있어도 Fencing Token이 필요한 이유는 무엇인가?

## 📝 한 줄 정리

> 분산 시스템의 안정성은 Network와 Clock, Process가 불확실하다는 사실을 인정하고 오래된 작업과 중복 실행이 데이터를 손상하지 못하도록 경계를 세우는 데서 시작한다.
