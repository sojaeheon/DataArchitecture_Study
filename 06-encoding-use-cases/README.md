# 06. 인코딩 활용 사례

> 같은 데이터라도 저장, 분석, 서비스 통신, 메모리 처리 중 어디에서 사용하는지에 따라 적합한 표현 방식이 달라진다.

## 🎯 학습 목표

- 저장 형식과 메모리 형식의 목적 차이를 설명한다.
- Parquet의 Columnar 구조와 Predicate Pushdown을 이해한다.
- REST, SOAP, RPC의 통신 방식을 비교한다.
- 원격 호출의 실패와 재시도 문제를 설명한다.
- Apache Arrow와 Arrow Flight의 역할을 구분한다.

## 🧭 형식은 사용 위치에 따라 달라진다

```mermaid
flowchart LR
    A[애플리케이션 객체] --> J[JSON 문서]
    A --> R[RPC 메시지]
    J --> S[(검색 엔진)]
    A --> P[(Parquet 파일)]
    P --> M[Arrow 메모리]
    M --> F[Arrow Flight]
```

| 사용 위치 | 중요하게 보는 기준 |
| --- | --- |
| 검색 엔진 | 문서 단위 갱신과 다양한 필드 검색 |
| 분석 파일 | 필요한 열만 읽기, 압축률, 대규모 Scan |
| 서비스 통신 | 계약, 호환성, 지연 시간, 오류 처리 |
| 메모리 분석 | CPU 친화적 배치 연산, 복사 비용 |
| 분산 데이터 전송 | 대용량 Batch의 빠른 이동과 병렬 처리 |

## 📄 문서 저장과 검색 엔진

Elasticsearch 같은 검색 엔진은 JSON 형태의 문서를 받아 내부 검색 구조에 저장한다. 각 문서는 고유 ID와 여러 필드를 가지며, 필드별 Inverted Index나 Column 계열 구조를 만들 수 있다.

원본 JSON을 그대로 저장하는 것과 검색용 Index를 만드는 것은 다른 작업이다.

- 원본 문서는 결과 반환과 재색인에 사용할 수 있다.
- 검색 Index는 특정 Term에서 문서를 빠르게 찾기 위해 사용한다.
- Mapping은 필드가 문자열, 숫자, 날짜, Keyword 중 무엇인지 결정한다.
- 같은 문자열도 전문 검색용 Text와 정확한 일치용 Keyword의 동작이 다르다.

문서 저장소의 유연한 Mapping을 스키마가 없다고 해석하면 안 된다. 잘못 추론된 필드 타입은 이후 문서와 충돌하거나 검색 결과를 왜곡할 수 있다.

## 📊 Row 형식과 Column 형식

### Row 중심

한 레코드의 모든 필드를 연속해서 저장한다. 특정 사용자나 주문 한 건을 조회하고 갱신하는 OLTP에 적합하다.

```text
[user1: id, name, age] [user2: id, name, age]
```

### Column 중심

같은 열의 값을 모아 저장한다. 많은 행 중 일부 열을 집계하는 분석 Query에 적합하다.

```text
[id1, id2, ...] [name1, name2, ...] [age1, age2, ...]
```

| 기준 | Row 중심 | Column 중심 |
| --- | --- | --- |
| 한 행 전체 조회 | 유리 | 여러 Column을 조합해야 함 |
| 일부 Column 대량 Scan | 불필요한 데이터도 읽음 | 필요한 Column만 읽음 |
| 개별 행 갱신 | 상대적으로 유리 | 일반적으로 복잡 |
| 압축 | 다양한 값이 섞임 | 비슷한 타입과 값이 모여 유리 |
| 대표 용도 | OLTP | OLAP |

## 🗂️ Parquet

Parquet은 분석용 Columnar 파일 형식이다. 데이터와 함께 스키마 및 통계 Metadata를 저장하는 Self-describing 형식이다.

### 계층 구조

```mermaid
flowchart TB
    F[Parquet File] --> RG1[Row Group 1]
    F --> RG2[Row Group 2]
    RG1 --> C1[Column Chunk A]
    RG1 --> C2[Column Chunk B]
    C1 --> P1[Data Page]
    C1 --> P2[Dictionary Page]
    F --> FT[Footer Metadata]
```

- **Row Group:** 여러 행을 묶은 수평 단위
- **Column Chunk:** Row Group 안의 특정 Column 데이터
- **Page:** Column Chunk 안의 인코딩과 압축 단위
- **Footer:** Schema, 위치, 통계 등 파일 Metadata

Parquet은 완전히 Column만 이어 붙인 형식이 아니라 Row Group과 Column Chunk를 결합한 Hybrid 구조다.

### 필요한 데이터만 읽기

분석 엔진은 다음 방법으로 읽을 범위를 줄일 수 있다.

