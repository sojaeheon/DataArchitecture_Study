# 09. 다중 리더와 리더리스 복제

> 여러 노드가 쓰기를 받으면 가용성과 지역성은 좋아지지만, 동시에 발생한 변경을 합치는 문제가 설계의 중심이 된다.

## 🎯 학습 목표

- 다중 리더 복제가 적합한 상황을 설명한다.
- 동시 쓰기 충돌의 발생 원인과 해결 전략을 비교한다.
- 리더리스 복제의 Quorum 읽기와 쓰기를 계산한다.
- Read Repair와 Hinted Handoff의 역할을 이해한다.
- Quorum만으로 강한 일관성이 보장되지 않는 이유를 설명한다.

## 👑👑 다중 리더 복제

다중 리더 방식에서는 둘 이상의 노드가 쓰기를 받고, 각 Leader의 변경을 다른 Leader에 복제한다.

```mermaid
flowchart LR
    C1[Region A Client] --> L1[Leader A]
    C2[Region B Client] --> L2[Leader B]
    L1 <-->|비동기 복제| L2
    L1 --> F1[Follower A]
    L2 --> F2[Follower B]
```

지역 내부 쓰기는 빠르지만 지역 간 복제가 비동기라면 같은 데이터를 양쪽에서 동시에 바꿀 수 있다.

### 적합한 사례

- 여러 Data Center에서 낮은 지연으로 쓰기를 받아야 하는 서비스
- 지역 간 Network 단절 중에도 쓰기를 계속해야 하는 시스템
- 여러 Device가 Offline 상태에서 수정 후 동기화하는 애플리케이션
- 여러 사용자가 동시에 편집하는 협업 도구

단일 지역 시스템에 단순히 Leader 수를 늘리는 것은 이점보다 충돌 복잡성을 키울 수 있다.

## ⚠️ 다중 리더의 핵심 문제

### 쓰기 충돌

두 Leader가 같은 값을 독립적으로 수정하면 어떤 값이 최종 상태인지 결정해야 한다.

```text
Leader A: title = "분산 시스템"
Leader B: title = "데이터 시스템"
```

충돌을 즉시 발견하지 못하고 복제 시점에 알게 되므로 응답 후에 해결이 필요할 수 있다.

### 제약 조건

Auto Increment Key, Unique Constraint, Foreign Key를 여러 Leader가 독립적으로 검사하면 각각은 유효하지만 합친 결과가 잘못될 수 있다.

### Network Partition

지역 간 연결이 끊겨도 각 Leader가 쓰기를 받으면 가용성은 유지되지만, 연결 복구 후 더 많은 충돌을 병합해야 한다.

## 🧩 충돌 해결 전략

### 사용자 개입

자동으로 합치기 어려운 업무 데이터는 여러 Version을 보여주고 사용자가 선택하게 한다.

- 복잡한 의미를 사람이 판단할 수 있다.
- 처리가 느리고 자동화하기 어렵다.
- 사용자에게 내부 복제 문제를 과도하게 노출할 수 있다.

### Last Write Wins

Timestamp 또는 Version이 가장 큰 쓰기만 남긴다.

- 구현이 단순하고 하나의 결과로 수렴하기 쉽다.
- Clock이 정확하지 않으면 실제 순서와 다르게 판단한다.
- 더 중요한 변경이 조용히 덮어써져 데이터가 유실될 수 있다.

LWW는 손실을 허용할 수 있고 최신 값의 정의가 명확한 Cache나 상태에 더 적합하다.

### 사용자 정의 병합

업무 규칙으로 값을 합친다.

```text
동시 입금: balance = 기존값 + 입금A + 입금B
```

도메인 의미를 보존할 수 있지만 연산의 결합 순서와 중복 적용을 고려해야 한다.

### CRDT

Conflict-free Replicated Data Type은 여러 Replica의 변경을 순서와 관계없이 병합해 같은 상태로 수렴하도록 설계된 자료구조다.

