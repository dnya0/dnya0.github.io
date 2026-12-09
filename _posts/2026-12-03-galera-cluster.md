---
title: Galera Cluster는 어떻게 데이터를 맞출까? — 인증 기반 복제부터 CDC까지
author: dnya0
date: 2026-12-03 09:00:00 +0900
categories: [Backend, CS]
tag: [Study, MariaDB, MySQL, Galera, Replication, HA, Concurrency, CDC]
math: false
mermaid: false
---

## 🥑 들어가며

온프레미스 서버 이중화를 알아보다가 Galera Cluster라는 이름을 봤다. DB 세 대가 클러스터로 묶여 있고, 모든 노드에서 쓰기가 가능하다고 한다. 익숙한 Primary–Replica 구조에서는 쓰기 담당 DB가 따로 있었는데, 모두 쓰기를 받으면 같은 데이터를 동시에 수정할 때는 어떻게 되는 걸까?

한 노드의 변경을 다른 노드에 전달한다는 설명을 듣고 나니 또 궁금해졌다. 그러면 일반적인 복제와 무엇이 다를까? 복제받는 노드 하나가 실패하면 나머지도 실패해야 할까? 이전에 정리했던 [CDC]({% post_url 2026-09-17-postgresql-cdc %})처럼 로그를 읽어 변경을 가져갈 수도 있을까?

주문 서비스와 회원 서비스가 서로 다른 DB에 쓰는 상황을 가정해서 하나씩 살펴보려고 한다. DB는 MariaDB Galera와 InnoDB를 기준으로 잡았다.

<br>

## 1. DB 세 대는 어떤 데이터를 가지고 있을까?

