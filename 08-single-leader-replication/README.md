# 08. 단일 리더 데이터 복제

> 복제는 같은 데이터의 사본을 여러 노드에 유지해 장애를 견디고 읽기 처리량을 확장하는 기술이다.

## 🎯 학습 목표

- 복제가 필요한 이유와 파티셔닝과의 차이를 설명한다.
- 단일 리더 복제의 쓰기와 읽기 흐름을 이해한다.
- 동기·비동기·반동기 복제의 트레이드오프를 비교한다.
- Follower 추가와 Leader Failover 과정을 설명한다.
- 복제 로그 방식과 복제 지연의 사용자 영향을 이해한다.

## 🧭 복제가 필요한 이유

같은 데이터를 여러 노드에 보관하면 다음 요구사항을 해결할 수 있다.

- **지연 시간 감소:** 사용자와 가까운 지역의 Replica에서 읽는다.
- **가용성 향상:** 일부 노드가 중단돼도 다른 사본으로 서비스를 계속한다.
- **읽기 확장:** 읽기 요청을 여러 Replica에 분산한다.
- **재해 복구:** 서로 다른 장애 영역에 데이터 사본을 둔다.

복제는 동일한 데이터를 복사하고, 파티셔닝은 서로 다른 데이터 조각을 나눈다. 실제 시스템은 각 Partition에 여러 Replica를 두어 두 전략을 함께 사용한다.

## 👑 단일 리더 복제

단일 리더 방식에서는 하나의 Leader가 쓰기를 받고, 하나 이상의 Follower가 변경 내용을 복제한다.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: Write
    L->>L: 로컬 반영
    L->>F1: Replication Log
    L->>F2: Replication Log
    L-->>C: Write Result
```

### Leader

- 모든 쓰기 요청을 처리한다.
- 변경 순서를 결정하고 복제 로그를 생성한다.
- Follower에 변경 내용을 전달한다.

### Follower

- Leader의 변경 로그를 같은 순서로 적용한다.
- 읽기 요청을 분산할 수 있다.
- Leader 장애 시 승격 후보가 될 수 있다.

Follower 읽기는 확장성에 유리하지만 최신 변경이 아직 도착하지 않았을 수 있다.

## 🔄 복제 전략

### 동기 복제

Leader가 Follower의 반영 확인을 받은 뒤 Client에 성공을 응답한다.

- 응답 전에 사본이 확보돼 내구성이 높다.
- Follower 또는 Network가 느리면 쓰기 지연이 증가한다.
- 모든 Follower를 동기로 묶으면 하나의 느린 노드가 전체 쓰기를 막을 수 있다.

### 비동기 복제

Leader가 자신의 쓰기를 완료하면 Follower 확인을 기다리지 않고 응답한다.

- 쓰기 지연이 낮고 Follower 장애의 영향을 덜 받는다.
- Leader가 복제 전에 사라지면 확인된 쓰기가 유실될 수 있다.
- Follower 읽기에서 과거 값이 보일 수 있다.

### 반동기 복제

일부 Follower만 동기로 확인하고 나머지는 비동기로 복제한다.

- 최소 하나의 최신 사본을 확보하면서 모든 Follower를 기다리지 않는다.
- 동기 Follower가 느리거나 장애가 나면 다른 Follower로 역할을 전환해야 한다.

| 기준 | 동기 | 비동기 | 반동기 |
| --- | --- | --- | --- |
| 쓰기 지연 | 높을 수 있음 | 낮음 | 중간 |
| 확인된 쓰기 내구성 | 높음 | Leader 장애 시 유실 가능 | 동기 사본 범위에서 높음 |
| Follower 장애 영향 | 큼 | 작음 | 정책에 따라 다름 |
| 복제 지연 | 확인된 Follower는 작음 | 발생 가능 | 일부에서 발생 |

## ➕ Follower 추가

운영 중인 Leader를 오래 중단하지 않고 새 Follower를 추가하려면 Snapshot과 복제 로그를 함께 사용한다.

1. Leader 데이터의 일관된 Snapshot을 만든다.
2. Snapshot이 어느 Log 위치까지 포함하는지 기록한다.
3. Snapshot을 새 Follower로 복사한다.
4. Follower가 Snapshot을 복원한다.
5. 기록한 위치 이후의 복제 로그를 요청한다.
6. 최신 상태를 따라잡으면 읽기와 Failover 후보에 포함한다.

Snapshot 기준 위치가 없으면 복사 중 발생한 변경을 정확히 이어서 적용할 수 없다.

## 🚨 Leader Failover

Leader가 중단되면 Follower 중 하나를 새 Leader로 승격한다.

```mermaid
flowchart LR
    D[장애 감지] --> S[최신 Follower 선택]
    S --> P[새 Leader 승격]
    P --> R[Client Routing 변경]
    R --> U[남은 Follower 재연결]
    U --> V[데이터 검증]
