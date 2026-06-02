# ExieCare

**AI-powered Healthcare companion app for UK patients.**

ExieCare helps patients understand hospital letters, track appointments, know their NHS rights, and navigate the healthcare system — all in plain English.

🌐 **[exiecare.co.uk](https://exiecare.co.uk)**

---

## The Problem

Every year, millions of NHS patients receive letters, referral notices, and appointment confirmations written in dense medical and administrative language. For many — particularly neurodivergent patients, older adults, and people managing complex care — this correspondence is confusing, anxiety-inducing, and easy to misread or ignore.

There is no simple, accessible tool that sits between the NHS and the patient and says: *here is what this letter means, here is what you need to do, and here are your rights.*

ExieCare is that tool.

---

## What It Does

| Feature | Description |
|---|---|
| **Letter Explanation** | Upload an NHS letter. GPT-4o reads it via AWS Textract OCR and returns a plain-English summary, key actions, and any rights alerts. |
| **Appointment Management** | AI detects appointment details from uploaded letters and lets you save them directly. View upcoming appointments with AI-generated prep notes. |
| **NHS Rights Checker** | Describes your situation in plain English and ExieCare flags any NHS waiting time breaches or rights violations. |
| **Know Your Rights** | A structured reference guide to NHS patient rights, waiting time standards, and escalation steps. |
| **Ask ExieAI** | A context-aware chat assistant scoped to your own documents. Includes crisis detection with emergency service routing. |
| **ExieCare Plus** | Subscription tier (£4.99/month) for unlimited document uploads and AI chat access. |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, TypeScript, Tailwind CSS |
| Backend | AWS Lambda (Node.js / TypeScript) × 8 functions |
| Database | DynamoDB |
| File Storage | S3 |
| Auth | AWS Cognito |
| AI | OpenAI GPT-4o |
| OCR | AWS Textract |
| Payments | Stripe |
| Encryption | KMS |
| Security | WAF, CloudTrail |
| API | API Gateway |
| Infrastructure | Terraform (zero drift) |
| Build | esbuild |
| Hosting | Vercel |

---

## Architecture

```
User Browser (exiecare.co.uk)
        │
        ▼
  Next.js Frontend (Vercel)
        │
        ▼
  API Gateway (AWS) — Cognito JWT on all routes
        │
        ├── document-upload       → Pre-signed S3 URL
        ├── document-explain      → Textract OCR + GPT-4o explanation
        ├── document-list         → Paginated vault with AI previews
        ├── appointment-create    → Create + AI prep notes
        ├── appointment-list      → List with days-until calculated
        ├── rights-checker        → GPT-4o rights analysis
        ├── chat-handler          → Context-aware chat + crisis detection
        └── subscription-manager → Stripe webhook + checkout session
                │
                ├── DynamoDB
                ├── S3
                ├── OpenAI GPT-4o
                └── AWS Textract
```

**Key architectural decisions:**
- Lambdas calling external APIs (OpenAI, Stripe) run outside the VPC at MVP to avoid NAT Gateway cost (~£37/month). Lambdas calling only AWS services use VPC Gateway Endpoints.
- All infrastructure defined in Terraform with zero drift.
- esbuild bundles each Lambda to a single ~300KB file — no `node_modules` in deployment packages.
- OpenAI API key stored in SSM Parameter Store, encrypted with KMS.
- CORS locked to `exiecare.co.uk` only.

---

## Project Status

| Phase | Description | Status |
|---|---|---|
| Phase 1 | AWS infrastructure (KMS, VPC, S3, DynamoDB, Cognito, WAF, CloudTrail) | ✅ Complete |
| Phase 1b | Terraform codification — all infra imported, zero drift | ✅ Complete |
| Phase 2 | All 8 Lambda functions built, deployed, and tested | ✅ Complete |
| Phase 3 | Next.js frontend — all pages and flows | ✅ Complete |
| Live | Deployed to exiecare.co.uk | ✅ Live |

---

## Compliance

ExieCare processes Special Category health data under UK GDPR Article 9.

- Privacy Policy — published
- Data Retention Policy — published
- Data Protection Impact Assessment (DPIA) — complete
- Accessibility Statement — published
- Cookie Policy — published
- ICO registration — complete
- OpenAI Data Processing Agreement — complete

---

## Screenshots

*Coming soon.*

---

## Built By

**Emmanuel Olawale** — solo, end-to-end, from blank AWS account to live production application.

Infrastructure → Backend → Frontend → Deployment → Compliance.

[emmanuelolawale.com](https://emmanuelolawale.com)

---

## Disclaimer

ExieCare is not a medical device and does not provide medical diagnosis or clinical advice. Users should always contact a qualified healthcare professional, NHS service, or emergency service where appropriate.
