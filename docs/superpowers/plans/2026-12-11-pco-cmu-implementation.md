# PCO CMU Hybrid Web Portal & Scholarship Management Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete PCO CMU (`https://pco.cmu.ac.th`) hybrid static landing page (`apps/landing`) and self-hosted scholarship web application (`apps/webapp`) with PostgreSQL + Prisma 7 + Docker Compose, atomic Google Email OTP onboarding, Gmail/ICS notifications, dynamic activity management, consultation threads, and admin tuition reconciliation.

**Architecture:** A two-app monorepo in `E:\webapp\pcocmu`: `apps/landing` is a zero-PII static site deployed 24/7 to GitHub Pages/Vercel that polls `<WEBAPP_URL>/api/health` and swaps the Web App entry card to direct Admin contacts when the local PC server is offline; `apps/webapp` is a Next.js 15 App Router + Prisma 7 + PostgreSQL 16 application running locally via Docker Compose with private disk file storage (`/api/files/[id]`), HMAC-SHA256 cookies, and Nodemailer Gmail App Password SMTP.

**Tech Stack:** Node.js 24, TypeScript 5, Next.js `^15.5.0` (App Router), React `^19`, Tailwind CSS `^4`, Prisma ORM `7.10.1` (`@prisma/adapter-pg` + `pg`), PostgreSQL 16 (Docker Compose), Nodemailer, `pdf-parse` (PDF tuition announcement text extraction), Vitest `^3.2.7`.

**Spec:** [`docs/superpowers/specs/2026-12-11-pco-cmu-design.md`](../specs/2026-12-11-pco-cmu-design.md)

---

## Global Constraints

- **Node & Package Versions:** Node.js `>=24`, `next@^15.5.0`, `react@^19.0.0`, `prisma@7.10.1`, `@prisma/client@7.10.1`, `@prisma/adapter-pg@7.10.1`, `pg@^8.13.0`, `vitest@^3.2.7`.
- **Prisma 7 Setup Rules:** Use `provider = "prisma-client"` with `output = "../src/generated/prisma"` in `prisma/schema.prisma`, `prisma.config.ts` with `defineConfig` + `env('DATABASE_URL')`, and instantiate `PrismaClient` with `new PrismaPg({ connectionString: process.env.DATABASE_URL })` as a module singleton.
- **No `create-next-app` in non-empty directory:** Author `package.json`, `tsconfig.json`, `next.config.ts`, `vitest.config.ts`, `.env.example`, and `.gitignore` directly.
- **React & Next.js Performance:** Parallelize independent queries with `Promise.all()`, use `Map`/`Set` for repeated lookups instead of nested `.find()`, never serialize `passwordHash` or admin-only tuition data into student responses.
- **Security & Auth:** Hash passwords with `crypto.scryptSync` + 16-byte random salt and verify with `crypto.timingSafeEqual`; sign cookies with HMAC-SHA256; derive `Secure` flag dynamically from `x-forwarded-proto === 'https'` or `request.url.startsWith('https://')`; query `user.isActive` in DB on every authenticated request; use `window.location.assign()` on login/logout.
- **Uploads & CSV:** Reject `image/svg+xml` uploads; validate server-side magic bytes and max size `<= 4 MB` (`<= 1 MB` for 1:1 icons); prepend UTF-8 BOM (`\uFEFF`) and escape `=`, `+`, `-`, `@`, `\t`, `\r` (CWE-1236) on all CSV exports.
- **Windows Execution Rules:** Run tests via `.\node_modules\.bin\vitest.cmd run` and typecheck via `.\node_modules\.bin\tsc.cmd --noEmit`; never run `npm run build` while `npm run dev` is active.
- **Typography & Branding:** Configure `CMUFont` via `@font-face` in `apps/webapp/src/app/globals.css` and `apps/landing/styles.css` with Thai sans fallback; default Admin tab is `กิจกรรม & ชั่วโมง`.

---

## Review Focus

1. **Atomic Onboarding OTP Rollback & Scope Isolation:** Submitting a wrong, expired, or >3-attempt OTP on `/api/auth/onboarding/verify` MUST clear the `ONBOARDING` cookie (`Max-Age=0`), return `401`, and leave `passwordHash` and `googleEmailVerified=false` untouched; an `ONBOARDING` cookie MUST receive `403` on all `/api/app/*` and `/api/admin/*` routes. *(Pinned in Task 4)*
2. **Concurrent Activity Seat Limit & Duplicate Registration:** Two parallel `POST /api/app/activities/[id]/register` requests for the last remaining seat MUST execute inside a serializable/atomic Prisma `$transaction` so seat count never exceeds `activity.seats` and duplicate `(activityId, userId)` registrations fail cleanly with `409`. *(Pinned in Task 6)*
3. **Deactivated Account & Zero Data Leakage:** When Admin sets `user.isActive = false`, an existing valid `FULL` session cookie MUST fail immediately with `401` on the next request; `GET /api/app/profile` and `GET /api/app/grades` MUST omit `passwordHash`, `prevTuition`, and `currTuition` entirely. *(Pinned in Task 4 & Task 5)*
4. **Upload XSS/Size Bypass & CSV Formula Injection:** Uploading a `.png`-named SVG (`<svg...>`) or >4 MB payload MUST be rejected (`400`/`413`) by magic-byte inspection; CSV cells starting with `=cmd|...`, `+`, `-`, `@` MUST be prefixed with `'` and output must start with `\uFEFF`. *(Pinned in Task 3 & Task 8)*
5. **Staged Tuition Import Isolation & Referential Integrity:** Creating or viewing a `STAGED` `TuitionImportBatch` MUST NOT alter `UniversityProgram.currTuition` or per-student tuition calculations until `POST /api/admin/tuition/imports/[id]/commit` runs; deleting or modifying programs cannot break existing student references. *(Pinned in Task 9)*

