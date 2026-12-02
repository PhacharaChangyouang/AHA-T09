# Backend Services

บริการหลังบ้านของ AHA-T09 ใช้ PostgreSQL แยกตามบริการและรันร่วมกันผ่าน [Docker Compose](../docker-compose.yml)

| บริการ | หน้าที่ | พอร์ตในเครื่อง |
| --- | --- | --- |
| [Auth](auth-service) | บัญชี เซสชัน และความสัมพันธ์ระหว่างผู้สูงอายุกับผู้ดูแล | `3001` |
| [Reminder](reminder-service) | ตารางยา การบันทึกการรับประทานยา และข้อมูลสำหรับผู้ดูแล | `3002` |
| [Notification](notification-service) | รายการแจ้งเตือนและการบันทึกคำขอ SOS ในฉบับรายวิชา | `3003` |

[OpenAPI](../docs/design/openapi.yaml) ระบุสัญญาของเส้นทางหลักผ่าน Gateway ที่ **http://localhost:8080** การตั้งค่าและวิธีเริ่มบริการอยู่ใน [README หน้าแรก](../README.md#วิธีรันในเครื่อง)
