# AI 메뉴 피커 (AI Menu Picker)

## 프로젝트 설명

사용자의 기분과 날씨, 보유 재료를 입력하면 AI가 오늘 먹을 메뉴 3가지를 추천해주는 단일 파일 웹 앱.
별도 서버 없이 브라우저에서 index.html 파일 하나만 열면 바로 사용 가능하다.

## 핵심 기능 목록

1. 기분 선택: 행복 / 피곤 / 우울 / 설렘 (버튼 선택 UI)
2. 날씨 선택: 맑음 / 흐림 / 비 / 눈 (버튼 선택 UI)
3. 재료 입력: 텍스트 자유 입력 (선택사항)
4. AI 메뉴 추천: OpenRouter API 호출 → 이모지 + 메뉴명 + 추천 이유 3가지 (한국어)
5. 결과 표시: 카드 3장 레이아웃으로 추천 결과 렌더링
6. 자동 폴백: OpenRouter 실패 시 OpenAI API로 자동 전환

## 기술 스택

- HTML5 / CSS3 / Vanilla JavaScript (ES6+)
- 외부 라이브러리 없음 (Google Fonts CDN만 허용)
- OpenRouter API (Primary): https://openrouter.ai/api/v1/chat/completions
  - 모델: deepseek/deepseek-r1-0528:free
- OpenAI API (Fallback): https://api.openai.com/v1/chat/completions
  - 모델: gpt-4o-mini

## 파일 구조

```
ai-menu-picker/
├── index.html    # 앱 전체 코드 (HTML + CSS + JS 모두 포함)
├── CLAUDE.md     # 이 파일
└── .env          # API 키 저장 (git에 포함하지 말 것)
```

## API 사용 방법

### 요청 흐름
1. 기분 / 날씨 버튼 선택 (필수)
2. 재료 입력 (선택사항)
3. "오늘 뭐 먹지?" 버튼 클릭
4. OpenRouter API 호출 → 실패 시 OpenAI 폴백
5. JSON 응답 파싱 → 카드 3장 렌더링

### AI 응답 형식 (JSON)
```json
{
  "menus": [
    {"emoji": "🍜", "name": "메뉴명", "reason": "추천 이유 (2~3문장, 한국어)"},
    {"emoji": "🍱", "name": "메뉴명", "reason": "추천 이유 (2~3문장, 한국어)"},
    {"emoji": "🥘", "name": "메뉴명", "reason": "추천 이유 (2~3문장, 한국어)"}
  ]
}
```

### 폴백 로직
- OpenRouter API 호출 시도 (deepseek/deepseek-r1-0528:free)
- 실패(네트워크 에러, 4xx, 5xx) 시 OpenAI API로 자동 폴백 (gpt-4o-mini)
- 둘 다 실패하면 한국어 에러 메시지를 UI에 표시

## 개발 지침

### 단일 파일 원칙
- 모든 코드는 `index.html` 하나에 작성
- 추가 `.js` 또는 `.css` 파일 생성 금지

### 한국어 응답 원칙
- AI 추천 결과는 반드시 한국어로 출력되도록 프롬프트에 명시
- UI 텍스트 전부 한국어로 작성

### UI/UX 원칙
- 색상 테마: 따뜻한 주황(#FF8C42), 노랑(#FFD93D), 크림(#FFF3E0) 계열
- 기분/날씨 버튼은 토글 방식 (하나만 선택 가능)
- 로딩 중 애니메이션 표시
- 카드 3장은 반응형 배치 (모바일/데스크톱)

### 에러 처리
- 기분 또는 날씨 미선택 시 경고 표시
- API 호출 실패 시 한국어 에러 메시지 표시
- JSON 파싱 실패 시 재시도 안내 표시
