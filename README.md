# AHA (Elderly Health Assistant) ระบบช่วยแจ้งเตือนการรับประทานยาสำหรับผู้สูงอายุ

เว็บแอปช่วยให้ผู้สูงอายุรับประทานยาตามเวลา และให้ผู้ดูแลติดตามการรับประทานยาของผู้สูงอายุที่เชื่อมโยงกัน

## ภาพหน้าจอระบบ

![หน้าเว็บไซต์ AHA](docs/portfolio/aha-landing.webp)

ภาพหน้า Landing Page ที่เผยแพร่ใน Portfolio ของผู้พัฒนา เป็นภาพจากรุ่นก่อนหน้า ไม่ใช่ภาพถ่ายสดของระบบปัจจุบัน และไม่มีข้อมูลบัญชีผู้ใช้หรือข้อมูลการรักษา

**Demo:** [ahahealth.online](https://ahahealth.online/) · **บทบาทของพชร:** หัวหน้าทีม / Full-stack Developer (รายละเอียดและเครดิตสมาชิกในหัวข้อ 2)

## 1. ภาพรวมโครงงาน

- รหัสทีม ENGSE601: T09
- ระบบทำอะไร: จัดการรายการยา ตั้งเวลาแจ้งเตือน บันทึกการรับประทานยาที่ผู้ใช้ยืนยันเอง และให้ผู้ดูแลติดตามสถานะของผู้สูงอายุ มีระบบสั่งงานด้วยเสียงแบบ Rule-based และปุ่มขอความช่วยเหลือ (SOS)
- ผู้ใช้หลัก: ผู้สูงอายุและผู้ดูแล
- หน่วยงานหรือผู้ใช้จริงที่ร่วมโครงงาน: กลุ่มผู้สูงอายุและผู้ดูแลในครอบครัว เป็นกลุ่มเป้าหมายสำหรับการทดสอบ UAT ในช่วงปลายเดือนกุมภาพันธ์ 2570
- สถานะตอนนี้: พัฒนาระบบบัญชี การเชื่อมโยงผู้ดูแล รายการยา ตารางแจ้งเตือน และหน้าจอสำหรับผู้ใช้ทั้งสองกลุ่มแล้ว ขณะนี้อยู่ในช่วงทดสอบและปรับปรุงระบบ โดยเฉพาะการแจ้งเตือน คำสั่งเสียง และ SOS
- ระบบที่ deploy แล้ว: [ahahealth.online](https://ahahealth.online/) เป็นระบบที่เปิดใช้งานจริง ส่วน AHA-T09 เป็นซอร์สโค้ดสำหรับรายวิชา ใช้ทดสอบในเครื่องด้วยข้อมูลสมมติและแยกจากระบบจริง

## 2. ทีมและหน้าที่

| สมาชิก | GitHub | บทบาทในโครงงาน | ฟีเจอร์หรือโมดูลที่รับผิดชอบ | งาน V&V ที่รับผิดชอบ |
| --- | --- | --- | --- | --- |
| พชร จันทร์ยวง | [@PhacharaChangyouang](https://github.com/PhacharaChangyouang) | หัวหน้าทีม · Full-stack Developer | Frontend, Backend, ฐานข้อมูล, ระบบแจ้งเตือน และโครงสร้างพื้นฐาน | Unit Test · Integration Test · ร่วม System Test และ UAT |
| ชัยมนัส วัฒนปรีดา | [@Chaimanas](https://github.com/Chaimanas) | วิเคราะห์ระบบ · UI/UX · เอกสาร | วิเคราะห์ความต้องการ ออกแบบหน้าจอ และจัดทำเอกสาร | ร่วม System Test และ UAT |

- อาจารย์ที่ปรึกษาโครงงาน: อาจารย์นริศ กำแพงแก้ว

## 3. เทคโนโลยีและการรันระบบ

- ภาษา เฟรมเวิร์ก และฐานข้อมูล: JavaScript/TypeScript · Next.js 15.5.29 กับ React · Node.js 22.23.4 กับ Express · PostgreSQL 18 (มีแผนอัปเดตเป็น 18.7) · Nginx · Docker Compose
- บริการภายนอกที่ระบบใช้: Google OAuth สำหรับเข้าสู่ระบบ และ Resend สำหรับส่งอีเมลในระบบจริง
- สิ่งที่ต้องติดตั้งก่อน: Node.js 22.23.4 · npm · Python 3 · Docker พร้อม Compose
- แอปมือถือ: มีซอร์ส Flutter จากโครงงานในรายวิชาของอาจารย์นุรักษ์ สำหรับการตรวจงาน ENGSE601 ใช้ Web/PWA เป็นหลัก

### ติดตั้งและรันบนเครื่องตัวเอง

ดาวน์โหลดซอร์สสำหรับรายวิชาและเปิด Terminal ที่โฟลเดอร์หลัก

```bash
git clone https://github.com/PhacharaChangyouang/AHA-T09.git
cd AHA-T09
```

จากนั้นสร้างค่าทดสอบและเริ่มบริการ

```bash
python3 scripts/academic/generate_local_env.py  # สร้าง .env สำหรับทดสอบในเครื่อง
docker compose up -d --build                   # เปิดบริการหลังบ้านและฐานข้อมูล
docker compose ps                              # ตรวจสถานะบริการ
```

หากมีไฟล์ `.env` ที่สร้างไว้แล้ว สามารถเริ่มจากคำสั่ง Docker Compose ได้เลย จากนั้นเปิด Terminal อีกหน้าที่โฟลเดอร์หลักเพื่อรันเว็บ

```bash
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

- เว็บ: http://localhost:3000
- API Gateway: http://localhost:8080

ใช้บัญชีและข้อมูลสมมติในการทดสอบ ไม่ commit ไฟล์ `.env` หรือค่าลับ เมื่อใช้งานเสร็จให้รัน `docker compose down` จากโฟลเดอร์หลัก

### รันชุดทดสอบ

```bash
(cd frontend && npm ci && npm run test:voice)
(cd backend/auth-service && npm ci && npm test -- --runInBand)
(cd backend/reminder-service && npm ci && npm test)
(cd backend/notification-service && npm ci && npm test)
```

ดูวิธีรัน Integration Test และ Security Test เพิ่มเติมที่ [tests/README.md](tests/README.md)

### โครงสร้าง repo

| โฟลเดอร์ | รายละเอียด |
| --- | --- |
| [frontend/](frontend/) | เว็บ Next.js/PWA และ BFF |
| [backend/](backend/) | บริการบัญชีและครอบครัว รายการเตือนยา และการแจ้งเตือน |
| [docs/](docs/) | เอกสารความต้องการ การออกแบบ และ V&V |
| [tests/](tests/) | ชุดทดสอบระบบ |
| [mobile_app/](mobile_app/) | ซอร์สแอป Flutter |
| [.github/workflows/](.github/workflows/) | การตั้งค่า GitHub Actions |

## 4. เอกสารของโครงงาน

| เอกสาร | ไฟล์ใน repo | ฉบับหรือสถานะ |
| --- | --- | --- |
| แบบเสนอโครงงาน (SE02) | [docs/srs/proposal.pdf](docs/srs/proposal.pdf) | ฉบับของทีม T09 |
| SRS และ RTM | [SRS-T09.pdf](docs/srs/SRS-T09.pdf) · [.docx](docs/srs/SRS-T09.docx) | 1.0 · tag `srs-v1.0` · RTM ยังไม่มีไฟล์แยก |
| เอกสารออกแบบ (D08) | [SDD-T09.pdf](docs/design/SDD-T09.pdf) · [.docx](docs/design/SDD-T09.docx) · [OpenAPI](docs/design/openapi.yaml) | 1.0 · tag `sdd-v1.0` |
| V&V Profile (D02) | [docs/vv/00-vv-profile.md](docs/vv/00-vv-profile.md) | อัปเดต 6 ธ.ค. 2569 |
| Case Analysis (D03) | [docs/vv/01-case-analysis.pdf](docs/vv/01-case-analysis.pdf) | ใบงานครั้งที่ 1 |
| V&V Strategy (D06) | [docs/vv/02-vv-strategy.md](docs/vv/02-vv-strategy.md) | 1.0 · 1 ธ.ค. 2569 |
| จุดตรวจ CP1 ทบทวน SRS | [docs/vv/cp1/](docs/vv/cp1/) | ทบทวนในคาบ 8 ธ.ค. 2569 · ส่ง 13 ธ.ค. 2569 เวลา 23:59 น. |
| จุดตรวจ CP2–CP5 | [docs/vv/](docs/vv/) | ดำเนินการตามกำหนดของรายวิชา |
| ผลทดสอบระบบจริง | [docs/vv/evidence/](docs/vv/evidence/) | สรุปผล 2 ธ.ค. 2569 |

## 5. การทำงานร่วมกันและการแจ้งข้อบกพร่อง

- branch หลัก: `main`
- วิธีรวมโค้ด: ทำงานใน branch แยก เปิด pull request ให้เพื่อนรีวิวก่อน merge ตามแผน V&V งานที่ต้องใช้ผู้รีวิว 2 คนจะประสานผู้รีวิวเพิ่มเติมตามที่อาจารย์อนุญาต
- CI: [GitHub Actions](.github/workflows/) รันการตรวจความปลอดภัย ทดสอบ Frontend, Backend, API และการกู้คืนฐานข้อมูลตามเงื่อนไขของแต่ละ workflow ดูผลผ่านและไม่ผ่านที่ [Actions ของ AHA-T09](https://github.com/PhacharaChangyouang/AHA-T09/actions) ส่วน [ผลทดสอบระบบจริง](docs/vv/evidence/README.md) ใช้เป็นหลักฐานอ้างอิงแยกต่างหาก
- แจ้งข้อบกพร่อง: เปิด [issue](https://github.com/PhacharaChangyouang/AHA-T09/issues) ติดป้าย `type:defect` กับป้ายความรุนแรงหนึ่งป้าย `severity:critical`, `severity:major` หรือ `severity:minor`
- รุ่นของเอกสาร: ใช้ git tag เช่น `srs-v1.0` และ `sdd-v1.0` สำหรับ SRS 1.1 จะสร้าง tag `srs-v1.1` หลังแก้ไขตามผล CP1
