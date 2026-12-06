# AHA — Elderly Health Assistant (AHA-T09)

เว็บแอปช่วยผู้สูงอายุจัดตารางยา รับการแจ้งเตือน และให้ผู้ดูแลที่ได้รับอนุญาตติดตามสถานะการรับประทานยา

## 1. ภาพรวมโครงงาน

- **รหัสทีม ENGSE601:** T09
- **ระบบทำอะไร:** AHA ช่วยจัดการรายการยาและตารางแจ้งเตือน บันทึกสถานะการรับประทานยาที่ผู้ใช้ยืนยันเอง และเชื่อมโยงผู้สูงอายุกับผู้ดูแลที่ได้รับอนุญาต นอกจากนี้มีการสั่งงานด้วยเสียงแบบ Rule-based และฟังก์ชัน SOS ตามขอบเขตโครงงาน ซึ่งยังต้องยืนยันผลการทดสอบตามแผน V&V
- **ผู้ใช้หลัก:** ผู้สูงอายุและผู้ดูแล
- **กลุ่มผู้ใช้จริงที่วางแผนชวนร่วมโครงงาน:** ผู้สูงอายุในครอบครัวและผู้ดูแลที่สมัครใจ ยังไม่ระบุหน่วยงานร่วมอย่างเป็นทางการ
- **สถานะตอนนี้ (6 ธ.ค. 2569):** ระยะ Testing & Improvement ยังไม่ได้กำหนดหมายเลข Sprint อย่างเป็นทางการ มีระบบบัญชีและครอบครัว รายการยา ตารางแจ้งเตือน หน้าผู้สูงอายุและผู้ดูแล รวมถึง SRS 1.0 และ SDD 1.0 แล้ว รอทบทวน SRS ไขว้ทีมใน CP1
- **ระบบที่ deploy แล้ว:** [AHA ระบบหลัก](https://ahahealth.online/) เป็น Production ที่แยกจาก repo นี้ ส่วน AHA-T09 (Academic Edition) ยังไม่มี URL deploy แยก ใช้ Docker Compose และข้อมูลสมมติในเครื่องเท่านั้น ไม่เชื่อม Production

## 2. ทีมและหน้าที่

| สมาชิก | GitHub | บทบาทในโครงงาน | ฟีเจอร์หรือโมดูลที่รับผิดชอบ | งาน V&V ที่รับผิดชอบ |
| --- | --- | --- | --- | --- |
| พชร จันทร์ยวง | [@PhacharaChangyouang](https://github.com/PhacharaChangyouang) | หัวหน้าโครงงาน / ผู้พัฒนาระบบ | Frontend, Backend, PostgreSQL, ระบบแจ้งเตือนและโครงสร้างพื้นฐาน | Unit และ Integration Test; ร่วม System Test และ UAT |
| ชัยมนัส วัฒนปรีดา | [@Chaimanas](https://github.com/Chaimanas) | วิเคราะห์ระบบ / UI/UX / เอกสาร | วิเคราะห์ความต้องการ ออกแบบ UI/UX และจัดทำเอกสาร | ร่วม System Test และ UAT |

- **อาจารย์ที่ปรึกษาโครงงาน:** อาจาร์ย นริศ กำแพงแก้ว

อ้างอิง [V&V Profile](docs/vv/00-vv-profile.md) และ [V&V Strategy](docs/vv/02-vv-strategy.md) โดยใช้ชื่อสมาชิกเดียวกันในจุดตรวจต่าง ๆ และไม่เผยแพร่ข้อมูลส่วนบุคคลที่ไม่จำเป็น

## 3. เทคโนโลยีและการรันระบบ

- **ภาษา เฟรมเวิร์ก และฐานข้อมูล:** JavaScript/TypeScript, Next.js 15.5.29, React, Node.js 22.23.4, Express, PostgreSQL 18(กำลังเตรยมอัพเดทไป18.7), Nginx Gateway และ Docker Compose; มีซอร์ส Flutter สำหรับอ้างอิง(โปรเจ็คในรายวิชาของอาจาร์ยนุรักษ์)
- **บริการภายนอก:** ระบบหลักมีการเชื่อม Google OAuth และบริการอีเมล; Academic Edition ใช้ข้อมูลสมมติและการตั้งค่าท้องถิ่น ไม่ต้องใช้บัญชีหรือค่าลับ Production
- **สิ่งที่ต้องติดตั้งก่อน:** Docker พร้อม Compose, Python 3, Node.js 22.23.4 และ npm

### ติดตั้งและรันบนเครื่องตัวเอง

จากโฟลเดอร์หลักของ repo:

```bash
python3 scripts/academic/generate_local_env.py
docker compose up -d --build
docker compose ps
```

สคริปต์สร้าง `.env` สำหรับเครื่องนี้ครั้งแรก หากมีไฟล์จากการตั้งค่าครั้งก่อนแล้ว ให้ใช้ไฟล์นั้นและเริ่มที่คำสั่ง Docker Compose จากนั้นเปิดอีก Terminal จากโฟลเดอร์หลัก:

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

เปิดเว็บที่ http://localhost:3000 และ API Gateway ที่ http://localhost:8080 ใช้บัญชีและข้อมูลสมมติเท่านั้น เมื่อเลิกใช้งานให้หยุดบริการด้วย `docker compose down` จากโฟลเดอร์หลัก ไม่ commit ไฟล์ .env หรือค่าลับ ให้ใช้ไฟล์ .env.example สำหรับตัวอย่างการตั้งค่า

### รันชุดทดสอบ

ตัวอย่างคำสั่งจากโฟลเดอร์หลัก (แยกชุดทดสอบตาม package):

```bash
(cd frontend && npm ci && npm run test:voice)
(cd backend/auth-service && npm ci && npm test -- --runInBand)
(cd backend/reminder-service && npm ci && npm test)
(cd backend/notification-service && npm ci && npm test)
```

คำสั่งอ้างอิง scripts ใน package.json ดู [ผลการรัน GitHub Actions](https://github.com/PhacharaChangyouang/AHA-T09/actions) สำหรับสถานะผ่าน/ไม่ผ่านของแต่ละชุด และ [คู่มือชุดทดสอบ](tests/README.md) สำหรับ Integration/Security Test และสภาพแวดล้อมที่จำเป็น

### โครงสร้าง repo

| โฟลเดอร์ | สิ่งที่อยู่ในโฟลเดอร์ |
| --- | --- |
| [frontend](frontend/README.md) | เว็บ Next.js/PWA และ BFF |
| [backend](backend/README.md) | บริการบัญชีและครอบครัว รายการเตือนยา และการแจ้งเตือน |
| [docs/srs](docs/srs/README.md), [docs/design](docs/design/README.md), [docs/vv](docs/vv/README.md) | เอกสารความต้องการ การออกแบบ และการทวนสอบ |
| [tests](tests/README.md) และ [CI workflows](.github/workflows) | ชุดทดสอบและสคริปต์ตรวจฉบับรายวิชา |
| [mobile_app](mobile_app) | ซอร์ส Flutter สำหรับอ้างอิง คู่มือนี้ครอบคลุม Web/PWA |

## 4. เอกสารของโครงงาน

| เอกสาร | ไฟล์ใน repo | ฉบับหรือสถานะ |
| --- | --- | --- |
| แบบเสนอโครงงาน (SE02) | [proposal.pdf](docs/srs/proposal.pdf) | มีแล้ว |
| SRS | [docs/srs/](docs/srs/) | 1.0 (tag `srs-v1.0`); รอ CP1 เพื่อจัดทำ 1.1 |
| RTM | [docs/srs/](docs/srs/) | ยังไม่มีฉบับแยก |
| เอกสารออกแบบ (D08) | [docs/design/](docs/design/) | 1.0 (tag `sdd-v1.0`) |
| OpenAPI | [openapi.yaml](docs/design/openapi.yaml) | 1.0.0 |
| V&V Profile (D02) | [00-vv-profile.md](docs/vv/00-vv-profile.md) | อัปเดต 6 ธ.ค. 2569 |
| Case Analysis (D03) | [01-case-analysis.pdf](docs/vv/01-case-analysis.pdf) | มีแล้ว |
| V&V Strategy (D06) | [02-vv-strategy.md](docs/vv/02-vv-strategy.md) | 1.0 |
| CP1 | [docs/vv/cp1/](docs/vv/cp1/) | มีโฟลเดอร์และรายการงาน CP1 แล้ว; กำหนดทบทวน SRS ไขว้ทีม 8 ธ.ค. 2569 และส่งผล 13 ธ.ค. 2569 เวลา 23:59 น. |
| CP2–CP5 | [docs/vv/](docs/vv/) | ยังไม่ได้จัดทำผลจุดตรวจ |
| หลักฐานผลทดสอบระบบหลัก | [docs/vv/evidence/](docs/vv/evidence/) | สรุปอ้างอิง 2 ธ.ค. 2569; แยกจากผล Academic Edition |

## 5. การทำงานร่วมกันและการแจ้งข้อบกพร่อง

- **branch หลัก:** `main`
- **วิธีรวมโค้ด:** ทำงานใน branch แยก เปิด Pull Request ให้เพื่อนรีวิวก่อน merge ตามแผน V&V; ตั้งแต่ครั้งที่ 4 วางแผนให้มีผู้รีวิว 2 คน โดยขอผู้รีวิวเพิ่มเติมตามที่อาจารย์อนุญาต
- **CI:** มี [GitHub Actions workflows](.github/workflows) สำหรับ Security Regression, supply-chain guard, IDOR/RBAC, SOS, schema/restore และ Trust & SEO รวมถึง Flutter CI โดยแต่ละ workflow มีเงื่อนไข trigger และ path filter ของตนเอง ผล Academic Edition ยังไม่ผ่านครบทุกชุด ดู [ผลรันจริง](https://github.com/PhacharaChangyouang/AHA-T09/actions) แยกจาก [ผลระบบหลัก](docs/vv/evidence/README.md) ซึ่งใช้เป็นหลักฐานอ้างอิงเท่านั้น
- **แจ้งข้อบกพร่อง (D04):** เปิด [GitHub Issue](https://github.com/PhacharaChangyouang/AHA-T09/issues) ติดป้าย `type:defect` และป้ายความรุนแรงเพียงหนึ่งป้าย: `severity:critical`, `severity:major` หรือ `severity:minor` ([รายการ Labels](https://github.com/PhacharaChangyouang/AHA-T09/labels))
- **รุ่นเอกสาร:** มี tags `srs-v1.0` และ `sdd-v1.0`; จะจัดทำ `srs-v1.1` หลังการทบทวน CP1 และแก้ไข SRS จริง

การตรวจและทดสอบใน repo ฉบับรายวิชาใช้สภาพแวดล้อมแยกและข้อมูลสมมติเท่านั้น
