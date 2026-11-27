# 수현's 주간 부동산 호가 리포트

안화동마을주공7단지(20·23평)와 미사강변센텀팰리스(30·34평 계열)의 매매 호가·실거래를
주차별 스냅샷으로 쌓아 보여 주는 정적 사이트입니다. 빌드 도구 없이 `index.html` 하나와
`data.js` 하나로 동작합니다.

```
real-estate-site/
├── index.html          화면(HTML·CSS·JS 포함), 외부 라이브러리 없음
├── data.js             주차별 스냅샷 배열  ← 매주 이 파일만 고치면 됩니다
├── preview/            검증용 스크린샷
└── tools/
    ├── build_data.py   베이스라인 md → data.js 생성기 (선택)
    └── verify.py       Chrome(Playwright) 렌더링·동작·콘솔 오류 검증
```

## 여는 법 / 올리는 법

- **내 컴퓨터에서 바로**: `index.html`을 더블클릭 (`file://`에서도 그대로 동작합니다.
  데이터는 `data.js`를 `<script>`로 읽으므로 서버가 필요 없습니다.)
- **GitHub Pages**: 저장소에 `index.html`, `data.js`를 올리고 Settings → Pages에서
  브랜치 루트를 지정.
- **Neocities**: 두 파일을 그대로 업로드.
- `data.js`와 `index.html`은 **같은 폴더**에 있어야 합니다. 없으면 화면에 안내 문구가 뜹니다.

## 화면 구성

- 상단: 사이트 제목, 마지막 업데이트 일시, 기준 주차, 단지 탭(한눈에 보기 / 두 단지)
- 평형별 카드: 매물 수(묶기 기준), 최저~최고 호가, 중위 호가, 저층 제외 최저,
  최근 실거래, 한국부동산원 시세, 전세, 전주 대비 증감(첫 주차는 `기준일`)
- 주간 호가 추이 차트: 최저·중위·최고 호가 + 실거래 기준선. 1주차에는 기준점과
  실거래 점선만, 2주차부터 추이선이 이어집니다.
- 이번 주 시그널 & 시장 메모, 다음 주 확인 포인트
- 매물 상세: 평형/층 필터, 검색(동·타입·특징), 정렬(호가·층·확인일·동)
- 매물이 1건뿐인 주차에는 "최저/최고" 배지를 붙이지 않습니다.

## 데이터 구조

`data.js`는 `window.REPORT_DATA` 하나를 정의합니다.

```js
window.REPORT_DATA = {
  site: { title, tagline, updatedAt, updatedLabel, sourceNote },
  complexes: {                    // 단지 소개·표 열 정의 (주차와 무관하게 고정)
    anhwa: { id, name, tab, short, region, address, link, facts[], areaMeta{}, columns[], jeonseListings[] },
    misa:  { ... , kb: {...} }
  },
  weeks: [                        // ← 주차별 스냅샷. 최신 주차가 마지막 원소
    {
      date: "2026-11-27",         // 정렬 기준 (YYYY-MM-DD)
      label: "2026-11-27 (금)",
      capturedAt: "2026-11-27 16:20~16:30 KST",
      isBaseline: true,
      complexes: {
        anhwa: {
          sale:   { raw, grouped, unique, header, split: [{label, count}] },
          jeonse: { raw, grouped, header },
          types: [ typeObject, ... ],
          signals: [{ tag, tone, title, body }],   // tone: hot|mint|ink|sand|warn
          memo: [ "..." ],                          // 읽는 법·조회 조건
          caveats: [ "..." ],
          checklist: [ "..." ],                     // 다음 주 확인 포인트
          compare: [{ pyeong, median, novDeals[], note }]
        },
        misa: { ... }
      }
    }
  ]
};
```

`typeObject`의 필드:

| 필드 | 설명 |
|---|---|
| `id`, `label`, `naver` | `"20"`, `"20평형"`, `"68㎡"` |
| `count`, `countNote` | 매물 수(동일매물 묶기 기준)와 기준 설명 |
| `min`, `minNote`, `max`, `maxNote` | 호가 범위와 근거 매물 |
| `median`, `medianNote`, `avg` | 중위·평균 호가 (만원 단위 정수) |
| `lowExcludedMin`, `lowExcludedNote` | 저층(1층·"저") 제외 최저 |
| `recentDeal` | `{ date, price, floor, note }` 최근 실거래 |
| `official` | `{ low, high, ratio, asOf, note }` 한국부동산원·KB 시세 |
| `jeonse` | `{ min, max, count, ratio, note }` |
| `distribution` | `[{ price, count }]` 가격대 분포 |
| `listings` | 매물 목록 (아래) |
| `transactions` | `[{ date, floor, price, note }]` (미사는 `dealGroups`) |

