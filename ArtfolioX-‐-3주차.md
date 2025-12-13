## 3주차 데모 구현 반영 (기능/데이터 정리)

---

## 1) 3주차 데모용 필수 기능

### 1-1. Templates 탭(신규): 템플릿 저장 + 규칙 적용 + 준비도 계산
- Templates 탭에서 사용자가 포트폴리오용 템플릿을 직접 저장할 수 있다.
- 규칙 빌더로 카테고리/최소/최대 값을 입력해서 룰을 만든다.
- 포트폴리오에서 템플릿을 적용하면 준비도를 계산해 결과를 보여준다.
  - 충족 / 부족 / 초과 형태로 표시
  - 전체 작품 수(min/max)와 카테고리별 개수(min/max)를 같이 본다
- 카테고리 규칙은 “한글 기준”으로 입력/저장한다.
- 서버에서는 한글/기존 영문 코드(기존 데이터) 모두 매칭되도록 정규화해서 비교한다.

### 1-2. 포트폴리오 공유 링크(읽기 전용 뷰어) + 코멘트 수집
- 포트폴리오에서 공유 링크를 발급한다.
- /share/:slug 에서 읽기 전용 뷰어로 포트폴리오를 확인할 수 있다.
- 공유 뷰에서 선생님이 코멘트를 작성하면 서버에 저장된다.
- 저장된 코멘트는 리스트로 표시된다(공유 뷰 또는 학생 쪽 화면에서 확인).

### 1-3. Works 캔버스 메모(작품별)
- Works 페이지 우측 패널에 “작품별 캔버스”를 둔다.
- 펜/도형(박스)/텍스트/지우개로 메모할 수 있다.
- DPI 스케일링/좌표 계산을 보정해서 마우스 포인터와 실제 그려지는 위치가 정확히 맞는다.
- 텍스트는 캔버스 위에서 실시간 렌더링되며, 깜박이는 커서 형태로 입력된다.
- 텍스트 색상 선택을 지원한다(기본 검정).
- 메모는 작품 단위로 저장/복원된다(데모 기준: localStorage 저장).

### 1-4. UI/테마(공통)
- Works/Portfolios/Templates/Share 전 페이지에 밝은 파스텔 테마를 일관 적용했다.
- 공통 폼 UI를 ui-* 클래스로 통일했다(버튼/입력/그리드).
- 템플릿/코멘트 영역에서 오버플로우/겹침 문제를 정리했다.

### 스코프 바깥 (추후 발전 가능성 정리)
- PDF 생성
- 고급 통계/차트
- 복잡한 권한 모델
- 다중 파일 업로드/처리
- 템플릿 추천 자동화/고도화

---

## 2) BDD 시나리오 (Given-When-Then) - 3주차 데모 반영

### A. 포트폴리오 공유 링크 생성
Given 사용자가 로그인했고, 공유 가능한 포트폴리오(버전)가 있다.  
When 포트폴리오에서 “공유 링크 만들기”를 클릭한다.  
Then 고유한 공유 URL이 생성되고, /share/:slug 에서 읽기 전용 뷰어로 확인할 수 있다.

### B. 공유 뷰에서 선생님 코멘트 작성
Given 선생님이 공유 링크로 포트폴리오 뷰어에 접근해 작품 리스트를 보고 있다.  
When 코멘트 폼에 이름/역할(선택)/코멘트를 입력하고 Submit을 클릭한다.  
Then 코멘트가 서버에 저장되고, 코멘트 목록에 바로 표시된다.

### C. 템플릿 생성(저장) - 규칙 빌더
Given 사용자가 Templates 탭에 들어왔다.  
When 템플릿 이름과 규칙(카테고리, 최소/최대)을 입력하고 저장한다.  
Then 템플릿이 목록에 추가되고, 포트폴리오에서 선택할 수 있다.

### D. 템플릿 적용 및 준비도 계산(충족/부족/초과)
Given 포트폴리오에 작품이 1개 이상 있고, 사용자가 템플릿을 선택했다.  
When 템플릿을 포트폴리오에 적용한다.  
Then 전체 작품 수/카테고리별 규칙 기준으로 준비도가 계산되어 충족/부족/초과가 표시된다.  
And 부족하거나 초과한 항목은 “어떤 규칙이 왜 문제인지” 같이 보여준다.

