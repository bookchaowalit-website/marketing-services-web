# 01 — Business process (As-Is / To-Be)

services คือสมุดรายการบริการ ("Service Ledger") ที่เริ่มด้วยสามรายการตัวอย่าง ผู้ใช้เพิ่มรายการของตัวเอง (ชื่อ, รายละเอียด, สถานะ Available/Draft/Paused) ค้นหา กรอง และลบ โดยเก็บใน `localStorage` ของ browser ไม่มีราคา การจอง หรือฟอร์มสอบถาม

Last reviewed: 2026-11-28 · commit `52cb296`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens the site"] --> RD{"read localStorage services-ledger-v2"}
  RD -->|"missing, corrupt or not an array"| SEED["3 sample service lines"]
  RD -->|"valid, malformed items dropped"| LIST["saved lines"]
  SEED --> ACT["search, filter by state, add, remove"]
  LIST --> ACT
  ACT -->|"add without a name"| REF["not added"]
  ACT -->|"add ok: new line on top"| SAVE["write lines to localStorage"]
  ACT -->|"remove: saved at once"| SAVE
  SAVE -.->|"after remove"| UNDO["Undo toast: restores the removed lines at their old place and saves again"]
  SAVE -->|"write fails, storage full or blocked"| KEEP["change shown this visit only, may be gone on reload"]
  ACT --> CNT["counters: lines, available, showing"]
  AG["Caller POST /api/mcp"] --> MCP["JSON-RPC: get_all, get_by_id, search over the sample lines only"]
  MCP -->|"unknown tool or method"| ERR["JSON-RPC error"]
  CRAWL["Crawler or share preview"] --> OG["generated opengraph and twitter images"]
  ERRS["Browser or server error"] --> SEN["Sentry, errors only, only when NEXT_PUBLIC_SENTRY_DSN is set"]
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> OWN["Vercel Git link builds every push to main, production updates when the build succeeds (verified 2026-11-28; not gated by CI)"] --> LIVE["Live site: production = 52cb296 (main HEAD e9070bf is ahead only by docs/ commits)"]
```

Sources: `lib/services.ts`, `lib/use-stored-state.ts`, `app/api/mcp/route.ts`, `app/opengraph-image.tsx`, `app/twitter-image.tsx`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: แก้ไขรายการที่มีอยู่ไม่ได้ (ลบได้อย่างเดียว); รายการที่ผู้ใช้เพิ่มไม่ออกจาก browser และ MCP เห็นแค่รายการตัวอย่าง; การเพิ่มโดยไม่มีชื่อถูกปฏิเสธ (ตรวจกับ `app/page.tsx`); รายงาน error ไป Sentry เป็นข้อยกเว้นเดียวที่ออกจาก browser; `scrubEvent` ใน `lib/sentry.ts` ลบ `request`, `user`, breadcrumbs, `extra`, ตัวแปรใน stack frame และ context ที่ไม่อยู่ในรายการปลอดภัย กับตัด query/fragment ออกจาก URL ในข้อความ แต่ข้อความ error ที่เป็นข้อความธรรมดายังอาจมีข้อมูลที่ผู้ใช้กรอก

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> VG["Vercel Git deploy on push to main"] --> LIVE["Live site"]
```

ส่วนกระบวนการของแอป (หน้าเว็บและ `/api/mcp`): ไม่มี To-Be ที่เขียนไว้

Sources: `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel deploy ด้วย CLI เท่านั้น (Git link ชี้ repo เก่า) ทำให้ push ไป main ไม่ deploy และ live ช้ากว่า main → Vercel Git deploy ทุกครั้งที่ push ไป main | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-services-frontend` Git link → `bookchaowalit-website/marketing-services-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการแอป (เช่น ราคา การจอง ฟอร์มสอบถาม) → owner กำหนดหรือยืนยันว่าคงเป็นสมุดรายการ | decide | owner | `PRODUCT.md` §What does not work |

## Open questions

- ไม่มีคำถามค้างเรื่อง deploy: production = 52cb296 ผ่าน Vercel Git (ตรวจกับ Vercel API 2026-11-28); main HEAD e9070bf นำหน้าเฉพาะ commit ใน docs/