`listings` 한 건:

```js
{ no: 1, pyeong: "20", dong: "706", floor: "12/15", dir: "남동",
  price: 33000, checked: "26.11.24",
  broker: { label: "3곳", count: 3 },
  features: "고층, 방2·화장실1" }
```

- `price`는 **만원 단위 정수**입니다. `33000` → 화면에 `3억 3,000`으로 표시됩니다.
- 미사 매물은 `type: "98B"`, `area: "74"`가 추가로 들어갑니다.
- `misa`는 `dealGroups: [{ label, rows: [...] }]`와 `typeTable: [...]`를 더 가집니다.

## 매주 새 주차 추가하기

1. `data.js`에서 **마지막 주차 객체를 통째로 복사**해 `weeks` 배열 끝에 붙입니다.
2. `date`(정렬 기준), `label`, `capturedAt`, `isBaseline`을 새 값으로 바꿉니다.
3. 각 단지의 `sale`·`jeonse` 건수와 `types[]`의 요약 값을 이번 주 조회 결과로 교체합니다.
4. `types[].listings`·`transactions`(미사는 `dealGroups`)를 이번 주 목록으로 바꿉니다.
5. `signals`·`memo`·`checklist`를 이번 주 내용으로 고칩니다.
6. 상단 `site.updatedAt`·`updatedLabel`을 갱신합니다.
7. 브라우저를 새로고침하면 끝입니다. 별도 빌드·서버·설정 파일이 없습니다.

추가하면 자동으로 처리되는 것:

- 헤더에 **주차 선택** 드롭다운이 나타나 과거 주차를 다시 볼 수 있습니다.
- 카드의 증감 배지와 "전주 대비"가 `weeks`의 **직전 주차**와 비교해 ▲/▼로 표시됩니다.
  (첫 주차는 `기준일` 표시)
- 차트가 최저·중위·최고·실거래 추이선으로 이어집니다.

> 값은 만원 단위 정수, 날짜는 `YYYY-MM-DD`, 확인일은 원문 표기(`26.11.27`) 그대로 넣습니다.
> **확인되지 않은 값은 비워 두세요**(`null` 또는 필드 생략). 화면은 없는 값을 추정하지 않습니다.

### 최소 예시 (새 주차 한 개)

```js
weeks.push({
  date: "2026-12-04",
  label: "2026-12-04 (금)",
  capturedAt: "2026-12-04 08:00 KST",
  isBaseline: false,
  complexes: {
    anhwa: { sale: {...}, jeonse: {...}, types: [ { id:"20", ..., listings:[...] } ],
             signals:[...], memo:[...], caveats:[...], checklist:[...], compare:[...] }
  }
});
```

## 데이터 출처와 한계

- 매물·호가: 네이버페이 부동산 등록 정보 (매매 · 전체동 · 랭킹순 · 동일매물 묶기 ON)
- 실거래: 국토교통부 신고 기준, **계약일** 기준이라 신고 시차가 있습니다.
- 시세: 한국부동산원(미사 일부는 KB부동산), 네이버 표기 기준.
- 등록 정보이므로 이미 계약됐거나 소진된 매물이 남아 있을 수 있습니다.
- 화면의 모든 수치는 위 두 베이스라인 문서(`real-estate/*.md`)에 적힌 값만 사용합니다.

## 검증 도구 (선택)

```bash
# 베이스라인 md에서 data.js를 다시 생성 (매물·실거래 목록 파싱)
python3 real-estate-site/tools/build_data.py

# 실제 Chrome으로 데스크톱(1440)·모바일(390) 렌더링, 콘솔 오류·탭·필터·차트 확인
python3 real-estate-site/tools/verify.py
```

`verify.py`는 Playwright와 Chromium이 필요합니다
(`pip install playwright && python3 -m playwright install chromium`).
스크린샷은 `real-estate-site/preview/`에 저장됩니다.
