<a href="https://lab.mdajam.com/en/"><picture><source media="(max-width: 680px)" srcset="assets/wall-small.webp"><img src="assets/wall.webp" width="100%" alt="Eight objects on eight fields of colour: a parcel, a patch panel, an X-ray film, a folded sheet, a form in three copies, a titanium plate, a woven cloth and a hospital wristband."></picture></a>

I am Mshary, a software engineer in Jeddah. I build web and desktop apps in Arabic and English, and I like the part of a problem where something goes wrong.

Each project below takes one engineering question and turns it into an object you can pull, break and put back together in the browser. Every one opens in English and Arabic, and none asks for an account.

| Open it | The question | |
| --- | --- | --- |
| **[FlowForge](https://flowforge.lab.mdajam.com)** | What happens when the carrier fails after the stock is reserved? | [Code](https://github.com/Mhy-1/flowforge-demo) |
| **[MeshPanel](https://panel.lab.mdajam.com)** | What happens to the rest of the system when one service goes quiet? | [Code](https://github.com/Mhy-1/meshpanel-demo) |
| **[CV X-ray](https://resume.lab.mdajam.com)** | What is left of your CV after a machine has read it? | [Code](https://github.com/Mhy-1/resume-demo) |
| **[Fold](https://linkedin.lab.mdajam.com)** | What is left of your post before someone taps more? | [Code](https://github.com/Mhy-1/linkedin-demo) |
| **[Triplicate](https://eform.lab.mdajam.com)** | How many times does a team write the same form? | [Code](https://github.com/Mhy-1/eform-demo) |
| **[Plate](https://lab.mdajam.com/plate/)** | How do you show seventy-five implants without seventy-five 3D models? | [Code](https://github.com/Mhy-1/plate) |
| **[Same Thread](https://survey.lab.mdajam.com)** | What happens to the answers you already have when you edit a live survey? | [Code](https://github.com/Mhy-1/survey-demo) |
| **[One Band](https://ems.lab.mdajam.com)** | Three hospitals each saw a normal patient. What did they miss? | With Saleh Al-Anazi |

## Private work, as case studies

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

## Also

**[My link page](https://github.com/Mhy-1/links-mdajam)** · Links that appear and expire on time, also on a page that was left open or reopened offline.

**Fuel Well** · Team capstone. Our team made Arabic nutrition labels searchable with Google Vision OCR. I worked on the React interface and helped prepare the dataset.

## Technologies I use

**Full stack** · `TypeScript` `React` `Next.js` `NestJS` `Three.js`  
**AI and automation** · `Python` `FastAPI` `sqlite-vec` `React Flow`  
**Desktop** · `Rust` `Tauri`  
**Data** · `PostgreSQL` `SQLite` `Prisma`

[mdajam.com](https://mdajam.com/en/) · [All eight projects](https://lab.mdajam.com/en/) · [Links](https://links.mdajam.com/)
