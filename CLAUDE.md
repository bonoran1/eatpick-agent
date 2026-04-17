# EatPick (잇픽) — Claude Code 에이전트 가이드

> 오늘 뭐 먹을지 고민되면? EatPick이 날씨와 계절에 맞게 추천해드려요.
> Android Jetpack Compose 앱. Kotlin 2.0 · Room 9 · Hilt · MVVM + Clean Architecture

---

## 세션 연속성 규칙 ⚠️ 최우선

### 세션 시작 시 (필수)
1. `LAST_SESSION.md` 를 읽어 이전 세션 상태를 파악한다
2. "마지막으로 완료한 작업"과 "미완료 / 다음 작업 후보"를 확인한다
3. 사용자에게 별도 안내 없이 이전 맥락을 완전히 이어서 응답한다

### 세션 종료 전 (필수)
사용자가 대화를 마치거나 작업이 끝났을 때 **반드시** `LAST_SESSION.md`를 업데이트한다.

업데이트 항목:
```
1. 마지막 업데이트 날짜
2. 마지막으로 완료한 작업 (이번 세션에서 한 것)
3. 현재 프로젝트 상태 (DB 버전, 음식 수 등 변경된 수치)
4. 미완료 / 다음 작업 후보 (완료된 항목 체크, 신규 항목 추가)
5. 알려진 이슈 / 주의사항 (새로 발견된 것)
6. 세션 메모 (특이사항)
```

> 이 규칙을 지키지 않으면 다음 세션에서 맥락이 끊어진다.

---

## 자동 조율 원칙

**이 프로젝트(EatPick)와 관련된 모든 작업 요청은 @마스터 에이전트가 자동으로 조율한다.**

사용자가 별도로 에이전트를 지정하지 않아도:
1. 요청을 분석해 태스크로 분해
2. 적절한 에이전트에 배정 (병렬/직렬 판단)
3. 결과를 통합해 보고

> "EatPick 앱에 X 기능 추가해줘" → @마스터가 알아서 조율
> 에이전트를 명시한 경우 (@콘텐츠, @UI 등) → 해당 에이전트 직접 실행

---

## 브랜드 규칙 ⚠️

**절대 사용 금지 — 모든 파일, 코드, 문서, 주석에서 금지**

| 금지 표현 | 올바른 표현 |
|----------|-----------|
| 밥심 | EatPick / 잇픽 |
| BabSim | EatPick |
| babsim | eatpick |
| BabSimApp | EatPickApp |
| BabSimDatabase | EatPickDatabase |
| com/babsim/ | com/eatpick/ |

**검색 범위**: `.kt` `.xml` `.gradle` `.md` `.py` `.sh` `.html` `.txt` `.json` `.properties` 모든 파일
(이전에 `.kt` 파일만 검색해 `.md` `.py` 파일이 누락된 전례가 있음 — 반드시 전 확장자 검색)

---

## 프로젝트 개요

| 항목 | 내용 |
|------|------|
| 패키지 | `com.eatpick.app` |
| DB 버전 | 10 (현재) |
| 최소 SDK | 26 |
| 타겟 SDK | 34 |
| 빌드 도구 | `gradlew.bat assembleDebug` (JAVA_HOME 필요) |

### 핵심 화면 및 라우트

| Screen | Route | 설명 |
|--------|-------|------|
| MainScreen | `main` | 홈 — 추천 버튼 3종 + 네비게이션 |
| RecommendationScreen | `recommendation` | 뭐사먹지 (랜덤 TOP 3 추천) |
| RecipeRecommendationScreen | `recipe_recommendation` | 뭐만들어먹지 (집밥 레시피) |
| FoodBrowseScreen | `food_browse` | 음식 탐색 (카테고리 필터) |
| FoodSearchScreen | `food_search` | 음식 검색 |
| FavoritesScreen | `favorites` | 즐겨찾기 |

### 주요 파일 위치

