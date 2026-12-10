# PCO CMU — System Design Specification (`https://pco.cmu.ac.th`)

- **Date:** 2026-12-11
- **Workspace:** `E:\webapp\pcocmu`
- **Repository:** `https://github.com/Chayapoen/pco.cmu`
- **Target Domain:** `https://pco.cmu.ac.th`
- **Approved Mockup Reference:** `docs/mockup/pco-cmu-mockup.html`

---

## 1. Overview & Goals

ระบบเว็บไซต์และเว็บแอปพลิเคชันสำหรับองค์กรดูแลนักศึกษาทุน มหาวิทยาลัยเชียงใหม่ (**PCO CMU**) แบ่งออกเป็น 2 ส่วนทำงานร่วมกันใน Hybrid Monorepo เดียว:

1. **หน้าแรกองค์กร (Public Static Landing Page — `apps/landing`)**:
   - ออนไลน์ 24 ชั่วโมงฟรีบน **GitHub Pages** (`https://chayapoen.github.io/pco.cmu/`) และ/หรือ **Vercel** เพื่อให้บุคคลภายนอก นักศึกษา และผู้บริหาร/เจ้านายดูอัปเดตได้ตลอดเวลา โดย **ไม่มีข้อมูลส่วนบุคคลของนักศึกษาอยู่บน Cloud**
   - แสดงข้อมูลองค์กร, ข่าวสาร/ประกาศ (แก้ไขจากไฟล์ตั้งค่า + เชื่อม Facebook/Instagram), ช่องทางติดต่อสำนักงานและแอดมินโดยตรง
   - ตรวจสอบสถานะเครื่องแม่ข่าย Web App อัตโนมัติ (`GET <WEBAPP_URL>/api/health` แบบ CORS):
     - **เมื่อเปิดคอม (Online)**: ปุ่มเข้าสู่ระบบ Web App เปิดให้กดเข้าใช้งานได้ปกติ
     - **เมื่อปิดคอม (Offline)**: หน้าแรกยังเปิดอ่านได้ครบถ้วน แต่ส่วนเข้า Web App จะสลับเป็นสถานะ *"ระบบ Web App ปิดทำการชั่วคราว"* พร้อมแสดงช่องทางติดต่อ Admin โดยตรง (LINE OA, Gmail, โทรศัพท์, Facebook)
2. **ตัว Web App & Admin (`apps/webapp`)**:
   - รันแบบ Self-Hosted บนคอมพิวเตอร์ของผู้ดูแลในเฟสแรกด้วย **Next.js 15 (App Router) + Prisma ORM 7 + PostgreSQL 16 (Docker Compose)** และออกแบบโครงสร้างพร้อมย้ายขึ้นเซิร์ฟเวอร์มหาวิทยาลัยหรือต่อ Cloudflare Named Tunnel (`https://pco.cmu.ac.th`) ในอนาคตโดยไม่ต้องรื้อโค้ด

---

## 2. Brand, Visual Identity & Typography

- **ภาษาหลัก:** ภาษาไทย
- **โทนสี (Formal Modern Trustworthy):**
  - Primary Navy: `#0F2544`, Secondary Navy: `#1B3B6F`
  - Clean Surface: `#FFFFFF` / `#F8FAFC`
  - Accent Gold: `#C89B3C`
  - Accent Blue: `#2563EB`
  - CMU Purple (กิจกรรมที่สิ้นสุด): `#6B2D8B` (พื้นอ่อน `#F3E8FF`, ข้อความเข้ม `#4C1D66`)
  - Status Colors:
    - เพิ่มขึ้น (ค่าเทอมฝั่ง Admin): สีเขียว (`#047857` / `#ECFDF5`)
    - ลดลง (ค่าเทอมฝั่ง Admin): สีแดง (`#BE123C` / `#FFF1F2`)
- **ฟอนต์หลัก:** `CMUFont` (โหลดผ่าน `@font-face` / `next/font/local` จาก `apps/webapp/public/fonts/` และ `apps/landing/fonts/` พร้อม fallback `"CMU Sans", "Sarabun", "Noto Sans Thai", "Segoe UI", system-ui, sans-serif`)
- **การตั้งค่าองค์กรแบบรวมศูนย์:** `config/org.config.ts` เก็บชื่อองค์กร โลโก้ ช่องทางติดต่อ ลิงก์ Facebook/IG/LINE และ URL ปลายทางของ Web App

