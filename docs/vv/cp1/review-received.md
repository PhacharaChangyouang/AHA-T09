# CP1 ข้อบกพร่องใน SRS ของทีมเราที่ได้รับจากการ inspection

## 1. ข้อมูลการตรวจที่ได้รับ

- ทีมผู้ตรวจ: T08
- รายงานวันที่ 11 ธันวาคม 2569: [Issue #5](https://github.com/PhacharaChangyouang/AHA-T09/issues/5)
- SRS ที่ถูกตรวจ: หน้าปกระบุฉบับร่าง 0.1 วันที่ 26 พ.ย. 2569; baseline ของทีม T09 คือ [srs-v1.0](https://github.com/PhacharaChangyouang/AHA-T09/tree/srs-v1.0) (commit bef86e9e); commit 3960f6a8 ที่ผู้ตรวจระบุไม่พบ จึงขอสอบทานกับ T08 แล้ว
- ฉบับแก้ 1.1 วันที่ 11 ธันวาคม 2569: [Word](https://github.com/PhacharaChangyouang/AHA-T09/blob/5128aebb54a0fc83bdbe5420b506ad03223384bf/docs/srs/SRS-T09.docx) · [PDF](https://github.com/PhacharaChangyouang/AHA-T09/blob/5128aebb54a0fc83bdbe5420b506ad03223384bf/docs/srs/SRS-T09.pdf) (commit 5128aebb; เผยแพร่ Release [srs-v1.1](https://github.com/PhacharaChangyouang/AHA-T09/releases/tag/srs-v1.1) วันที่ 11 ธันวาคม 2569 ณ commit `4b7aac0`; อยู่ระหว่างตรวจยืนยันจาก T08)
- ผลสรุปของ T08: ยอมรับเมื่อแก้แล้วตรวจยืนยัน

## 2. การจัดการข้อบกพร่องทีละข้อ

ผลด้านล่างอ้างภาคผนวก ข ของ Word ฉบับ 1.1 ที่อัปโหลดจริง; "ปรับเอกสารแล้ว" ไม่ได้หมายถึงผ่านการทดสอบหรือปิด defect ผู้รับผิดชอบรายข้อเป็นการจัดสรรตามแผน FR/BRL และ NFR/RTM ให้สมาชิกยืนยันร่วมกัน

| รหัสของผู้ตรวจ | issue ของทีมเรา | ความรุนแรง | ผลการพิจารณาเบื้องต้น | สิ่งที่แก้ใน SRS ฉบับ 1.1 | ผู้แก้ (เสนอ) |
|---|---|---|---|---|---|
| G-01 | [#6](https://github.com/PhacharaChangyouang/AHA-T09/issues/6) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-08.02–03, NFR-07; นับเวลาคลาดเคลื่อนเป็นผิด; เกณฑ์จริง TBD-08 | พชร / ชัยมนัส |
| G-02 | [#7](https://github.com/PhacharaChangyouang/AHA-T09/issues/7) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-03.02, NFR-03; กรอบเวลา TBD-02 | พชร / ชัยมนัส |
| G-03 | [#8](https://github.com/PhacharaChangyouang/AHA-T09/issues/8) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-02; เพดานเวลา/ข้อผิดพลาด TBD-08 | ชัยมนัส |
| G-04 | [#9](https://github.com/PhacharaChangyouang/AHA-T09/issues/9) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-03.06, UC-03; Retry TBD-03 | พชร |
| G-05 | [#10](https://github.com/PhacharaChangyouang/AHA-T09/issues/10) | major | ปรับเอกสารแล้ว | FR-08.04, UI-01 | พชร |
| G-06 | [#11](https://github.com/PhacharaChangyouang/AHA-T09/issues/11) | major | ปรับเอกสารแล้ว | ตาราง 30; TC-06-01–06 | ชัยมนัส |
| G-07 | [#12](https://github.com/PhacharaChangyouang/AHA-T09/issues/12) | minor | ปรับเอกสารแล้ว | UI-01–04, FR-08.02–04 | พชร |
| G-08 | [#13](https://github.com/PhacharaChangyouang/AHA-T09/issues/13) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-03.08, DR-09, SI-01; ต้องตรวจ Production เพิ่ม | พชร |
| G-09 | [#14](https://github.com/PhacharaChangyouang/AHA-T09/issues/14) | major | ปรับเอกสารแล้ว | FR-03.04–05, 07; ตาราง 24 | พชร |
| G-10 | [#15](https://github.com/PhacharaChangyouang/AHA-T09/issues/15) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | ตาราง 32; ชื่อ/วันเป็นข้อเสนอ | พชร / ชัยมนัส |
| G-11 | [#16](https://github.com/PhacharaChangyouang/AHA-T09/issues/16) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-07; ชุดคำสั่ง TBD-04 | ชัยมนัส |
| G-12 | [#17](https://github.com/PhacharaChangyouang/AHA-T09/issues/17) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-08, TC-13; RPO/RTO TBD-06 | ชัยมนัส / พชร |
| G-13 | [#18](https://github.com/PhacharaChangyouang/AHA-T09/issues/18) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-03.01, ตาราง 1; รูปแบบซ้ำ TBD-03 | พชร |
| G-14 | [#19](https://github.com/PhacharaChangyouang/AHA-T09/issues/19) | major | ปรับเอกสารแล้ว | BR-01, BR-03 | พชร |
| G-15 | [#20](https://github.com/PhacharaChangyouang/AHA-T09/issues/20) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-04; เครือข่าย TBD-02 | ชัยมนัส |
| G-16 | [#21](https://github.com/PhacharaChangyouang/AHA-T09/issues/21) | minor | ปรับเอกสารแล้ว | ตาราง 1, BRL-06 | พชร |
| G-17 | [#22](https://github.com/PhacharaChangyouang/AHA-T09/issues/22) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | SI-02, DR-06; ผู้ประมวลผล/การโอน TBD-05 | พชร |
| G-18 | [#23](https://github.com/PhacharaChangyouang/AHA-T09/issues/23) | major | ปรับเอกสารแล้ว | FR-08.02–03, 06 | พชร |
| G-19 | [#24](https://github.com/PhacharaChangyouang/AHA-T09/issues/24) | major | ปรับเอกสารแล้ว | ตาราง 30; TC-02-01–08 | ชัยมนัส |
| G-20 | [#25](https://github.com/PhacharaChangyouang/AHA-T09/issues/25) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-03; อุปกรณ์/เวลา TBD-02/04 | ชัยมนัส |
| G-21 | [#26](https://github.com/PhacharaChangyouang/AHA-T09/issues/26) | critical | ปรับเอกสารแล้ว | NFR-05, NFR-09, TC-14 | ชัยมนัส |
| G-22 | [#27](https://github.com/PhacharaChangyouang/AHA-T09/issues/27) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | FR-08.01, 06; TBD-04/07 | พชร |
| G-23 | [#28](https://github.com/PhacharaChangyouang/AHA-T09/issues/28) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | TBD-04, 07, 08 | พชร / ชัยมนัส |
| G-24 | [#29](https://github.com/PhacharaChangyouang/AHA-T09/issues/29) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-01, UI-04; ยืนยันกับผู้ใช้ TBD-08 | ชัยมนัส |
| G-25 | [#30](https://github.com/PhacharaChangyouang/AHA-T09/issues/30) | critical | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | DR-03, 07–09; ฐานกฎหมาย TBD-05 | พชร |
| G-26 | [#31](https://github.com/PhacharaChangyouang/AHA-T09/issues/31) | major | ปรับเอกสารแล้ว | FR-03.03, NFR-03, ตาราง 1 | พชร / ชัยมนัส |
| G-27 | [#32](https://github.com/PhacharaChangyouang/AHA-T09/issues/32) | major | ปรับเอกสารแล้ว | FR-08.05, UC-08 | พชร |
| G-28 | [#33](https://github.com/PhacharaChangyouang/AHA-T09/issues/33) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | BRL-02, FR-04.01, ภาคผนวก ค; TBD-07 | พชร |
| G-29 | [#34](https://github.com/PhacharaChangyouang/AHA-T09/issues/34) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-06, CON-04–05; TBD-04 | ชัยมนัส |
| G-30 | [#35](https://github.com/PhacharaChangyouang/AHA-T09/issues/35) | minor | ปรับเอกสารแล้ว | ตาราง 1, BRL-01/03/04 | พชร |
| G-31 | [#36](https://github.com/PhacharaChangyouang/AHA-T09/issues/36) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | DEP-02, SI-02, NFR-07; TBD-04/05 | พชร / ชัยมนัส |
| G-32 | [#37](https://github.com/PhacharaChangyouang/AHA-T09/issues/37) | major | ปรับเอกสารแล้ว | หัวข้อ 3.3.5–6 และตาราง 22 | พชร |
| G-33 | [#38](https://github.com/PhacharaChangyouang/AHA-T09/issues/38) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | NFR-03 เฉพาะยา; อัตรายอมรับ TBD-02 | ชัยมนัส |
| G-34 | [#39](https://github.com/PhacharaChangyouang/AHA-T09/issues/39) | major | ปรับเอกสารแล้ว | ตาราง 31ก; ปรับ NFR-01/02 | ชัยมนัส |
| G-35 | [#40](https://github.com/PhacharaChangyouang/AHA-T09/issues/40) | major | ปรับเอกสารแล้ว; มีประเด็นต้องยืนยัน | หัวข้อ 3.2, TBD-08; เสนอคง M | พชร / ชัยมนัส |

## 3. สรุปผล

- ได้รับทั้งหมด: critical 7 / major 25 / minor 3 / รวม 35
- บันทึกแนวทางแก้ใน SRS 1.1 ครบ 35 ข้อ: 14 ข้อระบุการปรับเอกสาร และ 21 ข้อระบุการปรับเอกสารควบคู่กับประเด็นค้าง/ต้องยืนยันเพิ่มเติม; ยังไม่มีข้อที่ทีมยืนยันว่าไม่แก้
- ประเด็นค้างอ้างรหัสในภาคผนวก ก ตาราง 32 มีผู้รับผิดชอบและกำหนดวันที่เสนอ 13 ธันวาคม 2569; ค่าที่ยังไม่ยืนยันไม่ถือเป็นผลทดสอบจริง
- ข้อเพิ่มเติมจากการตรวจร่วมกับ AI: ความไม่ตรงกันของฉบับหน้าปกกับ tag เดิม และความชัดเจนของขอบเขต Academic (Web Push/GPS ปิดจริง); ต้องให้ทีมพิจารณาก่อนนับเป็น defect ใหม่ ไม่รวมใน 35 ข้อ
- การตรวจยืนยันจาก T08: ส่ง [ความเห็นสรุปการแก้](https://github.com/PhacharaChangyouang/AHA-T09/issues/5#issuecomment-7625874744) แล้ว; คง Issue #5 และ #6–#40 เปิดไว้
- ไม่มีการอ้างผลทดสอบ Production เป็นผลทดสอบ Academic

## 4. รอบ AI ตรวจ SRS ของทีมเอง

- AI ที่ใช้: ChatGPT, 11 ธันวาคม 2569
- ขอบเขต: นิยามศัพท์, FR, NFR, BRL, Use Case, RTM และประเด็นค้างใน SRS baseline `srs-v1.0` เทียบกับภาคผนวกของฉบับแก้ โดยไม่ใช้ข้อมูลผู้ป่วยหรือ Secrets
- ข้อจำกัด: เป็นการตรวจซ้ำโดย AI ในบทสนทนาที่เห็นผล T08 แล้ว จึงไม่ใช่ blind inspection อิสระ และยังไม่มีหลักฐานการตัดสินร่วมกันของสมาชิก

| รหัส | ตำแหน่ง | AI ชี้ว่า | ข้อในรายการตรวจ | ตรงกับข้อของทีมผู้ตรวจ | ทีมตัดสิน | เหตุผล | issue หรือประเด็นค้าง |
|---|---|---|---|---|---|---|---|
| AI-01 | FR-08.02–03, NFR-07 | ต้องนับเวลาคลาดเคลื่อนเป็นคำสั่งผิดและยืนยันก่อนบันทึก | Q8,Q12 | G-01,G-11 | เสนอรับ; ต้องให้สมาชิกยืนยัน | ความเสี่ยงเวลายาผิด | #6,#16,TBD-08 |
| AI-02 | FR-03.02–03,NFR-03 | การส่งกับการได้รับต่างกัน ต้องระบุ failure flow และวิธีวัด | Q4,Q7,Q12 | G-02,G-04,G-20,G-26 | เสนอรับ; ต้องให้สมาชิกยืนยัน | Academic ปิด Web Push จริง | #7,#9,#25,#31 |
| AI-03 | NFR และภาคผนวก ก | ขาด requirement การกู้คืนและเกณฑ์ RPO/RTO | Q10,Q12 | G-12 | เสนอรับ; ต้องให้สมาชิกยืนยัน | ความเสี่ยงข้อมูลสูญหาย | #17,TBD-06 |
| AI-04 | SI-02, DR-03, NFR-05 | ระบุข้อมูลที่ส่ง ผู้ประมวลผล อายุข้อมูล และสิทธิ์ | Q15,Q12 | G-17,G-21,G-25 | เสนอรับ; ต้องให้สมาชิกยืนยัน | ข้อมูลสุขภาพต้องจำกัดการใช้ | #22,#26,#30,TBD-05 |
| AI-05 | 3.3, ตาราง 22,30,31 | ขาด UC-03/08 และกรณีทดสอบรายข้อ | Q4,Q13 | G-06,G-19,G-32,G-34 | เสนอรับ; ต้องให้สมาชิกยืนยัน | traceability ไม่ครบ | #11,#24,#37,#39 |
| AI-06 | BRL-02, ภาคผนวก ค | Taken ด้วยตนเองขัดกับสิทธิ์ยืนยันแทนที่ยังไม่กำหนด | Q11 | G-28 | เสนอรับ; ต้องให้สมาชิกยืนยัน | สิทธิ์และความหมายสถานะ | #33,TBD-07 |
| AI-07 | หน้าปก/ประวัติฉบับ | 0.1/0.1.1 ไม่ตรง tag srs-v1.0 | Q9,Q11 | เพิ่มเติม | เสนอรับ; ต้องให้สมาชิกยืนยัน | ตรวจชื่อฉบับให้สอดคล้อง | ภาคผนวก ข/ประวัติฉบับ |
| AI-08 | 2.4,2.6,FR-09.02/04 | ต้องแยก GPS/Push ของ Production จาก Academic | Q4,Q11 | ขยายประเด็น G-29 | เสนอรับ; ต้องให้สมาชิกยืนยัน | ขอบเขตการทดสอบต่างกัน | #34,TBD-04 |

- สรุปรอบตรวจซ้ำ: 8 ประเด็น (7 กลุ่มเกี่ยวข้องกับรายงาน T08, 1 ประเด็นเพิ่มเติม); เป็นข้อเสนอ AI ไม่ใช่ผลการลงมติของทีม
- ตัวอย่างข้อของ T08 ที่ไม่ได้แยกเป็นรายการในตาราง AI นี้: G-16 ความสม่ำเสมอของคำว่าเหตุการณ์ เพราะรอบตรวจซ้ำเน้นความเสี่ยงเชิงพฤติกรรม/ความปลอดภัยและ traceability; ไม่สามารถอ้างว่า AI พลาดในการตรวจแบบอิสระได้ เนื่องจาก AI เห็นรายงาน T08 มาก่อน
