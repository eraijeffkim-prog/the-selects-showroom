# THE SELECTS — 0원 쇼룸

`THE SELECTS` 전용 모바일 쇼룸(링크 허브). 정적 페이지라 운영 비용 0원입니다.
GitHub Pages(`main` 브랜치 루트)로 배포됩니다.

- 사이트: https://eraijeffkim-prog.github.io/the-selects-showroom/
- 구성: `index.html` · `style.css` · `products.json` · `assets/` (이미지)

## 새 상품 추가 (1·2번 PC 작업용)

상품은 **`products.json` 한 파일만** 고치면 됩니다. 코드는 손대지 마세요.
`fetch`가 캐시를 무시하도록 되어 있어, `git push` 후 1분 안에 사이트에 그대로 반영됩니다.

1. 이미지를 `assets/`에 넣습니다. 파일명 규칙: `<상품코드>-01.jpg` (예: `694949-01.jpg`)
2. `products.json`의 `"products": [` **바로 다음 줄**에 아래 블록을 붙여넣고 값을 바꿉니다.
   (기존 상품 앞에 넣으면 맨 위에 뜨고, 뒤에 넣어도 `added_at` 기준 최신순으로 자동 정렬됩니다.)
3. `git add -A && git commit -m "add 694949" && git push`

```json
{
  "id": "694949",
  "added_at": "2026-12-01T12:00:00+09:00",
  "brand": "NEW BALANCE",
  "name": "뉴발란스 남녀공용 쿠션 크루 양말 5족",
  "name_en": "Cushion Crew Socks 5 Pack",
  "code": "694949",
  "badge": "NEW",
  "images": [
    { "src": "assets/694949-01.jpg", "alt": "뉴발란스 쿠션 크루 양말" }
  ],
  "colors": [{ "name": "화이트", "hex": "#efefec" }],
  "sizes": ["M", "L"],
  "price": 15000,
  "links": { "smartstore": "https://smartstore.naver.com/..." },
  "specs": [
    { "label": "소재", "value": "면 80% · 폴리에스터 20%" },
    { "label": "출고", "value": "주문 확인 후 1~3일 내 발송" },
    { "label": "배송", "value": "무료배송 · 롯데택배" }
  ],
  "note": "코디 상품은 포함되지 않습니다.",
  "keywords": ["뉴발란스양말", "쿠션양말"]
}
```

### 필수 / 선택

| 키 | 필수 | 설명 |
|---|---|---|
| `id` | O | 상품 식별자(보통 공급처 품번) |
| `added_at` | O | ISO 시각. 최신순 정렬 기준 (예: `2026-12-01T12:00:00+09:00`) |
| `name` / `code` | O | 상품명 / 상품코드(검색·표시용) |
| `price` | O | 스마트스토어 판매가(숫자만, 원) |
| `links.smartstore` | O | 스마트스토어 상품 URL. **비워두면 버튼이 "직링크 준비 중" 안내로 동작** |
| `images` | 권장 | `[{ "src": "assets/...", "alt": "..." }]` 여러 장이면 좌우 스와이프 |
| `brand` `name_en` `badge` `colors` `sizes` `specs` `note` `keywords` | 선택 | 화면 표시용. 없으면 해당 영역이 자동으로 빠짐 |

### 주의

- JSON은 **쉼표** 규칙을 꼭 지키세요. 객체 사이에 쉼표가 없거나, 마지막 객체 뒤에 쉼표가 있으면 페이지가 "상품 정보를 불러오지 못했습니다"로 뜹니다.
- 기본 구매 버튼은 **스마트스토어 1순위**입니다. 2026-12-05 대표 지시로 골스튜디오 기존 카드에만 `links.coupang` 2순위 버튼과 승인 영상 `video.src`/`video.poster`/`video.credit`를 추가했습니다. 다른 상품에 임의로 채널이나 가격을 추가하지 않습니다.

### 구매 채널 버튼 규칙 (2026-12-06 확정)

카드마다 **실제로 판매 중인 채널 버튼만 1~3개** 표시합니다. 순서와 모양은 코드가 정합니다.

