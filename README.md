# Budget Approve

เว็บแอปพลิเคชันต้นแบบสำหรับระบบขอเบิกและอนุมัติงบประมาณออนไลน์ พัฒนาขึ้นเพื่อช่วยลดภาระงานเอกสารของฝ่ายบัญชี โดยเปลี่ยนจากการยื่นเอกสารกระดาษจำนวนมากมาเป็นการส่งคำขอ ตรวจสอบ อนุมัติ และทำจ่ายผ่านหน้าเว็บแทน

> **Live Demo:** [https://budget-approve.vercel.app/](https://budget-approve.vercel.app/)  
> **หมายเหตุ:** ข้อมูลทั้งหมดในเวอร์ชันนี้จัดเก็บใน `localStorage` ของเบราว์เซอร์ (สามารถสมัครใช้งานใหม่หรือใช้บัญชีทดลองด้านล่างได้)

## บัญชีทดลอง (Demo Accounts)

| Username | Password | Role | หมายเหตุ |
| :--- | :--- | :--- | :--- |
| `somsi` | `pass` | `employee` | พนักงานทั่วไป (ขอเบิกได้อย่างเดียว) |
| `somchai` | `pass` | `HEAD` | หัวหน้าแผนก |
| `wanida` | `pass` | `DIRECTOR` | หัวหน้าฝ่าย |
| `thanakorn` | `pass` | `MANAGING_DIRECTOR` | กรรมการผู้จัดการ |
| `kanya` | `pass` | `ACCOUNTANT` | `admin: true` (จัดการงบประมาณได้) |
| `nattaya` | `pass` | `ACCOUNTANT` | `admin: false` |
| `preecha` | `pass` | `FINANCE` | การเงิน (ดำเนินการทำจ่าย) |

## บทบาทผู้ใช้งาน (Roles & Permissions)
ทุกคนในระบบสามารถส่งคำขอเบิกงบประมาณได้ แต่สิทธิ์การอนุมัติจะจำกัดตามตำแหน่ง (**พนักงานทั่วไปไม่สามารถอนุมัติได้**):
- **Employee:** ยื่นคำขอเบิกงบประมาณ และตรวจสอบรายการคำขอของตนเอง
- **Head / Director / Managing Director:** ยื่นคำขอ, ตรวจสอบฟอร์ม และกดอนุมัติตามลำดับขั้น
- **Accountant / Finance:** ยื่นคำขอ, ตรวจสอบฟอร์ม, กดอนุมัติ, กดทำจ่าย และจัดการงบประมาณ

## ฟีเจอร์หลัก
- [x] **ระบบสมัครสมาชิกและเข้าสู่ระบบ (Login / Register)**
- [x] **ส่งคำขอเบิกงบประมาณ:** กรอกฟอร์มขออนุมัติผ่านหน้าเว็บแทนเอกสารกระดาษ
- [x] **ตรวจสอบและอนุมัติคำขอ:** ดูรายละเอียดฟอร์มที่ขอเบิกและกดอนุมัติตามสิทธิ์
- [x] **ดำเนินการทำจ่าย:** บันทึกสถานะการทำจ่ายสำหรับคำขอที่ผ่านการอนุมัติแล้ว
- [x] **ตั้งค่างบประมาณ:** กำหนดและจัดการงบประมาณแยกตามแต่ละแผนกและแต่ละฝ่าย

## เทคโนโลยีที่ใช้
- **Framework:** Next.js
- **Styling & UI:** Tailwind CSS, TailGrids
- **Data Storage:** Browser `localStorage`

## ขอบเขตงานและข้อจำกัด
- เป็น Frontend Prototype สำหรับรายวิชามหาวิทยาลัย จัดเก็บข้อมูลใน `localStorage` (ยังไม่ได้เชื่อมต่อ Backend / Database / API จริง)
- **ส่วนที่รับผิดชอบหลัก:** หน้า Login / Register และหน้าตั้งค่างบประมาณ (Manage Budget) โดยใช้ TailGrids ช่วยขึ้นโครง UI และใช้เครื่องมือ AI ช่วยในการเขียนโค้ดบางส่วน

## วิธีรันโปรเจกต์บนเครื่อง (Local Development)

```bash
# 1. ติดตั้ง Dependencies
npm install

# 2. รัน Development Server
npm run dev
```

## เข้าสู่ระบบ:
<img width="1920" height="916" alt="image" src="https://github.com/user-attachments/assets/e9ca8936-ec73-44fd-9f09-1b41da83f889" />

## สมัครสมาชิค:
<img width="1914" height="915" alt="image" src="https://github.com/user-attachments/assets/bc8bcc4a-4d1e-4b0a-bc0f-8e0d38fc38f4" />

## สร้างคำขอ:
<img width="1907" height="915" alt="image" src="https://github.com/user-attachments/assets/7a5e9771-da81-4aaf-a7e0-f5e68e1cb656" />

## หัวหน้าตรวจสอบและอนุมัติคำขอ:
<img width="1909" height="921" alt="image" src="https://github.com/user-attachments/assets/d2b025dc-d3de-4130-b7e9-b31268564797" />

## บัญชีตรวจสอบและอนุมัติคำขอ:
<img width="1902" height="916" alt="image" src="https://github.com/user-attachments/assets/512ceefc-e0eb-459f-8af8-9aceeb9e082d" />

## การเงินตรวจสอบและทำจ่าย:
<img width="1920" height="910" alt="image" src="https://github.com/user-attachments/assets/a903faa0-7993-4c4b-9664-3376a1b845aa" />

## จัดการงบประมาณ:
<img width="1909" height="921" alt="image" src="https://github.com/user-attachments/assets/77411c93-8f4e-4c71-8086-162a18d881c6" />



