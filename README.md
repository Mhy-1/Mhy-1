<picture>
  <source media="(max-width: 680px)" srcset="assets/mobile.webp">
  <img src="assets/night.webp" width="100%" alt="Mshary Ali Dajam — Software Engineer. Full Stack, AI Engineering and Automation.">
</picture>

```ts
const mshary = {
  apps: ["Web", "macOS"],
  locales: ["ar", "en"],
  asks: "Safe to retry?",
} as const
```

**[Try FlowForge](https://flowforge-demo.vercel.app/editor/flow-welcome-email)** · [Source](https://github.com/Mhy-1/flowforge-demo) · [Step order](https://github.com/Mhy-1/flowforge-demo/blob/fc43927b94a4cc400baa6e91ad5e06e55db9462b/src/lib/mock-executor.ts#L153-L194)  
I built an Arabic workflow editor with React Flow. Try a simulated welcome email, from webhook to log entry.

## Engineering case studies

I built both IDTE applications solo. Each PDF walks through a private project using fictional data.

<p><a href="studies/IDTE-System.pdf"><picture><source media="(max-width: 760px)" srcset="assets/system-small.webp"><img width="33%" src="assets/system.webp" alt="IDTE System case study (PDF)"></picture></a><a href="studies/Mesh-AI.pdf"><picture><source media="(max-width: 760px)" srcset="assets/mesh-small.webp"><img width="33%" src="assets/mesh.webp" alt="Mesh AI case study (PDF)"></picture></a><a href="studies/IDTE-ERP.pdf"><picture><source media="(max-width: 760px)" srcset="assets/erp-small.webp"><img width="33%" src="assets/erp.webp" alt="IDTE ERP case study (PDF)"></picture></a></p>

**[IDTE System](studies/IDTE-System.pdf)** · Billing and automation for freelancers  
I built a bilingual macOS app for tracking time, billing clients and reviewing follow-ups. I tested how the app handles two attempts to record one payment.

**[Mesh AI](studies/Mesh-AI.pdf)** · Document search and email drafting  
I built a local-first desktop app that shows the evidence behind an answer. In a small offline search experiment, the same report ranked first in English and fourth in Arabic.

**[IDTE ERP](studies/IDTE-ERP.pdf)** · In development  
I’m building an Arabic-first ERP with 16 business modules. I traced a fictional order from the warehouse to the ledger and reconciled the amount still due after a partial payment.

<details>
<summary>When is it safe to retry?</summary>

- **[IDTE System](studies/IDTE-System.pdf) · p. 3** — Two concurrent requests to record the same payment produced one payment record in an integration test.
- **[Mesh AI](studies/Mesh-AI.pdf) · p. 10** — After a simulated interruption, the service kept the outline and ran only the final three of six steps.
- **[IDTE ERP](studies/IDTE-ERP.pdf) · p. 4** — When I simulated a lost response, the interface asked the operator to check the invoice balance before retrying.

</details>

## More selected work

**[Survey Demo](https://github.com/Mhy-1/survey-demo)** · [Failed-request test](https://github.com/Mhy-1/survey-demo/blob/c448f3000d5c1899e0cb0b54f1b528dfda6b9884/src/hooks/__tests__/useSurveys.test.tsx#L57-L70)  
An Arabic survey builder with a mock API. The React hook tests cover successful responses and rejected requests.

**[Links](https://github.com/Mhy-1/links-mdajam)** · [Cache logic](https://github.com/Mhy-1/links-mdajam/blob/d02c2b1c68c643d8d0662c9505466720c886b2a1/src/hooks/useLinksData.js#L5-L16)  
My React hook checks visibility dates before showing cached links, so a link that expired between visits stays hidden.

**Fuel Well** · Team capstone  
Our team made Arabic nutrition labels searchable with Google Vision OCR. I worked on the React interface and helped prepare the dataset.

## Technologies I use

**Full stack** · `TypeScript` `React` `Next.js` `NestJS`  
**AI and automation** · `Python` `FastAPI` `sqlite-vec` `React Flow`  
**Desktop** · `Rust` `Tauri`  
**Data** · `PostgreSQL` `SQLite` `Prisma`

[Portfolio](https://mdajam.com/en/#work) · [Public repositories](https://github.com/Mhy-1?tab=repositories&type=public)