- Counter, Set, Map 등 특정 자료구조에 적용할 수 있다.
- 수학적으로 병합 가능하도록 연산과 Metadata를 설계한다.
- 모든 업무 규칙을 CRDT로 자연스럽게 표현할 수 있는 것은 아니다.

### Operational Transformation

협업 편집에서 동시 작업의 위치를 변환해 각 Replica가 같은 문서 상태에 도달하도록 한다.

- Text 편집처럼 순서와 위치가 중요한 작업에 활용된다.
- 구현과 검증이 복잡하고 중앙 조정 방식에 따라 특성이 달라진다.

### Version Vector

각 Replica 또는 Writer가 관찰한 Version을 Vector로 기록한다.

- 한 Version이 다른 Version보다 앞서는지 판단할 수 있다.
- 어느 쪽도 포함하지 않으면 동시 변경으로 판단한다.
- Writer 수가 많으면 Metadata가 커지고 관리가 복잡해질 수 있다.

### 충돌 회피

특정 데이터의 모든 쓰기를 같은 Leader로 Routing해 충돌 자체를 줄인다.

- 사용자, 계정, 지역별 Home Leader를 정할 수 있다.
- 해당 Leader 장애 시 Routing 변경과 재할당이 필요하다.
- 동일 데이터에 대한 다중 지역 쓰기 이점이 줄어든다.

| 전략 | 데이터 손실 | 자동화 | 적합한 상황 |
| --- | --- | --- | --- |
| LWW | 가능 | 높음 | 손실 허용 상태, Cache |
| 사용자 선택 | 판단에 따라 | 낮음 | 의미가 복잡한 문서 |
| 업무 병합 | 규칙에 따라 방지 | 중간 | 합산 등 명확한 도메인 규칙 |
| CRDT | 지원 연산에서 방지 | 높음 | Counter, Set, 협업 상태 |
| OT | 편집 의도 보존 목표 | 높음 | 실시간 문서 편집 |
| 충돌 회피 | 발생 빈도 감소 | 높음 | 데이터별 담당 Leader 지정 가능 |

## 🌐 리더리스 복제

리더리스 방식에는 고정된 Leader가 없다. Client 또는 Coordinator가 여러 Replica에 직접 읽기와 쓰기를 요청한다.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A
    participant B as Replica B
    participant D as Replica C
    C->>A: Write v2
    C->>B: Write v2
    C->>D: Write v2
    A-->>C: Ack
    B-->>C: Ack
    Note over C: W=2 충족