---

## Task 1: Monorepo Scaffolding, Docker Compose & Local Fonts/Config

**Files:**
- Create: `.gitignore`
- Create: `.env.example`
- Create: `docker-compose.yml`
- Create: `config/org.config.ts`
- Create: `apps/webapp/package.json`
- Create: `apps/webapp/tsconfig.json`
- Create: `apps/webapp/next.config.ts`
- Create: `apps/webapp/vitest.config.ts`
- Create: `apps/webapp/src/app/globals.css`
- Create: `apps/webapp/src/app/layout.tsx`
- Create: `apps/webapp/src/app/api/health/route.ts`
- Test: `apps/webapp/src/__tests__/health-and-config.test.ts`

**Interfaces:**
- Produces (`config/org.config.ts`): `ORG_CONFIG` (`orgNameTh`, `orgNameEn`, `domainTarget`, `contactEmail`, `contactPhone`, `lineOa`, `facebookUrl`, `instagramUrl`, `officeAddress`, `officeHours`, `defaultWebappUrl`, `newsItems`)
- Produces (`apps/webapp/src/app/api/health/route.ts`): `GET(req: Request): Promise<Response>` returning `{ ok: true, service: 'pco-cmu-webapp', timestamp: string }` with CORS headers allowing `apps/landing`.

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from 'vitest';
import { GET } from '@/app/api/health/route';
import { ORG_CONFIG } from '../../../../config/org.config';

describe('Health endpoint and org config', () => {
  it('returns ok:true with CORS header for landing page health checks', async () => {
    const res = await GET(new Request('http://localhost:3000/api/health'));
    expect(res.status).toBe(200);
    expect(res.headers.get('access-control-allow-origin')).toBe('*');
    const body = await res.json();
    expect(body.ok).toBe(true);
  });

  it('defines PCO CMU target domain and contact channels', () => {
    expect(ORG_CONFIG.domainTarget).toBe('https://pco.cmu.ac.th');
    expect(ORG_CONFIG.contactEmail).toContain('@');
  });
});
```

- [ ] **Step 2: Create monorepo config files (`docker-compose.yml`, `.gitignore`, `.env.example`, `apps/webapp/package.json`, `tsconfig.json`, `vitest.config.ts`) and run `npm install` in `apps/webapp`**

Run: `Set-Location E:\webapp\pcocmu\apps\webapp; npm install; .\node_modules\.bin\vitest.cmd run src/__tests__/health-and-config.test.ts`
Expected: FAIL with missing module `@/app/api/health/route` / `org.config`.

- [ ] **Step 3: Implement `config/org.config.ts`, `apps/webapp/next.config.ts`, `globals.css` (`CMUFont` `@font-face` + Tailwind v4), `layout.tsx`, and `GET` in `apps/webapp/src/app/api/health/route.ts`**

- [ ] **Step 4: Run test to verify it passes**

Run: `Set-Location E:\webapp\pcocmu\apps\webapp; .\node_modules\.bin\vitest.cmd run src/__tests__/health-and-config.test.ts`
Expected: PASS (2 tests).

- [ ] **Step 5: Commit**

```powershell
git add .gitignore .env.example docker-compose.yml config/ apps/webapp/package.json apps/webapp/tsconfig.json apps/webapp/next.config.ts apps/webapp/vitest.config.ts apps/webapp/src/
git commit -m "chore: scaffold monorepo, docker postgres, nextjs webapp, and health api"
```

---

## Task 2: Public Static Landing Page (`apps/landing`) & GitHub Pages Workflow

**Files:**
- Create: `apps/landing/index.html`
- Create: `apps/landing/styles.css`
- Create: `apps/landing/app.js`
- Create: `apps/landing/config.js`
- Create: `.github/workflows/ci.yml`
- Create: `.github/workflows/deploy-pages.yml`
- Test: `apps/webapp/src/__tests__/landing-status.test.ts`

**Interfaces:**
- Consumes: `GET <WEBAPP_URL>/api/health`
- Produces (`apps/landing/app.js`): `resolvePortalMode(healthResult: { ok: boolean } | null): 'online' | 'offline'` and DOM state switcher showing Web App login CTA when `'online'` or direct Admin contact links (`LINE OA`, `Gmail`, `Phone`, `Facebook`) when `'offline'`.

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from 'vitest';
import fs from 'node:fs';
import path from 'node:path';

describe('Static Landing Page contract', () => {
  it('contains health check polling and offline admin contact fallback without student PII', () => {
    const html = fs.readFileSync(path.resolve(__dirname, '../../../landing/index.html'), 'utf8');
    const js = fs.readFileSync(path.resolve(__dirname, '../../../landing/app.js'), 'utf8');
    expect(html).toContain('https://pco.cmu.ac.th');
    expect(html).toContain('CMUFont');
    expect(js).toContain('/api/health');
    expect(js).toContain('offline');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/landing-status.test.ts`