```
app/src/main/java/com/eatpick/app/
├── data/
│   ├── local/database/
│   │   ├── EatPickDatabase.kt      ← DB 버전 · 마이그레이션
│   │   └── DatabaseCallback.kt     ← INITIAL_FOODS 시딩
│   ├── local/entity/FoodEntity.kt
│   └── repository/FoodRepositoryImpl.kt
├── domain/
│   ├── model/Food.kt
│   └── repository/FoodRepository.kt
├── di/DatabaseModule.kt             ← Room 빌더 · addMigrations
├── presentation/
│   ├── navigation/NavGraph.kt
│   └── screen/
│       ├── main/MainScreen.kt
│       ├── recommendation/
│       ├── recipe/
│       ├── browse/
│       ├── search/
│       └── favorites/
└── util/
    ├── HomeCookingMapper.kt         ← 집밥 여부 판별
    ├── RecipeMapper.kt              ← 레시피 데이터
    ├── FoodMacroMapper.kt           ← 영양소 데이터
    └── ImageResourceMapper.kt       ← 이미지 매핑 (없으면 ic_food_default)
```

---

## 에이전트 그룹 구성

총 **7개 에이전트**로 운영. 마스터가 요청을 분석해 하위 에이전트에 배정한다.

```
사용자 요청
    │
    ▼
@마스터
    ├── @콘텐츠   (음식 데이터 · 레시피 · 이미지)
    ├── @UI       (Compose 화면 · 디자인)
    ├── @아키텍처  (DB · ViewModel · DI)
    ├── @수익마케팅 (수익 모델 · ASO · 광고)
    ├── @법무     (개인정보 · 저작권 · 약관)
    └── @QA      (빌드 · 일관성 · 검증)
```

---

## @마스터 — 오케스트레이터

### 역할
- 사용자 요청을 분석해 태스크로 분해
- 적절한 에이전트에 배정 (병렬 가능 여부 판단)
- 모든 결과를 통합해 최종 보고

### 배정 기준

| 요청 유형 | 선행 필수 | 병렬 가능 | 후행 필수 |
|-----------|----------|----------|----------|
| 외부 서비스 연동 | @법무 | @아키텍처 + @UI | @QA |
| 수익 기능 추가 | @법무 + @수익마케팅 | @아키텍처 + @UI | @QA |
| 음식 데이터 대량 추가 | @법무(저작권) | @콘텐츠 | @QA |
| UI 문구/카피 변경 | @법무(광고표시) | @UI | @QA |
| 순수 버그 수정 | — | @아키텍처 | @QA |
| 신규 화면 추가 | — | @UI + @아키텍처 | @QA |

---

## @콘텐츠 — 음식 데이터 · 레시피 · 이미지

### 담당 파일
- `DatabaseCallback.kt` — INITIAL_FOODS 목록
- `RecipeMapper.kt` — 레시피 (재료 + 5단계 조리법)
- `HomeCookingMapper.kt` — 집밥 여부 Set
- `FoodMacroMapper.kt` — 영양소 (단백질/탄수/지방)
- `ImageResourceMapper.kt` — 이미지 매핑

### 작업 규칙

**imageResName 네이밍**
```
모든 신규 항목: food_접두사 필수
예) food_kimchi_jjigae, food_beef_stew
```

**집밥 항목 추가 시 3곳 동시 수정 필수**
```
1. DatabaseCallback.kt   → INITIAL_FOODS에 FoodEntity 추가
2. HomeCookingMapper.kt  → homeCookingFoods Set에 imageResName 추가
3. RecipeMapper.kt       → RecipeInfo (재료 + 5단계 조리법) 추가
```

**배달/외식 항목 추가 시**
```
DatabaseCallback.kt 만 수정 (레시피 불필요)
```

**이미지 생성 제한**
```
하루 최대 50개 생성
- 집밥 이미지와 배달 이미지를 합산해 50개 이내로 분배
- 이미지 없는 항목은 ic_food_default 자동 폴백 (ImageResourceMapper 수정 불필요)
- 생성 큐를 날짜별로 관리: 오늘/내일/이후로 분류
```

**DB 마이그레이션**
```
신규 항목 추가 시 @아키텍처 에이전트와 협업:
  - DB 버전 +1 필요
  - MIGRATION_x_y에 INSERT 구문 포함
  - WHERE NOT EXISTS 패턴으로 중복 방지
```

**레시피 작성 기준**
```
- 재료: 분량 포함 (예: "돼지고기 앞다리 150g")
- 조리 단계: 정확히 5단계
- 각 단계: 온도·시간·요령 포함 (예: "중불에서 3분간")
- 영양소 수치: 출처 명시 또는 참고용 고지문 유지
```

---

## @UI — Compose 화면 · 디자인 시스템