```

하나의 Leader 장애가 전체 쓰기를 막지는 않지만 Replica가 서로 다른 Version을 가질 수 있다.

## 🔢 Quorum 읽기와 쓰기

- `N`: 전체 Replica 수
- `W`: 쓰기 성공에 필요한 Replica 수
- `R`: 읽기 응답에 필요한 Replica 수

일반적으로 `R + W > N`이면 읽기 Replica 집합과 최신 쓰기 Replica 집합이 최소 하나 이상 겹친다.

```text
N = 3, W = 2, R = 2
R + W = 4 > 3
```

### 선택의 영향

| 설정 | 장점 | 단점 |
| --- | --- | --- |
| 큰 `W`, 작은 `R` | 읽기가 빠를 수 있음 | 쓰기 가용성과 지연에 불리 |
| 작은 `W`, 큰 `R` | 쓰기가 빠를 수 있음 | 읽기 비용 증가 |
| `W=1`, `R=1` | 낮은 지연과 높은 가용성 | 오래된 값과 충돌 위험 증가 |

읽을 때 여러 Version 중 최신 또는 인과적으로 우세한 값을 선택하고 동시 Version은 병합해야 한다.

## 🛠️ 불일치 복구

### Read Repair

읽기 요청에서 Replica들의 Version을 비교하고 오래된 Replica에 최신 값을 다시 쓴다.

- 자주 읽는 데이터는 빠르게 복구된다.
- 거의 읽지 않는 데이터의 불일치는 오래 남을 수 있다.

### Anti-entropy

Background Process가 Replica의 데이터 범위를 비교해 누락된 값을 동기화한다.

- 읽히지 않는 데이터도 복구할 수 있다.
- 복구가 즉시 완료되지는 않으며 Network와 Disk 비용이 든다.

### Hinted Handoff

목표 Replica가 일시적으로 응답하지 않으면 다른 노드가 변경을 대신 보관하고 복구 후 전달한다.

- 장애 중 쓰기 가용성을 높인다.
- 원래 Replica 집합 밖에 쓰면 Quorum 교집합 가정이 약해질 수 있다.

## ⚠️ Quorum의 한계

`R + W > N`은 유용한 조건이지만 그 자체로 선형화 가능한 강한 일관성을 보장하지 않는다.

- Sloppy Quorum이 원래 `N` 밖의 노드를 사용할 수 있다.
- 두 쓰기가 동시에 발생하면 하나의 최신 값을 정하기 어렵다.
- 쓰기와 읽기가 겹치면 일부 Replica만 새 값을 가질 수 있다.
- 쓰기 실패 중 일부 Replica에는 값이 남을 수 있다.
- LWW가 잘못된 Clock 때문에 새 값을 버릴 수 있다.
- 장애 복구와 Membership 변경 중 Replica 집합이 달라질 수 있다.

강한 보장이 필요하면 합의, 조건부 쓰기, Transaction 또는 제품이 제공하는 일관성 수준을 별도로 확인해야 한다.

## ⚖️ 복제 모델 비교

| 기준 | 단일 리더 | 다중 리더 | 리더리스 |
| --- | --- | --- | --- |
| 쓰기 진입점 | Leader 하나 | 여러 Leader | 여러 Replica |
| 쓰기 순서 | Leader가 결정 | Leader 간 충돌 가능 | Version 비교 필요 |
| 지역별 쓰기 | Leader 지역 외 지연 | 유리 | 유리 |
| 장애 처리 | Failover | 충돌 병합과 Routing | Quorum과 Repair |
| 구현 복잡성 | 상대적으로 낮음 | 높음 | 높음 |
| 대표 문제 | 복제 지연, Split Brain | 동시 쓰기 충돌 | 오래된 Version, Quorum 설정 |

## ✅ 설계 점검표

- [ ] 여러 위치에서 동시에 쓰기를 받아야 하는 이유가 명확한가?
- [ ] 동일 데이터에 동시 쓰기가 발생할 수 있는가?
- [ ] 충돌을 감지할 Version Metadata가 있는가?
- [ ] 자동 병합이 보존해야 할 업무 의미를 정의했는가?
- [ ] `N`, `R`, `W`가 장애 허용 범위와 맞는가?
- [ ] Read Repair 외에 Background Repair가 있는가?
- [ ] 오래된 값과 동시 Version을 Application이 처리할 수 있는가?
- [ ] Quorum이 제공하지 않는 보장을 별도로 확인했는가?

## ❓ 확인 문제

1. 다중 리더가 단일 리더보다 적합한 대표 상황은 무엇인가?
2. LWW가 충돌을 제거하면서도 데이터 유실을 만들 수 있는 이유는 무엇인가?
3. Version Vector는 동시 쓰기를 어떻게 구분하는가?
4. `N=5`, `W=3`일 때 교집합을 기대하려면 최소 `R`은 얼마인가?
5. `R + W > N`이어도 강한 일관성이 보장되지 않는 이유는 무엇인가?

## 📝 한 줄 정리

> 여러 노드에서 쓰기를 허용하는 순간 복제의 핵심은 복사 자체가 아니라 동시 Version을 감지하고 업무 의미를 보존하며 수렴시키는 일이 된다.