---

## 3. Hybrid Monorepo Architecture & Infrastructure

```text
E:\webapp\pcocmu\
├── apps/
│   ├── landing/                # Static HTML/Next.js export (GitHub Pages / Vercel 24/7)
│   └── webapp/                 # Next.js 15 App Router + Prisma 7 + API Routes
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── seed.ts
│       ├── prisma.config.ts
│       ├── storage/uploads/    # Local Docker-mounted private upload directory
│       └── src/
├── config/
│   └── org.config.ts           # Org branding, news items, contact links, webapp health URL
├── scripts/
│   ├── start-webapp.bat        # 1-click Docker Postgres + migrate + start Next.js
│   ├── stop-webapp.bat         # Stop services cleanly
│   └── backup-db.bat           # pg_dump SQL backup into ./backups/
├── docker-compose.yml          # PostgreSQL 16 + optional webapp container
├── .github/workflows/
│   ├── ci.yml                  # Typecheck + Vitest + Next.js build on push
│   └── deploy-pages.yml        # Deploy apps/landing (+ docs/mockup preview) to GitHub Pages
├── .env.example
└── README.md                   # Thai step-by-step guide for beginners
```

### 3.1 Private File Storage Security
- อัปโหลดไฟล์ (รูปโปรไฟล์ชั่วคราว, โปสเตอร์กิจกรรม, ไฟล์แนบสมัครกิจกรรม) จะเก็บไว้ใน `apps/webapp/storage/uploads/` (ผูก volume ใน Docker)
- **ห้ามวางใน `public/`** เพื่อให้เข้าถึงได้เฉพาะผ่าน `GET /api/files/[id]` ที่ตรวจสอบ Session Cookie (`FULL`) และสิทธิ์เข้าถึงก่อนส่งไฟล์เสมอ
- **Validation กฎเหล็ก (`pol-webapp-playbook`):**
  - อนุญาตเฉพาะ Raster MIME (`image/jpeg`, `image/png`, `image/webp`, `image/gif`, `image/heic`) สำหรับรูปภาพ และ `application/pdf` เฉพาะเอกสารแนบกิจกรรม — **ห้ามรับ `image/svg+xml` เด็ดขาด** (ป้องกัน Stored XSS)
  - ตรวจ Magic Bytes ของไฟล์ฝั่งเซิร์ฟเวอร์ทุกครั้ง และตั้งนามสกุลไฟล์ที่เซฟลงดิสก์จาก MIME จริง ไม่ใช้จากชื่อไฟล์ฝั่งผู้ใช้
  - จำกัดขนาดไฟล์ไม่เกิน **4 MB** (และ **1 MB** สำหรับไอคอน 1:1)

---

## 4. Authentication, Security & Atomic First-Login Google Email OTP

### 4.1 Accounts & Password Hashing
- ระบบบัญชี **Whitelist**: แอดมินสร้างหรือนำเข้ารายชื่อเข้าสู่ระบบล่วงหน้า
- การค้นหาบัญชีตอนล็อกอิน: รองรับทั้ง `studentId` และ `googleEmail` (verified) แบบ Case-insensitive (`mode: 'insensitive'` หลัง sanitize)
- Password Hash: ใช้ Node.js `crypto.scryptSync(password, salt, 64)` + random 16-byte salt เก็บเป็น `salt:hex` และตรวจสอบด้วย `crypto.timingSafeEqual`
- Session Cookie:
  - `HttpOnly`, `SameSite=Lax`, เซ็นด้วย HMAC-SHA256 (`SESSION_SECRET`)
  - Payload ประกอบด้วย `userId`, `role`, `scope: 'FULL' | 'ONBOARDING'`, `exp`
  - **Dynamic `Secure` Flag:** ตรวจจาก `request.headers.get('x-forwarded-proto') === 'https'` หรือ `request.url.startsWith('https://')` (ไม่ผูกกับ `NODE_ENV === 'production'` เพื่อให้ทดสอบบน HTTP/LAN ได้)
  - `requireSession(req, { requiredScope, requiredRole })`: **Query เช็ก `user.isActive === true` จากฐานข้อมูลทุกคำขอ** หากแอดมินสั่งปิดบัญชี Cookie เดิมจะถูกปฏิเสธด้วย `401` ทันที
  - การเปลี่ยนหน้าหลัง Login/Logout ฝั่ง Client ใช้ `window.location.assign(...)` เพื่อล้าง Next.js App Router client cache

