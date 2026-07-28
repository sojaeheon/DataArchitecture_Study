# 03. 온라인 트랜잭션 처리(OLTP)

> OLTP 시스템의 성능은 데이터를 단순히 저장하는 것보다, 읽기와 쓰기 패턴에 맞는 저장 엔진과 인덱스를 선택하는 데서 결정된다.

## 🎯 학습 목표

- Append-only log의 장점과 한계를 설명한다.
- 해시 인덱스, SSTable, LSM Tree, B-Tree의 동작 방식을 비교한다.
- 읽기 중심과 쓰기 중심 워크로드에 적합한 저장 구조를 선택한다.
- WAL, compaction, Bloom filter가 필요한 이유를 이해한다.
- 기본 인덱스와 인메모리 데이터베이스의 특성을 설명한다.

## ⚙️ OLTP란?

OLTP(Online Transaction Processing)는 주문, 결제, 계좌 이체, 회원정보 수정처럼 **짧고 빈번한 트랜잭션을 실시간으로 처리하는 시스템**이다.

일반적인 OLTP 워크로드는 다음 특징을 가진다.

- 한 번에 소수의 레코드를 읽거나 변경한다.
- 사용자 요청에 즉시 응답해야 한다.
- 여러 사용자가 동시에 같은 데이터에 접근한다.
- 데이터의 정확성, 일관성, 장애 복구가 중요하다.
- 현재 시점의 최신 데이터를 주로 다룬다.

## 📝 가장 단순한 데이터베이스: Append-only log

키와 값을 파일 끝에 계속 추가하면 간단한 키-값 저장소를 만들 수 있다.

```text
hello,world1
hello2,world2
hello,world3
```

쓰기 요청은 파일 끝에 한 줄을 추가하면 되므로 빠르다. 같은 키가 여러 번 기록되었다면 가장 최근 값을 현재 값으로 해석한다.

반면 값을 읽으려면 파일 전체를 뒤에서부터 탐색해야 한다. 레코드 수가 `n`이라면 조회 비용은 `O(n)`이므로 데이터가 커질수록 성능이 떨어진다.

```mermaid
flowchart LR
    W[쓰기 요청] --> L[(Append-only log)]
    L -->|전체 탐색 O(n)| R[읽기 결과]
```

이 문제를 해결하기 위해 데이터의 위치를 빠르게 찾을 수 있는 **인덱스**를 추가한다. 인덱스는 읽기 성능을 높이지만, 쓸 때마다 함께 갱신해야 하므로 쓰기 비용과 저장공간을 증가시킨다.

## #️⃣ 해시 인덱스

해시 인덱스는 각 키가 데이터 파일의 어느 위치에 있는지 메모리 해시맵에 기록한다.

```text
key → byte offset → value
```

쓰기 과정은 다음과 같다.

1. 데이터를 로그 파일 끝에 추가한다.
2. 해당 키의 byte offset을 메모리 해시맵에 기록한다.
3. 같은 키가 다시 들어오면 해시맵의 위치를 최신 값으로 교체한다.

읽을 때는 해시맵에서 위치를 찾은 뒤 디스크의 해당 위치만 접근한다. 모든 키가 메모리에 들어갈 수 있고 특정 키가 자주 갱신되는 워크로드에 효과적이다.

### Segment와 compaction

로그 파일이 무한히 커지지 않도록 일정 크기나 시간이 지나면 새로운 segment를 만든다.

- 각 segment는 별도의 인메모리 해시맵을 가진다.
- 조회 시 최신 segment부터 확인한다.
- compaction은 중복 키를 제거하고 최신 값만 남긴다.
- merge는 여러 segment를 하나로 합쳐 조회해야 할 파일 수를 줄인다.
- 병합이 끝난 segment는 원자적으로 교체할 수 있다.

```mermaid
flowchart TB
    S1[Segment 1<br/>hello:1, world:2]
    S2[Segment 2<br/>hello:3, hash:4]
    S1 --> C[Compaction & Merge]
    S2 --> C
    C --> N[새 Segment<br/>hello:3, world:2, hash:4]
```