### E. 카테고리 정규화(한글 입력/저장 + 한글/영문 매칭)
Given 템플릿의 카테고리 규칙이 한글로 저장되어 있다.  
When 서버가 작품 카테고리와 템플릿 규칙을 비교한다.  
Then 한글/영문 코드가 섞여 있어도 같은 카테고리로 매칭되도록 정규화된 값으로 판단한다.

### F. Works 작품별 캔버스 메모 편집/복원
Given 사용자가 Works에서 특정 작품을 선택했다.  
When 펜/도형/텍스트/지우개로 캔버스에 메모하고 새로고침한다.  
Then 해당 작품의 메모가 복원되어 그대로 다시 보인다.  
And DPI 환경이 달라도 포인터 좌표와 드로잉 좌표가 어긋나지 않는다.

---

## 3) 데이터 구조

### PortfolioVersion (기존 + 공유/템플릿 적용을 위해 추가)
```ts
type PortfolioVersion = {
  id: string;
  userEmail: string;

  title: string;
  targetSchool?: string | null;
  targetMajor?: string | null;
  year?: string | null;

  items: Array<{
    workId: string;
    order: number;
    customTitle?: string | null;
    customDescription?: string | null;
  }>;

  templateId?: string | null;   // 적용한 템플릿
  shareSlug?: string | null;    // 공유 링크 slug
  sharedAt?: number | null;     // 발급 시각(선택)
};
```

### Template / TemplateRule (규칙 빌더)
```ts
type TemplateRule = {
  category: string;             // 한글 기준 입력/저장
  minCount?: number | null;     // 최소
  maxCount?: number | null;     // 최대(3주차 반영)
};

type Template = {
  id: string;
  name: string;
  rules: TemplateRule[];

  minTotal?: number | null;
  maxTotal?: number | null;

  createdAt?: number;
};
```

### 준비도 계산 결과(표시용)
“결과를 어떻게 보여줄지”가 흔들리면 UI도 흔들려서, 형태를 고정해두는 게 편하다.
```ts
type TemplateCheckStatus = "ok" | "lack" | "exceed";

type TemplateCheckItem = {
  key: string;                  // "total" 또는 정규화된 category key
  label: string;                // 화면 표시용(한글 카테고리)
  status: TemplateCheckStatus;
  actual: number;
  min?: number | null;
  max?: number | null;
};

type TemplateCheckResult = {
  status: TemplateCheckStatus;  // 전체 요약
  items: TemplateCheckItem[];
};
```

### FeedbackComment (공유 뷰 코멘트)
```ts
type FeedbackComment = {
  id: string;

  shareSlug: string;            // 공유 링크 기준으로 묶으면 동선이 단순해진다
  portfolioId?: string | null;  // 추적용(선택)

  workId?: string | null;       // 작품 코멘트면 workId, 전체면 null
  authorName: string;
  role?: string | null;
  text: string;
  createdAt: number;
};
```

### WorkCanvasMemo (작품별 캔버스 메모: 데모 기준 localStorage)
```ts
type WorkCanvasMemo = {
  workId: string;
  version: number;              // 포맷 변경 대비
  updatedAt: number;
  data: unknown;                // 펜/도형/텍스트를 복원 가능한 기록
};
```
---

## 4) 이번 주 구현 내용

- 템플릿: 정규화 매핑 케이스 늘리기 + 부족/초과 문장 표현 개선
- 공유 뷰: 읽기 전용 보장(편집 액션 차단) + 코멘트 폼 검증/에러 메시지
- Works 메모: DPI/좌표 회귀 확인 + 텍스트 입력(커서/겹침/클리핑) 안정화
- 테마/공통 UI: ui-* 규칙이 페이지마다 깨지지 않게 마감

---

## 5) 서비스 목적/타겟/핵심 가치

- 목적: 작품을 모으는 것에서 끝나지 않고, 학교별 포트폴리오 버전과 요구사항(템플릿), 피드백(코멘트)을 한 흐름으로 연결한다.
- 타겟: 미술 입시생(주 사용자), 지도 선생님/멘토(피드백 제공), 이후 미대생/창작자로 확장 가능.
- 핵심 가치: 준비도(충족/부족/초과)를 눈으로 확인해 누락을 줄이고, 공유 링크로 피드백을 쉽게 모으고, 작품별 메모로 개선 과정을 남긴다.