- Column Projection: Query에 필요한 Column만 읽는다.
- Predicate Pushdown: Filter 조건을 저장 계층까지 전달한다.
- Row Group Pruning: `min`, `max`, `null count` 통계로 불필요한 Row Group을 건너뛴다.
- Page Index: 지원되는 환경에서 Page 수준으로 범위를 줄인다.
- Bloom Filter: 특정 값이 없다는 사실을 빠르게 판단한다.

```sql
SELECT user_id, amount
FROM orders
WHERE order_date >= DATE '2026-07-01';
```

`order_date` 통계를 사용해 조건 범위와 겹치지 않는 Row Group을 읽지 않을 수 있다.

### 인코딩과 압축

- Dictionary Encoding: 반복되는 값을 작은 Dictionary ID로 대체한다.
- Run-Length Encoding: 같은 값이나 패턴의 반복 길이를 저장한다.
- Bit Packing: 작은 정수를 필요한 Bit 수만 사용해 묶는다.
- Compression Codec: Page 데이터를 Snappy, ZSTD 등으로 압축한다.

인코딩은 값의 논리적 표현을 줄이고, 압축은 Byte 패턴의 중복을 줄인다. 데이터 분포에 따라 효과가 달라진다.

### 파일 크기 선택

파일이 너무 작으면 Metadata와 Object Store 요청 수가 증가하고, 너무 크면 병렬 처리와 갱신 범위가 제한될 수 있다. Row Group 크기 역시 통계 기반 건너뛰기, 메모리 사용량, 압축률 사이에서 결정한다.

## 🌐 서비스 간 통신

Microservice Architecture는 애플리케이션을 독립적으로 배포할 수 있는 서비스로 나누고 Network API로 연결한다. 독립 배포는 장점이지만 함수 호출이 Network 호출로 바뀌면서 지연, 부분 장애, 버전 호환성 문제가 추가된다.

### REST

REST는 Resource를 URI로 식별하고 HTTP Method로 작업을 표현하는 아키텍처 스타일이다.

```http
GET /orders/42
POST /orders
PUT /orders/42
DELETE /orders/42
```

- HTTP 생태계와 Cache, 인증, 관측 도구를 활용하기 쉽다.
- JSON을 자주 사용하지만 REST가 JSON으로 제한되는 것은 아니다.
- Stateless 요청을 지향하지만 업무 상태가 없어지는 것은 아니다.
- Version을 URL이나 Header로 관리할 수 있다.

### SOAP

SOAP는 XML 기반 메시지 규약이며 WSDL을 통해 서비스 계약과 생성 코드를 정의할 수 있다.

- 엄격한 계약과 표준 확장 기능을 제공한다.
- 메시지와 도구 구성이 복잡할 수 있다.
- REST와 SOAP는 단순히 JSON 대 XML의 비교가 아니라 통신 스타일과 표준 생태계의 선택이다.

## 📞 RPC

RPC는 원격 서버의 Procedure를 로컬 함수처럼 호출하는 인터페이스를 제공한다. gRPC, Thrift, Avro RPC 등이 대표적이다.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Network
    participant S as Server
    C->>N: request
    N->>S: encoded message
    S->>S: execute
    S-->>N: response
    N-->>C: decoded result
