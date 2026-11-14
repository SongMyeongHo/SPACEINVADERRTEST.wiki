# SonarQube Community 코드 품질 분석 리포트

- 분석일: 2026-11-14 (KST)
- 저장소: `eoieiie/hello-world-invaders`, 브랜치 `main`
- 현재 커밋: `2528e043933a25b2d71ab7ccfb6669ee592b4555`
- 비교 기준: 2026-11-10 / `22f30110db7c6d5aa8eb22a2b742a8a7d63b4998`
- 분석 소스: `C:/spaceInvader/hello-world-invaders/src/**/*.java`

## 1. 분석 방법과 범위

SonarQube Community Build 26.11.0.134175, SonarJava 8.46.0.59609, SonarScanner CLI 8.3.1.16491을 사용했다. 최신 소스를 JDK 17로 새로 컴파일했으며 컴파일은 성공했다. 애플리케이션 소스는 수정하지 않았다.

일반 품질 분석은 `Sonar way comprehensive` Java 프로필(608개 활성 규칙), 복잡도 전수 측정은 이전과 동일한 `Method Complexity Inventory` 프로필 및 `java:S1541`, `Threshold=0`으로 각각 실행했다. 전수 측정용 이슈는 일반 품질 이슈에 합산하지 않는다. 이전 프로젝트와 결과 파일은 보존했다.

테스트 소스, 실행 테스트 결과 및 JaCoCo 커버리지는 이번 분석에 포함하지 않았다. 따라서 서버의 coverage 0% 표시는 보고서 미입력에 따른 수치이며, 실제 테스트 커버리지를 측정한 결과가 아니다. 의존성 취약점 및 게임 실행 동작 검증도 이번 정적 분석 범위에 포함하지 않는다.

## 2. 일반 품질 분석 결과

| 지표 | 현재 결과 |
| --- | --- |
| 운영 Java 파일 수 | 83 |
| 코드 줄 수 (NCLOC) | 13163 |
| 전체 순환 복잡도 | 3137 |
| 전체 인지 복잡도 | 2563 |
| 중복 코드 비율 (%) | 0.6 |
| 버그 | 28 |
| 취약점 | 1 |
| 코드 스멜 | 442 |
| 보안 핫스팟 | 0 |
| 추정 개선 작업량 (분) | 3173 |
| 신뢰성 등급 (1=A, 5=E) | 3.0 |
| 보안 등급 (1=A, 5=E) | 2.0 |
| 유지보수성 등급 (1=A, 5=E) | 1.0 |

- 미해결 일반 이슈: **471건**
- Quality Gate 서버 반환 상태: **OK**
- 이번 응답의 평가 조건 수는 **0개**다. `OK`를 전체 코드의 품질 합격으로 해석하지 않는다.
- 신규 프로젝트의 첫 분석이므로 Quality Gate 결과만으로 전체 코드가 개선됐거나 모든 품질 목표를 충족했다고 판단할 수 없다. 실제 평가 조건은 `quality-gate.json`에 보존했다.
- 버그·취약점 개수는 분석기 규칙의 탐지 결과이며, 실제 결함 확정 또는 안전성 보증을 뜻하지 않는다.

### 심각도별 이슈

| 심각도 | 건수 |
| --- | --- |
| MINOR | 172 |
| MAJOR | 148 |
| CRITICAL | 126 |
| INFO | 20 |
| BLOCKER | 5 |

### 빈도가 높은 규칙

| 규칙 | 건수 | 대표 메시지 |
| --- | --- | --- |
| java:S9438 | 66 | Make this private field "final", it is never reassigned. |
| java:S2629 | 42 | Use the built-in formatting to construct this argument. |
| java:S115 | 42 | Rename this constant name to match the regular expression '^[A-Z][A-Z0-9]*(_[A-Z0-9]+)*$'. |
| java:S1659 | 31 | Declare "STRIKE_END" on a separate line. |
| java:S3776 | 30 | Refactor this method to reduce its Cognitive Complexity from 33 to the 15 allowed. |
| java:S2184 | 24 | Cast one of the operands of this division operation to a "double". |
| java:S2696 | 17 | Make the enclosing method "static" or remove this set. |
| java:S3010 | 16 | Remove this assignment of "fileManager". |
| java:S1161 | 16 | Add the "@Override" annotation above this method signature |
| java:S3358 | 15 | Extract this nested ternary operation into an independent statement. |

