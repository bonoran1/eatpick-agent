# EatPick — 세션 상태 파일

> 이 파일은 매 세션 종료 전 Claude가 자동 업데이트한다.
> 새 세션 시작 시 SessionStart 훅이 모델 컨텍스트에 자동 주입한다.

---

## 마지막 업데이트
2026-04-17

## 마지막으로 완료한 작업
- 3차 집밥 100개 imageResName `food_` 접두사 누락 버그 수정
  - DatabaseCallback.kt: 100개 항목 imageResName 앞에 `food_` 추가
  - EatPickDatabase.kt: DB v9 → v10, MIGRATION_9_10 추가 (100개 UPDATE)
  - DatabaseModule.kt: addMigrations에 MIGRATION_9_10 등록
  - 결과: 3차 집밥 100개가 이제 뭐만들어먹지(HomeCookingMapper)에 정상 표시됨
- BUILD SUCCESSFUL (DB v10)

## 현재 프로젝트 상태

### 앱 기본 정보
- 패키지: `com.eatpick.app`
- DB 버전: **10**
- 최소 SDK: 26 / 타겟 SDK: 34
- 빌드: BUILD SUCCESSFUL 확인됨

### 음식 데이터 규모 (DatabaseCallback.kt INITIAL_FOODS)
| 구분 | 항목 수 | 비고 |
|------|--------|------|
| 원본 한식/중식/일식/양식/기타 | ~97개 | food_ 접두사 |
| 추가 50개 (2차) | 50개 | food_ 접두사 |
| 집밥 추가 100개 (3차) | 100개 | food_ 접두사 없음 (기존 버그) |
| 집밥 신규 25개 (4차) | 25개 | food_ 접두사 |
| 배달/외식 신규 50개 (4차) | 50개 | food_ 접두사 |
| **합계** | **~322개** | |

### 집밥 레시피 보유 현황 (RecipeMapper.kt)
- 총 레시피 수: 약 125개 (원본 ~100개 + 4차 신규 25개)
- 집밥 판별: HomeCookingMapper.kt — 약 165개 imageResName 등록

### 주요 화면 (모두 구현 완료)
- MainScreen (홈)
- RecommendationScreen (뭐사먹지)
- RecipeRecommendationScreen (뭐만들어먹지)
- FoodBrowseScreen (음식 탐색)
- FoodSearchScreen (음식 검색)
- FavoritesScreen (즐겨찾기)

### 에이전트 구조 (CLAUDE.md 정의)
```
@마스터 → @콘텐츠 / @UI / @아키텍처 / @수익마케팅 / @법무 / @QA
```

## 미완료 / 다음 작업 후보
- [ ] 이미지 생성: 신규 175개 항목 ic_food_default 표시 중 → 하루 50개씩 생성 필요 (3차 100개 + 4차 75개)
- [ ] 개인정보처리방침 화면 구현 (@법무 지적사항)
- [ ] 영양소 "참고용 데이터" 고지문 UI 추가
- [ ] AdMob 배너 연동 (@수익마케팅)
- [ ] 쿠팡 파트너스 재료 구매 링크 (@법무 선행 필요)
- [ ] 구독 기능 설계

## 알려진 이슈 / 주의사항
- DB 마이그레이션 규칙: 버전 업 시 반드시 EatPickDatabase.kt + DatabaseModule.kt 두 곳 동시 수정
- (수정 완료) 3차 집밥 100개 imageResName 접두사 불일치 → MIGRATION_9_10으로 해결
- 빌드 명령: `powershell -ExecutionPolicy Bypass -Command "$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'; ..."`

## 세션 메모
_각 세션 종료 시 여기에 특이사항 기록_
