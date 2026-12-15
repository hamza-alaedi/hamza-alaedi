## Hamza Alaedi — AI Engineer

I ship governed LLM features and the verification layers that make AI and data systems trustworthy in production,
and I ran them every day until my contract ended in December 2026.

From February to December 2026 I was the sole engineer at Faster Rent a Car, a UAE car-rental group, for its platforms: fleet telematics and
risk, and market intelligence, ranking and pricing, used by 2 rental companies. Both are still in production, used
by the staff and maintained by someone else since I left. Now I am building my own sales-conversation dataset to
train customer-facing models. Before that: AI research in medical imaging.

### What I have built

| System | What it does | In numbers |
|---|---|---|
| **Arbiter** — market intelligence, pricing & ranking · [case study →](https://github.com/hamza-alaedi/arbiter-case-study) | Grows revenue per car: each rental company ranks and prices every car on its own website by the factors it chooses, on verified market prices, through a human-approved, read-back-verified chain; partner cars sourced when demand outruns the fleet. A governed LLM layer runs 23 AI features. | 53 market sources · competitor data 99.2% correct after a link-by-link audit · full-site re-rank: 154 of 156 pages matched exactly · used by 2 rental companies |
| **Sentinel** — fleet telematics, risk & parts · [case study →](https://github.com/hamza-alaedi/sentinel-case-study) | Protects a rental fleet and its revenue: grades every GPS reading with 12 validity checks, checks each alert before anyone is told and proves it afterwards against fines and toll crossings. Renter-risk scoring, sanctions screening, parts prices. | traffic fines down 82% after it reached staff (company study) · staff messages ~300–400 → ~50–60 a day · only 2.6% of sent alerts withdrawn · 375K missing readings restored · used by 2 rental companies |
| **Sales-Conversation Dataset** *(independent, ongoing)* · [case study →](https://github.com/hamza-alaedi/sales-conversation-dataset) | My own project: a clean, verified, privacy-safe dataset from sales conversations gathered from several sources, to train multilingual customer-facing models, on a foundation where only a closed-deal record proves an outcome. | ~2.4M messages collected, cleaned and masked · 36,250 deals re-settled against closed-deal records · 227 unsupported "wins" caught |

Each case study covers the architecture, design decisions and measured results, with demo code on synthetic data.
No employer code or data is published here.

### How I work
- **Explainable by construction.** Engines show why they decided; a model never silently fills a gap.
- **Never fabricate.** Unknown data shows as unknown, a thin market holds the price, a stopped source is never read as zero.
- **Governed AI.** Every model call is logged and budget-capped, untrusted text is treated as data, personal data is masked.
- **Verify before publish.** Every price, page order and alert is read back or checked against independent evidence.

### University projects (I led the AI in both)
- **[Growtica](https://github.com/hamza-alaedi/growtica-smart-agriculture)** — graduation project, graded **96/100**:
  plant-disease detection (92.54% on real-world photos, 38 classes; 125K+ training images, PyTorch and TensorFlow),
  a two-stage toxic-plant classifier (94.41% AUC) and an Arabic plant-care assistant (RAG, Llama 3.3 70B).
- **[Naba](https://github.com/hamza-alaedi/naba-arabic-voice-assistant)** — junior project, graded **94/100**: an
  Arabic voice assistant for blind users — image captioning, visual question answering (PaliGemma, 87%) and Syrian
  banknote recognition (~93%).

### Research
- **Multi-modal sudden-cardiac-death risk** (RISE-MICCAI mentorship): ECG + cardiac MRI + clinical fusion, interpretable
  by design. The full pipeline is built; training is on hold until access to the restricted cohorts is granted.
- **LISA-MICCAI 2025** (solo entry): hippocampus and basal-ganglia segmentation on 0.064T paediatric MRI, 68.4% / 71.2% DSC.

### Stack
Python · FastAPI · PostgreSQL · TypeScript · Next.js · React · Prisma · OpenAI & Claude APIs · PyTorch · TensorFlow · scikit-learn ·
Docker · Railway

### Contact
[LinkedIn](https://www.linkedin.com/in/hamza-alaedi) · hamzalaedi@gmail.com
