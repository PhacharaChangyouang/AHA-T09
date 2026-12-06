# ENGSE601 — T09 Verification & Validation

## เอกสารรายวิชา

| งาน | เอกสาร |
| --- | --- |
| D02 | [V&V Profile](00-vv-profile.md) — ทีม ขอบเขตระบบ และความเสี่ยง |
| D03 | [Case Analysis](01-case-analysis.pdf) — ใบงานครั้งที่ 1 ฉบับทีม |
| D06 | [V&V Strategy](02-vv-strategy.md) — กลยุทธ์และระดับการทดสอบ |

## CP1

ตรวจ SRS ไขว้ในคาบ **8 ธ.ค. 2569** กำหนดส่ง **13 ธ.ค. 2569 เวลา 23:59 น.** ใช้ [SRS ของทีมที่ตรึง commit](https://github.com/PhacharaChangyouang/AHA-T09/blob/f5814b5808a5ac35752b57cc036b0848fab1029f/docs/srs/SRS-T09.pdf)

หลังทบทวน ให้เก็บผลที่ทีมตรวจให้และผลที่ได้รับไว้ใน `docs/vv/cp1/` พร้อม README ระบุผู้รับผิดชอบ เปิด Issue สำหรับข้อบกพร่องที่ได้รับ แล้วส่ง **SRS 1.1** ใน [docs/srs](../srs/README.md) พร้อม tag `srs-v1.1` สถานะปัจจุบันรอตรวจไขว้ ดู [โครงสร้าง CP1 และรายการงาน](cp1/README.md)

## หลักฐานและผลทดสอบ

- [ผล CI/CD และการตรวจเว็บสาธารณะของ AHA ระบบหลัก](evidence/README.md) ใช้อ้างอิงประกอบรายงาน
- [ผล GitHub Actions ของ AHA-T09](https://github.com/PhacharaChangyouang/AHA-T09/actions) เป็นผลที่รันกับโค้ดฉบับรายวิชา
- [ตำแหน่งชุดทดสอบ](../../tests/README.md)