### 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 순차 쓰기로 쓰기 처리량이 높다 | 전체 키의 해시맵이 메모리에 들어가야 한다 |
| 키 하나를 빠르게 조회한다 | 범위 검색에 적합하지 않다 |
| append-only 구조라 복구와 동시성 관리가 비교적 단순하다 | 장애 후 해시맵을 다시 구성해야 한다 |
| compaction으로 중복과 파일 단편화를 줄인다 | 디스크 기반 해시맵은 랜덤 I/O와 충돌 비용이 크다 |

## 📚 SSTable

SSTable(Sorted String Table)은 segment의 키-값 쌍을 **키 순서로 정렬해 저장한 파일**이다. compaction을 통해 하나의 segment에는 같은 키가 한 번만 존재하도록 한다.

정렬되어 있기 때문에 해시 인덱스보다 다음 작업에 유리하다.

- 정렬된 여러 segment를 merge sort 방식으로 효율적으로 병합한다.
- 모든 키가 아닌 일부 키만 메모리에 기록하는 sparse index를 사용할 수 있다.
- 두 인덱스 위치 사이를 순차 탐색해 값을 찾을 수 있다.
- 인접한 키를 블록으로 묶어 압축하므로 저장공간과 I/O를 줄인다.
- 범위 검색을 지원할 수 있다.

## 🌲 LSM Tree

LSM(Log-Structured Merge) Tree는 메모리의 정렬 구조와 디스크의 SSTable을 결합한다.

### 쓰기 흐름

```mermaid
flowchart LR
    W[쓰기] --> M[Memtable<br/>메모리 정렬 트리]
    M -->|크기 임계값| S[SSTable로 flush]
    S --> C[백그라운드 compaction]
```

- 새로운 쓰기는 먼저 red-black tree 같은 인메모리 균형 트리인 memtable에 기록한다.
- memtable이 임계 크기에 도달하면 정렬된 상태로 SSTable에 저장한다.
- flush 중에도 새로운 memtable이 다음 쓰기를 처리한다.
- 오래된 SSTable은 백그라운드에서 size-tiered 또는 level-tiered 방식으로 병합한다.

### 읽기 흐름

1. memtable에서 키를 찾는다.
2. 없으면 가장 최근 SSTable부터 오래된 SSTable 순서로 확인한다.
3. Bloom filter를 이용해 키가 없는 SSTable을 건너뛴다.

LSM Tree는 쓰기를 순차화할 수 있어 로그, 시계열 데이터, Cassandra, HBase, LevelDB처럼 **쓰기 비중이 높은 환경**에 적합하다.

## 🌳 B-Tree

B-Tree는 관계형 데이터베이스에서 가장 널리 사용하는 인덱스 구조다.

- 키-값을 정렬된 상태로 유지한다.
- 일반적으로 4KB 크기의 고정 page를 사용한다.
- 각 page에는 키와 자식 page에 대한 참조가 들어 있다.
- 균형 트리이므로 탐색 깊이는 `O(log n)`이다.
- branching factor가 커서 대규모 데이터도 보통 3~4단계 안에 찾는다.

키를 갱신할 때는 해당 leaf page를 찾아 수정한 뒤 디스크에 다시 쓴다. 새로운 키를 넣을 공간이 없다면 page를 둘로 나누고 부모 page를 갱신한다.

### WAL과 동시성 제어

B-Tree page가 수정되는 도중 장애가 발생하면 일부 변경만 반영될 수 있다. 이를 방지하기 위해 실제 page를 변경하기 전에 WAL(Write-Ahead Log)에 변경 내용을 기록한다.

여러 스레드가 동시에 트리를 읽고 수정할 때는 일관되지 않은 상태가 노출되지 않도록 latch와 같은 가벼운 잠금도 필요하다.

## ⚖️ LSM Tree와 B-Tree

