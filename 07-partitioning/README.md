# 07. 데이터 파티셔닝

> 파티셔닝은 데이터를 여러 노드에 나누어 확장하는 방법이며, 좋은 파티션 키는 저장량뿐 아니라 요청 부하까지 고르게 분산한다.

## 🎯 학습 목표

- 파티셔닝과 복제의 목적 차이를 설명한다.
- 범위 및 해시 파티셔닝의 장단점을 비교한다.
- Hot Spot이 발생하는 원인과 완화 방법을 이해한다.
- 보조 인덱스의 지역·전역 분할 방식을 비교한다.
- 재균형 전략과 요청 Routing 방식을 설명한다.

## 🧱 파티셔닝과 복제

대규모 데이터셋을 여러 조각으로 나누어 각 노드에 저장하는 것을 파티셔닝 또는 Sharding이라고 한다.

```mermaid
flowchart TB
    D[(전체 데이터)] --> P1[Partition 1]
    D --> P2[Partition 2]
    D --> P3[Partition 3]
    P1 --> N1[Node A]
    P2 --> N2[Node B]
    P3 --> N3[Node C]
```

| 구분 | 목적 | 결과 |
| --- | --- | --- |
| **파티셔닝** | 데이터와 요청 부하를 여러 노드에 분산 | 노드마다 서로 다른 데이터 보유 |
| **복제** | 장애 대응과 읽기 확장 | 같은 데이터의 사본을 여러 노드가 보유 |

실제 분산 데이터베이스는 Partition마다 Replica를 둘 수 있다. 파티셔닝과 복제는 대체 관계가 아니라 함께 사용되는 독립적인 설계 축이다.

## ⚖️ 좋은 분배의 기준

파티션이 고르게 나뉘어야 다음 효과를 얻을 수 있다.

- 노드별 디스크 사용량 균형
- CPU와 Network 부하 분산
- 여러 Partition의 병렬 Query
- 특정 노드 장애의 영향 범위 제한

데이터 개수만 같다고 부하가 균등한 것은 아니다. 특정 Key의 읽기나 쓰기가 압도적으로 많다면 그 Partition이 병목이 된다.

## 🔤 Key Range 파티셔닝

연속된 Key 범위를 각 Partition에 할당한다.

```text
Partition A: A ~ G
Partition B: H ~ N
Partition C: O ~ Z
```

### 장점

- Partition 안에서 Key가 정렬된다.
- 시작과 끝 범위가 있는 Query를 한정된 Partition에서 처리할 수 있다.
- 시간, 이름, 숫자 구간 탐색에 자연스럽다.

### 단점

- 데이터 분포를 미리 알기 어렵다.
- 증가하는 Timestamp를 Key로 쓰면 최신 쓰기가 마지막 Partition에 몰린다.
- 사전에 정한 경계가 실제 데이터 분포와 맞지 않을 수 있다.

경계는 운영자가 직접 정하거나 저장소가 통계와 크기를 보고 동적으로 나눌 수 있다.

## #️⃣ Hash 파티셔닝

Key의 Hash 값을 계산하고 Hash 공간을 Partition에 나눈다.

```text
partition = hash(key) 범위에 해당하는 Partition
```

암호학적으로 강한 Hash가 필요한 것은 아니지만 같은 Key에 항상 같은 결과를 내고 값이 충분히 고르게 퍼져야 한다.

### 장점

- Key가 고르게 분포한다면 데이터와 요청을 분산하기 쉽다.
- 연속 증가 Key의 쓰기 집중을 완화할 수 있다.

### 단점

- 인접한 원본 Key가 서로 다른 Partition으로 흩어진다.
- 원본 Key의 범위 Query가 여러 Partition을 조회해야 할 수 있다.
- Partition 수를 단순 Mod 연산에 사용하면 수가 변할 때 많은 Key가 이동한다.

범위 Query와 고른 분산을 동시에 얻기 위해 복합 Key를 사용할 수 있다.

```text
Partition key: user_id
Clustering key: event_time
```

사용자는 Hash로 분산하고, 같은 사용자의 Event는 시간순으로 정렬할 수 있다.

## 🔥 Hot Spot과 데이터 쏠림

Hash 파티셔닝도 특정 Key 자체에 요청이 몰리면 해결하지 못한다. 유명인의 사용자 ID, 전 세계 공통 설정 Key, 특정 날짜의 Event가 대표적이다.

### 완화 방법

Hot Key에 임의 또는 순차 Suffix를 붙여 여러 Key로 나눈다.

```text
celebrity:0
celebrity:1
celebrity:2
...
```

### 비용

- 쓰기는 여러 Partition으로 분산된다.
- 읽을 때 모든 Suffix를 조회해 결과를 합쳐야 한다.
- 어떤 Key를 분할했는지 Metadata를 관리해야 한다.
- 분할 개수를 변경하는 과정이 복잡하다.