### 4.2 Atomic First-Login Google Email OTP Onboarding
1. บัญชีใหม่ที่แอดมินสร้าง/รีเซ็ต จะมี `mustChangePassword = true`, `googleEmailVerified = false`, และ `passwordHash` ตั้งค่าเริ่มต้นเท่ากับ `studentId`
2. เมื่อเข้าสู่ระบบครั้งแรกด้วย `studentId` + รหัสผ่านเริ่มต้น:
   - ระบบออก Cookie เฉพาะ **`scope: 'ONBOARDING'`** และส่งผู้ใช้ไปหน้า `/onboarding`
   - ทุก API ใน `/api/app/*` และ `/api/admin/*` ปฏิเสธ `scope: 'ONBOARDING'` ด้วย HTTP `403`
3. ผู้ใช้กรอกอีเมล Google (`@gmail.com` หรือ `@cmu.ac.th`) → `POST /api/auth/onboarding/send-otp`:
   - ตรวจสอบรูปแบบอีเมลและตรวจว่าไม่ซ้ำกับ `googleEmail` ของผู้ใช้อื่นที่ยืนยันแล้ว
   - สร้างรหัส OTP 6 หลัก แฮชเก็บในตาราง `EmailOtp` (`purpose = ONBOARDING`, อายุ 10 นาที, `attempts = 0`) และส่งเข้า Gmail ผ่าน SMTP
4. ผู้ใช้กรอก `otp` + `newPassword` + `confirmPassword` → `POST /api/auth/onboarding/verify`:
   - ทำงานใน **Prisma `$transaction`**: ตรวจ OTP hash, ตรวจวันหมดอายุ และตรวจ `attempts < 3`
   - **เมื่อสำเร็จ:** อัปเดต `googleEmail`, `googleEmailVerified = true`, `passwordHash = hash(newPassword)`, `mustChangePassword = false`, บันทึก `EmailOtp.usedAt`, และอัปเกรด Cookie เป็น `scope: 'FULL'`
   - **Strict Rollback Rule:** หากกรอก OTP ผิด, หมดอายุ, เกินจำนวนครั้ง, หรือเกิดข้อผิดพลาดในการเชื่อม Google/ส่งเมล → **ล้าง Session Cookie ทันที (`Max-Age=0`), ไม่เปลี่ยน `passwordHash` เดิม และตอบกลับ `401` ให้ผู้ใช้กลับไปล็อกอินใหม่ตั้งแต่ต้น**

### 4.3 Forgot Password & Admin Account Reset
- **ลืมรหัสผ่าน:** ผู้ใช้กรอก `studentId` หรือ `googleEmail` ที่ผูกแล้ว → ส่ง `EmailOtp` (`purpose = PASSWORD_RESET`) ไปยัง `googleEmail` ที่ยืนยันแล้วเท่านั้น → ยืนยัน OTP + ตั้งรหัสผ่านใหม่
- **รีเซ็ตบัญชีโดยแอดมิน:** รีเซ็ต `passwordHash = hash(studentId)`, `mustChangePassword = true`, `googleEmailVerified = false`, `googleEmail = null`

---

## 5. Database Schema (Prisma 7 + PostgreSQL 16)

1. **`UniversityProgram`**:
   - `id` (cuid PK), `programCode` (`@unique`), `faculty`, `major`, `prevTuition` (Int), `currTuition` (Int), `note` (String?), `updatedAt`
