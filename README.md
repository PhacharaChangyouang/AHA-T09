# AHA-T09 — Academic Edition

โครงงานทีม T09 สำหรับรายวิชา ENGSE601 Verification & Validation

AHA เป็นเว็บแอปสำหรับให้ผู้สูงอายุจัดตารางยา รับการแจ้งเตือน และบันทึกการรับประทานยาที่ผู้ใช้ยืนยันเอง ผู้ดูแลที่ได้รับอนุญาตสามารถติดตามสถานะของผู้สูงอายุที่เชื่อมโยงได้ ฉบับนี้จัดไว้ตรวจงานรายวิชาและรันกับข้อมูลสมมติในเครื่อง

## ทีมและหน้าที่

| สมาชิก | หน้าที่ |
| --- | --- |
| [พชร จันทร์ยวง](https://github.com/PhacharaChangyouang) | หัวหน้าโครงงาน พัฒนาเว็บ บริการหลังบ้าน ฐานข้อมูล ระบบแจ้งเตือน และโครงสร้างพื้นฐาน |
| [ชัยมนัส วัฒนปรีดา](https://github.com/Chaimanas) | วิเคราะห์ระบบ ออกแบบ UI/UX จัดทำเอกสาร และร่วมทดสอบระบบ |

[รายละเอียดทีมและแผนทวนสอบ](docs/vv/00-vv-profile.md)

## เอกสารสำหรับตรวจงาน

| งาน | เอกสาร |
| --- | --- |
| D02–D03 | [V&V Profile](docs/vv/00-vv-profile.md) และ [Case Analysis](docs/vv/01-case-analysis.pdf) |
| D04 | [GitHub Issues](https://github.com/PhacharaChangyouang/AHA-T09/issues) และ [Labels](https://github.com/PhacharaChangyouang/AHA-T09/labels) |
| D05–D07 | [ข้อเสนอโครงงาน](docs/srs/proposal.pdf), [V&V Strategy](docs/vv/02-vv-strategy.md) และ [SRS](docs/srs/README.md) |
| D08 | [SDD 1.0 และ OpenAPI](docs/design/README.md) · [ชุดเอกสารที่ tag sdd-v1.0](https://github.com/PhacharaChangyouang/AHA-T09/tree/sdd-v1.0/docs/design) |
| CP1 | รอทบทวน SRS ไขว้ทีมในคาบ 8 ธ.ค. 2569 · [รายละเอียด CP1](docs/vv/README.md#cp1) |

- [ผลทดสอบของ AHA ระบบหลัก](docs/vv/evidence/README.md) ใช้อ้างอิงประกอบงาน V&V
- [ผล GitHub Actions ของ AHA-T09](https://github.com/PhacharaChangyouang/AHA-T09/actions) แสดงสถานะตามการรันของ repo ฉบับรายวิชา

## วิธีรันในเครื่อง

ต้องมี Docker พร้อม Compose, Python 3 และ Node.js 22.23.4 พร้อม npm เปิด Terminal ที่โฟลเดอร์หลักของ repo แล้วรัน

```sh
python3 scripts/academic/generate_local_env.py
docker compose up -d --build
docker compose ps
```

สคริปต์สร้าง `.env` สำหรับเครื่องนี้ครั้งแรก หากมีไฟล์จากการตั้งค่าครั้งก่อนแล้ว ให้ใช้ไฟล์นั้นและเริ่มที่คำสั่ง Docker Compose ส่วนเว็บให้เปิดอีก Terminal จากโฟลเดอร์หลักแล้วรัน

```sh
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

เปิดเว็บที่ **http://localhost:3000** และใช้ **http://localhost:8080** สำหรับ API ผ่าน Gateway ใช้บัญชีและข้อมูลสมมติเท่านั้น เมื่อเลิกใช้งานให้หยุดบริการด้วย `docker compose down` จากโฟลเดอร์หลัก

## โครงสร้าง repo

| โฟลเดอร์ | สิ่งที่อยู่ในโฟลเดอร์ |
| --- | --- |
| [frontend](frontend/README.md) | เว็บ Next.js/PWA และ BFF สำหรับเรียกบริการหลังบ้าน |
| [backend](backend/README.md) | บริการบัญชีและครอบครัว รายการเตือนยา และการแจ้งเตือน |
| [docs/srs](docs/srs/README.md), [docs/design](docs/design/README.md), [docs/vv](docs/vv/README.md) | เอกสารความต้องการ การออกแบบ และการทวนสอบ |
| [tests](tests/README.md) และ [CI workflows](.github/workflows) | สคริปต์ตรวจและชุดทดสอบฉบับรายวิชา |
| [mobile_app](mobile_app) | ซอร์ส Flutter สำหรับอ้างอิง การรันและการตรวจตามคู่มือนี้ครอบคลุม Web/PWA |

การตรวจฉบับรายวิชาใช้สภาพแวดล้อมในเครื่องและข้อมูลสมมติ ส่วนระบบที่ให้บริการจริงอยู่คนละ repo
