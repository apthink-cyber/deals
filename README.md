# 프리스토리지 · 쇼츠 소개 상품 모음

유튜브 쇼츠 채널 **프리스토리지**의 프로필 링크용 상품 모음 페이지입니다.
시청자는 쇼츠에서 들은 번호(예: "1번 상품")를 검색창에 입력해 바로 쿠팡으로 이동합니다.

- 라이브: https://apthink-cyber.github.io/deals/
- 구성: `index.html` (모바일 우선 UI) + `products.json` (상품 목록)

## 상품 추가·교체 방법

`products.json`의 `products` 배열에 항목을 넣고 커밋·푸시하면 바로 반영됩니다.

```json
{
  "id": 3,
  "name": "상품명",
  "reason": "한 줄 추천 이유",
  "category": "업무·테크",
  "url": "https://link.coupang.com/a/XXXXXXX",
  "sample": false,
  "partner": true
}
```

- `id`: 쇼츠에서 부르는 번호 (`#3`)
- `category`: `업무·테크` / `생활·가전` / `기타` 중 하나
- `url`: 쿠팡 파트너스 단축 링크(`https://link.coupang.com/a/…`). 현재 #1~#4 모두 실제 파트너스 링크입니다.
- `sample`: `true`면 카드에 **샘플** 배지가 표시됩니다. 실제 상품으로 바꿀 때는 `false`.
- `partner`: 쿠팡 파트너스 링크 여부 표시용.

## 주의

- 페이지 상단에 쿠팡 파트너스 고지 문구가 항상 노출됩니다.
- 가격·재고는 쿠팡 판매 페이지 기준이며 페이지에 고정하지 않습니다.