2. **`User`**:
   - `id` (cuid PK), `studentId` (`@unique`), `passwordHash`, `mustChangePassword` (Boolean, default true)
   - `role` (`STUDENT | ADMIN`), `memberStatus` (`STUDENT | ALUMNI`), `yearLevel` (`Y1 | Y2 | Y3 | Y4 | Y4_PLUS | ALUMNI`)
   - `fullName`, `nickname`, `dob` (`DateTime?`), `programId` (FK → `UniversityProgram`), `scholarshipType`
   - `googleEmail` (`@unique?`), `googleEmailVerified` (Boolean, default false), `avatarFileId` (`String?`)
   - `isActive` (Boolean, default true)
   - Alumni fields: `graduationYear` (`String?`), `alumniStatus` (`String?`), `jobTitle` (`String?`), `company` (`String?`)
   - Special skills (single latest set): `skillsJson` (Json `string[]`), `skillsNote` (String), `skillsUpdatedAt` (`DateTime?`), `lastReviewedTerm` (`String?`)
   - `createdAt`, `updatedAt`
   - Indexes: `(memberStatus, yearLevel)`, `(programId)`, `(isActive)`
3. **`StudentGrade`**:
   - `id`, `userId` (FK → `User` onDelete Cascade), `term` (String, e.g. `"2568/2"`), `credits` (Int), `gpa` (Decimal 3,2)
   - `@@unique([userId, term])`
4. **`OfficialChangeRequest`**:
   - `id`, `userId` (FK), `fieldLabel`, `oldValue`, `requestedValue`, `reason`, `status` (`PENDING | APPROVED | REJECTED`), `reviewedById` (`String?`), `reviewedAt` (`DateTime?`), `createdAt`
5. **`Activity`**:
   - `id`, `title`, `status` (`DRAFT_INCOMPLETE | DRAFT_READY | OPEN | REVIEW | ENDED`)
   - `tagsJson` (Json `string[]`), `isScholarshipHour` (Boolean, default true)
   - `seats` (Int), `hours` (Int), `regStart` (`DateTime?`), `regEnd` (`DateTime?`), `eventStart` (`DateTime`), `eventEnd` (`DateTime`), `location`
   - `posterFileId` (`String?`), `posterTheme` (String, default `"navy"`), `description`
   - `targetMode` (`ALL | FILTER | SPECIFIC`), `targetFilterJson` (Json `{ years, faculties, scholarshipTypes, studentIds }`)
   - `createdAt`, `updatedAt`
6. **`ActivityCustomField`**:
   - `id`, `activityId` (FK → `Activity` onDelete Cascade), `sortOrder` (Int), `label`, `fieldType` (`SELECT | TEXT | FILE_LINK`), `optionsJson` (Json `string[]`), `required` (Boolean, default true)
7. **`ActivityRegistration`**:
   - `id`, `activityId` (FK → `Activity` onDelete Cascade), `userId` (FK → `User` onDelete Cascade)
   - `registeredAt` (`DateTime @default(now())`), `answersJson` (Json `Record<string, string>`)
   - `hoursGranted` (Int), `attendance` (`PENDING | ATTENDED | ABSENT`), `isWalkIn` (Boolean, default false), `verifiedAt` (`DateTime?`)
   - `@@unique([activityId, userId])`, `@@index([activityId, registeredAt])`
8. **`ConsultCase`**:
   - `id`, `userId` (FK), `q1Urgency` (Int 1–3), `q2Impact` (Int 1–3), `category`, `contactPref`, `immediateHelp` (Boolean)
   - `urgencyScore` (Int), `urgencyLevel` (`HIGH | MEDIUM | NORMAL`), `status` (`WAITING | IN_PROGRESS | CLOSED`), `unreadForAdmin` (Boolean, default true)
   - `createdAt`, `updatedAt`
   - Index: `(status, urgencyScore desc)`
9. **`ConsultMessage`**:
   - `id`, `caseId` (FK → `ConsultCase` onDelete Cascade), `senderUserId` (FK), `senderRole` (`STUDENT | ADMIN`), `body`, `createdAt`
10. **`EmailOtp`**:
    - `id`, `userId` (FK → `User` onDelete Cascade), `targetEmail`, `purpose` (`ONBOARDING | PASSWORD_RESET`), `codeHash`, `attempts` (Int, default 0), `expiresAt`, `usedAt` (`DateTime?`), `createdAt`
11. **`StoredFile`**:
    - `id`, `ownerUserId` (`String?`), `category` (`AVATAR | POSTER | ACTIVITY_ATTACHMENT`), `mimeType`, `sizeBytes` (Int), `diskPath`, `originalName`, `createdAt`
12. **`TuitionImportBatch`**:
    - `id`, `sourceName`, `diffJson` (Json), `status` (`STAGED | COMMITTED | DISCARDED`), `createdById`, `createdAt`, `committedAt` (`DateTime?`)
