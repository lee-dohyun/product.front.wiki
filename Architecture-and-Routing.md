# 아키텍처 · 라우팅

## 1. `optional-auth-hosts` 인증 모델

`product.posselect.com` 은 게이트웨이 `gateway.security.optional-auth-hosts` 로 지정되어 있습니다.

- **비로그인 통과**: `ACCESS_TOKEN` 쿠키가 없어도 모든 화면을 볼 수 있고 장바구니·비회원 주문을 이용할 수 있습니다.
- **쿠키 존재 시 신원 주입**: 쿠키가 유효하면 게이트웨이가 `X-User-Id`, `X-User-Email`, `X-User-Name` 을 주입하여, 장바구니·주문·찜·리뷰 요청이 회원 계정에 연결됩니다.

---

## 2. 라우트 구성 (`app/`)

이 저장소는 자체 Next.js API Route Handler 를 두지 않고 모든 API 호출을 동일 출처(`https://product.posselect.com/api/...`)로 보내 게이트웨이를 통해 백엔드로 프록시합니다.

| 경로 | 설명 |
|---|---|
| `/` | 상품 목록 (`ProductListClient.tsx`) |
| `/products/[id]` | 상품 상세, 고시(`ProductNotice`), Q&A(`ProductQa`), 리뷰(`ProductReviewsSection`), 404(`not-found.tsx`) |
| `/cart` | 장바구니 및 주문/결제 화면 |
| `/guest-order` | 비회원 주문 조회 및 클레임 신청 (`ClaimSection.tsx`) |
| `/sitemap.xml`, `/robots.txt` | 상품 카탈로그 사이트맵 (`app/sitemap.ts`, `app/robots.ts`) |

- **공통 크롬 및 폴백**: `app/layout.tsx` 에서 `<posselect-header search-href="/" cart-api-base="" categories-api-base="" />` 및 `<posselect-footer>` 를 로드하며, `app/error.tsx`, `app/global-error.tsx`, `app/not-found.tsx` 를 제공합니다.

---

## 3. 게이트웨이 라우트 매핑 (`product.posselect.com`)

| 브라우저 요청 경로 | 게이트웨이 라우트 ID | 백엔드 서비스 |
|---|---|---|
| `/api/products/**`, `/api/categories/**`, `/api/cart/**`, `/api/wishlists/**`, `/api/reviews/**` | `product-api` | `product.api` (`X-Channel: 1`) |
| `/api/orders/**` | `order-api` | `order.api` (`X-Channel: 1`) |
| `/api/auth/addresses/**`, `/api/auth/me/grade` | `auth-api-addresses-product` | `auth.api` |
| 그 외 `POST/PUT/PATCH/DELETE` | `product-front-block-write` | `403` 차단 |