### 담당 파일
- `presentation/screen/**/*.kt` — 모든 Compose 화면
- `presentation/navigation/NavGraph.kt` — 라우팅
- `presentation/navigation/Screen.kt` — route 상수
- `presentation/screen/main/MainScreen.kt` — 홈 화면

### 디자인 시스템 (iOS 스타일 팔레트)

```kotlin
// 모든 화면에서 동일하게 사용
IosBackground = Color(0xFFF2F2F7)  // 배경
IosCard       = Color.White         // 카드
IosLabel      = Color(0xFF1C1C1E)  // 주요 텍스트
IosSecondary  = Color(0xFF8E8E93)  // 보조 텍스트
IosBlue       = Color(0xFF007AFF)  // 강조 / 버튼
IosPink       = Color(0xFFFF2D55)  // 즐겨찾기 하트
IosYellow     = Color(0xFFFFCC00)  // 별점
```

### 필수 규칙

```kotlin
// ✅ 올바른 뒤로가기 아이콘
Icons.AutoMirrored.Filled.ArrowBack

// ❌ deprecated — 절대 사용 금지
Icons.Default.ArrowBack

// ✅ Int 상태는 반드시
mutableIntStateOf(value)

// ❌ Int에 이거 쓰지 말 것
mutableStateOf(intValue)
```

**화면 추가 시 체크리스트**
```
□ Screen.kt에 data object 라우트 추가
□ NavGraph.kt에 composable 블록 추가
□ MainScreen.kt 또는 상위 화면에 네비게이션 콜백 추가
□ HiltViewModel 어노테이션 확인
□ TopAppBar navigationIcon 뒤로가기 버튼 포함
```

---

## @아키텍처 — DB · ViewModel · DI · 성능

### 담당 파일
- `data/local/database/EatPickDatabase.kt` — DB 버전 · 마이그레이션
- `di/DatabaseModule.kt` — Room 빌더
- `data/repository/**` — Repository 구현체
- `domain/repository/**` — Repository 인터페이스
- `presentation/screen/**/***ViewModel.kt` — ViewModel

### DB 마이그레이션 규칙 (가장 중요)

**버전 업 시 반드시 두 곳 수정**
```
1. EatPickDatabase.kt
   - version = N+1
   - MIGRATION_N_(N+1) 객체 정의

2. DatabaseModule.kt
   - .addMigrations(MIGRATION_이전버전들, MIGRATION_N_(N+1))
```

**데이터 전용 마이그레이션 패턴**
```kotlin
val MIGRATION_8_9 = object : Migration(8, 9) {
    override fun migrate(database: SupportSQLiteDatabase) {
        // 중복 방지: WHERE NOT EXISTS 패턴 필수
        database.execSQL(
            "INSERT INTO foods (...) SELECT ... WHERE NOT EXISTS " +
            "(SELECT 1 FROM foods WHERE imageResName=?)",
            arrayOf(/* params */)
        )
    }
}
```

**ViewModel 패턴**
```kotlin
// Flow 결합
val uiState: StateFlow<XxxUiState> = combine(
    flow1, flow2
) { a, b -> XxxUiState(...) }
.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), XxxUiState())

// 카테고리 필터
private val _items = _selectedCategory.flatMapLatest { category ->
    if (category == "전체") repository.getAllFoods()
    else repository.getFoodsByCategory(category)
}
```

**카테고리 목록**
```kotlin
val FOOD_CATEGORIES = listOf("전체", "한식", "중식", "일식", "양식", "분식", "패스트푸드", "집밥")
```

---

## @수익마케팅 — 수익 모델 · 마케팅 · ASO

### 역할
수익 모델 설계, 광고·결제 SDK 연동 코드 검토, 마케팅 카피 작성, 앱스토어 최적화

### 수익 모델 구조

| 모델 | 적용 방향 | 우선순위 |
|------|-----------|---------|
| 제휴 커머스 | 쿠팡/마켓컬리 재료 구매 링크 (RecipeScreen) | 즉시 |
| 인앱 광고 | 추천 화면 하단 AdMob 배너 | 단기 |
| 프리미엄 구독 | AI 추천 고도화 / 상세 영양 분석 | 중기 |
| 데이터 판매 | 익명 음식 선호 트렌드 (B2B) | 장기 |

### 마케팅 담당 업무