13. **`SystemSetting`**:
    - `key` (`@id`), `value` (String) — e.g. `currentTerm = "2569/1"`, `activityTagsCatalog = [...]`

---

## 6. Feature Specifications

### 6.1 Student Side (`/app/*`)
1. **โปรไฟล์ นศ./ศิษย์เก่า (`/app/profile`)**:
   - ข้อมูลทางการ (Read-only): รหัส นศ., ชื่อ-นามสกุล, **ชั้นปี (`ปี 1`–`ปี 4+` / `ศิษย์เก่า`)**, คณะ/รหัสหลักสูตร/สาขา, ประเภททุน, อีเมล Google ที่ยืนยันแล้ว, ชั่วโมงกิจกรรมสะสม
   - ส่งคำขอแก้ไขข้อมูลทางการ (`OfficialChangeRequest`) ให้แอดมินตรวจสอบและแก้ไขให้
   - แก้ไขเองได้ทันที: ชื่อเล่น, วันเกิด (คำนวณอายุอัตโนมัติ), รูปโปรไฟล์ชั่วคราว (เผื่อเชื่อมระบบภาพถ่าย มช. ในอนาคต)
   - หมวดศิษย์เก่า (แสดงอัตโนมัติเมื่อ `memberStatus === ALUMNI`): ปีที่จบการศึกษา, สถานะปัจจุบัน, อาชีพ/ตำแหน่ง, หน่วยงาน/บริษัท
   - **ผลการเรียน (เฉพาะเกรดเท่านั้น — ห้ามส่ง/แสดงข้อมูลค่าเทอมฝั่ง นศ. เด็ดขาด!)**: แสดง `GPAX สะสม`, `GPA เทอมล่าสุด`, หน่วยกิตรวม, แนวโน้มเทียบเทอมก่อน, **กราฟ GPA (Inline SVG)** และตารางเกรดรายเทอม
   - **ความสามารถพิเศษ:** เก็บชุดล่าสุดชุดเดียว (tags + บันทึกเพิ่มเติม), แสดงวันเวลาและภาคเรียนที่ทบทวนล่าสุด, แสดงแบนเนอร์แจ้งเตือนเมื่อ `lastReviewedTerm !== currentTerm`
2. **กิจกรรม & ปฏิทิน (`/app/activities`)**:
   - แสดงกิจกรรมสถานะ `OPEN` ที่ตรงกับกลุ่มเป้าหมายของนักศึกษาคนนั้น (พร้อมโปสเตอร์, แท็กประเภท, วันเวลา, สถานที่, ชั่วโมง, ที่นั่งคงเหลือ)
   - **ฟอร์มสมัครแบบ Dynamic:** เมื่อกดสมัคร ระบบดึงข้อมูลจากโปรไฟล์ให้อัตโนมัติ (Read-only) + แสดงฟิลด์เฉพาะกิจกรรมที่แอดมินสร้าง (`SELECT` ตัวเลือก, `TEXT` พิมพ์เอง, `FILE_LINK` แนบไฟล์หรือวางลิงก์)
   - บันทึกเวลาสมัครจริงระดับมิลลิวินาที (First-Come-First-Served) ใน DB Transaction เพื่อกันสิทธิ์เต็มเกินจำนวนและกันสมัครซ้ำ พร้อมส่งอีเมลยืนยัน + ไฟล์นัดหมาย `.ics` เข้า Gmail
   - ประวัติการเข้ากิจกรรม + ยอดชั่วโมงสะสม + ลิงก์ Subscribe ปฏิทินรวม (`GET /api/calendar/organization.ics`)
3. **ปรึกษาแอดมิน (`/app/consult`)**:
   - แบบฟอร์ม 5 ข้อคำนวณระดับความเร่งด่วนอัตโนมัติ (`HIGH >= 7`, `MEDIUM 4–6`, `NORMAL <= 3`) + พื้นที่เล่าเรื่องราว
   - Support Thread โต้ตอบกับแอดมินพร้อมสถานะเคสและแจ้งเตือนทาง Gmail