### 버그로 분류된 항목

| 규칙 | 위치 | 진단 |
| --- | --- | --- |
| java:S2184 | src/engine/DrawManager.java:1074 | Cast one of the operands of this division operation to a "double". |
| java:S2184 | src/engine/DrawManager.java:1148 | Cast one of the operands of this subtraction operation to a "double". |
| java:S899 | src/engine/FileManager.java:345 | Do something with the "boolean" value returned by "createNewFile". |
| java:S899 | src/engine/FileManager.java:424 | Do something with the "boolean" value returned by "createNewFile". |
| java:S2184 | src/engine/LightningChain.java:365 | Cast one of the operands of this subtraction operation to a "float". |
| java:S2184 | src/engine/LightningChain.java:366 | Cast one of the operands of this subtraction operation to a "float". |
| java:S2184 | src/engine/LightningChain.java:414 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/engine/LightningChain.java:414 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2885 | src/engine/MinimalFormatter.java:18 | Make "FORMAT" an instance variable. |
| java:S2184 | src/engine/PointsEffect.java:236 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:270 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:271 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:272 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:394 | Cast one of the operands of this subtraction operation to a "long". |
| java:S2184 | src/engine/PointsEffect.java:402 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:403 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:404 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/engine/PointsEffect.java:470 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/engine/WarpIn.java:188 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/engine/WarpIn.java:269 | Cast one of the operands of this integer division to a "double". |
| java:S2184 | src/engine/WarpIn.java:326 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/entity/EnemyShip.java:196 | Cast one of the operands of this integer division to a "double". |
| java:S2184 | src/entity/FinalBoss.java:493 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/entity/FinalBoss.java:494 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/item/ItemAPI.java:142 | Cast one of the operands of this subtraction operation to a "double". |
| java:S2184 | src/item/ItemEffectSystem.java:181 | Cast one of the operands of this addition operation to a "double". |
| java:S2184 | src/item/ItemSystem.java:247 | Cast one of the operands of this addition operation to a "double". |
| java:S2142 | src/screen/Screen.java:93 | Either re-interrupt this method or rethrow the "InterruptedException" that can be caught here. |

### 취약점으로 분류된 항목

| 규칙 | 위치 | 진단 |
| --- | --- | --- |
| java:S4507 | src/engine/Core.java:117 | Make sure this debug feature is deactivated before delivering the code in production. |

### 개선 우선순위와 코드 확인 결과

1. **예외 처리·로그 검토:** `Core.java:117`의 `printStackTrace()`가 S4507로 분류됐다. 배포 환경에서 스택 정보가 누구에게 노출되는지 확인하고 배포용 로그 정책에 맞춰 처리한다. 외부 공격 가능성까지 검증한 결과는 아니다. `Screen.java:93`은 `InterruptedException`을 잡고 바로 반환하므로 인터럽트 상태 복구 여부를 검토한다.
2. **공유 상태와 파일 처리:** `MinimalFormatter.java:18`은 static `SimpleDateFormat`을 여러 호출에서 공유한다. 병렬 로그 호출을 고려해 불변 포매터 적용을 검토한다. `FileManager.java:345,424`는 `createNewFile()` 반환값을 무시한다. 뒤의 파일 출력 처리까지 함께 확인하여 불필요한 사전 생성 제거 또는 생성 결과 처리를 결정한다. 반환값 무시만으로 저장 실패가 확정된 것은 아니다.
3. **수치 연산은 의도를 확인한 뒤 수정:** S2184 경고에는 정수 나눗셈·형변환 관련 항목이 포함된다. `DrawManager.java:1074`의 `height / 3`은 픽셀 정렬 의도인지 확인한다. `EnemyShip.java:196`의 `(elapsed / FLICKER_INTERVAL) % 2`는 깜박임 구간을 구분하는 정수 연산이므로 기계적으로 실수 나눗셈으로 바꾸면 동작을 바꿀 수 있다. 각 항목은 재현 사례와 함께 판단해야 한다.
4. **복잡한 메서드 분리:** 아래 순환 복잡도 상위 메서드부터 책임별로 분리하고 충돌·화면 전환 등 기존 동작을 검증한다. 순환 복잡도와 S3776의 인지 복잡도는 서로 다른 지표이므로 섞어 집계하지 않는다.
5. **유지보수 규칙 정리:** 상위 반복 규칙은 프로젝트 스타일·지원 Java 버전을 확인해 적용한다. Sonar의 3,173분 개선 작업량은 규칙 기반 추정치이며 실제 개발 일정으로 확정하지 않는다.