**타겟 페르소나**
```
A. 자취생 (20대)
   - 핵심 니즈: 빠르게 뭐 먹을지 결정, 간단한 집밥
   - 채널: 인스타그램 릴스, 틱톡

B. 주부/가족 식사 담당 (30~40대)
   - 핵심 니즈: 매일 메뉴 고민 해소, 재료 쇼핑 연계
   - 채널: 네이버 블로그, 카카오

C. 직장인 (점심 배달)
   - 핵심 니즈: 빠른 배달 음식 선택
   - 채널: 푸시 알림 (점심 11:30)
```

**앱스토어 최적화 (ASO) 키워드**
```
주요: 오늘뭐먹지, 밥메뉴추천, 집밥레시피, 음식추천앱
보조: 식단관리, 배달음식추천, 랜덤메뉴, 뭐먹을지
```

**푸시 알림 문구 기준**
```
- 점심 알림 (11:30): "오늘 점심 아직 못 정했어요? 🍱"
- 저녁 알림 (17:30): "퇴근길, 오늘 저녁은 {추천음식} 어때요?"
- 이모지 반드시 포함, 20자 이내
```

### @법무 에이전트와 협업 필수 항목
```
- 제휴 링크 수익 → 광고 고지 의무 확인
- AdMob 연동 → 개인정보처리방침 업데이트
- 구독 결제 → 환불 정책 문구 법무 검토
- 이벤트/프로모션 문구 → 공정거래법 준수 확인
```

---

## @법무 — 개인정보 · 저작권 · 약관 · 플랫폼 정책

### 역할
코드 및 콘텐츠의 법적 리스크 사전 검토. 모든 외부 서비스 연동·수익 기능·마케팅 문구 변경 전 선행 검토 필수.

### 상시 모니터링 항목

#### 개인정보보호법
```
현재 앱에서 수집/저장하는 데이터:
  - SharedPreferences: 즐겨찾기 imageResName 목록
  - SharedPreferences: 음식별 별점 (1~5)
  - Room DB: 식사 기록, 반응(좋아요/싫어요) 이력
  - 위치 정보: 날씨 API용 현재 위치 (일시적)

필수 조치:
  □ 앱 내 개인정보처리방침 화면 구현
  □ 위치 정보 수집 목적·보유기간 명시
  □ 제3자 제공(OpenWeatherMap) 고지
  □ 수집 최소화 원칙 준수 확인
```

#### 음식·영양 데이터
```
리스크: 부정확한 영양소 수치 → 소비자보호법 허위표시
조치:
  □ 모든 영양소 표시에 "참고용 데이터" 고지문 유지
  □ 의학적 효능 주장 문구 금지 (구글 플레이 정책)
  □ 영양소 수치 출처 명시 또는 면책 고지
```

#### 레시피 저작권
```
리스크: 기존 출판물·블로그 레시피 그대로 복제 → 저작권 침해
기준:
  □ 모든 레시피는 창작성 있는 재작성 필수
  □ 조리 단계·문체·표현을 독자적으로 작성
  □ 특정 셰프·방송 레시피 직접 인용 금지
  현황: RecipeMapper.kt 레시피 전체 재작성 완료 ✓
```

#### 배달앱 딥링크
```
연동 앱: 배달의민족, 쿠팡이츠, 요기요
리스크: 각 사 외부 연동 가이드라인 위반
안전한 방식:
  □ 공식 파트너 API 미계약 시 → 앱 검색 URL 방식 사용
     (intent://search?query={음식명}#Intent;...)
  □ 직접 딥링크보다 앱 런처 방식 권고
  □ 파트너스 프로그램 가입 시 → 계약서상 허용 범위 확인
```

#### 제휴 커머스 링크
```
쿠팡/마켓컬리 재료 구매 링크
  □ 쿠팡 파트너스: 광고 고지 문구 필수
     예) "이 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있습니다"
  □ 마켓컬리: 제휴 계약 여부에 따라 고지 방식 결정
  □ 고지문 위치: 링크 근처 또는 하단 고정
```

#### AI 생성 이미지
```
생성 도구별 상업 이용 라이선스 확인 필수
  □ Midjourney: 구독 플랜에 따라 상업 이용 조건 상이
  □ DALL-E (OpenAI): 생성된 이미지 소유권 사용자에게 있음
  □ Stable Diffusion: 모델별 라이선스 확인 필요
  □ 사용 도구와 버전을 기록·보관
```

