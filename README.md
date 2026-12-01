## Hamza Alaedi — AI Engineer

I build AI and data platforms, ship them to production, and then run them every day.

For the past ten months I have been the sole engineer of a UAE car-rental group's operations platforms:
market intelligence and pricing, fleet telematics and risk, and sales-conversation intelligence. Each one is designed
as multi-tenant SaaS that any rental company could run. Before that: AI research in medical imaging and computer vision.

### What I have built

| System | What it does | In numbers |
|---|---|---|
| **Arbiter** — market intelligence, pricing & ranking · [case study →](https://github.com/hamza-alaedi/arbiter-case-study) | Reads the rental market, verifies every price, and ranks and prices the fleet on the company website through a human-approved, read-back-verified chain. A governed LLM layer drives ~20 AI features. | 53 market sources · 950 API endpoints · 6,000+ tests · full-site re-rank: 154 of 156 pages verified 100% |
| **Sentinel** — fleet telematics, risk & parts · [case study →](https://github.com/hamza-alaedi/sentinel-case-study) | Validates every GPS reading with 12 physics checks and verifies each alert against independent evidence before it is sent. Renter-risk scoring, sanctions screening, parts-price intelligence. | 91.2% of sent alerts correct vs 71.3% from the GPS provider · 375K lost readings found and restored · ~8,000 tests |
| **Customer Desk** — sales conversation intelligence *(in development)* · [case study →](https://github.com/hamza-alaedi/customer-desk-case-study) | Turns every WhatsApp sales conversation into a deal whose outcome is proved by a contract; AI analysis of lost deals and coaching for salespeople (paused while outcomes are re-proved). | 36,250 deals re-settled against ERP contracts · 93% of rentals linked to their conversation · 227 false wins removed |

Each case study covers the architecture, design decisions and measured results, with demo code on synthetic data.
No employer code or data is published here.

### How I work
- **Explainable by construction.** Engines show why they decided; a model never silently fills a gap.
- **Never fabricate.** Unknown data shows as unknown, a thin market holds the price, a stopped source is never read as zero.
- **Governed AI.** Every model call is logged and budget-capped, untrusted text is treated as data, personal data is masked.
- **Verify before publish.** Every price, page order and alert is read back or checked against independent evidence.

### University projects (I led the AI in both)
- **[Growtica](https://github.com/hamza-alaedi/growtica-smart-agriculture)** — graduation project, graded **96/100**:
  plant-disease detection (92.54% on real-world photos, 38 classes), a two-stage toxic-plant classifier (94.41% AUC)
  and an Arabic plant-care assistant (agent + RAG, Llama 3.3 70B).
- **[Naba](https://github.com/hamza-alaedi/naba-arabic-voice-assistant)** — junior project, graded **94/100**: an
  Arabic voice assistant for blind users — image captioning, visual question answering (PaliGemma, 87%) and Syrian
  banknote recognition (93.2%).

### Research
- **Multi-modal sudden-cardiac-death risk** (RISE-MICCAI mentorship): ECG + cardiac MRI + clinical fusion, interpretable
  by design. The full pipeline is built; training is on hold until access to the restricted cohorts is granted.
- **LISA-MICCAI 2025:** hippocampus and basal-ganglia segmentation on 0.064T paediatric MRI, 68.4% / 71.2% DSC.

### Stack
Python · FastAPI · PostgreSQL · TypeScript · Next.js · React · Prisma · OpenAI & Claude APIs · PyTorch · scikit-learn ·
Docker · Railway

### Contact
[LinkedIn](https://www.linkedin.com/in/hamza-alaedi) · hamzalaedi@gmail.com