```

### 로컬 호출과 다른 점

- Network 지연 시간이 변하고 Timeout이 발생한다.
- 요청이 서버에 도착했는지 Client가 알 수 없는 경우가 있다.
- 서버가 처리했지만 응답만 유실될 수 있다.
- 재시도하면 같은 작업이 두 번 실행될 수 있다.
- Client와 Server의 언어와 버전이 다를 수 있다.
- 인코딩, 복사, 연결 관리 비용이 추가된다.

### 재시도와 멱등성

결제 요청이 성공한 뒤 응답만 사라졌다면 Client 재시도는 중복 결제를 만들 수 있다. 안전한 재시도를 위해 요청 ID를 포함하고 Server가 이미 처리한 ID인지 확인하는 방법을 사용할 수 있다.

```text
POST /payments
Idempotency-Key: payment-request-1234
```

모든 실패를 동일하게 재시도하지 않는다. Timeout, 연결 실패, 검증 오류, 권한 오류를 구분하고 최대 횟수, Backoff, 전체 Deadline을 정한다.

### 호환성

Server는 모든 Client를 동시에 업데이트할 수 없다고 가정해야 한다.

- 새 필드는 Optional 또는 기본값과 함께 추가한다.
- 삭제 예정 필드는 충분한 전환 기간을 둔다.
- 생성 코드와 Schema 버전을 추적한다.
- 구버전 요청을 언제까지 지원할지 정책을 정한다.

## 🏹 Apache Arrow

Apache Arrow는 분석 시스템 사이에서 공유할 수 있는 **언어 독립적인 In-memory Columnar Format**이다.

Parquet과 Arrow는 모두 Columnar이지만 목적이 다르다.

| 구분 | Parquet | Arrow |
| --- | --- | --- |
| 주된 위치 | 디스크·Object Storage | 메모리 |
| 목표 | 압축과 효율적인 장기 저장 | 빠른 연산과 시스템 간 교환 |
| 접근 방식 | 필요한 Column과 Row Group 읽기 | 배열 Buffer를 직접 처리 |
| 활용 | Data Lake 파일 | Pandas, Spark, 분석 엔진 |

### Arrow Array

Arrow Array는 값을 하나의 객체 목록으로 저장하지 않고 역할별 Buffer로 나눈다.

- Value Buffer: 실제 값
- Validity Bitmap: 각 위치가 Null인지 표시
- Offset Buffer: 문자열과 같은 가변 길이 값의 경계
- Type 정보: 정수, 문자열, Timestamp 같은 논리 타입
- Dictionary Buffer: Dictionary Encoding을 사용할 때 실제 값

```text
Logical values: [1, null, 2, 4]
Validity bits:  [1, 0, 1, 1]
Value buffer:   [1, ?, 2, 4]
```

연속된 Buffer는 CPU Cache와 SIMD Vector 연산에 유리하다. 시스템이 동일한 메모리 Layout을 이해하면 데이터를 행 객체로 다시 포장하고 해제하는 비용을 줄일 수 있다.

Zero-copy는 모든 상황에서 복사가 절대 없다는 뜻이 아니다. 같은 Buffer를 호환되는 구성 요소가 직접 읽을 수 있는 조건에서 변환과 복사를 피할 수 있다는 의미다.

## ✈️ Arrow Flight

Arrow Flight는 gRPC 위에서 Arrow RecordBatch를 전송하는 고성능 데이터 서비스 Protocol이다.

```mermaid
sequenceDiagram
    participant C as Flight Client
    participant S as Flight Server
    C->>S: GetFlightInfo(query)
    S-->>C: Endpoint와 Ticket
    C->>S: DoGet(ticket)
    S-->>C: Stream<RecordBatch>
```

- `GetFlightInfo`: 데이터 위치와 Endpoint 정보를 얻는다.
- `DoGet`: Ticket에 해당하는 데이터를 Stream으로 받는다.
- `DoPut`: RecordBatch Stream을 서버로 보낸다.
- 여러 Worker Endpoint를 반환해 Client가 병렬로 데이터를 받을 수 있다.

일반 RPC가 작은 업무 요청에 자주 사용된다면 Arrow Flight는 분석용 대용량 Batch 전송에 초점을 둔다.

## ⚖️ 사용 사례별 선택

| 요구사항 | 우선 검토할 형식 |
| --- | --- |
| 사람이 확인하는 Web API | JSON + 명시적 API Schema |
| 타입이 엄격한 서비스 간 RPC | Protobuf/gRPC, Thrift 등 |
| Data Lake의 분석 파일 | Parquet |
| 분석 엔진 사이의 메모리 교환 | Arrow |
| 분산 분석 결과의 대량 전송 | Arrow Flight |
| 전문 검색과 문서 조회 | 검색 엔진의 Document + Mapping |

하나의 형식으로 저장, 통신, 메모리 처리를 모두 해결하려 하지 않는다. 경계마다 목적에 맞는 형식을 사용하되 변환 횟수와 계약 관리 비용을 함께 계산한다.

## ✅ 설계 점검표

- [ ] Query가 행 전체를 읽는지 일부 Column만 읽는지 파악했는가?
- [ ] Parquet의 파일 및 Row Group 크기를 실제 Query로 측정했는가?
- [ ] Predicate Pushdown이 적용되는 타입과 조건인지 확인했는가?
- [ ] 원격 호출의 Timeout, 재시도, Deadline을 정의했는가?
- [ ] 중복 요청을 안전하게 처리할 멱등성 전략이 있는가?
- [ ] Client와 Server의 버전 공존 기간을 고려했는가?
- [ ] Parquet과 Arrow의 저장·메모리 역할을 구분했는가?
- [ ] Zero-copy가 가능한 실제 경계를 확인했는가?

## ❓ 확인 문제

1. Columnar 파일이 일부 Column 집계에 유리한 이유는 무엇인가?
2. Parquet의 `min`과 `max` 통계가 Scan 범위를 줄이는 과정은 무엇인가?
3. 원격 호출 Timeout이 발생했을 때 성공 여부를 확정할 수 없는 이유는 무엇인가?
4. Parquet과 Arrow는 모두 Columnar인데 사용 목적이 어떻게 다른가?
5. Arrow Flight가 일반 JSON HTTP API보다 유리한 작업은 무엇인가?

## 📝 한 줄 정리

> 데이터 표현은 저장 효율, Query 형태, 통신 안정성, 메모리 연산 중 어느 경계를 최적화하는지에 따라 선택해야 한다.