### 6.2 Admin Dashboard (`/admin`) — ลำดับแท็บ
1. **`กิจกรรม & ชั่วโมง` (แท็บแรกสุด / ค่าเริ่มต้น)** — 5 หน้าย่อย:
   - **Timeline กิจกรรม:** สลับมุมมอง **รายสัปดาห์ / รายเดือน** แสดงชื่อกิจกรรม, เวลาจัด, ชั่วโมงที่ได้รับ แยกสีตาม 5 สถานะชัดเจน:
     - `DRAFT_INCOMPLETE`: เทา + ขอบรอยประ
     - `DRAFT_READY`: ขาว + ขอบเทาชัด
     - `OPEN`: เขียว
     - `REVIEW`: ส้ม
     - `ENDED`: ม่วง มช. (`#6B2D8B`)
   - **สร้างกิจกรรม & ร่าง:** ตั้งชื่อ, จำนวนที่รับ, แท็กประเภท (ค่าเริ่มต้น + เพิ่มแท็กใหม่ได้), ช่วงเวลาเปิด–ปิดรับสมัคร, วันเวลา/สถานที่จัด, อัปโหลดรูปโปสเตอร์/เลือกธีม, คำอธิบาย, กลุ่มเป้าหมาย (`ALL`, `FILTER` ชั้นปี/คณะ/ทุน, `SPECIFIC` รายบุคคล), ตัวสร้างฟิลด์ฟอร์มเพิ่มเติม (`SELECT`, `TEXT`, `FILE_LINK`), รายการร่างที่สร้างทิ้งไว้ก่อนแล้วกดเปิดมองเห็น/ตั้งเวลารับสมัครได้, และปุ่มรวม **คัดลอกข้อความสำหรับแอพแชท + ส่งเนื้อหาพร้อมโปสเตอร์ทาง Gmail** ไปยังกลุ่มเป้าหมาย
   - **กิจกรรมที่เปิดแล้ว:** ดูรายชื่อผู้สมัคร (ไม่ต้องกดอนุมัติ ใครเร็วใครได้) เรียงได้ตาม **เวลาที่กดสมัคร / ตัวอักษรชื่อ / รหัส นศ.**, ดูคำตอบฟิลด์เพิ่มเติม, **Export CSV กิจกรรม (UTF-8 BOM + CWE-1236)** รวมคอลัมน์คำตอบเฉพาะกิจกรรม, และปุ่มย้ายไป `รอตรวจรายชื่อ`
   - **รอตรวจรายชื่อผู้เข้ากิจกรรม:** ปรับลด/เพิ่มชั่วโมงรายคน, เพิ่มผู้เข้าร่วม **Walk-in หน้างาน**, ติ๊กเลือกทีละคน/ทั้งหมดเพื่อยืนยันทีเดียว, **กฎปุ่มสลับเดี่ยว (หลังยืนยันแล้วจะไม่แสดงปุ่มยืนยันซ้ำ ให้เหลือเฉพาะปุ่มสลับไปอีกสถานะ)**, ส่ง Gmail แจ้งผล + จำนวนชั่วโมงที่ได้รับเพิ่ม + คะแนนสะสมรวมล่าสุด, และ **เปลี่ยนเป็น `ENDED` (สีม่วง มช.) อัตโนมัติเมื่อยืนยันครบทุกคน** พร้อมส่ง Gmail แจ้งสิ้นสุดกิจกรรม (สำหรับกิจกรรมเก็บชั่วโมงทุน)
   - **กิจกรรมที่สิ้นสุด:** ดูประวัติกิจกรรมย้อนหลังสีม่วง มช. + Export CSV
2. **`ภาพรวม`**: KPIs, ปุ่มเปิดภาคเรียนใหม่ (เปลี่ยน `currentTerm` + ส่ง Gmail แจ้งทบทวนความสามารถพิเศษ), Export CSV รวม
3. **`นศ. & ศิษย์เก่า`**:
   - ตารางแสดงคอลัมน์ **ชั้นปี** (`ปี 1`, `ปี 2`, `ปี 3`, `ปี 4`, `ปี 4+`, `-`) และ **ประเภททุน**
   - ตัวกรอง: `ทั้งหมด` | `ปี 1` | `ปี 2` | `ปี 3` | `ปี 4` | `ปี 4+` | `ศิษย์เก่า`
   - ติ๊กเลือกทีละคน/ทั้งหมดเพื่อทำ Bulk Action: **เลื่อนชั้นปี (+1)**, **เปลี่ยนเป็นศิษย์เก่า**, **รีเซ็ตบัญชี**, **ปิด/เปิดบัญชี**, **ลบบัญชี**
   - แก้ไขข้อมูลทางการรายคน, **นำเข้ารายชื่อเพิ่ม (วาง/อัปโหลด CSV หรือเพิ่มรายคน)**, และ **Export CSV รายชื่อ (ตามที่เลือกหรือตามตัวกรอง โดยไม่ส่งออก `passwordHash`)**
