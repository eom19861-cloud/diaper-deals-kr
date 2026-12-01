# 기저귀·물티슈 쿠팡 단가 비교 (1매당 최저가)

쿠팡에서 파는 상품만 모아 — 같은 돈이면 몇 매를 사는지 — 기저귀와 아기 물티슈를 **1매당 가격**으로 비교하는 정적 웹앱입니다.
빌드 과정이 없어서 GitHub에 올린 그대로 Vercel에서 서빙됩니다.

- 카테고리: 기저귀 / 아기 물티슈
- 1매당 단가 계산기: 목록 위 접기/펼치기 패널. 가격·팩당 매수·팩 수(기본 1) 또는 총 매수를 넣으면 1매당 가격을 계산해 **현재 목록의 최저·평균 단가와 나란히** 비교합니다
- 검색·공유: `<title>`·description·keywords·canonical·Open Graph(`og-image.png` 1200×630)·Twitter 카드·JSON-LD(`WebApplication`)·`robots.txt`·`sitemap.xml`
- 데이터: `data/products.json`의 모든 품목이 **쿠팡 판매가·쿠팡 링크** 기준입니다
- 필터: 기저귀(브랜드·단계·팬티형/밴드형), 물티슈(브랜드·캡형/리필형)
- 정렬: **1매당 최저가순(기본)**, 총 구매가순, 최신 갱신순
- 상단에 마지막 확인 시각(`updatedAt`) 표시
- 쿠팡파트너스 대비: `data/config.json`의 `partnersEnabled` 한 줄로 고지 문구와 제휴 링크 표시가 켜집니다

## 구조

```
index.html                      화면 골격 (SEO·Open Graph·JSON-LD 메타 포함)
styles.css                      모바일 퍼스트 스타일 (내비·가이드·표 공통 스타일 포함)
app.js                          데이터 로딩·필터·정렬·단가 계산
data/products.json              상품 데이터 (매일 이 파일만 교체)
data/config.json                사이트 문구·파트너스 설정
og-image.png                    공유 미리보기 이미지 (1200×630)
robots.txt                      검색 로봇 허용 + sitemap 위치
sitemap.xml                     색인할 URL 목록
guides/index.html               가이드 목록 허브
guides/diaper-stage-guide.html  기저귀 단계·팬티형 전환·사이즈업 신호
guides/unit-price-guide.html    1매당 단가 계산법·특가 판별
guides/baby-wipes-guide.html    물티슈 평량·원단·구성별 단가
guides/diaper-stock-guide.html  대량 구매·적정 재고·보관
about.html                      사이트 소개(가격 기준·갱신 방식·문의)
privacy.html                    개인정보처리방침(광고 쿠키·쿠팡 파트너스 고지)
```

## 공통 내비게이션·푸터

모든 페이지 상단에 `.site-head`(브랜드 + 단가 계산 / 육아 가이드 / 사이트 소개), 하단에 `.foot__links`(단가 계산 · 육아 가이드 · 사이트 소개 · 개인정보처리방침)를 같은 마크업으로 넣었습니다. 새 페이지를 추가할 때는 이 두 블록을 그대로 복사하고 링크 경로와 `aria-current`만 맞추면 됩니다. 페이지 안의 링크는 `/guides/...`처럼 루트 기준 절대 경로를 씁니다(로컬 확인도 저장소 루트에서 서버를 띄워야 링크가 맞습니다).

가이드 글은 `<div class="prose">`로 본문을 감싸면 표·체크리스트·강조 박스 스타일이 적용됩니다. 회사·개인 연락처는 이메일 한 개만 노출하고, 전화번호나 주소는 넣지 않습니다.

## 매일 갱신하는 법

`data/products.json`에서 두 가지만 바꾸면 됩니다.

1. `updatedAt` — 화면 상단 "최저가 확인 … 기준"에 그대로 표시됩니다.
2. `items` — 상품별로 아래 필드를 갱신합니다.