## 3. 이전 복잡도 측정과 비교

| 지표 | 이전 | 현재 | 변화 |
| --- | --- | --- | --- |
| 일반 메서드 수 | 977 | 986 | +9 |
| 복잡도 10 이하 | 940 | 949 | +9 |
| 복잡도 10 초과 | 37 | 37 | +0 |
| 명시적 생성자 수 | 133 | 133 | +0 |
| 본문 없는 선언 수 | 25 | 25 | +0 |
| 대조되지 않은 메서드 수 | 0 | 0 | +0 |

현재 복잡도 10 이하 일반 메서드 비율은 **96.25%**이다. 일반 메서드는 본문이 있는 명시적 메서드이며, 생성자는 별도 집계한다. 복잡도 값은 SonarJava S1541에서 추출하고 JDK 구문 분석 목록과 대조했다. 자체 추정값은 사용하지 않았다.

이전 리포트의 Cloud 일반 이슈 16건 및 중복률 0.6%는 다른 분석 서비스·규칙 설정 결과이므로 이번 Community 일반 품질 결과와 직접 증감 비교하지 않는다. 복잡도는 같은 Community 분석기 및 측정 기준으로 비교했다.

### 복잡도가 높은 일반 메서드 상위 15개

| 파일:줄 | 메서드 | 순환 복잡도 |
| --- | --- | --- |
| src/screen/GameScreen.java:474 | update() | 46 |
| src/engine/WarpIn.java:178 | drawWarp(Graphics2D,boolean[][],int,int,Color,int,double,long) | 38 |
| src/item/ItemDefinitions.java:251 | validateDefinitions() | 38 |
| src/screen/ShipSelectScreen.java:752 | drawInfo() | 25 |
| src/screen/GameScreen.java:875 | draw() | 24 |
| src/screen/GameScreen.java:1071 | manageCollisions() | 23 |
| src/screen/AchievementsScreen.java:147 | update() | 22 |
| src/screen/ShopScreen.java:647 | drawDetail() | 22 |
| src/entity/EnemyShipFormation.java:223 | update() | 21 |
| src/screen/TutorialScreen.java:84 | updatePractice() | 21 |
| src/screen/ShopScreen.java:539 | drawList() | 19 |
| src/engine/Core.java:101 | main(String[]) | 17 |
| src/engine/PurchaseManager.java:184 | purchase(ShopItem,Currency,boolean) | 17 |
| src/engine/PurchaseManager.java:764 | load() | 17 |
| src/item/ItemSystem.java:402 | onEvent(ItemEvent) | 17 |

### 동일 시그니처 메서드의 복잡도 변화

| 파일 | 메서드 | 이전 | 현재 | 증감 |
| --- | --- | --- | --- | --- |
| src/engine/DrawManager.java | drawTitle(Screen) | 1 | 4 | 3 |
| src/screen/AchievementsScreen.java | update() | 19 | 22 | 3 |
| src/item/ItemSystem.java | update(Entity,boolean) | 3 | 1 | -2 |
| src/screen/AchievementsScreen.java | draw() | 4 | 6 | 2 |

신규 시그니처는 14개, 사라진 시그니처는 5개다. 이름 변경은 신규·삭제로 집계될 수 있으며, 행 번호 변화만으로 신규 메서드로 판단하지 않았다.

## 4. 현재 열려 있는 파일

### src/engine/FileManager.java

일반 이슈 28건, 일반 메서드 23개, 복잡도 10 초과 1개.