Galera는 여러 DB 노드가 같은 데이터를 유지하는 멀티 프라이머리 클러스터다. 예전 자료에는 멀티 마스터라는 표현도 많이 나온다. 정상 클러스터에 참여하고 쓰기가 허용된 노드라면 어느 노드에서든 변경을 시작할 수 있다. [MariaDB Galera 구조](https://mariadb.com/docs/server/architecture/topologies/galera-cluster)

```text
DB 1                  DB 2                  DB 3
회원 데이터 전체       회원 데이터 전체       회원 데이터 전체
주문 데이터 전체       주문 데이터 전체       주문 데이터 전체
```

세 DB가 회원과 주문 데이터를 모두 갖는다. 데이터를 나눠 보관하는 샤딩과는 다르다. 앱이 DB 하나에 주문 생성 요청을 보내면, Galera가 그 변경을 나머지 노드에 전달한다.

```text
주문 서비스 ── 주문 생성 요청 ──→ DB 1
                                  │
                             Galera 내부 복제
                                  ├──→ DB 2
                                  └──→ DB 3
```

DB 2와 DB 3에서는 전달받은 변경을 자기 데이터에 적용한다. 주문 API 호출은 처음 한 번뿐이다.

<br>

## 2. 그러면 Primary–Replica와 무엇이 다를까?

한 DB의 변경을 다른 DB에 복제한다는 점은 같다. 커밋하는 과정을 보면 차이가 드러난다.

일반적인 비동기 Primary–Replica는 Primary가 커밋을 확정할 때 Replica의 수신·적용 완료를 기다리지 않는다.

```text
Primary: 변경 실행 → 커밋 → 앱에 성공 응답
Replica: 변경 수신 → 적용
         (Primary 커밋과 별도로 진행)
```

따라서 Replica 연결이 끊겨도 Primary는 쓰기를 계속할 수 있다. 반대로 변경을 전달하기 전에 Primary가 사라지면, 승격한 Replica에 최근 데이터가 없을 수 있다. Primary–Replica에도 반동기 등 다른 방식이 있으므로, 이 비교는 비동기 복제를 기준으로 한다. [MySQL 비동기·반동기 복제](https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html)

Galera에서는 커밋 과정에 클러스터의 변경 전파·순서 조정·충돌 검사가 들어간다. 요청을 받은 노드가 혼자 변경을 확정한 뒤 나머지가 따라오는 구조와는 다르다.

| 구분 | 비동기 Primary–Replica | Galera |
| --- | --- | --- |
| 쓰기 역할 | 지정된 Primary가 담당 | 정상 노드 모두 가능 |
| 커밋 과정 | Replica 완료를 기다리지 않음 | 클러스터 복제·인증 과정에 참여 |
| 쓰기 노드 장애 | Replica 승격과 연결 전환 필요 | 쿼럼을 유지하는 정상 노드로 연결 전환 |
| 동시 쓰기 | 한 Primary 안에서 조정 | 로컬 동시성 제어와 노드 간 충돌 검사 필요 |

Galera를 단일 writer로 운영할 수도 있다. ProxySQL이 모든 쓰기를 DB 1로 보내고 장애 시 DB 2로 전환하는 방식이다. DB 1로만 쓰기를 보내기로 정했을 뿐, 나머지 DB도 쓰기를 받을 수 있다. [ProxySQL Galera 설정](https://proxysql.com/documentation/galera-configuration)

<br>

## 3. 인증 기반 복제는 무엇을 인증할까?

**인증(Certification)**은 트랜잭션의 변경을 확정해도 되는지 검사하는 과정이다.

기본 흐름은 로컬에서 먼저 실행하고, 커밋할 때 변경을 전파해 검사하는 것이다. 우선 충돌이 없다고 가정하고 실행하기 때문에 낙관적 실행(Optimistic Execution)이라고 부른다. [인증 기반 복제](https://mariadb.com/docs/galera-cluster/galera-architecture/certification-based-replication)

### 로컬 실행과 Write-set

앱이 DB 1에서 트랜잭션을 실행하는 동안에는 InnoDB의 행 잠금과 MVCC가 그대로 동작한다. 여기에 노드 간 충돌 검사가 추가되는 셈이다.

커밋할 때 변경 내용과 변경한 행의 키 등을 **Write-set**으로 묶어 클러스터에 전달한다. 각 노드에서 발생한 Write-set에는 공통 순서가 부여되고, 각 노드는 같은 규칙으로 인증 검사를 수행한다.

```text
DB 1에서 트랜잭션 실행
        ↓
COMMIT 요청
        ↓
Write-set 전파와 공통 순서 결정
        ↓
동시 변경과의 충돌 검사
        ├─ 통과 → 커밋, 다른 노드에도 적용
        └─ 실패 → 원래 트랜잭션 롤백
```

변경한 키와 실행 구간을 바탕으로 충돌을 검사한다. 흔히 “먼저 커밋한 쪽이 이긴다”고 설명하지만, 기준은 서버 시각이 아니라 클러스터가 정한 순서다.

### 같은 재고를 두 노드에서 차감한다면

상품 42번의 재고가 10개라고 해보자. 두 요청이 서로 다른 DB에서 다음 SQL을 실행한다.

```sql
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 42
  AND quantity > 0;
```

```text
트랜잭션 A → DB 1 → 상품 42번 재고 차감
트랜잭션 B → DB 2 → 상품 42번 재고 차감
```

DB 1의 행 잠금이 DB 2의 같은 행까지 직접 잠그지는 않는다. 두 트랜잭션이 겹쳐 실행되면 노드 간 충돌이 발생할 수 있다. 한쪽이 먼저 인증을 통과하면 다른 쪽은 롤백될 수 있으며, 앱에서는 데드락 계열 오류로 보일 수 있다. 복제 적용과 로컬 트랜잭션의 잠금이 충돌해 로컬 작업이 중단되는 경우도 있어, 모든 충돌이 COMMIT 한 지점에서만 발견된다고 가정하면 안 된다.

B가 실패했다면 새 트랜잭션에서 다시 차감한다. A의 변경으로 재고가 9개인 상태에서 B도 성공하면 최종 재고는 8개가 된다. 경쟁이 계속될 수 있으므로 재시도 횟수와 대기 시간에는 제한을 둔다.

같은 행을 변경한다고 항상 실패하는 것은 아니다. A가 끝나고 그 결과를 반영한 상태에서 B가 시작하면 순서대로 성공할 수 있다. [Galera 충돌 관련 상태 변수](https://mariadb.com/docs/galera-cluster/reference/galera-cluster-status-variables#wsrep_local_bf_aborts)

<br>

## 4. 주문 서비스와 회원 서비스가 동시에 쓰면?

이번에는 변경 대상이 다르다고 해보자.

```text
주문 서비스 → DB 1 → orders에 주문 추가
회원 서비스 → DB 2 → members의 전화번호 변경
```

두 트랜잭션은 로컬에서 동시에 실행할 수 있다. Galera가 Write-set의 공통 순서를 정하고, 서로 충돌하지 않는다면 둘 다 통과한다. 최종적으로 세 DB 모두 새 주문과 변경된 전화번호를 갖는다.

공통 순서가 있다는 것이 모든 SQL을 처음부터 하나씩 실행한다는 뜻은 아니다. 로컬 실행은 동시에 진행할 수 있고, 복제 적용도 의존성 조건에 따라 병렬로 처리할 수 있다. [Galera 복제 적용 스레드](https://mariadb.com/docs/galera-cluster/about-galera-replication#galera-slave-threads)

반대로 서비스 이름이 달라도 같은 데이터를 건드릴 수 있다.

```text
주문 서비스 → DB 1 → 회원 100번의 포인트 차감
회원 서비스 → DB 2 → 회원 100번의 포인트 수정
```

이 경우에는 충돌이 생길 수 있다. 서비스별로 DB를 나누기 전에 같은 회원이나 재고를 수정하는 경로가 얼마나 겹치는지 봐야 한다.

서비스별 DB 계정이나 스키마를 기준으로 ProxySQL에서 목적지를 나눌 수 있다. API별 분산은 앱이 트랜잭션 시작 전에 사용할 커넥션 풀을 선택하는 식으로 구현할 수 있다. ProxySQL은 HTTP URL을 보지 않으므로 `/orders`라는 경로를 직접 판단하지는 못한다. [ProxySQL 라우팅 규칙](https://proxysql.com/documentation/main-runtime/mysql-tables/)

다만 주문 생성과 포인트 차감이 반드시 함께 성공해야 한다면, 두 작업을 임의로 다른 DB 연결에 나누면 안 된다. 같은 연결의 한 트랜잭션으로 처리하거나 서비스 간 별도 일관성 처리가 필요하다. 서로 다른 서비스가 시작한 트랜잭션은 각각 성공하거나 실패한다.

<br>

## 5. 복제받는 노드 하나가 실패하면?

이번에는 같은 데이터를 수정해서 롤백된 상황이 아니라, 복제 도중 DB 3이 꺼졌다고 해보자.

DB 1과 DB 2가 정상적으로 통신하고 과반수를 유지한다면 서비스를 계속할 수 있다. 노드 세 대, 동일한 투표 가중치, 별도 중재자나 강제 복구 설정이 없는 상황을 가정하면 다음과 같다.

| 상황 | 결과 |
| --- | --- |
| 3대 정상 | 정상 서비스 |
| 1대 장애, 나머지 2대 연결 유지 | 장애 감지·구성 변경 후 서비스 지속 가능 |
| 2대가 갑자기 장애, 1대만 남음 | 쿼럼 상실로 정상 쓰기 중단 |
| 네트워크가 2대와 1대로 분리 | 과반수인 2대 쪽 지속, 1대 쪽 정상 업무 처리 중단 |

클러스터가 계속 동작하는 데 필요한 과반수를 **쿼럼(Quorum)**이라고 한다. 노드가 가장 많이 모여 있다는 것만으로는 부족하다. 5대가 2·2·1로 갈라졌다면 어느 쪽도 과반수를 확보하지 못한다.

Non-Primary가 된다는 것이 반드시 DB 프로세스 종료를 뜻하지는 않는다. 프로세스가 살아 있어도 업무 쿼리를 거절할 수 있다. 따라서 프록시에서 TCP 포트가 열렸는지만 확인해서는 부족하다. [Galera 쿼럼과 복구](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery)

노드는 살아 있는데 치명적인 오류로 변경을 적용하지 못할 수도 있다. 이때는 해당 노드를 서비스 대상에서 빼고 원인을 확인한 뒤 재동기화한다. 다른 노드에서 이미 확정한 변경을 되돌리거나, 적용 오류를 무시한 채 요청을 계속 받는 식으로 처리하면 안 된다.

또한 앱이 타임아웃을 받았다고 무조건 롤백됐다고 판단하면 안 된다. DB는 커밋했지만 성공 응답이 유실됐을 수 있다. 주문 요청 ID와 고유 제약으로 결과를 확인하고 중복 생성을 막는 처리가 필요하다.

<br>

## 6. 동기 복제면 어느 노드에서 읽어도 최신일까?

Galera는 **Virtually Synchronous Replication**으로 설명된다. 변경의 전파와 인증을 커밋 과정에서 조정하지만, 각 노드가 데이터에 적용하는 시점까지 완전히 같지는 않다.

```text
DB 1: 주문 커밋 성공
DB 2: 해당 Write-set이 적용 대기열에 있음

앱이 즉시 DB 2에서 주문 조회 → 아직 안 보일 수 있음
```

따라서 커밋 성공을 “세 DB가 모두 데이터 파일 반영까지 끝냈다”로 이해하면 안 된다. 쓰기 직후 조회에는 같은 writer를 사용하거나, `wsrep_sync_wait`로 필요한 동기화를 기다리는 방법을 검토한다. 대기 비용과 트랜잭션의 스냅샷·격리 수준도 함께 고려해야 한다. [Galera 시스템 변수](https://mariadb.com/docs/galera-cluster/reference/galera-cluster-system-variables)

인증 검사가 모든 업무 조건을 보호하는 것도 아니다. 두 당직자가 각각 다른 행에 저장돼 있다고 해보자. 두 트랜잭션이 동시에 “다른 당직자가 남아 있다”고 읽고 자기 행을 비활성화하면, 서로 다른 행을 변경했는데도 당직자가 아무도 남지 않는 결과가 가능하다.

이런 **Write Skew**는 단순한 동일 행 쓰기 충돌 검사만으로 해결되지 않는다. 여러 행에 걸친 업무 조건에는 별도의 동시성 제어가 필요하다. Galera를 사용한다고 클러스터 전체에 Serializable이 자동으로 제공되는 것은 아니다. [Galera 정합성·격리 수준 제한](https://github.com/mariadb-corporation/mariadb-docs/blob/main/galera-cluster/reference/mariadb-galera-cluster-known-limitations.md)

이전에 [동시성 제어 방법]({% post_url 2026-11-23-concurrency-control-methods %})에서 다뤘던 문제도 그대로 남는 것이다. 복제된 값이 같더라도 “당직자가 최소 한 명은 있어야 한다”는 조건까지 지켜졌다는 뜻은 아니다.

<br>

## 7. 장애가 났던 DB는 어떻게 따라잡을까?

복구된 DB 3에는 중단돼 있던 동안의 변경이 빠져 있다. 이 데이터를 따라잡는 방법은 두 가지다.

| 방식 | 전달하는 데이터 | 조건 |
| --- | --- | --- |
| IST — Incremental State Transfer | 누락된 변경분 | 호환되는 상태 이력과 필요한 Write-set이 donor에 남아 있음 |
| SST — State Snapshot Transfer | 전체 상태 스냅샷 | 신규 노드이거나 IST 조건을 충족하지 못함 |

최근 Write-set은 **GCache**에 보관한다. 잠깐 중단됐다 돌아온 노드는 이 캐시에서 빠진 변경만 받을 수 있다. 오래 중단돼 필요한 이력이 사라졌다면 전체 스냅샷을 받아야 한다. [IST와 GCache](https://mariadb.com/docs/galera-cluster/high-availability/rapid-node-recovery-with-ist-and-the-gcache)

데이터를 제공하는 노드는 Donor, 받는 노드는 Joiner라고 한다. SST가 donor에 주는 영향은 전송 방식에 따라 다르다. 모든 SST가 donor를 전체 전송 시간 동안 읽기 전용으로 만드는 것은 아니며, `mariadb-backup` 같은 비차단 방식도 있다. 그래도 백업·전송 I/O 부하는 발생한다. [MariaDB Backup SST](https://mariadb.com/docs/galera-cluster/high-availability/state-snapshot-transfers-ssts-in-galera-cluster/mariadb-backup-sst-method)

클러스터 전체가 중단됐다면 복구 기준 노드도 중요하다. 아무 노드나 새 클러스터로 시작하면 최신 변경을 잃을 수 있어, 복구된 트랜잭션 위치와 `safe_to_bootstrap` 등을 확인하는 절차가 필요하다.

<br>

## 8. Galera도 로그 파일을 만들까?

이전에 PostgreSQL CDC를 공부할 때는 WAL에서 변경을 읽는 흐름을 봤다. 그렇다면 Galera는 클러스터 전체가 로그 파일 하나를 공유하는 걸까?

로그도 각 노드가 따로 만든다. MariaDB에는 용도에 따라 여러 종류의 기록이 있다.

| 기록 | 주요 역할 |
| --- | --- |
| InnoDB Redo log | 장애 후 변경 복구 |
| InnoDB Undo log | 롤백과 MVCC의 이전 버전 조회 |
| Binary log — binlog | 일반 복제·시점 복구·로그 기반 CDC에 사용하는 변경 이벤트 |
| Galera Write-set / GCache | 노드 간 변경 복제와 누락 변경 재전송 |

InnoDB는 메모리의 페이지를 변경하면서 redo 정보를 만든다. 변경된 페이지를 데이터 파일에 쓰기 전에 필요한 redo를 영속화하는 것이 Write-Ahead Logging의 핵심이다. 평상시 모든 UPDATE가 로그 파일을 다시 읽어서 실행된다는 의미는 아니다. [InnoDB Redo Log](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-redo-log), [MariaDB 구조](https://mariadb.com/docs/server/server-management/install-and-upgrade/mariadb/migrating-to-mariadb/migrating-to-mariadb-from-sql-server/understanding-mariadb-architecture)

Galera는 DB 1의 redo 파일을 다른 DB에 그대로 복사하지 않는다. Write-set을 전달받은 DB 2도 자기 InnoDB에서 변경을 적용하고 자기 redo·undo를 사용한다. 같은 주문을 저장하더라도 각 노드의 물리 로그 파일은 다를 수 있다.

CDC Connector는 보통 binlog를 읽는다. GCache는 Galera 노드가 누락된 변경을 따라잡을 때 사용하는 캐시다.

<br>

## 9. Galera에서 CDC를 연결하려면

MariaDB의 일반적인 로그 기반 CDC는 binlog를 읽는다. Galera에서도 binlog를 활성화해 연결할 수 있지만, **선택한 노드의 binlog에 어떤 변경이 기록되는지**부터 확인해야 한다.

```text
주문 서비스 → DB 1 ── Galera 복제 ──→ DB 2
회원 서비스 ───────────────────────→ DB 2
                                      │
                              DB 2의 binlog
                                      │
                                CDC Connector
```

DB 2에 회원 변경만 기록되고 DB 1에서 복제받은 주문 변경은 기록되지 않는다면, DB 2만 읽는 CDC는 주문을 놓친다. MariaDB Galera에서 복제받은 Write-set까지 binlog에 남기려면 `log_bin`과 함께 `log_slave_updates=ON`을 확인해야 한다. [Galera와 일반 복제 연결](https://mariadb.com/docs/galera-cluster/high-availability/using-mariadb-replication-with-mariadb-galera-cluster/using-mariadb-replication-with-mariadb-galera-cluster-using-mariadb-replica)

binlog에 변경이 남는 것까지 확인했다면, CDC 연결과 복구 조건을 살펴볼 차례다.

- Connector가 사용하는 MariaDB 버전·이벤트 형식과 호환되는지 확인한다.
- 변경 전후 값이 필요한 경우 binlog 형식과 row image 설정을 확인한다.
- CDC 중단 시간을 감당할 binlog 보존 기간을 정한다.
- 다른 노드로 전환할 때 이어 읽을 위치를 어떻게 찾는지 확인한다.
- 재연결과 재처리로 같은 이벤트를 다시 받아도 안전하게 처리한다.

DB 1의 `binlog.000123:456`이 DB 2의 같은 파일명·위치와 대응한다고 가정하면 안 된다. GTID를 사용하더라도 MariaDB의 GTID와 Galera의 상태 식별자를 구분하고, 실제 Connector가 지원하는 전환 방식과 필요한 설정을 확인해야 한다.

모든 노드의 binlog를 동시에 읽으면 더 안전할 것 같지만, 복제된 동일 변경을 여러 번 수집할 수도 있다. 어느 노드에서 수집하고 장애 시 어디로 옮길지부터 정해야 한다. 알림처럼 외부 동작으로 이어지는 CDC라면 이전에 정리한 [Outbox와 중복 처리]({% post_url 2026-11-18-cdc-user-notifications %})도 함께 필요하다.

<br>

## 10. 운영할 때 남는 문제들

### 노드 수만큼 쓰기 성능이 늘지는 않는다

DB 세 대에 요청을 나눠도 각 노드는 다른 두 노드의 변경까지 적용한다. 요청 실행 부하는 분산할 수 있지만 복제 적용 비용이 사라지지는 않는다.

느린 노드에 적용할 변경이 쌓이면 **Flow Control**이 새 변경의 복제를 일시적으로 멈춰 따라잡을 시간을 준다. 한 노드의 느린 디스크나 큰 트랜잭션이 클러스터 전체의 쓰기 지연으로 이어질 수 있는 이유다. [Galera Flow Control](https://mariadb.com/docs/galera-cluster/galera-management/performance-tuning/flow-control-in-galera-cluster/)

큰 트랜잭션에는 Galera 4의 [Streaming Replication](https://mariadb.com/docs/galera-cluster/galera-management/performance-tuning/using-streaming-replication-for-large-transactions)을 사용할 수도 있다. 앞서 설명한 기본 흐름과 달리 실행 중인 트랜잭션을 조각으로 나눠 복제·인증한다. 추가 기록과 롤백 비용이 있으므로 적용할 작업을 골라야 한다.

### 쓰기를 한 노드에 모으는 이유

서로 다른 데이터를 주로 다루는 서비스라면 노드별 분산을 검토할 수 있다. 반대로 주문·취소·재고 보정처럼 같은 행을 자주 수정한다면 한 writer에 모으는 편이 노드 간 충돌을 줄일 수 있다. 단일 writer여도 로컬 데드락과 재시도 처리는 필요하다.

프록시를 두 개 운영한다면 각자의 writer 선택도 살펴야 한다. 두 ProxySQL에 각각 `max_writers=1`을 설정했다고 클러스터 전체에 동일한 writer 하나가 강제되는 것은 아니다. 관측한 장애 상태가 다르면 다른 노드를 선택할 수 있다.

### DB HA와 서비스 전체 HA는 다르다

앱 2대, Galera DB 3대, NAS 1대가 있다고 해보자.

| 계층 | 담당할 문제 |
| --- | --- |
| Keepalived와 VIP | 앱 진입 주소의 소유권 전환 |
| HAProxy | 정상 앱으로 요청 분산 |
| ProxySQL 등 DB 접속 계층 | 정상 Galera 노드로 연결 |
| Galera | 데이터 복제·인증·쿼럼 |
| NAS | 공유 파일 저장과 스토리지 장애 대응 |

Galera가 정상이어도 앱이 죽은 DB의 IP에 계속 연결하면 요청은 실패한다. DB 세 대가 같은 NAS에 데이터 파일을 두었다면 NAS 장애가 전체 DB 장애로 이어질 수도 있다.

복제는 백업도 아니다. 잘못된 DELETE도 복제되므로 별도 백업과 복원 시험이 필요하다. 실제 도입 시에는 노드 장애뿐 아니라 네트워크 분리, 재합류, 커밋 응답 유실, CDC 재연결을 업무 요청과 함께 시험해야 한다.

<br>

## 마치며

처음에는 “모든 DB에서 쓰기가 가능하면 더 빠르지 않을까?” 싶었다. 그런데 각 노드가 다른 노드의 변경까지 적용해야 하고, 같은 데이터를 수정하면 재시도 비용도 생긴다. Galera에서도 쓰기를 한 노드에 모으는 구성을 쓰는 이유를 이제 조금 알 것 같다.

다음에는 주문·회원 요청을 서로 다른 노드에 보내서, 다른 행을 수정할 때와 같은 재고를 수정할 때의 결과를 비교해보고 싶다. 노드를 하나 중단한 뒤 복구했을 때 binlog에 어떤 변경이 남는지도 확인해보면 CDC 연결까지 이해하는 데 도움이 될 것 같다.

<br>

## 참고 자료

- [SightStudio — Galera Cluster에 대해 알아보자](https://sightstudio.tistory.com/59)
- [MariaDB — Certification-Based Replication](https://mariadb.com/docs/galera-cluster/galera-architecture/certification-based-replication)
- [MariaDB — Understanding Quorum, Monitoring, and Recovery](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery)
- [MariaDB — Using MariaDB Replication with MariaDB Galera Cluster](https://mariadb.com/docs/galera-cluster/high-availability/using-mariadb-replication-with-mariadb-galera-cluster/using-mariadb-replication-with-mariadb-galera-cluster-using-mariadb-replica)