```json
{
  "id": "huggies-maxdry-band-4",
  "category": "diaper",          // diaper | wipe
  "brand": "하기스",
  "name": "하기스 맥스드라이 뉴 공용 대형 밴드형",
  "stage": 4,                    // 기저귀만: 단계(4~7) / 물티슈는 null
  "type": "밴드형",               // 기저귀만: 팬티형 | 밴드형
  "form": null,                  // 물티슈만: 캡형 | 리필형
  "packLabel": "60매 × 2팩 = 총 120매",
  "totalCount": 120,             // 총 매수 (단가 계산의 분모)
  "totalPrice": 48400,           // 쿠팡 판매가
  "shipping": 0,                 // 배송비 (무료면 0)
  "seller": "쿠팡 로켓배송",
  "unitPrice": 403,              // 참고값. 화면은 직접 계산하므로 안 맞으면 화면 값이 맞습니다
  "url": "https://www.coupang.com/vp/products/8353195786",  // 쿠팡 상품 페이지 또는 쿠팡 검색 링크
  "partnerUrl": null,            // 파트너스 승인 후 제휴 링크
  "note": "대형 9~13kg · 밴드형 중 최저 단가",
  "checkedAt": "2026-11-17"      // 최신 갱신순 정렬에 사용
}
```

**단가 규칙:** `1매당 = (totalPrice + shipping) ÷ totalCount`. 화면 표시는 원 단위 반올림.

## 쿠팡파트너스 켜기

1. 쿠팡파트너스 승인 후 `data/config.json`에서
   - `partnersEnabled`를 `true`로,
   - `partners.affiliateId`를 발급받은 ID로 채웁니다.
2. 상품별 `partnerUrl`에 제휴 링크를 넣습니다. `partnerUrl`이 비어 있으면 원래 `url`로 이동합니다.
3. `partnersEnabled`가 `true`이면
   - 히어로 바로 아래에 **필수 고지 문구**(`partnersNotice`) 배너가 항상 표시되고,
   - `partnerUrl`이 있는 카드에는 구매 버튼 아래에 **`COUPANG` + 제휴 링크 주소**(`link.coupang.com/...`)가 함께 표시되며,
   - 구매 버튼과 제휴 링크에 `rel="sponsored"`가 붙습니다.

고지 문구와 제휴 링크 표기는 쿠팡파트너스 심사(대가성 문구·링크 노출)에서 확인하는 항목이라 지우지 마세요.

> 쿠팡파트너스는 제휴 링크로 발생한 구매에 수수료를 지급하며, 고지 문구 노출이 필수입니다.
> 가격·재고는 파트너스 API 약관상 별도 계약이 필요할 수 있으니, 자동 수집 전에 약관을 확인하세요.

## 검색 등록(SEO) · 공유 미리보기

- 공유 카드: `og-image.png`(1200×630)가 `https://diaper-deals-kr.vercel.app/og-image.png`로 서빙됩니다. 문구를 바꿀 때는 이미지를 같은 크기로 다시 만들어 루트에 두세요.
- `robots.txt`: 모든 로봇 허용 + `Sitemap: https://diaper-deals-kr.vercel.app/sitemap.xml`
- `sitemap.xml`: 메인 + 가이드 5개(허브 포함) + about/privacy, 총 8개 URL. 페이지를 추가하면 `<url>`을 함께 추가하세요.
- 네이버 서치어드바이저·구글 서치 콘솔에는 **사이트 URL** `https://diaper-deals-kr.vercel.app/`, **사이트맵** `https://diaper-deals-kr.vercel.app/sitemap.xml`을 넣으면 됩니다. (네이버는 소유 확인 메타태그를 받으면 `<head>`에 추가)

## 로컬에서 보기

`fetch`로 JSON을 읽기 때문에 `file://`로는 동작하지 않습니다. 정적 서버로 띄우세요.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Vercel 배포

Vercel → **Add New → Project → 이 저장소 Import** → Framework Preset `Other`,
Build Command 비움, Output Directory 비움 → Deploy. `index.html`이 루트에 있어 바로 서빙됩니다.

## 데이터 출처

2026-11-17 기준 쿠팡에서 판매 중인 상품의 공개 판매가(무료배송 기준)를 수집했고, 2026-12-01부터는 로그인 없이 보이는 일반 판매가(비로그인 노출가) 기준으로 갱신합니다.
각 상품의 `url`은 쿠팡 상품 페이지이거나 해당 상품의 쿠팡 검색 결과이며, 실제 결제 금액은 쿠폰·카드 할인·와우회원 혜택으로 달라질 수 있습니다.
