# 주요 기능 · 백엔드 연동

## 1. 주요 기능 및 `lib/` 모듈

| 기능 | UI / 모듈 | 연동 API |
|---|---|---|
| 상품 목록 · 필터 · 검색 | `ProductListClient.tsx`, `lib/product-list.ts`, `lib/product-server.ts` | `GET /api/products`, `GET /api/categories` |
| 상품 상세 · 옵션/변형 매칭 | `ProductDetailClient.tsx`, `lib/variant-matching.ts`, `ProductNotice.tsx` | `GET /api/products/{id}`, `/policy`, `/seller`, `/attributes` |
| 찜(위시리스트) | `lib/wishlist.ts` | `POST/GET/DELETE /api/wishlists` (로그인 필요) |
| RAG 상품 Q&A | `ProductQa.tsx`, `lib/product-qa.ts` | `POST /api/products/qa` |
| 상품 리뷰 · 신고 | `ProductReviewsSection.tsx`, `lib/product-reviews.ts` | `GET/POST /api/products/{id}/reviews*`, `POST /api/reviews/{id}/report` |
| 장바구니 · 등급할인 · 주문 | `app/cart/page.tsx`, `lib/cart-summary.ts`, `lib/grade-discount.ts`, `lib/order-submit.ts` | `/api/cart/**`, `/api/auth/me/grade`, `/api/auth/addresses/**`, `POST /api/orders`, `POST /api/orders/{id}/pay` |
| 비회원 주문 조회 · 클레임 | `app/guest-order/page.tsx`, `ClaimSection.tsx`, `lib/claim.ts`, `lib/order-display.ts` | `POST /api/orders/guest-lookup`, `/api/orders/{id}/claims`, `X-Guest-Token` |
| SEO · 메타데이터 | `lib/product-seo.ts`, `app/sitemap.ts`, `app/robots.ts` | `product.posselect.com/sitemap.xml` |

---

## 2. 사용자 설명서 (`docs/user-guide/`)

- [상품 목록 둘러보기 (browse-product-list.md)](https://github.com/lee-dohyun/product.front/blob/main/docs/user-guide/browse-product-list.md)
- [상품 상세 및 장바구니·주문 (product-detail-and-cart.md)](https://github.com/lee-dohyun/product.front/blob/main/docs/user-guide/product-detail-and-cart.md)
- [비회원 주문 조회 (guest-order.md)](https://github.com/lee-dohyun/product.front/blob/main/docs/user-guide/guest-order.md)
