# 로컬 개발 · 배포 가이드

## 1. 스택 및 명령어 (`package.json`)

- **스택**: Next.js `16.4.1`, React `^19.0.0`, Tailwind CSS `^4`, TypeScript `^5`, Vitest `^4.1.11`, `@posselect/ui`
- **빌드 출력**: `next.config.ts` 의 `output: "standalone"`, `transpilePackages: ["@posselect/ui"]`

```bash
npm run dev           # 로컬 개발 서버 (:3000)
npm run typecheck     # tsc --noEmit
npm run lint          # eslint .
npm run test          # vitest run
npm run build         # standalone 프로덕션 빌드
```

푸시 전 `scripts/verify.sh` 가 타입체크·린트·테스트를 검증합니다.

---

## 2. 개발 및 배포 주의사항

1. **게이트웨이 라우트 누락 주의**: `product.front` 에는 API Route Handler 가 없으므로 새 `/api/...` 경로를 호출하려면 `gateway` `application.yml` 에 라우트를 먼저 추가해야 합니다(미추가 시 Next.js 로 떨어져 404 반환).
2. **비로그인/로그인 이중 경로 테스트**: `product.posselect.com` 은 `optional-auth-hosts` 이므로 장바구니·주문서·리뷰 작성 자격 등은 게스트 상태와 `ACCESS_TOKEN` 쿠키 보유 상태를 모두 확인합니다.
3. **쓰기 차단 (`product-front-block-write`)**: 앱 내부 Server Action 또는 쓰기 Route Handler 를 추가하면 프로덕션에서 `403` 이 됩니다.
4. **CI/CD**: `main` push -> Docker Buildx -> Trivy CRITICAL 취약점 게이트 -> self-hosted runner(`k3s-home`)가 `deployment/product-front -n customer` 배포.