모든 Key에 Salting을 적용하면 불필요한 Scatter/Gather 비용이 커진다. 실제로 쏠리는 Key를 탐지해 선택적으로 적용하는 편이 효율적이다.

## 🔍 보조 인덱스 파티셔닝

Primary Key가 아닌 필드로 조회하려면 보조 인덱스가 필요하다. 분산 저장소에서는 인덱스 자체도 여러 노드에 나누어야 한다.

### Document-based: 지역 보조 인덱스

각 데이터 Partition이 자신이 가진 문서의 보조 인덱스를 함께 관리한다.

```mermaid
flowchart TB
    Q[색상=red Query] --> P1[Partition 1 Local Index]
    Q --> P2[Partition 2 Local Index]
    Q --> P3[Partition 3 Local Index]
    P1 --> M[결과 병합]
    P2 --> M
    P3 --> M
```

- 쓰기는 해당 문서를 가진 Partition 하나에서 처리하기 쉽다.
- 보조 인덱스 Query는 모든 Partition에 요청하는 Scatter/Gather가 필요하다.
- 느린 Partition 하나가 전체 Query 지연을 늘릴 수 있다.

### Term-based: 전역 보조 인덱스

색상이나 단어 같은 Index Term 자체를 Partition Key로 사용한다.

```text
Index Partition A: blue, green
Index Partition B: red, yellow
```

- 특정 Term Query는 해당 Index Partition만 조회할 수 있다.
- 한 문서가 여러 Term을 가지면 쓰기가 여러 Index Partition을 갱신한다.
- 원본 데이터와 전역 인덱스 사이의 일관성 관리가 복잡하다.
- 비동기 인덱싱을 사용하면 갱신 직후 검색에 나타나지 않을 수 있다.

| 기준 | 지역 인덱스 | 전역 인덱스 |
| --- | --- | --- |
| 쓰기 | 한 데이터 Partition 중심 | 여러 Index Partition 갱신 가능 |
| 읽기 | 모든 Partition Scatter/Gather | Term 담당 Partition 조회 |
| 일관성 | 상대적으로 단순 | 분산 갱신 필요 |
| 적합한 경우 | 쓰기가 많고 Query Fan-out 허용 | 검색이 많고 Term 조회 최적화 필요 |

## 🔄 Partition Rebalance

노드를 추가하거나 제거하면 Partition을 다시 배치해야 한다.

### 목표

- 노드 사이에 데이터와 부하를 공평하게 나눈다.
- 재균형 중에도 읽기와 쓰기를 가능한 한 계속 처리한다.
- Network와 Disk를 통한 데이터 이동량을 줄인다.
- 장애 복구와 계획된 확장을 모두 지원한다.

재균형은 공짜가 아니다. 대규모 데이터 복사는 Network와 Disk I/O를 사용하고 정상 요청의 지연 시간을 높일 수 있다. 이동 속도 제한과 단계적 배치가 필요하다.

## 🚫 `hash(key) mod N`의 문제

Partition 수를 `N`이라 할 때 다음 방식은 간단하다.

```text
partition = hash(key) mod N
```

그러나 `N`이 바뀌면 대부분 Key의 나머지가 달라져 대규모 재배치가 발생한다. Partition 수가 자주 바뀌는 분산 시스템에는 적합하지 않을 수 있다.

## 🧊 고정된 Partition 수

처음부터 노드 수보다 많은 Partition을 만들고 각 노드에 여러 Partition을 배치한다.

```text
Node A: p0, p4, p8
Node B: p1, p5, p9
Node C: p2, p6, p10
Node D: p3, p7, p11
```

노드를 추가하면 기존 Partition 일부를 새 노드로 이동한다. Key와 Partition의 매핑은 유지되므로 Partition 내부 데이터를 다시 나눌 필요가 없다.

### 장점

- 재균형 단위가 명확하다.
- 노드 추가와 제거 시 Partition 소유권만 옮길 수 있다.

### 한계

- 처음 정한 Partition 수가 장기적인 상한과 관리 비용에 영향을 준다.
- Partition별 크기와 부하가 크게 달라질 수 있다.
- Partition Metadata가 너무 많으면 관리 비용이 증가한다.

## 📏 동적 범위 파티셔닝

Partition이 목표 크기를 넘으면 둘로 Split하고, 너무 작아지면 인접 Partition과 Merge한다. B-Tree Page 분할과 비슷한 방식이다.

```mermaid
flowchart LR
    P[A ~ Z] --> P1[A ~ M]
    P --> P2[N ~ Z]
```

### 장점

- 데이터 크기에 비례해 Partition 수가 변한다.
- Range Query의 지역성을 유지할 수 있다.

### 한계