Expected: FAIL with `ENOENT`.

- [ ] **Step 3: Implement `apps/landing/*` (matching approved landing design + `CMUFont` + live online/offline check) and `.github/workflows/{ci,deploy-pages}.yml` (publishing `apps/landing` and `docs/mockup/pco-cmu-mockup.html` to GitHub Pages)**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/landing-status.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/landing .github/workflows apps/webapp/src/__tests__/landing-status.test.ts
git commit -m "feat: add 24/7 static landing page with live webapp health fallback and github workflows"
```

---

## Task 3: Prisma 7 Schema, DB Singleton, Seed Data, CSV Utils & File Upload Security

**Files:**
- Create: `apps/webapp/prisma.config.ts`
- Create: `apps/webapp/prisma/schema.prisma`
- Create: `apps/webapp/prisma/seed.ts`
- Create: `apps/webapp/src/lib/prisma.ts`
- Create: `apps/webapp/src/lib/csv.ts`
- Create: `apps/webapp/src/lib/upload.ts`
- Create: `apps/webapp/src/app/api/files/[id]/route.ts`
- Test: `apps/webapp/src/__tests__/csv-and-upload.test.ts`

**Interfaces:**
- Produces (`apps/webapp/src/lib/prisma.ts`): `prisma` singleton (`PrismaClient` with `PrismaPg`)
- Produces (`apps/webapp/src/lib/csv.ts`): `toCsvDocument(headers: string[], rows: (string | number | null | undefined)[][]): string`, `sanitizeCsvCell(value: unknown): string`, `parseCsvLines(rawText: string): string[][]`
- Produces (`apps/webapp/src/lib/upload.ts`): `validateAndInspectUpload(input: { mimeType: string; bytes: Uint8Array; maxBytes?: number; allowPdf?: boolean }): { ext: string; safeMime: string }`

- [ ] **Step 1: Write the failing tests (including Review Focus #4: SVG-in-PNG XSS & >4 MB rejection + CWE-1236 + BOM)**

```ts
import { describe, it, expect } from 'vitest';
import { toCsvDocument, sanitizeCsvCell } from '@/lib/csv';
import { validateAndInspectUpload } from '@/lib/upload';

