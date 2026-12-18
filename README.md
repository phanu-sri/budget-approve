# Budget Approve

เว็บแอปพลิเคชันต้นแบบสำหรับระบบขอเบิกและอนุมัติงบประมาณออนไลน์ พัฒนาขึ้นเพื่อช่วยลดภาระงานเอกสารของฝ่ายบัญชี โดยเปลี่ยนจากการยื่นเอกสารกระดาษจำนวนมากมาเป็นการส่งคำขอ ตรวจสอบ อนุมัติ และทำจ่ายผ่านหน้าเว็บแทน

> **Live Demo:** `https://budget-approve.vercel.app/`
> **หมายเหตุ:** ข้อมูลทั้งหมดในเวอร์ชันนี้จัดเก็บใน `localStorage` ของเบราว์เซอร์ (สามารถสมัครใช้งานหรือทดสอบตามบัญชีที่ระบุได้)
> **บัญชีทดลอง:**
  - username: somsi password: pass role: employee
  - username: somchai password: pass role: HEAD
  - username: wanida password: pass role: DIRECTOR
  - username: thanakorn password: pass role: MANAGING_DIRECTOR
  - username: kanya password: pass role: ACCOUNTANT admin: true
  - username: nattaya password: pass role: ACCOUNTANT admin: false
  - username: preecha password: pass role: FINANCE
  

## บทบาทผู้ใช้งาน (Roles & Permissions)
ทุกคนในระบบสามารถส่งคำขอเบิกงบประมาณได้ แต่สิทธิ์การอนุมัติจะจำกัดตามตำแหน่ง (**พนักงานทั่วไปไม่สามารถอนุมัติได้**):
- **พนักงาน (Employee):** ยื่นคำขอเบิกงบประมาณ และตรวจสอบรายการคำขอของตนเอง
- **หัวหน้าแผนก / หัวหน้าฝ่าย:** ยื่นคำขอ, ตรวจสอบฟอร์ม และกดอนุมัติ
- **บัญชี / การเงิน:** ยื่นคำขอ, ตรวจสอบฟอร์ม, กดอนุมัติ, กดทำจ่าย และจัดการงบประมาณ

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

## วิธีรันโปรเจกต์บนเครื่อง (Local Development)

```bash
# 1. ติดตั้ง Dependencies
npm install

# 2. รัน Development Server
npm run dev
```

## Login Page:
`<img width="1920" height="916" alt="image" src="https://github.com/user-attachments/assets/e9ca8936-ec73-44fd-9f09-1b41da83f889" />`

## Register Page:
`<img width="1914" height="915" alt="image" src="https://github.com/user-attachments/assets/bc8bcc4a-4d1e-4b0a-bc0f-8e0d38fc38f4" />`

## Manage Budget:
`<img width="1909" height="921" alt="image" src="https://github.com/user-attachments/assets/77411c93-8f4e-4c71-8086-162a18d881c6" />`



