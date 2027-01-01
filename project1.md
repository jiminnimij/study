# StudioXBE 데이터 아키텍처 리팩토링 계획 — ERD와 트랜잭션부터 분산 처리와 확장까지

광고 시안 폴더를 다른 팀으로 옮기면 외부 디자이너에게만 공유했던 파일이 새 팀에도 보일까? 결제 승인 직후 서버가 멈추면 같은 주문에 크레딧을 두 번 지급할 수도 있을까? 두 상황 모두 요청을 다시 처리할 때 어떤 데이터를 기준으로 판단할지가 중요하다.

StudioXBE 코드를 따라가며 **오류가 났을 때 사용자에게 미치는 영향과 복구 난이도**를 기준으로 개선 순서를 정했다. 먼저 접근 권한과 결제 내역을 지키고, 파일 삭제와 시안 생성을 중단된 지점에서 복구할 수 있게 한다. 그다음 조회 비용과 작업 대기 시간을 측정해 복제나 분산 처리가 필요한 곳을 찾는다.

분석 기준은 `develop`의 `ec63057`이다. Java 17, Spring Boot 3.5.5, Spring Data JPA와 Redis, MySQL 드라이버를 사용한다. 그림은 엔티티 매핑에서 복원한 논리 ERD다. 운영 DB의 제약과 실행 계획은 별도로 확인해야 한다. 개선 SQL은 MySQL 8.4와 InnoDB를 가정했다. [분석한 소스](https://github.com/jiminnimij/StudioXBE/tree/ec63057ee05833469f06fdac5e2cec79464faf08) · [빌드 설정](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/build.gradle)

## 1. 사용자에서 광고 시안까지 이어지는 관계

프로젝트 목록을 만들 때 출발점은 폴더다. `project`에는 사용자 ID가 없다. 사용자와 폴더 사이에 놓인 `folder_managers`가 직접 부여한 권한을 담고, 서비스가 상속 규칙을 적용해 프로젝트를 읽을 수 있는지 판단한다.

![사용자와 폴더는 folder_managers로 연결된다. 한 폴더에 여러 프로젝트가 속하며 프로젝트마다 결과물 여러 개와 최대 한 개의 채팅방이 연결된다.](./assets/project1/workspace.svg)


| 관계 | 코드를 읽을 때 주목할 점 |
| --- | --- |
| 사용자 ↔ 폴더 | 한 사용자가 여러 폴더에 참여하고 한 폴더에도 여러 사용자가 참여한다. 연결 행에 `permission`과 `link_mode`가 있다. |
| 폴더 → 프로젝트 → 결과물 | 프로젝트의 폴더는 필수다. `images`는 생성 버전을 여러 행으로 보관하고 채팅에서 만든 영상도 이 엔티티로 저장한다. 프로젝트에는 썸네일 키가 따로 있다. |
| 템플릿 → 프로젝트 | 프로젝트의 `template_id`는 선택 값이다. `template_keyword`는 템플릿마다 검색용 키워드를 여러 개 담는다. `items`는 카테고리와 URL을 가진 독립 엔티티다. |
| 프로젝트 → 채팅방 → 메시지 | `chat_room.project_id`에 유일 조건이 있다. 기록을 처음 조회할 때도 방을 생성할 수 있다. 방은 선택 대기 상태를, 메시지는 발화와 첨부 키를 담는다. |

예를 들어 프로젝트를 다른 폴더로 옮기면 `ProjectService.moveProject`는 원래 폴더와 목적지의 쓰기 권한을 확인한 뒤 프로젝트의 폴더를 바꾼다. 결과물은 같은 `project_id`를 계속 참조한다. 이 구조에서는 이미지마다 폴더 ID를 고칠 필요가 없다. [Project](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/entity/Project.java) · [ProjectService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/service/ProjectService.java) · [ChatService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatService.java)

### 요청 하나에 JPA와 JDBC가 함께 등장하는 이유

| 요청 | 서비스에서 실제로 따라가는 경로 |
| --- | --- |
| 프로젝트의 이미지 목록 | `getProjectWithFolderById` → `isUserReadable` → `ClosureFolderRepository.findPermission` → `ImageRepository.findByProject` → 페이지 정보와 DTO |
| 하위 폴더 생성 | 부모 조회와 쓰기 권한 검사 → `saveAndFlush` → JDBC로 부모의 모든 조상 경로와 자기 경로 삽입 |
| 폴더 이동 | 양쪽 쓰기 권한과 순환 검사 → `Folder.move` → JDBC로 기존 경로 삭제와 신규 경로 삽입 → 네이티브 UPDATE로 ACL 루트 변경 |
| 템플릿 검색 | JPQL에서 키워드와 템플릿을 조인하고 응답 DTO 생성자로 필요한 열만 전달 |

`@EntityGraph(attributePaths = "folder")`는 프로젝트를 가져올 때 폴더도 함께 로딩하도록 지정한다. 목록에서는 응답에 필요한 필드가 정해져 있어 템플릿 검색처럼 DTO를 직접 만들 수 있다. 경로를 복사할 때는 `INSERT ... SELECT` 한 문장으로 여러 행을 만든다. 부모의 조상 수만큼 자바 객체를 만들 필요가 없다. [ProjectRepository](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/repository/ProjectRepository.java) · [TemplateKeywordRepository](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/template/repository/TemplateKeywordRepository.java) · [Spring Data JPA의 조회 그래프](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)

> 👩‍💻 **함께 알아두면 좋은 내용 · JDBC가 읽는 시점**
>
> `createSubFolder`는 새 폴더를 `saveAndFlush`한 뒤 JDBC에 ID를 넘긴다. flush는 영속성 컨텍스트의 변경을 DB에 반영하고, 커밋은 트랜잭션을 확정한다. 두 작업이 같은 트랜잭션에 참여하려면 JPA와 JDBC가 같은 데이터 소스와 이를 지원하는 트랜잭션 관리자를 사용해야 한다. [FolderService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/service/FolderService.java) · [JpaTransactionManager](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html)

DB 밖의 데이터도 있다. `ChatService`는 S3에 올린 파일의 객체 키를 저장한다. Redis에는 이메일 인증 토큰, 비밀번호 재설정 코드, 인증 완료 표시 두 종류, 사용자별 리프레시 토큰, 통화 쌍별 환율까지 여섯 종류의 `@RedisHash`가 있다. 예컨대 `verifiedEmail`의 TTL은 300초, `exchangeRate`는 90,000초(25시간)다. Spring Data Redis는 양수 TTL을 설정한 키에 만료 명령을 적용한다. 환율 캐시가 만료된 뒤에도 과거 결제 금액을 설명하려면 승인 당시의 환산 근거를 결제와 함께 보관해야 한다. [ExchangeRate](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/redis/ExchangeRate.java) · [Spring Data Redis의 TTL](https://docs.spring.io/spring-data/redis/reference/redis/redis-repositories/expirations.html)

### 저장소와 실행 방식에 따라 달라지는 실패 지점

| 코드에서 확인한 구조 | 이 구조에서 따져 볼 질문 |
| --- | --- |
| MySQL과 Redis, S3를 함께 사용한다. | 각 저장소가 일시적으로 응답하지 않을 때 어떤 동작을 계속할 수 있는가? |
| 시안은 병렬로 생성하고 정기 결제는 스케줄로 실행한다. | 요청이 끝나는 시점과 실패할 때 다시 시작하는 단위는 무엇인가? |
| 사용자별 분산 락과 DB 트랜잭션을 함께 쓴다. | 여러 사용자가 같은 방을 바꾸거나 서버가 교체돼도 규칙이 지켜지는가? |

저장소의 빌드와 배포 설정에서는 MySQL 복제 토폴로지, 테이블 파티션 DDL, Kafka나 Hadoop을 운영하는 구성을 확인할 수 없었다. 뒤에서 다룰 복제본과 이벤트 스트림, 맵리듀스는 부하와 복구 요건에 따라 검토할 설계안이다. [빌드 의존성](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/build.gradle) · [서비스 구성](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/docker-compose.yml) · [배포 워크플로](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/.github/workflows/deploy.yml)

## 2. 폴더를 옮길 때 상속을 어디서 멈출까?

폴더 이동은 직접 부모(`parent_folder`), 조상과 자손의 경로(`closure_folders`), 권한 탐색을 멈출 경계(`acl_root_folder_id`)를 함께 바꾼다. 셋이 어긋나면 이동 직후부터 공유 범위가 달라질 수 있어 가장 먼저 살펴볼 부분이다.

`A → B → C` 순서로 폴더를 만들었다고 하자. Closure Table은 트리에서 도달할 수 있는 조상과 자손의 쌍을 미리 저장한다. 자기 자신까지 포함하면 다음 여섯 행이 생긴다.

| 조상 | 자손과 거리(depth) |
| --- | --- |
| A | A(0), B(1), C(2) |
| B | B(0), C(1) |
| C | C(0) |

C에서 사용자 한 명의 권한을 찾으면 C, B, A 순으로 후보가 나온다. `findPermission`은 이 중 ACL 루트 아래에 있는 후보만 남기고 `depth`가 가장 작은 행을 고른다. B가 ACL 루트라면 A에서 받은 권한은 후보에서 빠진다. 전체 사용자 목록은 `ROW_NUMBER()`로 사용자별 순번을 매겨 각자의 첫 행을 고른다. [권한 조회 SQL](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/ClosureFolderRepository.java)

이 구조는 조직도나 카테고리처럼 하위 전체를 자주 읽을 때 유용하다. 대신 한 줄로 이어진 폴더 n개에 경로가 n(n+1)/2개 생긴다. 이동할 때도 새 부모의 조상 수(자기 포함)에 이동할 서브트리의 폴더 수를 곱한 만큼 새 경로를 넣는다. 새 경로의 거리는 ‘새 부모까지의 거리 + 새로 연결한 한 단계 + 이동 루트에서 자손까지의 거리’다. [경로 생성](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/ClosureFolderInsertRepository.java) · [이동 SQL](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/ClosureFolderMoveRepository.java)

### 경로는 맞는데 권한이 달라지는 경우

다음은 `moveFolder`가 호출하는 `updateAclRootForSubtree`의 원문이다. 목적지의 ACL 루트가 `newRootId`로 들어간다. [FolderRepository](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/FolderRepository.java)

```sql
UPDATE folders f
JOIN closure_folders cf
  ON cf.descendant_folder_id = f.folder_id
SET f.acl_root_folder_id = :newRootId
WHERE cf.ancestor_folder_id = :targetFolderId
```

![B를 D 아래로 옮기면 현재 SQL은 B와 C, E의 ACL 루트를 모두 D로 바꾼다. 독립 권한을 유지하려면 C와 E는 C를 가리켜야 한다.](./assets/project1/acl-move.svg)

그림의 C는 `UNLINK`이고 E는 C의 권한을 상속한다. 현재 SQL은 B의 모든 자손을 갱신하므로 C와 E의 ACL 루트도 D가 된다. 예를 들어 D에만 직접 권한이 있는 사용자가 있다면 이동 뒤 C의 권한 조회에 D의 행이 포함될 수 있다. C의 `link_mode`는 여전히 `UNLINK`다.

**이동 뒤에도 독립적으로 공유한 폴더의 경계를 유지한다**는 정책을 채택한다면, 각 폴더에서 가장 가까운 `UNLINK` 조상을 다시 찾으면 된다. 다음은 경로를 바꾼 직후 실행할 대체 SQL이다. 깊이 0을 포함하므로 이동 대상 자체가 `UNLINK`인 경우도 처리한다.

```sql
WITH ranked AS (
    SELECT sub.descendant_folder_id AS folder_id,
           boundary.folder_id AS root_id,
           ROW_NUMBER() OVER (
               PARTITION BY sub.descendant_folder_id
               ORDER BY path.depth, boundary.folder_id
           ) AS rn
    FROM closure_folders sub
    JOIN closure_folders path
      ON path.descendant_folder_id = sub.descendant_folder_id
    JOIN folders boundary
      ON boundary.folder_id = path.ancestor_folder_id
     AND boundary.link_mode = 'UNLINK'
    WHERE sub.ancestor_folder_id = :targetFolderId
)
UPDATE folders f
JOIN ranked r ON r.folder_id = f.folder_id AND r.rn = 1
SET f.acl_root_folder_id = r.root_id;
```

이 계산은 모든 경로에 독립 루트가 한 개 이상 있다는 전제가 필요하다. 후보가 없는 폴더는 조인에서 빠지므로 먼저 후보를 얻은 폴더 수와 이동 대상 수를 비교하고 누락이 있으면 이동을 취소한다. 값이 그대로인 행도 있어 UPDATE의 변경 건수로 검증하면 틀릴 수 있다. 링크를 끊거나 다시 연결하는 `changeLinkMode`에도 같은 규칙을 적용한다. 루트 이동을 허용할지, 이동 때 직접 부여한 권한을 유지할지도 함께 정해야 한다. [Folder의 생성과 이동](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/entity/Folder.java) · [링크 변경과 이동](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/service/FolderService.java)

### 권한 한 건을 식별하는 키

`FolderManagerBulkRepository`는 상속을 끊을 때 부모의 유효 권한을 복사한다. 아래는 기존 SQL이다. [일괄 저장 코드](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/FolderManagerBulkRepository.java)

```sql
INSERT INTO folder_managers (folder_id, user_id, permission, link_mode, created_at, updated_at)
VALUES (?, ?, ?, (SELECT link_mode FROM folders WHERE folder_id = ?), NOW(), NOW())
ON DUPLICATE KEY UPDATE
    permission = VALUES(permission),
    link_mode = VALUES(link_mode),
    updated_at = NOW()
```

MySQL은 기본 키나 유일 키가 충돌해야 UPDATE로 넘어간다. 자동 생성 ID만 유일하다면 같은 사용자를 같은 폴더에 두 번 넣어도 새 ID가 생긴다. `FolderManager`와 `ClosureFolder`의 매핑에는 아래 두 복합 유일 키가 보이지 않는다. 실제 적용 전 `SHOW CREATE TABLE`과 `SHOW INDEX`로 기존 제약부터 확인하자. [FolderManager](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/entity/FolderManager.java) · [ClosureFolder](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/entity/ClosureFolder.java) · [MySQL의 중복 키 처리](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html)

```sql
SELECT folder_id, user_id, COUNT(*) AS copies
FROM folder_managers
GROUP BY folder_id, user_id HAVING COUNT(*) > 1;

SELECT ancestor_folder_id, descendant_folder_id, COUNT(*) AS copies
FROM closure_folders
GROUP BY ancestor_folder_id, descendant_folder_id HAVING COUNT(*) > 1;

-- 중복과 기존 인덱스를 확인하고 정리한 뒤 적용할 후보
ALTER TABLE folder_managers
    ADD UNIQUE KEY uq_folder_user (folder_id, user_id);
ALTER TABLE closure_folders
    ADD UNIQUE KEY uq_path (ancestor_folder_id, descendant_folder_id),
    ADD KEY ix_up (descendant_folder_id, depth, ancestor_folder_id);
```

같은 사용자에게 READ와 WRITE가 동시에 있다면 어떤 권한이 유효했는지 먼저 확인한다. 경로의 깊이가 충돌하면 `parent_folder`에서 경로를 재구성해 대조한다. `uq_path`는 조상으로 시작하는 하위 탐색에, `ix_up`은 자손을 고정하고 가까운 조상 순으로 읽는 쿼리에 맞췄다. 복합 인덱스는 왼쪽 열부터 정렬되므로 두 탐색 방향의 비용이 다르다. 인덱스를 늘리면 폴더 이동 때 갱신할 항목도 늘어난다. [MySQL 복합 인덱스](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)

> 👩‍💻 **MySQL 8.4에서 새 행을 참조하는 방법** · 2026-12-31 확인
>
> 위 SQL에서 갱신할 값을 가리키는 `VALUES(permission)` 문법은 MySQL 8.4에서 사용 중단 권고 대상이다. 새 행에 별칭을 붙이면 입력값의 출처가 분명해진다. 예를 들어 `VALUES (...) AS incoming ON DUPLICATE KEY UPDATE permission = incoming.permission, link_mode = incoming.link_mode, updated_at = NOW()`로 바꿀 수 있다. [MySQL 공식 문서](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html)

유일 키가 해결하는 범위도 구분해야 한다. `inviteManager`는 인원을 세고 5명 미만이면 초대한다. 4명일 때 서로 다른 두 사람을 동시에 초대하면 두 요청이 모두 검사를 통과할 수 있다. 같은 폴더에 대한 초대는 트랜잭션 첫 단계에서 해당 폴더 행을 `SELECT ... FOR UPDATE`로 잠그고 인원을 다시 세는 방식으로 직렬화할 수 있다. 상속된 권한까지 제한에 포함한다면 상위 권한 변경도 같은 잠금 규칙에 참여해야 한다. 잠금 범위가 넓어질수록 서로 기다리는 요청이 늘어난다. [초대 처리](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/service/FolderManagerService.java) · [InnoDB 잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

## 3. 결제 한 건으로 크레딧을 몇 번 지급했을까?

구독 영역은 현재 사용량을 나타내는 `user_plans`, 청구 기간을 기록하는 `subscriptions`, 추가 구매분인 `extra_credits`로 나뉜다. `UserPlanService`는 현재 요금제의 기본 제공량에서 사용량을 빼고 유효한 추가 크레딧을 더한다. 추가분은 시작 시각을 포함하고 종료 시각을 제외해 합산하며 가장 이른 만료 시각도 구한다. [요금제 조회](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/UserPlanService.java) · [추가분 집계](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/repository/ExtraCreditRepository.java)

![사용자 한 명에게 요금제 최대 한 건과 여러 구독, 결제 수단, 결제 이력, 추가 크레딧이 연결된다. 추가 크레딧과 결제 이력 사이에는 직접 매핑이 없다.](./assets/project1/payment.svg)

`PaymentHistory`는 테이블명을 명시하지 않아 그림에 클래스명을 썼다. `extra_credits.user_plan_id`는 이름과 달리 추가 지급 행 자체의 자동 생성 기본 키다. `UserPlan`과 연결된다고 읽기 쉬우므로 새 스키마에서는 `extra_credit_id`로 이름을 맞추는 편이 좋다. 더 중요한 문제는 같은 사용자가 같은 상품을 두 번 샀을 때 어느 지급이 어느 결제에서 왔는지 식별하기 어렵다는 점이다. [PaymentHistory](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/PaymentHistory.java) · [ExtraCredit](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/ExtraCredit.java)

### 승인 요청 전에 주문번호와 금액을 확정하기

`CreditPaymentService.buyCredit`의 일부다. 결제 키를 받은 뒤 여기서 주문번호를 새로 만든다. [CreditPaymentService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/CreditPaymentService.java)

```java
String orderId = UUID.randomUUID().toString();
PaymentHistory paymentHistory = PaymentHistory.createPaymentHistory(user, orderId, option.getPrice());
paymentHistoryRepository.save(paymentHistory);

long amount = BigDecimal.valueOf(option.getPrice())
        .multiply(exchangeRateService.getKrwRate())
        .setScale(0, RoundingMode.HALF_UP)
        .longValue();

CreditPaymentRequest creditPaymentRequest = new CreditPaymentRequest(paymentKey, orderId, amount);
```

토스페이먼츠에서 `orderId`는 결제 요청 때 상점이 부여한 주문 식별자다. 승인 단계에서 새 UUID를 만들면 최초 주문과 같은 번호임을 보장할 수 없다. 또 이력의 `amount`에는 처음에 옵션 가격이 들어가고, 승인 응답을 반영할 때 `totalAmount`로 바뀐다. 예를 들어 100크레딧의 가격 4에 가상의 환율 1,350원을 곱하면 승인 요청액은 5,400원이다. 같은 열을 읽어도 처리 시점에 따라 단위가 달라진다. [토스페이먼츠 결제 API](https://docs.tosspayments.com/reference) · [가격 옵션](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/enums/CreditOption.java) · [승인 응답 반영](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/BillingKeyApprovalService.java)

주문을 먼저 만들고 서버가 계산한 원화 금액과 주문번호를 결제 화면에 전달하자. 주문에는 사용자, 옵션, 지급 수량, 원가격과 통화, 적용 환율, 확정 원화 금액을 저장한다. 승인 때는 주문의 소유자와 금액을 대조하고 저장된 값을 그대로 사용한다. 현재 `paidAt`은 READY 생성과 실패 시에도 설정되므로 성공 시각은 `approved_at`, 시도 시각은 `attempted_at`처럼 의미를 분리한다.

| 처리 단계 | 저장할 사실 | 중간에 멈췄을 때 |
| --- | --- | --- |
| 짧은 트랜잭션 1 | 유일한 주문번호로 주문을 저장하고 승인 시도 시 READY에서 PROCESSING으로 조건부 변경한다. | 변경 건수가 0이면 기존 결과나 진행 상태를 돌려준다. |
| 외부 승인 호출 | 확정한 주문번호와 금액으로 요청한다. | 응답이 끊기면 결과 미확정으로 두고 원래 주문번호로 조회한다. |
| 짧은 트랜잭션 2 | 응답의 주문번호·금액·승인 상태를 확인하고 성공 기록과 지급을 함께 커밋한다. | 커밋 전 장애가 나면 미완료 주문을 조회해 같은 확정 절차를 다시 수행한다. |

`@Transactional` 안에서 HTTP 요청을 보내도 MySQL의 롤백이 이미 처리된 외부 승인을 취소해 주지는 않는다. 예를 들어 승인 직후 서버가 멈추면 먼저 커밋해 둔 주문이 복구의 출발점이 된다. Spring의 기본 롤백 규칙은 런타임 예외와 Error에 적용된다. 이 프로젝트의 `TossService`는 통신 중 발생한 `IOException`을 자체 예외로 감싸므로 호출부의 `throws IOException`만 보고 트랜잭션 결과를 단정하기 어렵다. [TossService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/TossService.java) · [Spring의 롤백 규칙](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)

### 같은 주문을 다시 처리해도 지급은 한 번만

한 주문이 추가 크레딧 한 건을 만든다는 정책을 가정하자. 새 주문 테이블과 기존 지급 테이블을 연결하는 최소 예시다. 실제 주문에는 앞서 정한 환산 근거와 승인 응답 필드도 보관한다.

```sql
CREATE TABLE credit_order (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL UNIQUE,
    user_id BIGINT NOT NULL,
    amount_krw BIGINT NOT NULL,
    grant_units INT NOT NULL,
    status VARCHAR(20) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    CHECK (amount_krw > 0 AND grant_units > 0)
);

ALTER TABLE extra_credits
    ADD COLUMN credit_order_id BIGINT NULL,
    ADD UNIQUE KEY uq_credit_grant (credit_order_id),
    ADD FOREIGN KEY (credit_order_id) REFERENCES credit_order(id);
```

```sql
-- 외부 호출 전에 한 요청만 승인 시도를 맡는다.
UPDATE credit_order
SET status = 'PROCESSING'
WHERE order_id = :orderId AND user_id = :userId AND status = 'READY';
```

지급 시에도 주문 행을 잠그고 이미 성공했으면 기존 지급 결과를 반환한다. 새 지급의 사용자와 수량은 저장된 주문에서 가져온다. 재처리 경로 두 곳이 동시에 INSERT를 시도해도 유일 키가 같은 주문의 두 번째 지급을 막는다. 이것이 같은 요청을 여러 번 처리해도 결과가 한 번 처리한 것과 같도록 만드는 **멱등성**이다. 기존 지급을 수용하려고 열을 NULL 허용으로 추가했으므로 신규 구매에서는 주문 연결을 필수로 검사한다. 과거 행은 근거가 있는 경우에만 연결한다.

결제 수단도 건수를 맞춰야 한다. `BillingKey.user`는 다대일인데 저장소는 아래처럼 한 건을 기대한다. 재발급 이력을 보관하면 비활성 키도 조회 대상이다. [BillingKey](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/BillingKey.java) · [BillingKeyRepository](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/repository/BillingKeyRepository.java)

```java
Optional<BillingKey> findByUser(User user);
```

구독을 갱신할 때는 해당 구독이 가리키는 결제 수단의 소유자와 활성 상태를 확인한다. 최초 결제에는 방금 발급한 키를 직접 전달할 수 있다. 사용자가 여러 결제 수단을 보유한다면 기본 수단을 명시하고, 한 개만 허용한다면 사용자별 활성 키 한 건이라는 규칙을 DB에서도 강제한다. [키 발급 경로](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/BillingKeyService.java) · [구독 매핑](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/Subscription.java)

## 4. 정기 결제 100건을 읽으면 100건마다 커밋될까?

서울 시각 03시에 실행되는 `approveTodaySubscriptions`는 다음 날 0시보다 청구 시각이 이른 구독을 ID 순으로 100건씩 읽는다. 마지막 ID를 다음 조회의 하한으로 쓰므로 앞쪽 행이 처리 대상에서 빠져도 페이지 번호가 밀리지 않는다. 다만 오늘 오후에 청구 예정인 구독도 이 날짜 조건을 통과한다. 업무 기준이 ‘오늘 청구분’인지 ‘지금까지 도래한 청구분’인지에 따라 경계가 달라진다. [BillingScheduler](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/schedule/BillingScheduler.java) · [대상 조회](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/repository/SubscriptionRepository.java)

다음은 반복문 안의 실제 조회 코드다. [SubscriptionService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/SubscriptionService.java)

```java
List<Subscription> subscriptions = subscriptionRepository.findDailyBillingTargets(
        startOfTomorrow,
        now,
        lastId,
        activeStatuses,
        PageRequest.of(0, BATCH_SIZE)
);
```

`BATCH_SIZE`는 한 번에 가져올 행 수다. 바깥 메서드와 다른 빈의 `paySubscription`에 모두 `@Transactional`이 붙어 있어 기본 전파 방식인 `REQUIRED`에서는 전체 반복이 한 물리 트랜잭션에 참여한다. 한 건씩 결제 API를 호출하는 동안 앞서 변경한 엔티티와 잠금이 오래 남을 수 있다. 폴더 권한 저장의 `JdbcTemplate.batchUpdate`가 여러 SQL 실행을 묶는 것과도 목적이 다르다. [승인 처리](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/BillingKeyApprovalService.java) · [권한 일괄 저장](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/repository/FolderManagerBulkRepository.java)

예를 들어 첫 결제는 외부에서 성공하고 두 번째에서 런타임 예외가 발생했다고 하자. 예외가 내부 트랜잭션 프록시를 통과하면서 전체 트랜잭션이 롤백 대상으로 표시되면, 반복문이 예외를 잡고 세 번째 결제를 호출해도 마지막 커밋에서 `UnexpectedRollbackException`이 발생할 수 있다. 외부 승인과 내부 이력이 어긋나는 범위가 한 주문에서 배치 전체로 넓어진다. [Spring의 트랜잭션 전파](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)

> 👩‍💻 **함께 알아두면 좋은 내용 · 다음 호출과 최종 커밋을 각각 검증하기**
>
> `approveTodaySubscriptions_whenOnePaymentFails_continueNextPayment`는 Mockito로 첫 호출에서 예외를 만들고 다음 결제 호출을 검사한다. Spring 프록시와 실제 DB가 참여하는 통합 테스트에서는 결제 서버만 대역으로 두고, 작업이 끝난 다음 새 트랜잭션에서 첫 성공 이력과 실패 기록을 다시 읽어야 한다. [기존 테스트](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/test/java/net/studioxai/studioxBe/payment/SubscriptionServiceTest.java) · [Spring의 롤백 처리](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)

### 청구 회차와 재시도 시각을 보관하기

구독 42의 5월 청구를 예로 들자. 일괄 작업은 청구 대상 ID와 **갱신 전의 청구 예정 시각**을 가져와 회차를 등록한다. 등록한 뒤에는 같은 회차의 시도 횟수가 늘어도 주문번호를 유지한다. 아래는 한 구독의 같은 예정 시각에 정기 청구가 한 번이라는 정책을 사용한 예다.

```sql
CREATE TABLE billing_cycle (
    cycle_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    subscription_id BIGINT NOT NULL,
    due_at DATETIME(6) NOT NULL,
    order_id VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin NOT NULL UNIQUE,
    status VARCHAR(20) NOT NULL,
    retry_at DATETIME(6),
    UNIQUE KEY uq_cycle (subscription_id, due_at),
    KEY ix_retry (status, retry_at, cycle_id),
    FOREIGN KEY (subscription_id) REFERENCES subscriptions(subscription_id)
);
```

1. 긴 외부 트랜잭션을 없애고 대상 페이지를 짧게 읽는다. 같은 회차를 두 서버가 등록하면 유일 키 충돌 후 기존 회차를 조회한다. 기존 주문의 금액과 플랜도 회차에 고정한다.
2. 한 워커가 상태를 조건부로 바꿔 선점하고 커밋한다. 외부 승인 뒤 별도의 짧은 트랜잭션에서 이력, 기간 갱신, 월 사용량 초기화를 함께 처리한다. 처리 중인 회차에는 담당 워커와 선점 만료 시각을 기록한다. 구체적인 선점 SQL은 8절의 시안 생성 예제에서 살펴본다.
3. 승인이 거절된 건과 응답을 잃은 건을 구분한다. 응답이 불명확하면 주문부터 조회한다. 재시도 가능한 실패는 다음 실행 시각과 최대 시도 횟수를 기록하고 한도를 넘으면 수동 확인 대상으로 남긴다.

현재 `markBillingFailed`는 실패 응답 처리 시 `now.plusMinutes(30)`을 기록한다. 그런데 `BillingScheduler`에서 정기 승인 호출은 하루 한 번이고 재시도는 TODO로 남아 있다. 03시 실패 후 03시 30분부터 재시도할 수 있어도 그때 실행해 줄 호출자가 필요하다. 일정 주기로 `retry_at <= 현재 시각`인 회차를 선점하면 최초 청구와 재시도를 독립적으로 운영할 수 있다. 통신 예외로 실패 응답 처리에 도달하지 못한 경우에는 미확정 회차를 별도로 복구한다. [Subscription](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/Subscription.java) · [승인 스케줄](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/schedule/BillingScheduler.java) · [결제 호출](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/TossService.java)

배포 워크플로에는 Blue와 Green을 전환하는 절차가 있고 앱은 `@EnableScheduling`을 사용한다. 두 인스턴스가 같은 예약 시각에 살아 있다면 각 인스턴스에서 스케줄이 실행될 수 있다. HTTP 트래픽 전환과 예약 작업의 실행 주체는 별개다. 배포가 겹치는 시나리오에서도 회차별 선점과 중복 방지를 검증하자. [배포 설정](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/.github/workflows/deploy.yml) · [스케줄 활성화](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/StudioxBeApplication.java) · [Spring 스케줄링](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)

## 5. Redis가 비었을 때도 결제할 수 있을까?

Redis는 키로 값을 찾는 NoSQL 저장소다. 이 프로젝트에서는 같은 Redis 기술을 사용해도 값이 사라졌을 때의 의미가 다르다. 만료가 정상 동작인 데이터도 있고, 새 값을 가져올 때까지 업무가 멈추는 데이터도 있다.

| 데이터 | 현재 접근 방식 | 유실되거나 오래됐을 때 |
| --- | --- | --- |
| 리프레시 토큰 | 사용자 ID를 키로 저장하고 토큰 값으로도 조회한다. | 토큰을 찾지 못하면 갱신이 실패한다. 여러 기기의 세션을 각각 유지하려면 세션 식별자가 필요하다. |
| 인증 완료 표시 | 이메일을 키로 제한된 시간 동안 보관한다. | 만료 뒤에는 인증을 다시 진행해야 한다. |
| USD/KRW 환율 | `USD:KRW` 한 건을 조회한다. | `getKrwRate`가 예외를 던져 환산 경로가 중단된다. |
| 분산 락 | 사용자와 작업 종류를 조합한 키에 점유 시간을 둔다. | 점유 기록이 사라지면 같은 작업이 겹칠 수 있어 DB 확정 조건이 필요하다. |

[토큰 저장과 검색](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/infra/redis/service/TokenService.java) · [이메일 인증 표시](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/auth/entity/VerifiedEmail.java) · [환율 저장과 조회](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/service/ExchangeRateService.java) · [Redisson 연결 설정](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/infra/redis/config/RedissonConfig.java)

환율은 애플리케이션 준비 이벤트와 매일 서울 시각 오전 9시에 갱신한다. 월요일 09시에 저장한 값이 25시간 유효하다면 화요일 09시 갱신을 놓쳐도 10시까지는 남아 있다. 추가 갱신이 없으면 수요일 03시 정기 결제 때는 이미 만료됐다. 이때 조회 코드는 외부 API에서 다시 가져오지 않는다. [초기화 코드](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/Initializer/ExchangeRateInitializer.java) · [갱신 시각](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/schedule/ExchangeRateScheduler.java) · [환율 TTL](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/payment/entity/redis/ExchangeRate.java)

```java
ExchangeRate exchangeRate = exchangeRateRepository.findById(EXCHANGE_RATE_ID)
        .orElseThrow(() -> new ExchangeRateExceptionHandler(ExchangeRateErrorCode.NOT_FOUND_EXCHANGE_RATE));
```

환율 제공 시각과 서버가 수집한 시각을 함께 저장하고 최대 허용 경과 시간을 정책으로 정한다. 정상 값을 DB에 이력으로 저장하면 Redis가 비었을 때도 허용 범위 안의 마지막 값을 찾을 수 있다. 허용 시간을 넘겼다면 신규 환산은 보류하고 재수집한다. 이미 주문 금액이 확정된 건에는 주문에 저장한 값을 쓴다.

> 👩‍💻 **함께 알아두면 좋은 내용 · 복제와 재시작 복구**
>
> Redis의 RDB는 시점별 스냅샷을 만들고 AOF는 쓰기 명령을 기록한다. 기본 비동기 복제에서는 복제본에 도달하기 전에 주 서버가 멈추면 승격 뒤 최근 쓰기가 사라질 수 있다. Compose의 데이터 볼륨과 Redisson의 `useSingleServer()`만으로 실제 영속화 주기나 장애 전환 구성을 확정할 수 없다. [Redis 영속화](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Redis 복제](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) · [Compose](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/docker-compose.yml)

## 6. 폴더를 삭제하면 S3 파일까지 지워질까?

`deleteProject`는 채팅 메시지와 방, 이미지 행, 프로젝트를 순서대로 삭제한다. `deleteFolder`는 하위 폴더 ID를 깊은 순서로 모아 권한과 경로를 지운 뒤 다음 코드를 실행한다. [프로젝트 삭제](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/service/ProjectService.java) · [폴더 삭제](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/folder/service/FolderService.java)

```java
for (Long id : subFolderIds) {
    folderRepository.deleteById(id);
    folderRepository.flush();
}

// TODO: 하위 프로젝트 (cutOut Image 삭제)
```

`project.folder_id`가 삭제를 제한하는 외래 키라면 프로젝트가 남은 폴더에서 삭제가 막힌다. 제약이 없으면 사라진 폴더를 가리키는 프로젝트가 남을 수 있다. 우선 비어 있지 않은 하위 트리는 삭제를 거절하는 정책으로 시작할 수 있다. 프로젝트 생성과 삭제가 겹칠 때를 위해 외래 키도 유지한다. [MySQL 외래 키 동작](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)

하위 프로젝트까지 함께 지우는 기능이 필요하다면 파일 키를 잃기 전에 삭제 작업을 기록해야 한다. 다음은 **트랜잭셔널 아웃박스**를 적용한 예다. 보통 주문 저장과 이벤트 발행을 연결할 때 쓰는 패턴으로, 여기서는 별도 작업자가 S3 삭제를 맡는다. [AWS의 트랜잭셔널 아웃박스 설명](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

1. DB 트랜잭션에서 삭제 대상 프로젝트의 전용 객체 키를 모아 `file_delete_outbox`에 넣는다. 공유 템플릿과 다른 프로젝트가 참조하는 객체는 제외한다.
2. 같은 트랜잭션에서 메시지·채팅방·이미지·프로젝트와 폴더 관련 행을 참조 순서에 맞게 지운다. 롤백되면 삭제 작업도 함께 사라진다.
3. 작업자는 커밋된 작업을 읽어 파일 삭제를 요청하고 완료 시각을 기록한다. 실패하면 다음 시도 시각과 횟수를 남긴다. 파일 삭제 직후 완료 표시 전에 중단될 수 있으므로 같은 작업을 재처리할 수 있게 만든다.

이 방식에는 DB에서 프로젝트가 사라진 뒤 파일이 잠시 남는 구간이 있다. 작업이 오래 밀리는지 확인하려면 미완료 건수와 가장 오래된 작업의 대기 시간을 함께 본다. 객체 키를 재사용한다면 늦게 도착한 작업이 새 파일을 지우지 않도록 삭제할 객체 버전도 식별해야 한다.

## 7. 채팅에서 선택한 시안을 어떻게 식별할까?

현재는 한 번 생성한 시안들의 S3 키를 쉼표로 합쳐 메시지와 채팅방에 저장한다. 선택할 때는 방에 있는 값을 다시 분리한다. 아래 두 줄은 각각 생성과 선택 경로에서 발췌했다. [ChatService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatService.java) · [ChatRoom](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/entity/ChatRoom.java)

```java
String conceptKeysJoined = String.join(",", conceptKeys);
```

```java
String[] conceptKeys = pendingKeys.split(",");
```

두 열 모두 매핑 길이가 2,000자다. 키의 개수와 길이가 늘면 전체 길이를 관리해야 하고, 키에 쉼표가 들어가면 선택 번호의 의미가 바뀐다. 예를 들어 `a,b.png`와 `c.png`를 합쳤다가 분리하면 세 조각이 된다. 선택 순서가 중요하므로 메시지와 순번을 묶어 한 첨부를 식별하자.

```sql
CREATE TABLE chat_attachment (
    chat_message_id BIGINT NOT NULL,
    position_no INT NOT NULL,
    object_key TEXT NOT NULL,
    PRIMARY KEY (chat_message_id, position_no),
    CHECK (position_no >= 0),
    FOREIGN KEY (chat_message_id)
        REFERENCES chat_message(chat_message_id) ON DELETE CASCADE
);
```

첫 시안부터 0, 1, 2로 저장하면 사용자가 선택한 번호로 한 행을 읽을 수 있다. 방에는 선택 대기 중인 메시지 ID를 두고, 그 메시지가 같은 방에 속하는지 검사한다. 대기 중에는 정리 작업이 원본 메시지를 지우지 않도록 제외하거나 만료 시 방의 상태를 먼저 해제한다. 첨부가 많으면 목록의 메시지 ID를 모아 한 번에 조회한 뒤 메시지별로 묶는다. [기존 보존 기간 처리](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatMessageCleanupService.java)

전환할 때는 새 첨부를 두 형식으로 쓰고 기존 데이터를 나눠 옮긴다. 분리한 키를 실제 객체 목록과 대조해 경계가 모호한 행은 따로 남긴다. 건수와 순서를 검증한 뒤 읽기를 전환한다. 현재 `sendMessage`의 분산 락 키는 사용자 ID를 쓴다. 여러 사용자가 한 방을 공유한다면 선택 대상을 갱신할 때 방 ID와 기존 대기 메시지 ID, 상태를 WHERE 조건에 넣고 변경 건수가 한 건일 때만 선택을 확정하는 방식도 필요하다.

## 8. 시안을 네 개씩 만들면 요청도 네 배로 처리할 수 있을까?

시안 생성 버튼을 두 사람이 거의 동시에 눌렀다고 하자. 첫 번째 요청만으로도 서버 한 대의 시안 생성 스레드 네 개를 모두 쓸 수 있다. 두 번째 요청이 기다리는 시간은 AI 모델이 응답하는 시간보다 길어질 수도 있다.

### 병렬 실행과 비동기 응답은 어떻게 다를까?

`GeminiChatClient.generateConceptImages`에서 시안별 작업을 제출하는 부분과 결과를 기다리는 부분이다. [GeminiChatClient](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/infra/ai/gemini/GeminiChatClient.java)

```java
for (int i = 0; i < 4; i++) {
    final int variation = i;
    futures.add(CompletableFuture.supplyAsync(() ->
            generateSingleConcept(userPrompt, variation, currentImageBase64, referenceBase64, maskBase64), geminiExecutor));
}
```

```java
String base64 = future.get(120, TimeUnit.SECONDS);
conceptBase64List.add(base64);
```

`supplyAsync`는 실행기에 작업을 넘기고 결과를 받을 객체를 즉시 돌려준다. 네 작업을 먼저 제출해서 실행 시간이 겹칠 수 있다. 이후 제출 순서대로 `get`을 호출하므로 늦게 끝난 첫 시안도 목록의 첫 번째에 놓인다. 120초는 각 `get` 호출의 최대 대기 시간이다. 그 뒤 `ChatService`는 결과를 하나씩 디코딩해 S3에 올리고 메시지와 선택 대기 상태를 저장한다. 사용자는 이 과정이 끝나야 시안 목록을 받는다. [Java 17 CompletableFuture](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CompletableFuture.html) · [ChatService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatService.java)

![현재 요청은 시안 네 개의 병렬 생성과 순차 업로드를 기다린다. 개선안에서는 작업을 커밋하고 202와 작업 ID를 반환한 뒤 워커가 결과를 저장한다.](./assets/project1/generation-flow.svg)

실행기 설정은 다음 한 줄이다. `newFixedThreadPool`은 동시에 실행할 작업 수를 제한하고 나머지는 크기 제한이 없는 대기열에 넣는다. 요청 두 개가 시안 여덟 개를 제출하고 아직 하나도 끝나지 않았다면 네 개가 실행되고 네 개는 기다린다. 대기 중에도 작업이 참조하는 원본 이미지와 마스크 문자열은 메모리에 남을 수 있다. [AiPropertiesConfig](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/config/AiPropertiesConfig.java) · [Java 17 Executors](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Executors.html)

```java
return Executors.newFixedThreadPool(4);
```

지금의 응답 형식을 유지한다면 먼저 **요청 단위로** 동시 접수량을 제한한다. 작업 단위로만 거절하면 네 번째 시안에서 거절된 뒤 앞의 세 작업은 계속 실행될 수 있다. 전체 요청에 공통 마감 시각을 두고, 남은 시간을 외부 호출과 결과 대기에 나눠 쓴다. 대기 시간이 길어져도 접수를 받아야 한다면 그림 아래쪽처럼 작업 ID를 먼저 반환하는 API가 적합하다. HTTP 202는 접수를 뜻하므로 상태 조회 경로와 실패 사유도 제공한다. [Java의 작업 대기열과 거절 정책](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html) · [HTTP 202](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3)

### 작업을 맡은 서버가 멈추면 누가 이어받을까?

처음에는 MySQL에 작업을 저장하고 별도 워커가 가져가는 방식으로도 시작할 수 있다. 다음은 **개선안**이다. 클라이언트가 재전송해도 같은 작업을 찾도록 `(user_id, request_id)`를 유일하게 두고, 같은 키에 다른 입력이 오면 거절한다. 작업에는 프로젝트, 입력 객체 키, 프롬프트, 상태, 시도 횟수와 선점 만료 시각을 기록한다.

```sql
-- 짧은 트랜잭션에서 실행한다. 행을 찾았을 때만 UPDATE한다.
SELECT job_id, attempt
FROM generation_job
WHERE status = 'QUEUED' AND available_at <= NOW(6)
ORDER BY available_at, job_id
LIMIT 1 FOR UPDATE SKIP LOCKED;

UPDATE generation_job
SET status = 'RUNNING', attempt = attempt + 1, lease_until = :deadline
WHERE job_id = :jobId AND status = 'QUEUED';
```

`FOR UPDATE`로 선택한 행을 잠그고 다른 워커는 잠긴 행을 건너뛴다. 선점 결과를 커밋한 뒤 AI를 호출해야 외부 응답을 기다리며 잠금을 붙잡지 않는다. `(status, available_at, job_id)`가 탐색용 인덱스 후보다. 잠긴 행을 건너뛰면 처리 순서가 바뀔 수 있어 엄격한 순차 처리가 필요한 방은 별도로 순번을 확인한다. [MySQL 잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)

```sql
-- attempt에는 선점 후의 시도 번호를 전달한다.
UPDATE generation_job
SET status = 'SUCCEEDED', result_key = :resultKey, lease_until = NULL
WHERE job_id = :jobId AND status = 'RUNNING'
  AND attempt = :attempt AND lease_until > NOW(6);
```

만료된 작업을 회수해 다시 선점하면 시도 번호가 올라간다. 이전 워커가 뒤늦게 돌아오면 갱신 건수가 0이므로 결과를 게시하지 않는다. 갱신에 성공한 경우에만 같은 트랜잭션에서 결과 행과 방 상태를 확정한다. S3 키에도 작업 ID와 시도 번호를 넣어 서로 덮어쓰지 않게 하고 채택되지 않은 파일은 정리한다. 이 검사는 중복 게시를 막지만 외부 생성 비용이 두 번 발생할 수 있다. 공급자가 작업 조회를 지원하면 재호출 전에 기존 작업의 완료 여부부터 확인해야 한다.

### 분산 락과 트랜잭션이 보호하는 범위

`sendMessage`와 `selectConcept`에 붙은 두 애너테이션을 보자. [ChatService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatService.java)

```java
@DistributedLock(key = "'ai:chat:user:' + #userId")
@Transactional
```

`DistributedLockAspect`는 Redisson의 `tryLock`에 기본 대기 시간 5초와 점유 시간 120초를 전달한다. 같은 사용자가 서로 다른 방에 보낸 요청은 같은 키를 두고 경쟁한다. 반대로 한 방을 공유하는 두 사용자는 서로 다른 키를 얻는다. 이미지 생성의 `ai:image:user:`도 별도 키다. 지정한 점유 시간이 지나면 아직 작업 중이어도 락이 풀릴 수 있다. 앞서 본 `get`의 120초에 앞뒤 DB 조회와 업로드까지 넣어 보면 두 시간 설정을 같게 맞추는 것만으로는 충분하지 않다. [락 기본값](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/lock/DistributedLock.java) · [락 실행 코드](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/lock/DistributedLockAspect.java) · [이미지 생성](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/service/ImageService.java) · [Redisson의 leaseTime](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/)

같은 시안을 두 사람이 동시에 선택한 경우를 생각해 보자. 방이 선택 대기 중이고 사용자가 보고 있던 시안 묶음이 여전히 유효할 때만 한 요청이 처리 권한을 얻어야 한다. 7절에서 제안한 대기 메시지 ID와 새 상태 `GENERATING`을 쓰면 다음처럼 표현할 수 있다.

```sql
UPDATE chat_room
SET status = 'GENERATING'
WHERE chat_room_id = :roomId
  AND status = 'AWAITING_CONCEPT_SELECT'
  AND pending_message_id = :messageId;
```

변경 건수가 1일 때만 같은 트랜잭션에서 생성 작업을 등록한다. 0이면 최신 방 상태를 반환한다. 최종 실패 때는 그 작업이 여전히 방의 현재 작업인지 확인한 뒤 재선택을 허용한다. 사용자별 락은 접수량을 조절하고, DB의 조건부 변경은 공유 상태를 확정하는 역할을 맡는다.

영상 생성에도 다른 실패 지점이 있다. `VideoService.generateVideo`에는 다음 순서가 보인다. [VideoService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/service/VideoService.java) · [VideoController](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/image/controller/VideoController.java)

```java
geminiOmniVideoClient.generateAndUploadToS3(base64Image, prompt, videoS3Key);

Project project = Project.create(null, null, folder, FileType.VIDEO);
projectRepository.save(project);

Image image = Image.create(project, videoS3Key);
imageRepository.save(image);

project.updateThumbnailObjectKey(request.imageObjectKey());
```

컨트롤러와 서비스 메서드에서 이 저장들을 하나로 묶는 트랜잭션 선언이 보이지 않는다. 외부 트랜잭션이 없다면 첫 저장만 커밋된 뒤 두 번째 저장이 실패할 수 있고, 마지막 썸네일 변경도 자동 반영을 기대하기 어렵다. 업로드 뒤 별도 빈의 `@Transactional` 메서드에서 썸네일을 설정하고 프로젝트와 결과물을 함께 저장하자. DB 확정에 실패한 파일은 작업 기록을 기준으로 회수한다. [Spring Data JPA의 트랜잭션 경계](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)

## 9. 채팅이 늘면 인덱스를 추가할까, 테이블을 나눌까?

인덱스는 찾을 행의 범위를 좁히고, 파티셔닝은 데이터를 나눠 읽거나 관리할 단위를 만든다. 읽기 복제는 같은 데이터를 다른 서버에도 둔다. 먼저 채팅 목록의 조회 범위를 바로잡고, 실행 계획과 읽기 지연을 기준으로 다음 단계를 정해 보자.

### 채팅 기록이 정확히 50개라면 다음 페이지가 있을까?

보존 기간 안에 메시지가 정확히 50개인 방을 가정해 보자. `ChatService.getChatHistory`의 페이지 크기는 50이다. 첫 요청에서 50개를 모두 반환해도 아래 조건은 참이 된다. 사용자는 한 번 더 요청한 뒤에야 빈 목록을 받는다. [ChatService](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatService.java)

```java
boolean hasNext = recent.size() == PAGE_SIZE;
```

다음 페이지가 존재한다는 증거는 **51번째 행**이다. 첫 요청에서는 최신 51개를 읽고 50개만 보낸다. 이후에는 직전 응답에서 가장 오래된 메시지의 생성 시각과 ID를 함께 보낸다. 이 두 값을 다음 범위의 시작점으로 쓰는 방식이 키셋 페이지네이션이다. 채팅이나 활동 피드처럼 최신 데이터가 계속 추가되는 목록에 어울린다.

```sql
-- 두 번째 요청부터 사용한다. 첫 요청에서는 커서 조건만 뺀다.
SELECT chat_message_id, created_at, role, message_type, content, image_keys
FROM chat_message
WHERE chat_room_id = :roomId
  AND created_at > :cutoff
  AND (created_at < :cursorTime
       OR (created_at = :cursorTime AND chat_message_id < :cursorId))
ORDER BY created_at DESC, chat_message_id DESC
LIMIT 51;
```

```java
// rows는 최신순이다. 이 목록에서 응답에 포함할 범위를 먼저 확정한다.
boolean hasNext = rows.size() > PAGE_SIZE;
List<ChatMessage> visible = new ArrayList<>(
        rows.subList(0, Math.min(rows.size(), PAGE_SIZE)));
ChatMessage cursor = hasNext ? visible.get(visible.size() - 1) : null;
Collections.reverse(visible);
```

커서는 50번째 행에서 만들고 51번째 행은 다음 요청에 포함한다. 같은 시각에 생성된 메시지도 ID로 순서가 정해진다. 기존 API의 `page`를 쓰는 클라이언트에는 전환 기간이 필요하다. 기존 페이지 번호를 유지하려면 오프셋을 `page × 50`으로 고정하고 조회 한도만 51로 늘린다. `PageRequest.of(page, 51)`을 그대로 쓰면 두 번째 페이지의 시작점도 한 칸 밀린다.

`ChatMessage`에는 이미 `(chat_room_id, created_at)` 인덱스가 있다. 테스트 DB에서 같은 방의 첫 페이지와 깊은 페이지에 대해 `EXPLAIN ANALYZE`로 실제 읽은 행 수와 정렬 단계를 비교한다. 보존 기간이 지난 메시지를 지우는 `deleteOlderThan`은 방 조건이 없으므로 시간 단독 인덱스의 효과도 별도로 측정한다. [ChatMessage](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/entity/ChatMessage.java) · [ChatMessageRepository](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/repository/ChatMessageRepository.java) · [MySQL 실행 계획](https://dev.mysql.com/doc/refman/8.4/en/explain.html)

### 최근 메시지 조회와 오래된 메시지 삭제

| 접근 패턴 | 먼저 확인할 항목 | 비용과 한계 |
| --- | --- | --- |
| 한 방의 최근 51건 | 기존 `(chat_room_id, created_at)` 인덱스에서 읽은 행 수와 정렬 여부 | 같은 시각의 ID 정렬까지 실행 계획으로 확인한 뒤 추가 인덱스를 결정한다. |
| 전체 방의 만료 메시지 | `created_at`부터 시작하는 인덱스와 작은 단위의 삭제 | 모든 삽입·삭제에 보조 인덱스 유지 비용이 든다. |
| 정기 결제 대상 | `status`, `nextBillingAt`의 선택도와 `id > lastId` 순회 비용 | 여러 상태와 날짜 범위, ID 정렬을 한 인덱스로 모두 만족한다고 가정하기 어렵다. |

`ChatMessageCleanupService`는 기본 보존 기간 30일을 적용해 매일 03시에 경계보다 오래된 행을 한 번에 지운다. 결제 스케줄러와 달리 시간대를 따로 지정하지 않았다. 대량 삭제가 다른 쓰기를 오래 막는다면 다음처럼 고정한 경계까지 조금씩 지울 수 있다. 500은 실험용 묶음 크기다. [정리 작업](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/service/ChatMessageCleanupService.java) · [삭제 쿼리](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/domain/chat/repository/ChatMessageRepository.java) · [복합 인덱스](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)

```sql
DELETE FROM chat_message
WHERE created_at < :cutoff
ORDER BY created_at, chat_message_id
LIMIT 500;
```

한 묶음씩 커밋하고 처리 건수와 잠금 대기를 기록한다. 7절의 대기 메시지 참조를 도입했다면 해당 메시지를 제외하거나 상태를 먼저 정리한다. 키셋 조회와 삭제 모두 실제 분포를 반영한 테스트 DB에서 실행 계획과 처리 시간을 비교한다. [MySQL의 DELETE와 LIMIT](https://dev.mysql.com/doc/refman/8.4/en/delete.html)

월별 범위 파티션은 특정 월만 읽거나 보존 기간을 완전히 지난 월을 통째로 제거할 때 유리하다. 하지만 30일 보존 경계가 월 중간이라면 그달의 일부만 지워야 한다. 게다가 현재 매핑을 그대로 옮기기에는 다음 제약이 있다. [MySQL 파티션 가지치기](https://dev.mysql.com/doc/refman/8.4/en/partitioning-pruning.html)

> 👩‍💻 **헷갈리기 쉬운 점 · MySQL 8.4의 파티션과 외래 키** · 2026-12-31 확인
>
> InnoDB의 사용자 정의 파티션 테이블은 외래 키를 갖거나 다른 테이블의 외래 키 참조 대상이 될 수 없다. 파티션 식에 쓰인 열은 모든 유일 키에 포함돼야 하므로 `created_at`으로 나누면 기존 `chat_message_id` 단독 기본 키도 재검토해야 한다. 방과 메시지, 첨부의 참조 무결성을 유지하려면 시간별 파티션은 별도 분석 이력에서 먼저 검토하는 편이 낫다. [스토리지 엔진 제한](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations-storage-engines.html) · [유일 키 제한](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations-partitioning-keys-unique-keys.html)

서버 여러 대로 쓰기를 분산하는 샤딩까지 간다면 분배 키가 쿼리 경로를 좌우한다. `chat_room_id`로 나누면 한 방의 메시지를 한 서버에서 읽기 쉽지만 인기 방 하나의 쓰기가 한곳에 몰린다. 폴더 루트를 기준으로 나누면 다른 루트로 폴더를 옮길 때 경로와 권한, 프로젝트까지 서버 사이로 이동할 수 있다. 먼저 방별 요청 편중과 루트 간 이동 빈도를 측정해야 한다. [샤딩과 분배 키 선택](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding)

### 읽기 복제본을 붙이면 권한 회수는 언제 보일까?

MySQL의 기본 비동기 복제에서는 원본에서 커밋한 변경을 복제본이 나중에 적용할 수 있다. 예를 들어 관리자가 폴더 공유를 해제한 직후 다른 사용자가 이미지 목록을 요청하면, 적용이 늦은 복제본에는 여전히 권한 행이 남아 있을 수 있다. [MySQL 복제](https://dev.mysql.com/doc/refman/8.4/en/replication.html)

| 읽기 경로 | 복제본 도입 시 제안 | 이유 |
| --- | --- | --- |
| 폴더 권한 판정, 결제 승인 확인, 지급 여부 확인 | 원본에서 최신 상태를 확인하고 쓰기 조건을 재검증한다. | 오래된 판정이 파일 노출이나 중복 처리로 이어질 수 있다. |
| 방금 생성한 프로젝트 상세 | 생성 응답에 필요한 값을 담거나 원본에서 읽는다. | 작성자가 자신의 쓰기를 곧바로 볼 수 있어야 한다. |
| 공개 템플릿 탐색, 일별 집계 | 지연 허용 범위를 정하고 복제본 사용을 검토한다. | 잠시 이전 목록을 보여 줘도 되는 읽기를 분산할 수 있다. |

원본으로 보내도 이미 열린 트랜잭션에서 이전 값을 볼 수 있다. InnoDB의 기본 `REPEATABLE READ`에서 일반 일관 읽기는 첫 일관 읽기가 만든 스냅샷을 재사용한다. 그래서 초대 인원을 제한할 때 잠금 전에 읽은 숫자를 그대로 쓰면 곤란하다. 초대 관련 쓰기가 같은 기준 행을 먼저 잠그도록 통일하고 그 뒤 유효 인원을 확인해야 한다. 복제 지연과 트랜잭션 격리 수준을 각각 점검하는 이유다. [InnoDB 격리 수준](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)

## 10. 완료 이벤트를 누가 다시 읽어야 할까?

생성 작업 하나가 끝나면 사용자에게 알림을 보내고, 운영 화면의 성공 건수를 갱신하고, 나중에 모델별 사용량을 다시 계산하고 싶다고 하자. 여기서 `GenerateConcepts`는 한 워커가 맡을 명령이고 `GenerationCompleted`는 여러 소비자가 각자 읽을 수 있는 사실이다. 시안 네 장을 하나의 요청으로 집계할지 네 개의 파일로 집계할지도 이때 정한다.

현재 `ExchangeRateInitializer`가 받는 `ApplicationReadyEvent`는 앱이 준비됐을 때 환율 조회를 시작하는 신호다. 여러 서버가 읽은 위치를 저장하고 지난 완료 내역을 재생하려면 이벤트를 보관하는 로그가 필요하다. 예를 들어 생성 결과와 다음 형태의 이벤트를 6절에서 설명한 방식으로 이벤트 전용 아웃박스에 같은 트랜잭션으로 기록할 수 있다. [초기화 리스너](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/main/java/net/studioxai/studioxBe/global/Initializer/ExchangeRateInitializer.java) · [트랜잭셔널 아웃박스](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

```json
{
  "eventId": "evt-42-7",
  "type": "GenerationCompleted",
  "schemaVersion": 1,
  "jobId": 42,
  "projectId": 17,
  "sequence": 7,
  "occurredAt": "2026-05-01T14:59:58Z",
  "fileType": "IMAGE",
  "outputCount": 4
}
```

### 이벤트 스트림과 스트림 처리

이벤트 스트림은 일어난 일을 순서대로 추가해 두는 기록이다. 스트림 처리는 새 기록을 계속 읽으며 통계나 상태를 갱신하는 계산이다. 위 이벤트를 알림 소비자는 한 번의 완료로, 통계 소비자는 요청 한 건과 파일 네 건으로 해석한다. 소비자가 늘어나면 처리 위치와 실패 복구도 각각 관리한다.

| 선택지 | 어떻게 동작하나 | StudioXBE에서 검토할 조건 |
| --- | --- | --- |
| DB 작업 테이블 | 워커가 처리할 행을 선점하고 완료 상태를 쓴다. | 영상 생성이나 S3 정리처럼 작업별 성공과 재시도만 추적하면 충분할 때 |
| Redis Streams | `XADD`로 추가하고 소비자 그룹이 `XREADGROUP`으로 읽는다. 처리 후 `XACK`하고 남은 미확인 항목은 다른 워커가 회수할 수 있다. | 이미 Redis를 운영하고 짧은 보관 범위에서 작업을 분배할 때. 락·토큰과 메모리를 경쟁하므로 보관 한도와 장애 복구를 먼저 정한다. |
| Kafka | 토픽을 파티션으로 나누고 그룹별로 오프셋을 기록한다. 보관 기간 안에서는 위치를 되돌려 재처리할 수 있다. | 알림·통계·정산 검증이 서로 다른 속도로 읽고 과거 기록을 자주 재생해야 할 때. 브로커 운영과 스키마 호환성 관리 비용이 생긴다. |

[Redis Streams와 소비자 그룹](https://redis.io/docs/latest/develop/data-types/streams/) · [Kafka의 토픽과 파티션](https://kafka.apache.org/41/getting-started/introduction/)

Kafka에서 프로젝트별 순서가 필요하면 `projectId`를 키로 일관되게 같은 파티션으로 보내고, 생산 단계도 프로젝트 순번대로 발행한다. 파티션이 보장하는 순서는 기록된 순서다. 두 발행자가 8번을 먼저 쓰고 7번을 나중에 쓰면 소비자가 `sequence`로 누락과 역전을 감지해야 한다. 인기 프로젝트가 몰리는 파티션은 워커를 늘려도 병목으로 남을 수 있다.

아웃박스 발행 직후 완료 표시 전에 서버가 멈추면 같은 이벤트가 다시 온다. 통계 소비자는 다음 키를 사용해 중복을 걸러낼 수 있다.

```sql
CREATE TABLE consumed_event (
    consumer_name VARCHAR(64) NOT NULL,
    event_id VARCHAR(80) NOT NULL,
    processed_at DATETIME(6) NOT NULL,
    PRIMARY KEY (consumer_name, event_id)
);
```

처리 기록 삽입과 통계 갱신을 한 DB 트랜잭션에서 실행한다. 커밋 후에만 스트림에 처리를 확인한다. 같은 키가 이미 커밋돼 있으면 합산을 건너뛴다. 알림과 통계가 서로의 처리를 가리지 않도록 소비자 이름까지 키에 넣었다. 외부 알림 전송에는 별도의 발송 기록과 수신 API의 중복 방지 기능이 필요하다. 통계를 처음부터 다시 만들 때는 별도 집계 테이블과 새 소비자 이름을 함께 써야 한다.

### 자정이 지난 뒤 도착한 시안은 어느 날 집계할까?

위 예시의 발생 시각은 서울 기준 5월 1일 23시 59분 58초다. 네트워크 지연으로 5월 2일 00시 00분 03초에 도착했다면 처리 시각으로 센 보고서에서는 하루가 달라진다. 생성일별 통계는 발생 시각을 서울 날짜로 변환해 집계하고, 운영 지연은 도착 시각과 발생 시각의 차이로 측정한다.

스트림 처리에서는 날짜나 분 단위로 창을 나누고, 어느 시점까지의 이벤트가 대체로 도착했는지 나타내는 워터마크를 둔다. 늦은 이벤트를 언제까지 반영할지 정하고 이후 도착분은 일괄 재집계로 보정할 수 있다. 여기서 업무 기준이 되는 날짜와 보정 규칙은 실시간 화면과 일별 보고서에 동일하게 적용한다. [Apache Beam의 워터마크와 지연 데이터](https://beam.apache.org/documentation/programming-guide/)

### 맵리듀스로 한 달치를 다시 계산한다면

이벤트가 한 DB에서 충분히 처리되는 동안에는 중복을 제거한 완료 이력에 `GROUP BY`를 적용하면 된다. 여러 날짜의 대규모 이력이 객체 스토리지에 나뉘어 있고 반복해서 전체를 스캔해야 할 때는 맵리듀스(MapReduce)의 분산 일괄 처리를 검토할 만하다. 다음은 입력을 `eventId`로 먼저 중복 제거했다고 가정한 예다. [Apache Hadoop MapReduce 튜토리얼](https://hadoop.apache.org/docs/stable/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html)

| 단계 | 하는 일 | 같은 날 IMAGE 요청 두 건이 각각 4장, 2장을 만든 예 |
| --- | --- | --- |
| Map | 입력 조각을 병렬로 읽고 날짜·유형을 키로 내보낸다. | `(5월 1일, IMAGE) → (1, 4)`와 `(5월 1일, IMAGE) → (1, 2)` |
| Shuffle | 같은 키의 값을 같은 집계 작업으로 보낸다. | `[(1, 4), (1, 2)]` |
| Reduce | 요청 수와 파일 수를 각각 합한다. | 요청 2건, 파일 6장 |

합계처럼 부분 결과를 다시 더할 수 있으면 각 작업에서 먼저 합쳐 네트워크 전송량을 줄인다. 평균 생성 시간까지 계산한다면 그룹별 소요 시간 합계와 건수를 전달하고 마지막에 나눈다. 작업마다 건수가 다를 때 평균끼리 단순 평균하면 결과가 달라진다. 재집계 결과는 날짜별로 교체해야 같은 날을 다시 실행해도 수치가 부풀지 않는다.

## 11. 신뢰성·확장성·유지보수성을 어떻게 확인할까?

Prometheus 설정은 Blue와 Green의 `/actuator/prometheus`를 15초 간격으로 수집하도록 작성돼 있다. 여기에 다음 지표를 추가하면 느린 외부 호출과 내부 작업 적체를 구별할 수 있다. 아래 항목은 측정 제안이다. [Prometheus 설정](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/config/prometheus/prometheus.yml)

| 관점 | 관찰하거나 재현할 상황 | 판단 기준 |
| --- | --- | --- |
| 신뢰성 | 결제 승인 직후 프로세스를 종료하고 같은 회차를 다시 실행한다. | 미확정 회차가 복구되고 성공 이력과 지급이 각각 한 번만 남는지 확인한다. |
| 확장성 | 동시 생성 요청을 늘리며 큐 대기 시간과 Gemini 호출 시간의 95백분위수, 실행 중인 작업 수, 거절률을 함께 기록한다. | 외부 호출 시간은 일정한데 접수 후 대기만 길어지면 워커 용량과 호출 한도를 함께 확인한다. |
| 일관성 | 두 사용자가 같은 시안을 동시에 선택하고 이전 워커의 완료를 늦게 보낸다. | 한 작업의 결과만 방에 게시되고 나머지 파일이 회수되는지 확인한다. |
| 유지보수성 | 시안 수 변경, 결제 재시도 정책 변경, 이벤트 필드 추가를 각각 테스트한다. | 시안 수는 실행기 크기와 독립적으로 조절되고 이전 이벤트도 읽을 수 있어야 한다. |

특히 `ChatServiceTest.getChatHistory_hasNext`는 현재 50건을 반환하도록 설정하고 `hasNext`가 참이라고 검증한다. 9절의 개선안을 적용할 때 이 테스트를 49·50·51건으로 나누고, 51번째 메시지가 다음 페이지에 정확히 한 번 나타나는지까지 검사해야 한다. 코드와 함께 바꿔야 할 규칙이 테스트에도 들어 있는 사례다. [ChatServiceTest](https://github.com/jiminnimij/StudioXBE/blob/ec63057ee05833469f06fdac5e2cec79464faf08/src/test/java/net/studioxai/studioxBe/chat/ChatServiceTest.java)

```java
assertThat(response.hasNext()).isTrue();
```

운영 코드는 외부 요청을 보내는 부분, DB에서 상태 전이를 확정하는 부분, 실패한 작업을 다시 찾는 부분으로 나눌 수 있다. 예를 들어 정기 결제와 수동 재처리가 같은 회차 확정 메서드를 호출하면 한쪽에만 지급 중복 검사가 빠지는 실수를 줄인다. 로그에는 주문번호·작업 ID·시도 번호를 남기고 지표는 작업 종류와 결과처럼 가짓수가 제한된 항목으로 집계한다.

### 단계별로 남겨 둘 회귀 테스트

처음 던진 질문으로 돌아가 보자. 현재 이동 SQL에서는 C가 독립 폴더로 표시돼도 권한 탐색 범위가 D까지 넓어진다. 독립 공유를 유지하기로 했다면 이동 전후에 C와 E에서 실제로 조회되는 사용자 집합까지 비교해야 한다. 이 검사를 먼저 고정해야 이후에 경로 저장 방식이나 인덱스를 바꿔도 같은 권한을 보장할 수 있다.

| 검증 대상 | 테스트할 상황 | 통과 기준 |
| --- | --- | --- |
| 권한과 경로 | B를 D 아래로 이동하고 C의 상속을 해제·복구한다. | 독립 상태에서 C와 E의 루트는 C다. 다시 연결하면 D다. 자기 경로는 폴더마다 정확히 하나다. |
| 주문과 지급 | 같은 주문의 승인 응답을 두 번 처리하고 승인 직후 중단을 재현한다. | 복구 후 주문의 원화 금액이 같고 지급은 한 건이다. |
| 정기 결제 | 두 인스턴스가 같은 회차를 읽고 한 건에서 예외가 발생한다. | 회차별 승인 중복이 없고 다른 주문의 커밋이 유지된다. |
| 삭제 | 하위 프로젝트가 있는 폴더를 삭제하고 파일 작업을 재시도한다. | 선택한 삭제 정책을 지키며 공유 파일과 롤백된 프로젝트의 파일이 남는다. |
| 작업 복구 | 시안 생성 도중 워커를 멈추고 다른 서버가 이어받는다. | 만료된 시도의 결과가 최신 시안을 덮어쓰지 않는다. |
| 채팅 | 49·50·51건과 동일 시각 메시지를 조회한다. | 첫 페이지의 다음 페이지 여부는 각각 거짓·거짓·참이다. 전체 순회 중 누락과 중복이 없다. |
| 이벤트 재처리 | 같은 완료 이벤트를 두 번 보내고 자정 뒤에 전날 기록을 보낸다. | 중복 집계 없이 발생일 기준 일괄 집계와 일치한다. |

## 12. 리팩토링은 어떤 순서로 진행할까?

첫 변경은 2절의 폴더 이동 사례를 테스트로 재현하는 일이다. B를 D 아래로 옮기기 전후에 누가 하위 폴더 C의 파일을 읽을 수 있는지 확인한다. 이후에도 각 단계에서 실패 상황을 먼저 재현하고 수정 후 같은 테스트를 다시 실행한다.

![폴더 권한을 먼저 고치고 결제와 정기 청구, 파일 삭제, 채팅과 시안 생성 순으로 복구 절차를 마련한다. 조회와 이벤트 처리는 부하와 재처리 수요를 확인한 뒤 확장한다.](./assets/project1/refactoring-plan.svg)

1. **폴더 권한을 보존한다.** 기존 권한과 경로의 중복을 정리한 뒤 복합 유일 키를 추가한다. 이동과 상속 변경에 같은 ACL 루트 계산을 적용한다.
2. **결제와 정기 청구를 한 건씩 복구한다.** 주문번호와 환산 금액을 먼저 확정한다. 청구 회차별로 트랜잭션을 나누고, 승인 결과가 불분명한 건은 원래 주문번호로 조회한다.
3. **파일 삭제 실패에 대비한다.** 우선 프로젝트가 남은 폴더의 삭제를 막는다. 일괄 삭제를 열기 전에 DB 삭제와 파일 정리 작업을 함께 기록하고, 중단된 작업을 다시 실행해 본다.
4. **채팅과 시안 생성의 중복 처리를 막는다.** 첨부 순번과 대기 메시지 ID를 옮긴 뒤 조건부 갱신으로 선택을 한 번만 확정한다. 생성 대기가 길면 접수와 실행을 분리하고 워커 장애를 재현한다.
5. **측정 결과에 따라 확장한다.** 채팅 페이지 경계를 고치고 실행 계획을 비교한다. 읽기 부하가 남으면 지연을 허용하는 조회부터 분산한다. 여러 소비자가 같은 이력을 다시 읽어야 할 때 이벤트 스트림을 검토한다.

첫 배포의 완료 기준은 간단하다. B를 다른 팀으로 옮겨도 독립 폴더 C와 그 아래 E의 시안은 원래 공유한 사람들만 볼 수 있어야 한다. 이 기준을 회귀 테스트로 남겨 두면 나중에 읽기 복제본을 도입할 때도 같은 질문으로 설계를 검증할 수 있다.