| 규칙 | 줄 | 진단 |
| --- | --- | --- |
| java:S1141 | 500 | Extract this nested try block into a separate method. |
| java:S3010 | 66 | Remove this assignment of "logger". |
| java:S3776 | 95 | Refactor this method to reduce its Cognitive Complexity from 21 to the 15 allowed. |
| java:S2093 | 101 | Change this "try" to a try-with-resources. |
| java:S4719 | 107 | Replace Charset.forName() call with StandardCharsets.UTF_8 |
| java:S1192 | 107 | Define a constant instead of duplicating this literal "UTF-8" 9 times. |
| java:S2629 | 144 | Invoke method(s) only conditionally. Use the built-in formatting to construct this argument. |
| java:S2093 | 216 | Change this "try" to a try-with-resources. |
| java:S1192 | 218 | Define a constant instead of duplicating this literal "scores" 3 times. |
| java:S2093 | 289 | Change this "try" to a try-with-resources. |
| java:S4719 | 301 | Replace Charset.forName() call with StandardCharsets.UTF_8 |
| java:S9412 | 316 | Replace this "Collections.sort()" with "List.sort()". |
| java:S2093 | 333 | Change this "try" to a try-with-resources. |
| java:S899 | 345 | Do something with the "boolean" value returned by "createNewFile". |
| java:S4719 | 349 | Replace Charset.forName() call with StandardCharsets.UTF_8 |
| java:S2093 | 383 | Change this "try" to a try-with-resources. |
| java:S3012 | 398 | Use "Arrays.copyOf", "Arrays.asList", "Collections.addAll" or "System.arraycopy" instead. |
| java:S3012 | 405 | Use "Arrays.copyOf", "Arrays.asList", "Collections.addAll" or "System.arraycopy" instead. |
| java:S899 | 424 | Do something with the "boolean" value returned by "createNewFile". |
| java:S2093 | 427 | Change this "try" to a try-with-resources. |
| java:S7158 | 535 | Use "isEmpty()" to check whether a "StringBuilder" is empty or not. |
| java:S2093 | 596 | Change this "try" to a try-with-resources. |
| java:S2629 | 599 | Use the built-in formatting to construct this argument. |
| java:S4719 | 603 | Replace Charset.forName() call with StandardCharsets.UTF_8 |
| java:S2629 | 606 | Use the built-in formatting to construct this argument. |
| java:S2093 | 640 | Change this "try" to a try-with-resources. |
| java:S4719 | 644 | Replace Charset.forName() call with StandardCharsets.UTF_8 |
| java:S1141 | 650 | Extract this nested try block into a separate method. |

### src/engine/soundEngine/SoundManager.java

일반 이슈 1건, 일반 메서드 12개, 복잡도 10 초과 0개.

| 규칙 | 줄 | 진단 |
| --- | --- | --- |
| java:S3010 | 46 | Remove this assignment of "logger". |

## 5. 산출물 및 재현

- `quality-issues.csv` / `quality-issues.json`: 일반 품질 이슈 전체, 위치 및 규칙
- `method-complexity.csv`: 일반 메서드 전체 순환 복잡도
- `methods-above-10.csv`: 복잡도 10 초과 일반 메서드
- `all-callable-complexity.csv`: 생성자를 포함한 측정값
- `method-inventory.csv`, `unmatched-methods.csv`, `summary.json`: 전수 대조 증거와 집계
- `quality-measures.json`, `complexity-measures.json`: 원본 지표
- `quality-task.json`, `complexity-task.json`: 서버 처리 성공 및 analysisId
- `*-profiles.json`, `*.properties`, `*-scan.log`: 적용 프로필, 설정 및 실행 기록
- `Analyze.ps1`: 컴파일된 classes 디렉터리를 사용해 두 분석을 재실행
- `Export-Complexity.ps1`: 최신 복잡도 이슈를 목록과 대조하여 추출
- `build_report.py`: 원본 데이터로 Markdown 보고서와 CSV 생성

일반 품질 대시보드: http://127.0.0.1:9000/dashboard?id=invaders-20261114-quality

복잡도 대시보드: http://127.0.0.1:9000/dashboard?id=invaders-20261114-complexity

로컬 SonarQube 서버가 실행 중일 때 대시보드에 접속할 수 있다.