- Split과 Merge 과정에서 데이터 이동이 발생한다.
- 빈 데이터셋은 초기에 Partition 하나로 시작해 한 노드에 쓰기가 집중될 수 있다.
- 초기 분산을 위해 미리 범위를 나누는 Pre-splitting이 필요할 수 있다.

## ⭕ Consistent Hashing

Hash 공간을 Ring으로 보고 노드를 Ring 위의 위치에 배치한다. Key는 Hash 위치에서 시계 방향으로 만나는 노드에 할당할 수 있다.

```mermaid
flowchart LR
    K[hash(key)] --> R[Hash Ring]
    R --> N[다음 위치의 Node]
```

노드가 추가되면 인접 범위의 일부 Key만 새 노드로 이동한다. 단순 Mod 방식보다 이동 범위를 줄일 수 있다.

실제 시스템은 하나의 물리 노드를 Ring의 여러 위치에 배치하는 Virtual Node나 가중치를 사용해 분포를 개선할 수 있다.

> Consistent Hashing은 특정 알고리즘 하나를 의미하기보다 구성 변경 시 Key 이동을 제한하려는 Hash Partitioning 계열 설계다. 제품마다 Ring, Token, Virtual Node 구현이 다르다.

## 🧭 요청 Routing

Client는 요청할 Key가 어느 Partition과 Node에 있는지 알아야 한다.

### 임의 노드 접속

Client가 아무 노드에 요청하고, 해당 노드가 담당 노드로 전달한다.

- Client가 단순하다.
- 노드 간 추가 Hop이 발생할 수 있다.

### Routing Tier

별도의 Router나 Coordinator가 Partition 배치를 알고 요청을 전달한다.

- Client와 Storage Node의 결합을 줄인다.
- Routing Tier의 확장성과 가용성을 설계해야 한다.

### Client 직접 Routing

Client가 Partition Metadata를 보유하고 담당 노드에 직접 연결한다.

- 추가 Hop을 줄일 수 있다.
- Metadata Cache의 갱신과 오래된 정보 처리가 필요하다.

## 📡 Service Discovery

Partition 배치가 변경되면 Client와 Router가 새 정보를 알아야 한다.

- ZooKeeper와 같은 Coordination Service에 배치를 등록한다.
- Cluster의 Master Node가 Metadata를 제공한다.
- 노드 사이 Gossip Protocol로 상태를 전파한다.

Metadata에는 버전이나 Epoch를 두어 오래된 Routing 정보를 구분할 수 있어야 한다. Client가 이전 Node에 요청했을 때 새 담당 Node로 Redirect하거나 Metadata를 새로 가져오는 흐름도 필요하다.

## 🛒 실무 예시: 주문 데이터

주문 테이블을 `customer_id`로 Hash Partition하면 한 고객의 주문을 같은 Partition에 모을 수 있다.

- 고객별 주문 조회는 한 Partition에서 처리할 수 있다.
- 전체 기간 매출 집계는 여러 Partition을 병렬 Scan한다.
- 대형 법인 고객 하나에 주문이 몰리면 Hot Key가 될 수 있다.
- 주문 시간만으로 Range Partition하면 최근 주문 쓰기가 마지막 Partition에 몰릴 수 있다.

파티션 키는 저장 데이터의 현재 분포뿐 아니라 미래의 주요 Query와 트래픽 집중 패턴을 함께 보고 선택해야 한다.

## ✅ 설계 점검표

- [ ] 파티션 키의 값과 요청 빈도 분포를 측정했는가?
- [ ] 범위 Query와 단건 Query 중 무엇이 중요한가?
- [ ] 특정 Hot Key가 발생할 가능성이 있는가?
- [ ] 보조 인덱스 Query의 Fan-out을 허용할 수 있는가?
- [ ] 노드 추가와 제거 시 이동할 데이터 양을 예측했는가?
- [ ] 재균형 중 서비스 지연과 가용성 목표가 있는가?
- [ ] Client가 최신 Partition Metadata를 얻는 방법이 있는가?
- [ ] 파티셔닝과 복제 전략을 별도로 정의했는가?

## ❓ 확인 문제

1. 범위 파티셔닝과 해시 파티셔닝은 범위 Query에서 어떻게 다른가?
2. Hash를 사용해도 Hot Spot이 발생할 수 있는 이유는 무엇인가?
3. 지역 보조 인덱스가 읽기에서 Scatter/Gather를 요구하는 이유는 무엇인가?
4. `hash(key) mod N`에서 `N`을 변경하면 어떤 문제가 발생하는가?
5. Routing Tier와 Client 직접 Routing의 트레이드오프는 무엇인가?

## 📝 한 줄 정리

> 파티셔닝의 핵심은 데이터를 나누는 공식보다 실제 Query와 부하, 재균형, Routing까지 포함해 분산의 전체 비용을 설계하는 것이다.