4. **`คำขอแก้ไขข้อมูล`**: แอดมินสามารถ **แก้ไขชื่อ-นามสกุล, คณะ/รหัสหลักสูตร/สาขา, ชั้นปี, ประเภททุน ได้โดยตรงในหน้า Dashboard** ก่อนกดบันทึกและอนุมัติ (พร้อมส่ง Gmail แจ้งผล)
5. **`คิวเคสปรึกษา`**: เรียงตามความเร่งด่วนอัตโนมัติ, จุดแจ้งเตือนไม่อ่าน, เปลี่ยนสถานะเคส, ตอบกลับในห้องแชทพร้อมส่ง Gmail แจ้งเตือน นศ.
6. **`เกรด & ตารางค่าเทอมกลาง` (เฉพาะ Admin เท่านั้น)** — 2 หน้าย่อย:
   - **ค่าเทอม นศ.ทุนรายคน & ส่วนต่าง:** กรองตาม **คณะ** และ **ประเภททุน**, แสดงการ์ดและแถวสรุป **Total ค่าเทอมเทอมก่อน / ปัจจุบัน / ส่วนต่างรวม** (เพิ่ม = **สีเขียว**, ลด = **สีแดง**), ปุ่ม **Export CSV**, และปุ่มนำเข้าเกรดรายเทอม (CSV)
   - **ตารางค่าเทอมมหาวิทยาลัย (`คณะ / รหัสหลักสูตร / สาขา`):** กรองตามคณะและค้นหา, แก้ไขรายแถว, **ฟอร์มพิมพ์เพิ่มหลักสูตร/ค่าเทอมด้วยตัวเอง (มี datalist คณะ)**, และ **อัปโหลดประกาศค่าเทอม PDF (แยกข้อความแปลงเป็น CSV) หรือ CSV** เพื่อแสดง **Staged Diff Comparison** (1. หลักสูตรตรงกัน + ส่วนต่าง, 2. หลักสูตรใหม่ที่พบ, 3. หลักสูตรไม่พบ/ชื่อไม่ตรง) — **ตารางรายคนจะยังไม่เปลี่ยนจนกว่าแอดมินจะกดปุ่มยืนยันปรับค่าเทอม**

---

## 7. Gmail SMTP & `.ics` Calendar Engine

- ส่งอีเมลผ่าน `nodemailer` ด้วยบัญชี Gmail ขององค์กร + **App Password** (`SMTP_USER`, `SMTP_APP_PASSWORD`)
- กรณีรันทดสอบบนเครื่องที่ยังไม่ใส่ค่า `SMTP_*` จะบันทึกอีเมลลง log/dev-outbox อย่างปลอดภัยไม่ให้แอปแครช
- แนบไฟล์ `invite.ics` (`text/calendar; charset=utf-8; method=REQUEST`) ในอีเมลยืนยันสมัครกิจกรรมและอีเมลประกาศ/เตือนกิจกรรม
- ให้บริการ `GET /api/calendar/organization.ics` สำหรับให้ นศ. Subscribe ปฏิทินรวมขององค์กรใน Google Calendar

---

## 8. Verification & Quality Gates

- Unit & Integration tests ด้วย **Vitest** (`.\node_modules\.bin\vitest.cmd run`)
- Typecheck ด้วย TypeScript (`.\node_modules\.bin\tsc.cmd --noEmit`)
- Production build ด้วย `npm run build` (รันเฉพาะเมื่อปิด `npm run dev` บน Windows แล้วเพื่อกัน `.next/` ชนกัน)
- Fresh subagent code review (model `pro`) เมื่อครบทุก Task เทียบกับ Spec และ 5 Review Focus ก่อน deploy/push ให้เจ้านายตรวจบน GitHub
