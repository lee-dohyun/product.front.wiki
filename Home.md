# product.front 위키

`product.front`는 PosSelect 쇼핑몰의 **상품 카탈로그·상세·장바구니·주문·비회원 주문 조회**를 담당하는 Next.js(`16.4.1`) App Router 프론트엔드입니다(`product.posselect.com`).

## 핵심 역할

- **상품 탐색 및 상세**: 전체 상품 목록/필터/검색(`/`), 상품 상세(`/products/[id]`) — 옵션/변형 선택, 찜 토글, 상품 고시정보, RAG 기반 Q&A, 리뷰 목록·작성·신고, 판매자 정보
- **장바구니 및 주문**: 장바구니 수량/삭제, 회원 등급 할인 반영 주문서, 배송지 선택 및 결제(`/cart`)
- **비회원 주문 조회**: 비회원 주문번호·전화번호 기반 조회 및 취소/반품/교환 클레임(`/guest-order`)

## 페이지

- [아키텍처 · 라우팅](Architecture-and-Routing) — `optional-auth-hosts` 동작, 페이지/SEO 라우트, 게이트웨이 프록시 매핑
- [주요 기능 · 백엔드 연동](Features-and-Integration) — 카탈로그/RAG/리뷰/장바구니/비회원 주문 모듈 및 사용자 설명서 3종
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vitest/TypeScript/ESLint, `verify.sh`, 게이트웨이 라우트·쓰기 차단 주의사항

## 관련 링크

- 도메인 표준 용어: [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