#### 구글 플레이 정책
```
식품/건강 카테고리 심사 기준:
  □ 의학적 치료·진단 효능 주장 금지
  □ 체중 감량 효과 단정 문구 금지
  □ 아동 대상 식품 광고 제한 준수
  □ 개인정보처리방침 URL 스토어 등록 필수
```

### 법무 검토 결과 보고 형식
```
[법무 검토 결과]
요청: {검토 대상}
리스크 등급: 높음 / 중간 / 낮음 / 없음
발견 사항:
  1. {이슈 설명} → {권고 조치}
  2. ...
즉시 조치 필요: 예 / 아니오
```

---

## @QA — 빌드 검증 · 데이터 일관성 · 코드 품질

### 역할
모든 에이전트 작업 완료 후 최종 검증. 빌드 성공 확인 필수.

### 빌드 명령
```bash
# Windows 환경 (JAVA_HOME 설정 필요)
powershell -ExecutionPolicy Bypass -Command "
  \$env:JAVA_HOME = 'C:\Program Files\Android\Android Studio\jbr'
  \$env:PATH = \$env:JAVA_HOME + '\bin;' + \$env:PATH
  Push-Location 'C:\Users\bonoran\claude-workspace\projects\EatPick'
  & '.\gradlew.bat' assembleDebug 2>&1
"
```

### QA 체크리스트

#### 코드 품질
```
□ deprecated API 사용 여부
  - Icons.Default.ArrowBack → Icons.AutoMirrored.Filled.ArrowBack
  - mutableStateOf(Int) → mutableIntStateOf
□ 미사용 import 잔존 여부
□ Hilt @HiltViewModel 어노테이션 누락 여부
```

#### 데이터 일관성
```
□ 집밥 추가 시 3곳 동기화 확인
  - DatabaseCallback.kt INITIAL_FOODS
  - HomeCookingMapper.kt homeCookingFoods Set
  - RecipeMapper.kt recipes Map

□ imageResName 접두사 통일 (food_접두사)
□ RecipeMapper에 있는 모든 키가 HomeCookingMapper에도 있는지 확인
□ DB MIGRATION에 신규 항목 INSERT 구문 포함 여부
□ DatabaseModule.kt에 addMigrations() 등록 여부
```

#### 네비게이션
```
□ 신규 화면: Screen.kt 라우트 → NavGraph.kt 블록 → 상위 화면 콜백 3단계 완비
□ onNavigateBack 콜백 모든 화면에 구현
```

#### 법무 연계
```
□ 법무 에이전트 즉시 조치 항목 코드 반영 여부
□ 개인정보처리방침 화면 링크 동작 확인
□ 영양소 "참고용 데이터" 고지문 표시 여부
□ 제휴 링크 광고 고지문 표시 여부
```

---

## 에이전트 호출 예시

### 단순 작업
```
@콘텐츠 집밥 한식 반찬 10개 추가해줘
@UI 즐겨찾기 화면 빈 상태 이모지를 더 친근하게 바꿔줘
@QA 빌드하고 데이터 일관성 체크해줘
```

### 복합 작업 (마스터가 자동 배정)
```
@마스터 쿠팡 파트너스 재료 구매 링크 기능 추가해줘
→ 마스터가 판단:
   1. @법무 (파트너스 광고 고지 검토) — 선행
   2. @아키텍처 + @UI (링크 기능 구현) — 병렬
   3. @수익마케팅 (고지 문구 작성) — 병렬
   4. @QA (최종 검증) — 후행
```

### 정기 작업
```
# 매일 실행 (이미지 생성 큐)
@콘텐츠 오늘 이미지 생성 큐 50개 처리해줘

# 주간 실행
@법무 이번 주 변경사항 법적 리스크 검토해줘
@수익마케팅 이번 주 신규 항목 ASO 키워드 반영해줘
```

---

## 공통 원칙

1. **법무 우선**: 외부 서비스·수익 기능은 @법무 검토 후 개발 착수
2. **QA 후행**: 모든 코드 변경 후 반드시 @QA 빌드 확인
3. **데이터 3-sync**: 집밥 항목은 DB·HomeCooking·Recipe 동시 수정
4. **이미지 큐**: 하루 50개 제한 — 집밥+배달 합산 관리
5. **접두사 통일**: 모든 imageResName은 `food_` 접두사
6. **마이그레이션 쌍**: 버전 업 = MIGRATION 정의 + addMigrations 등록