describe('CSV sanitization and upload magic-byte security', () => {
  it('prepends UTF-8 BOM and neutralizes formula injection prefixes', () => {
    expect(sanitizeCsvCell('=CMD("calc")')).toBe(`"'=CMD(""calc"")"`);
    expect(sanitizeCsvCell('+66812345678')).toBe(`"'+66812345678"`);
    expect(sanitizeCsvCell('@SUM(A1)')).toBe(`"'@SUM(A1)"`);
    const csv = toCsvDocument(['ชื่อ', 'สูตร'], [['สมชาย', '=1+1']]);
    expect(csv.startsWith('\uFEFF')).toBe(true);
    expect(csv).toContain(`"'=1+1"`);
  });

  it('rejects image/svg+xml and spoofing SVG payloads claiming image/png', () => {
    const svgBytes = new TextEncoder().encode('<svg xmlns="http://www.w3.org/2000/svg"><script>alert(1)</script></svg>');
    expect(() => validateAndInspectUpload({ mimeType: 'image/svg+xml', bytes: svgBytes })).toThrow();
    expect(() => validateAndInspectUpload({ mimeType: 'image/png', bytes: svgBytes })).toThrow();
  });

  it('rejects uploads larger than 4 MB and accepts valid PNG magic bytes', () => {
    const pngHeader = new Uint8Array([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a, 0, 0]);
    expect(validateAndInspectUpload({ mimeType: 'image/png', bytes: pngHeader })).toEqual({ ext: 'png', safeMime: 'image/png' });
    const oversized = new Uint8Array(4 * 1024 * 1024 + 1);
    oversized.set(pngHeader);
    expect(() => validateAndInspectUpload({ mimeType: 'image/png', bytes: oversized })).toThrow();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/csv-and-upload.test.ts`
Expected: FAIL with module not found.

- [ ] **Step 3: Implement `prisma/schema.prisma`, `prisma.config.ts`, `src/lib/prisma.ts`, `prisma/seed.ts`, `src/lib/csv.ts`, `src/lib/upload.ts`, and `GET /api/files/[id]`**

Run `.\node_modules\.bin\prisma.cmd generate` after writing `schema.prisma` (verify Prisma 7 client generates into `src/generated/prisma`).

- [ ] **Step 4: Run tests to verify they pass**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/csv-and-upload.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/prisma apps/webapp/prisma.config.ts apps/webapp/src/lib apps/webapp/src/app/api/files apps/webapp/src/__tests__/csv-and-upload.test.ts
git commit -m "feat: add Prisma 7 schema, seed data, UTF-8 CSV utilities, and magic-byte upload validator"
```

---

## Task 4: Authentication, Atomic First-Login Google OTP Onboarding & Mailer/ICS

**Files:**
- Create: `apps/webapp/src/lib/auth.ts`
- Create: `apps/webapp/src/lib/mailer.ts`
- Create: `apps/webapp/src/lib/ics.ts`
- Create: `apps/webapp/src/app/api/auth/login/route.ts`
- Create: `apps/webapp/src/app/api/auth/logout/route.ts`
- Create: `apps/webapp/src/app/api/auth/onboarding/send-otp/route.ts`
- Create: `apps/webapp/src/app/api/auth/onboarding/verify/route.ts`
- Create: `apps/webapp/src/app/api/auth/forgot-password/send-otp/route.ts`
- Create: `apps/webapp/src/app/api/auth/forgot-password/verify/route.ts`
- Create: `apps/webapp/src/app/login/page.tsx`
- Create: `apps/webapp/src/app/onboarding/page.tsx`
- Test: `apps/webapp/src/__tests__/auth-onboarding.test.ts`

**Interfaces:**
- Produces (`src/lib/auth.ts`): `hashPassword(password: string): string`, `verifyPassword(password: string, stored: string): boolean`, `signSessionToken(payload: { userId: string; role: 'STUDENT' | 'ADMIN'; scope: 'FULL' | 'ONBOARDING' }): string`, `isHttpsRequest(req: Request): boolean`, `requireSession(req: Request, opts?: { requiredRole?: 'ADMIN' | 'STUDENT'; allowOnboarding?: boolean }): Promise<SessionUser>`
- Produces (`src/lib/mailer.ts`): `sendGmailNotification(msg: { to: string | string[]; subject: string; text: string; html?: string; icsAttachment?: { filename: string; content: string }; posterDataUri?: string }): Promise<{ delivered: boolean; mode: 'smtp' | 'dev-log' }>`
- Produces (`src/lib/ics.ts`): `buildIcsInvite(event: { uid: string; title: string; description: string; location: string; start: Date; end: Date }): string`

- [ ] **Step 1: Write the failing tests (covering Review Focus #1 & #3: scrypt, dynamic Secure cookie flag, Atomic OTP rollback keeping temp password unchanged, ONBOARDING cookie 403 on `/api/app/*`, deactivated user `401`, and `.ics` output)**

```ts
import { describe, it, expect, vi } from 'vitest';
import { hashPassword, verifyPassword, isHttpsRequest, signSessionToken, verifySessionToken } from '@/lib/auth';
import { buildIcsInvite } from '@/lib/ics';

describe('Auth, dynamic Secure cookie, and ICS invite builder', () => {
  it('hashes and verifies passwords with scrypt timingSafeEqual', () => {
    const hash = hashPassword('660510421');
    expect(verifyPassword('660510421', hash)).toBe(true);
    expect(verifyPassword('wrongpass', hash)).toBe(false);
  });

  it('computes cookie Secure flag from actual protocol rather than NODE_ENV', () => {
    expect(isHttpsRequest(new Request('http://192.168.1.50:3000/api/auth/login'))).toBe(false);
    expect(isHttpsRequest(new Request('http://localhost:3000/api/auth/login', { headers: { 'x-forwarded-proto': 'https' } }))).toBe(true);
  });

  it('rejects tampered HMAC session tokens and preserves ONBOARDING scope', () => {
    const token = signSessionToken({ userId: 'u1', role: 'STUDENT', scope: 'ONBOARDING' });
    const parsed = verifySessionToken(token);
    expect(parsed?.scope).toBe('ONBOARDING');
    expect(verifySessionToken(token + 'x')).toBeNull();
  });

  it('builds valid VCALENDAR METHOD:REQUEST ICS string', () => {
    const ics = buildIcsInvite({
      uid: 'act-1@pco.cmu.ac.th',
      title: 'ค่ายอาสา PCO CMU',
      description: 'รายละเอียด',
      location: 'มช.',
      start: new Date('2026-12-19T01:30:00Z'),
      end: new Date('2026-12-19T08:30:00Z'),
    });
    expect(ics).toContain('BEGIN:VCALENDAR');
    expect(ics).toContain('METHOD:REQUEST');
    expect(ics).toContain('SUMMARY:ค่ายอาสา PCO CMU');
  });
});
```

Add route handler unit tests mocking `@/lib/prisma` in the same file asserting:
- Wrong OTP on `POST /api/auth/onboarding/verify` returns `401`, sets `Set-Cookie` with `Max-Age=0`, and never calls `prisma.user.update`.
- `requireSession` throws `403` when `scope === 'ONBOARDING'` and `allowOnboarding` is false, and throws `401` when DB `user.isActive === false`.

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/auth-onboarding.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `auth.ts`, `mailer.ts`, `ics.ts`, `/api/auth/*` routes, `/login/page.tsx`, and `/onboarding/page.tsx`**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/auth-onboarding.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/lib/auth.ts apps/webapp/src/lib/mailer.ts apps/webapp/src/lib/ics.ts apps/webapp/src/app/api/auth apps/webapp/src/app/login apps/webapp/src/app/onboarding apps/webapp/src/__tests__/auth-onboarding.test.ts
git commit -m "feat: add scrypt/HMAC auth, atomic Google OTP onboarding with rollback, and Gmail/ICS mailer"
```

---

## Task 5: Student Profile, Grades-Only View (Zero Tuition Leakage), Special Skills & Official Change Requests

**Files:**
- Create: `apps/webapp/src/lib/gpa.ts`
- Create: `apps/webapp/src/app/api/app/profile/route.ts`
- Create: `apps/webapp/src/app/api/app/change-requests/route.ts`
- Create: `apps/webapp/src/app/api/admin/change-requests/[id]/route.ts`
- Create: `apps/webapp/src/components/GradeSvgChart.tsx`
- Create: `apps/webapp/src/app/app/profile/page.tsx`
- Test: `apps/webapp/src/__tests__/profile-and-change-requests.test.ts`

**Interfaces:**
- Consumes: `requireSession` from `src/lib/auth.ts`, `sendGmailNotification` from `src/lib/mailer.ts`
- Produces (`src/lib/gpa.ts`): `computeGpaxAndDeltas(grades: { term: string; credits: number; gpa: number }[]): { gpax: string; totalCredits: number; rows: Array<{ term: string; credits: number; gpa: number; deltaPrev: number }> }`
- Produces (`GET /api/app/profile`): Returns student profile, `yearLevel`, alumni fields (if `ALUMNI`), special skills, `needsSkillReview`, `grades` summary, and `changeRequests` — **strictly omitting `passwordHash`, `prevTuition`, and `currTuition`**.
- Produces (`PATCH /api/admin/change-requests/[id]`): Accepts `{ action: 'APPROVE' | 'REJECT', fullName?, programCode?, yearLevel?, scholarshipType? }` so Admin can directly edit official fields inline and approve atomically, then sends Gmail notification.

- [ ] **Step 1: Write the failing test (including Review Focus #3: zero tuition/passwordHash keys in student profile API)**

```ts
import { describe, it, expect, vi } from 'vitest';
import { computeGpaxAndDeltas } from '@/lib/gpa';

describe('Student GPA calculation and zero tuition leakage', () => {
  it('computes weighted GPAX and term-over-term GPA deltas', () => {
    const res = computeGpaxAndDeltas([
      { term: '2568/1', credits: 18, gpa: 3.50 },
      { term: '2568/2', credits: 18, gpa: 3.75 },
    ]);
    expect(res.gpax).toBe('3.63');
    expect(res.totalCredits).toBe(36);
    expect(res.rows[1].deltaPrev).toBeCloseTo(0.25, 2);
  });

  it('never includes prevTuition, currTuition, or passwordHash in GET /api/app/profile JSON', async () => {
    // Mock requireSession & prisma.user.findUnique returning full user + program with tuition fields
    // Call GET /api/app/profile and assert response JSON has no prevTuition/currTuition/passwordHash keys
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/profile-and-change-requests.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `gpa.ts`, `/api/app/profile`, `/api/app/change-requests`, `/api/admin/change-requests/[id]`, `GradeSvgChart.tsx`, and `/app/profile/page.tsx`**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/profile-and-change-requests.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/lib/gpa.ts apps/webapp/src/app/api/app/profile apps/webapp/src/app/api/app/change-requests apps/webapp/src/app/api/admin/change-requests apps/webapp/src/components/GradeSvgChart.tsx apps/webapp/src/app/app/profile apps/webapp/src/__tests__/profile-and-change-requests.test.ts
git commit -m "feat: add student/alumni profile, grades-only SVG chart, and admin inline-edit change requests"
```

---

## Task 6: Activities Lifecycle — Timeline, Builder, Target Audience, Dynamic Registration & Open List Export

**Files:**
- Create: `apps/webapp/src/lib/activity-targeting.ts`
- Create: `apps/webapp/src/app/api/admin/activities/route.ts`
- Create: `apps/webapp/src/app/api/admin/activities/[id]/route.ts`
- Create: `apps/webapp/src/app/api/admin/activities/[id]/blast/route.ts`
- Create: `apps/webapp/src/app/api/admin/activities/[id]/export/route.ts`
- Create: `apps/webapp/src/app/api/app/activities/route.ts`
- Create: `apps/webapp/src/app/api/app/activities/[id]/register/route.ts`
- Create: `apps/webapp/src/app/api/calendar/organization.ics/route.ts`
- Create: `apps/webapp/src/app/app/activities/page.tsx`
- Create: `apps/webapp/src/components/admin/ActivitiesWorkspace.tsx`
- Test: `apps/webapp/src/__tests__/activities-registration.test.ts`

**Interfaces:**
- Produces (`src/lib/activity-targeting.ts`): `isStudentEligible(student: { studentId: string; yearLevel: string; faculty: string; scholarshipType: string }, activity: { targetMode: string; targetFilterJson: unknown }): boolean`
- Produces (`POST /api/app/activities/[id]/register`): Validates `answersJson` against `ActivityCustomField[]`, checks `isStudentEligible`, executes Prisma `$transaction` checking `registeredCount < activity.seats` and unique `(activityId, userId)` (returning `409` on full/duplicate), sends Gmail + `.ics`.
- Produces (`GET /api/admin/activities/[id]/export`): Streams UTF-8 BOM CSV with profile columns + dynamic custom field answer columns (`answersJson[field.label]`).

- [ ] **Step 1: Write the failing test (covering Review Focus #2: transactional seat limit + duplicate guard, targeting filter, and dynamic CSV export columns)**

```ts
import { describe, it, expect } from 'vitest';
import { isStudentEligible } from '@/lib/activity-targeting';

describe('Activity targeting and transactional registration', () => {
  it('filters eligibility accurately for ALL, FILTER, and SPECIFIC modes', () => {
    const stu = { studentId: '660510421', yearLevel: 'Y3', faculty: 'คณะวิศวกรรมศาสตร์', scholarshipType: 'ก' };
    expect(isStudentEligible(stu, { targetMode: 'ALL', targetFilterJson: {} })).toBe(true);
    expect(isStudentEligible(stu, { targetMode: 'FILTER', targetFilterJson: { years: ['Y1'] } })).toBe(false);
    expect(isStudentEligible(stu, { targetMode: 'SPECIFIC', targetFilterJson: { studentIds: ['660510421'] } })).toBe(true);
  });

  it('returns 409 when seats are already full during registration transaction', async () => {
    // Mock prisma.$transaction + count === activity.seats -> assert HTTP 409 and no registration created
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/activities-registration.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `activity-targeting.ts`, `/api/admin/activities/*`, `/api/app/activities/*`, `/api/calendar/organization.ics`, `/app/activities/page.tsx`, and `ActivitiesWorkspace.tsx` (Timeline Weekly/Monthly with 5 status colors + Builder with tags/poster/custom fields/Copy+Gmail + Open sorted registrations & CSV export)**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/activities-registration.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/lib/activity-targeting.ts apps/webapp/src/app/api/admin/activities apps/webapp/src/app/api/app/activities apps/webapp/src/app/api/calendar apps/webapp/src/app/app/activities apps/webapp/src/components/admin/ActivitiesWorkspace.tsx apps/webapp/src/__tests__/activities-registration.test.ts
git commit -m "feat: add activities timeline, builder, targeting, dynamic registration modal, and CSV export"
```

---

## Task 7: Post-Event Attendance Review, Walk-ins, Gmail Score Alerts & Auto-Transition to Ended

**Files:**
- Create: `apps/webapp/src/lib/attendance-service.ts`
- Create: `apps/webapp/src/app/api/admin/activities/[id]/attendance/route.ts`
- Create: `apps/webapp/src/app/api/admin/activities/[id]/walk-in/route.ts`
- Modify: `apps/webapp/src/components/admin/ActivitiesWorkspace.tsx`
- Test: `apps/webapp/src/__tests__/attendance-auto-end.test.ts`

**Interfaces:**
- Consumes: `sendGmailNotification` from `src/lib/mailer.ts`
- Produces (`src/lib/attendance-service.ts`): `applyAttendanceVerification(tx, params: { activityId: string; updates: Array<{ registrationId: string; attendance: 'ATTENDED' | 'ABSENT'; hoursGranted?: number }> }): Promise<{ updatedRegistrations: Array<{ userId: string; googleEmail: string | null; hoursGranted: number; attendance: string; cumulativeHours: number }>; transitionedToEnded: boolean; broadcastScholarshipEnded: boolean }>`

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from 'vitest';
import { applyAttendanceVerification } from '@/lib/attendance-service';

describe('Post-event attendance verification & auto-transition to ENDED', () => {
  it('transitions activity from REVIEW to ENDED when last PENDING registration is verified and flags scholarship broadcast', async () => {
    // Mock prisma tx with 2 registrations (1 ATTENDED, 1 PENDING) for isScholarshipHour=true activity
    // Verify the last PENDING row as ATTENDED with 4 hours
    // Assert transitionedToEnded === true, broadcastScholarshipEnded === true, and cumulativeHours computed accurately
  });

  it('keeps activity in REVIEW when at least one registration remains PENDING', async () => {
    // Mock prisma tx with 2 PENDING registrations, verify 1 -> assert transitionedToEnded === false
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/attendance-auto-end.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `attendance-service.ts`, `/attendance` & `/walk-in` routes, and update `ActivitiesWorkspace.tsx` (`รอตรวจรายชื่อ` with single-toggle button after verify, bulk checkboxes, Walk-in modal + `กิจกรรมที่สิ้นสุด` CMU Purple view)**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/attendance-auto-end.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/lib/attendance-service.ts apps/webapp/src/app/api/admin/activities apps/webapp/src/components/admin/ActivitiesWorkspace.tsx apps/webapp/src/__tests__/attendance-auto-end.test.ts
git commit -m "feat: add post-event attendance review, walk-ins, Gmail score updates, and auto-end transition"
```

---

## Task 8: Admin Consultation Queue + Students/Alumni Directory (Year Filters, Bulk Actions, Import & Export CSV)

**Files:**
- Create: `apps/webapp/src/app/api/app/consult/route.ts`
- Create: `apps/webapp/src/app/api/app/consult/[id]/messages/route.ts`
- Create: `apps/webapp/src/app/api/admin/consult/route.ts`
- Create: `apps/webapp/src/app/api/admin/consult/[id]/route.ts`
- Create: `apps/webapp/src/app/api/admin/students/route.ts`
- Create: `apps/webapp/src/app/api/admin/students/bulk/route.ts`
- Create: `apps/webapp/src/app/api/admin/students/import/route.ts`
- Create: `apps/webapp/src/app/api/admin/students/export/route.ts`
- Create: `apps/webapp/src/app/app/consult/page.tsx`
- Create: `apps/webapp/src/components/admin/DirectoryManager.tsx`
- Create: `apps/webapp/src/components/admin/ConsultQueue.tsx`
- Test: `apps/webapp/src/__tests__/directory-and-consult.test.ts`

**Interfaces:**
- Produces (`POST /api/admin/students/bulk`): `{ ids: string[], operation: 'PROMOTE_YEAR' | 'MARK_ALUMNI' | 'RESET_ACCOUNT' | 'TOGGLE_ACTIVE' | 'DELETE' }` (protects currently signed-in admin from self-delete).
- Produces (`POST /api/admin/students/import`): Accepts CSV rows or single student JSON, skips duplicate `studentId`s, sets temp password = `studentId` (`mustChangePassword: true`), returns `{ added, skipped }`.
- Produces (`GET /api/admin/students/export`): Exports selected IDs or filtered rows as UTF-8 BOM CSV without `passwordHash`.

- [ ] **Step 1: Write the failing test**

```ts
import { describe, it, expect } from 'vitest';

describe('Admin Directory bulk promotion, CSV import/export, and Consult triage scoring', () => {
  it('calculates urgencyLevel HIGH when score >= 7, MEDIUM for 4-6, NORMAL for <= 3', async () => {
    // Test triage scoring helper / POST /api/app/consult handler
  });

  it('promotes Y1->Y2->Y3->Y4->Y4_PLUS and never exposes passwordHash in student export CSV', async () => {
    // Test bulk promotion logic and GET /api/admin/students/export output headers/rows
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/directory-and-consult.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement consult APIs, directory bulk/import/export APIs, `/app/consult/page.tsx`, `DirectoryManager.tsx`, and `ConsultQueue.tsx`**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/directory-and-consult.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/app/api/app/consult apps/webapp/src/app/api/admin/consult apps/webapp/src/app/api/admin/students apps/webapp/src/app/app/consult apps/webapp/src/components/admin/DirectoryManager.tsx apps/webapp/src/components/admin/ConsultQueue.tsx apps/webapp/src/__tests__/directory-and-consult.test.ts
git commit -m "feat: add consult triage/threads and admin student directory with year filters, bulk ops, and CSV import/export"
```

---

## Task 9: Admin Tuition & Grade Center (2 Sub-Pages, Manual Program Add, Staged PDF/CSV Diff)

**Files:**
- Create: `apps/webapp/src/lib/tuition-diff.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/students/route.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/students/export/route.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/programs/route.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/programs/[id]/route.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/imports/stage/route.ts`
- Create: `apps/webapp/src/app/api/admin/tuition/imports/[id]/commit/route.ts`
- Create: `apps/webapp/src/app/api/admin/grades/import/route.ts`
- Create: `apps/webapp/src/components/admin/TuitionManager.tsx`
- Create: `apps/webapp/src/app/admin/page.tsx`
- Test: `apps/webapp/src/__tests__/tuition-reconciliation.test.ts`

**Interfaces:**
- Produces (`src/lib/tuition-diff.ts`): `computeTuitionDiff(existing: UniversityProgram[], incoming: Array<{ programCode: string; faculty: string; major: string; newTuition: number }>): { matched: DiffMatch[]; newPrograms: DiffNew[]; missingPrograms: DiffMissing[] }` and `extractTuitionRowsFromPdfText(pdfText: string): Array<{ programCode: string; faculty: string; major: string; newTuition: number }>`
- Produces (`/admin/page.tsx`): Renders all 6 Admin tabs with `กิจกรรม & ชั่วโมง` as the default first tab (`activeTab = 'activities'`).

- [ ] **Step 1: Write the failing test (covering Review Focus #5: staged diff matching, new/missing detection, and zero live mutation before commit)**

```ts
import { describe, it, expect } from 'vitest';
import { computeTuitionDiff } from '@/lib/tuition-diff';

describe('University Tuition Reconciliation Diff', () => {
  it('separates matched, new, and missing programs without mutating existing rows', () => {
    const existing = [
      { id: '1', programCode: 'ENG-CPE-01', faculty: 'คณะวิศวกรรมศาสตร์', major: 'วิศวกรรมคอมพิวเตอร์', prevTuition: 22500, currTuition: 25000 },
      { id: '2', programCode: 'MED-PH-01', faculty: 'คณะแพทยศาสตร์', major: 'แพทยศาสตรบัณฑิต', prevTuition: 32000, currTuition: 32000 },
    ];
    const incoming = [
      { programCode: 'ENG-CPE-01', faculty: 'คณะวิศวกรรมศาสตร์', major: 'วิศวกรรมคอมพิวเตอร์', newTuition: 27000 },
      { programCode: 'ENG-AI-01', faculty: 'คณะวิศวกรรมศาสตร์', major: 'วิศวกรรมปัญญาประดิษฐ์', newTuition: 28000 },
    ];
    const diff = computeTuitionDiff(existing, incoming);
    expect(diff.matched).toHaveLength(1);
    expect(diff.matched[0].delta).toBe(2000);
    expect(diff.newPrograms).toHaveLength(1);
    expect(diff.missingPrograms).toHaveLength(1);
    expect(existing[0].currTuition).toBe(25000);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/tuition-reconciliation.test.ts`
Expected: FAIL.

- [ ] **Step 3: Implement `tuition-diff.ts`, `/api/admin/tuition/*`, `/api/admin/grades/import`, `TuitionManager.tsx` (Sub-page 1 with green/red deltas, totals, CSV export; Sub-page 2 with manual typed add + inline edit + PDF/CSV staged diff), and `/admin/page.tsx` (`กิจกรรม & ชั่วโมง` first)**

- [ ] **Step 4: Run test to verify it passes**

Run: `.\node_modules\.bin\vitest.cmd run src/__tests__/tuition-reconciliation.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```powershell
git add apps/webapp/src/lib/tuition-diff.ts apps/webapp/src/app/api/admin/tuition apps/webapp/src/app/api/admin/grades apps/webapp/src/components/admin/TuitionManager.tsx apps/webapp/src/app/admin apps/webapp/src/__tests__/tuition-reconciliation.test.ts
git commit -m "feat: add admin tuition delta tracking, manual program entry, and staged PDF/CSV diff"
```

---

## Task 10: Windows 1-Click Scripts, Beginner Thai Guide (`README.md`), Full Verification & Fresh Code Review

**Files:**
- Create: `scripts/start-webapp.bat`
- Create: `scripts/stop-webapp.bat`
- Create: `scripts/backup-db.bat`
- Modify: `README.md`
- Create: `apps/webapp/src/app/api/admin/settings/new-term/route.ts`

**Interfaces:**
- Produces: Windows `.bat` scripts starting Docker Compose (`postgres`), pushing schema (`prisma db push` / `migrate deploy`), seeding initial admin if empty, and launching Next.js on `http://localhost:3000`.

- [ ] **Step 1: Write `scripts/start-webapp.bat`, `scripts/stop-webapp.bat`, `scripts/backup-db.bat`, `/api/admin/settings/new-term`, and beginner-friendly Thai `README.md` (covering Docker Desktop, `.env`, Gmail App Password, GitHub Pages boss preview, and migrating to `https://pco.cmu.ac.th`)**

- [ ] **Step 2: Run full typecheck & complete Vitest suite**

Run:
```powershell
Set-Location E:\webapp\pcocmu\apps\webapp
.\node_modules\.bin\tsc.cmd --noEmit
.\node_modules\.bin\vitest.cmd run
```
Expected: `tsc` exits `0` with zero errors; all Vitest suites PASS.

- [ ] **Step 3: Run production build check (ensure no dev server is running)**

Run: `Set-Location E:\webapp\pcocmu\apps\webapp; npm run build`
Expected: `next build` succeeds cleanly.

- [ ] **Step 4: Commit & dispatch fresh `pro` subagent code review against Spec and Review Focus**

```powershell
git add scripts README.md apps/webapp/src/app/api/admin/settings
git commit -m "docs: add Windows 1-click scripts and Thai operations guide"
```