| 순서 | `links` 키 | 표시 | 링크를 넣는 기준 |
|---|---|---|---|
| 1 | `smartstore` | 전체 폭 메인 버튼(밝은 배경) + 가격 | 항상 (없으면 "직링크 준비 중" 안내) |
| 2 | `coupang` | 아래 2칸 중 왼쪽, 주황 점 | 쿠팡에서 판매 중인 상품만 (글로벌 브랜드 제외) |
| 3 | `toss` | 아래 2칸 중 오른쪽, 파란 점 | 토스쇼핑에서 판매 중인 상품만 |

- 1개만 있으면 전체 폭 1버튼, 2개면 스마트스토어 위 + 아래 전체 폭, 3개면 아래 2칸으로 나뉩니다.
- 360px 이하 화면에서는 전부 세로 1열로 떨어집니다.
- **확인하지 않은 주소는 넣지 않습니다.** 채널 링크가 비어 있으면 그 버튼은 그리지 않습니다.
- 토스쇼핑 고객 링크는 `https://toss.shopping/i/<옵션ID>` 형식입니다.
- 공급처·소싱처 이름은 페이지에 노출하지 않습니다(브랜드/상품 정보만 표기).

## 로컬 확인

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 검색

`?q=692401` 처럼 URL로 바로 필터할 수 있습니다(예: `https://eraijeffkim-prog.github.io/the-selects-showroom/?q=692401`).
카드의 상품코드를 탭해도 같은 검색이 걸립니다.

## V2.0 — 채널 버튼·클릭 추적 (2026-12-13)

대표님 2026-12-13 01:43 확정 개편에 따라 쇼룸을 **유튜브 1 + 네이버 클립 1** 유입의 착지점으로 정비했습니다.

### 1) 실제 판매 중인 채널 버튼만 노출

`products.json`의 각 상품에 `channels` 블록이 있습니다.

```json
"channels": {
  "smartstore": { "state": "ON_SALE", "live": true, "url": "https://...", "base_url": "https://...", "checked_at": "..." },
  "coupang":    { "state": "UNREGISTERED", "live": false },
  "toss":       { "state": "ON_SALE", "live": true, "url": "https://..." }
}
```

- `live: true`인 채널만 버튼이 그려집니다. `SOLD_OUT`·`UNREGISTERED`는 자동으로 숨습니다.
- 상품 단위 `status`가 `ON_SALE`이 아니면 목록에서 제외됩니다.
- `channels`가 없는 옛 상품은 `links` 기준으로 동작합니다(하위 호환).

### 2) 유입 채널 이어받기 (nt_source / UTM)

유튜브·클립 프로필에서 쇼룸으로 올 때 `?nt_source=yt` 또는 `?nt_source=clip`을 붙입니다.
쇼룸은 그 값을 읽어 **스마트스토어·쿠팡·토스 아웃링크에 그대로 이어 붙입니다.**

```
?nt_source=yt
→ https://smartstore.naver.com/eraitrading/products/13911560902
   ?nt_source=yt&nt_medium=showroom&nt_detail=13911560902&nt_keyword=card:smartstore
   &utm_source=youtube&utm_medium=showroom&utm_campaign=the_selects&utm_content=card:smartstore
```

- `nt_source`는 최초 유입 채널(`yt`·`clip`), `nt_medium`은 `showroom`(쇼룸 경유)입니다.
- `nt_detail`은 스마트스토어 상품번호(또는 영문 slug)입니다. **6자리 품번은 공개 URL에 쓰지 않습니다.**
- 쿠팡·토스는 `utm_*`로 같은 값을 남깁니다(플랫폼이 지원하는 표준 파라미터).

### 3) 상품 상태·가격 점검 필드

`price_status`(`VERIFIED`·`MISMATCH`·`UNVERIFIED`), `price_checked_at`, `price_note`를 기록합니다.
가격은 **대표님 확인 없이 바꾸지 않습니다** — 표기와 실판매가가 다르면 `MISMATCH`로 남기고 보고합니다.