```

### 주요 단계

1. Heartbeat, Health Check, Timeout으로 Leader 장애를 감지한다.
2. 가장 최신 로그를 가진 Follower를 선택한다.
3. 새 Leader로 승격하고 Client를 재연결한다.
4. 다른 Follower가 새 Leader를 따르도록 변경한다.
5. 이전 Leader가 돌아오면 Follower로 재가입시킨다.

### 어려운 문제

- **Timeout 선택:** 짧으면 일시적 지연을 장애로 오인하고, 길면 복구가 늦어진다.
- **비동기 쓰기 유실:** 새 Leader에 없는 쓰기를 폐기하거나 병합해야 할 수 있다.
- **Split Brain:** 이전 Leader와 새 Leader가 동시에 쓰기를 받으면 데이터가 갈라진다.
- **외부 시스템 불일치:** Auto Increment ID나 Cache가 되돌아간 Log와 충돌할 수 있다.

Failover는 자동화 여부보다 **두 Leader가 동시에 유효하지 않도록 보장하는가**가 중요하다.

## 📜 복제 로그 방식

### Statement 기반

Leader가 실행한 SQL 문장을 Follower에서 다시 실행한다.

- 구현이 직관적이고 로그가 작을 수 있다.
- `NOW()`, `RAND()` 같은 비결정적 함수가 다른 결과를 만들 수 있다.
- 실행 순서와 Trigger, Auto Increment에 따라 결과가 달라질 수 있다.

### WAL Shipping

Storage Engine의 저수준 변경 로그를 그대로 전달한다.

- 디스크에 기록한 것과 같은 변경을 복제해 정확성이 높다.
- 데이터베이스 및 Storage Format 버전에 강하게 결합된다.
- Version Upgrade와 이기종 복제에 제약이 있다.

### 논리적 Row 기반 로그

삽입, 수정, 삭제된 Row의 논리적 내용을 기록한다.

- Storage Engine 내부 형식과 분리돼 Version Upgrade와 CDC에 유리하다.
- 특정 Table이나 Column만 선택해 외부 시스템으로 보낼 수 있다.
- 로그 생성과 변환 비용이 추가된다.

### Trigger 기반

애플리케이션 요구에 맞는 변경을 Database Trigger로 별도 Table에 기록한다.

- 복제 대상과 변환 규칙을 세밀하게 제어할 수 있다.
- Trigger 코드가 쓰기 경로에 추가돼 성능과 운영 복잡성이 증가한다.
- Schema 변경 때 Trigger도 함께 유지해야 한다.

## ⏳ 복제 지연

비동기 Follower는 Leader보다 뒤처질 수 있다. 짧은 지연도 사용자에게 논리적 오류처럼 보일 수 있다.

### Read-after-write 일관성

사용자가 방금 쓴 내용을 다음 읽기에서 볼 수 있도록 보장한다.

구현 방법:

- 자신의 데이터는 일정 시간 Leader에서 읽는다.
- 쓰기 Log 위치를 Session에 기록하고 해당 위치까지 복제한 Follower만 선택한다.
- 여러 Device를 사용하는 경우 쓰기 위치 정보를 공유한다.

### Monotonic Reads

한 번 본 값보다 오래된 값을 이후에 보지 않도록 보장한다.

사용자가 최신 Follower에서 읽은 뒤 느린 Follower로 이동하면 화면이 과거로 되돌아간 것처럼 보일 수 있다. 같은 사용자를 같은 Replica로 Routing하거나 마지막으로 본 Log 위치 이상의 Replica를 선택한다.

### Consistent Prefix Reads

인과관계가 있는 변경을 올바른 순서로 보게 한다.

```text
질문 작성 → 답변 작성
```

답변이 다른 Partition에서 더 빨리 복제되면 질문보다 먼저 보일 수 있다. 관련 Event를 같은 Partition에 두거나 인과 순서를 추적해 읽기를 지연할 수 있다.

| 보장 | 방지하는 현상 |
| --- | --- |
| Read-after-write | 내가 저장한 내용이 바로 사라져 보임 |
| Monotonic Reads | 이미 본 최신 값이 과거 값으로 되돌아감 |
| Consistent Prefix | 결과가 원인보다 먼저 보임 |

이 세 보장은 모든 읽기를 최신으로 만드는 강한 일관성과 다르다. 사용자 경험에 필요한 범위만 선택하면 읽기 확장성을 유지할 수 있다.

## 📊 관찰할 지표

- Replica별 적용 Log 위치
- Leader와 Follower의 Byte 또는 시간 기준 Lag
- 동기 Follower 응답 지연
- Failover 횟수와 소요 시간
- 복제 재시도와 오류 수
- Follower 읽기에서의 오래된 데이터 비율
- Snapshot 전송 시간과 Catch-up 속도

## ✅ 설계 점검표

- [ ] 복제의 우선 목적이 가용성, 읽기 확장, 지역 분산 중 무엇인지 정했는가?
- [ ] Client 성공 응답에 필요한 Replica 수를 정의했는가?
- [ ] 확인된 쓰기의 허용 가능한 유실 범위가 있는가?
- [ ] Leader 장애 감지와 승격 기준이 명확한가?
- [ ] Split Brain을 막을 장치가 있는가?
- [ ] 사용자에게 필요한 읽기 일관성 수준을 정했는가?
- [ ] 복제 Lag과 Failover를 지속적으로 측정하는가?

## ❓ 확인 문제

1. 비동기 복제에서 Client가 성공을 받은 데이터가 유실될 수 있는 이유는 무엇인가?
2. 새 Follower가 Snapshot 이후 변경을 놓치지 않으려면 무엇이 필요한가?
3. Leader 장애 Timeout을 너무 짧게 설정하면 어떤 문제가 생기는가?
4. WAL과 논리적 Row 로그는 Version Upgrade에서 어떻게 다른가?
5. Read-after-write와 Monotonic Reads는 각각 어떤 사용자 경험을 보장하는가?

## 📝 한 줄 정리

> 단일 리더 복제는 쓰기 순서를 단순하게 만들지만, 복제 지연과 Failover에서 데이터 내구성·가용성·읽기 일관성 사이의 선택이 필요하다.