| 구분 | LSM Tree | B-Tree |
| --- | --- | --- |
| 기본 단위 | Memtable과 SSTable | 고정 크기 page |
| 쓰기 방식 | 메모리 기록 후 순차 flush | 대상 page를 찾아 직접 수정 |
| 강점 | 높은 쓰기 처리량 | 빠른 단건·범위 조회 |
| 추가 비용 | Compaction과 write amplification | Page split과 랜덤 쓰기 |
| 읽기 | 여러 구조를 확인할 수 있음 | 트리를 따라 직접 탐색 |
| 적합한 환경 | Write-heavy | Read-heavy |
| 대표 사례 | Cassandra, HBase, LevelDB | MySQL, PostgreSQL |

한쪽이 항상 우수한 것은 아니다. 읽기와 쓰기의 비율, 범위 검색의 빈도, 지연시간 목표, 메모리와 디스크 특성을 함께 고려해야 한다.

## 🗂️ 다양한 인덱스

| 인덱스 | 용도 |
| --- | --- |
| Primary index | 레코드를 고유하게 식별한다 |
| Secondary index | 고유하지 않은 다른 필드의 조회를 지원한다 |
| Heap file | 실제 데이터를 인덱스와 분리하고 포인터로 접근한다 |
| Clustered index | 실제 행 데이터를 인덱스 안에 함께 저장한다 |
| Concatenated index | 여러 컬럼을 하나의 복합 키로 결합한다 |
| Multi-dimensional index | 위도·경도 같은 여러 차원의 범위를 검색한다 |
| Full-text/Fuzzy index | 텍스트, 오타, 유사어 등을 검색한다 |

Clustered index는 읽기 성능을 높일 수 있지만 인덱스가 커지고 쓰기 비용이 증가한다. 복합 인덱스는 컬럼 순서에 따라 지원할 수 있는 쿼리가 달라지므로 실제 조회 패턴을 기준으로 구성해야 한다.

## ⚡ 인메모리 데이터베이스

인메모리 데이터베이스는 데이터를 RAM에 저장해 디스크 I/O를 제거한다.

- 매우 낮은 지연시간을 제공한다.
- 디스크 저장을 위한 직렬화 비용을 줄일 수 있다.
- Redis의 priority queue처럼 특화된 자료구조를 제공할 수 있다.
- 로그, snapshot, replication으로 영속성을 보완한다.
- 메모리가 부족하면 LRU 데이터를 디스크로 내렸다가 다시 가져오는 anti-caching을 사용할 수 있다.

향후 NVM(Non-Volatile Memory)이 널리 사용되면 메모리와 영구 저장소의 경계가 달라져 저장 엔진 설계에도 영향을 줄 수 있다.

## ✅ 설계 점검

- [ ] 단건 조회와 범위 조회 중 어느 쪽이 중요한가?
- [ ] 읽기와 쓰기의 비율은 어떠한가?
- [ ] 모든 키의 인덱스를 메모리에 유지할 수 있는가?
- [ ] Compaction이 만드는 디스크 I/O와 write amplification을 감당할 수 있는가?
- [ ] 장애 후 WAL 재생 또는 인덱스 재구성 시간은 허용 가능한가?
- [ ] 필요한 쿼리에 맞춰 최소한의 인덱스만 구성했는가?

## 📝 확인 문제

1. Append-only log의 쓰기는 빠르지만 읽기가 느린 이유는 무엇인가?
2. Hash index가 범위 검색에 적합하지 않은 이유는 무엇인가?
3. SSTable의 정렬이 sparse index와 효율적인 merge를 가능하게 하는 이유는 무엇인가?
4. LSM Tree의 memtable, flush, compaction은 각각 어떤 역할을 하는가?
5. B-Tree에서 WAL과 latch가 필요한 이유는 무엇인가?
6. 쓰기 중심 서비스와 읽기 중심 서비스에 각각 어떤 구조를 우선 검토해야 하는가?

## 🔑 한 줄 정리

> OLTP 저장 엔진의 선택은 빠른 순차 쓰기와 compaction을 활용하는 LSM Tree, 직접적이고 안정적인 읽기를 제공하는 B-Tree 사이에서 워크로드에 맞는 균형을 찾는 과정이다.
