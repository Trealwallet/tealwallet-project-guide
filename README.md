# TealWallet

**Product identity and care, explored with a Web3-ready direction.**

틸월렛은 제품 정보와 관리 흐름, 디지털 제품 여권(DPP)을 이어 보는 서비스 프로젝트입니다. 이 저장소에는 프로젝트 안내와 공개 업데이트만 기록합니다.

## About this repository

This repository is for public project notes: an overview, high-level technology choices, design direction, and verified update notes. **It does not contain application source code, build packages, private test evidence, credentials, or customer data.**

## Project direction

We are exploring how people can find a product’s identity and care information in one place, and how user-directed wallet connections and verifiable records can support that journey. Wallet connection alone does not represent a completed product service or a commercial release.

The product experience is designed around clear service categories, short action labels, and a mobile-first layout that also adapts to desktop. Sample experiences should be clearly identified; features that are unavailable should not be presented as live actions.

## Public preview status

- **Latest verified public review preview:** R71, published for review on 3 December 2026.
- The preview focuses on example-based product information and navigation. It is not a commercial launch.
- Real repair intake, wallet signing, on-chain writes, and payment are outside that preview. Browser, phone, battery, and commercial acceptance are tracked separately from automated checks.
- Later local work is not described as a public release until its publication is independently verified.

See [CHANGELOG.md](CHANGELOG.md) for concise update notes.

## Technology overview

| Area | Technology | Why it fits |
| --- | --- | --- |
| Web experience | JavaScript / TypeScript | Shared, maintainable browser flows across the service. |
| Development tools | Node.js | One familiar toolchain for local service work and build tasks. |
| Public review preview | Cloudflare Pages | Hosts the existing web preview without distributing the application source here. |
| Native app work | Kotlin for Android; Swift for iOS | Allows platform-specific mobile behavior where needed. |

These are high-level project notes. They do not imply that every platform or feature has completed device or commercial acceptance.

## Design references

These links are research references; this repository does not bundle their code or assets.

- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — interface research and design guidance
- [m3e-canvas](https://github.com/lnkiai/m3e-canvas) — UI and canvas reference
- [anime.js](https://github.com/juliangarnier/anime) — web animation reference
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) — accessible interaction patterns

## Update notes

Public notes separate implemented changes, example flows, public preview scope, and items not yet verified. Automated checks are not presented as proof of real-wallet, device, battery, security, or commercial acceptance.

---

# 한국어 안내

틸월렛은 제품 정보와 케어 흐름, 디지털 제품 여권을 연결하는 프로젝트입니다. 이 저장소는 소개·기술 방향·디자인 참고·검증된 공개 업데이트만 다룹니다. 앱 소스, 빌드 파일, 내부 검수 자료, 비밀키, 개인정보는 포함하지 않습니다.

현재 확인된 공개 검수본은 **2026년 12월 3일 R71**입니다. 예시 중심의 제한된 미리보기이며 상용 출시를 의미하지 않습니다. 실제 수리 접수, 지갑 서명, 체인 기록, 결제와 휴대폰·배터리 검수는 이 미리보기에서 확인된 범위가 아닙니다.

서비스 선택은 짧고 직관적인 버튼으로 시작하고, 세로형 모바일을 우선하면서 PC에서도 자연스럽게 이어지는 흐름을 지향합니다. 디자인 레퍼런스는 참고 자료이며 이 저장소에 관련 코드나 에셋을 복사해 두지 않습니다.
