# 📱 EDX-Tracer: ระบบทะเบียนเอกสารอิเล็กทรอนิกส์
## โครงสร้างโครงการพัฒนาระบบฝั่งมือถือ (Mobile Application)

**อ้างอิง:** Software Requirements Specification (SRS-EDX.md)
**บริบทองค์กร:** โรงพยาบาล/หน่วยงานราชการ
**เทคโนโลยีหลัก:** LINE/LIFF, QR Code Scanner, PHP Backend, MySQL Database
**ปลายทาง:** Mobile (Android/iOS) ผ่านแพลตฟอร์ม LINE

---

## 📌 ส่วนหลัก (Key Components)

### 1️⃣ ข้อมูลผู้ใช้งาน (User Personas)
จากข้อกำหนดใน SRS-EDX ระบบรองรับผู้ใช้งาน 3 ประเภท:

| บทบาท | หน้าที่หลัก | ฟีเจอร์ที่ใช้ |
|------|-----------|-----------|
| **เจ้าหน้าที่สารบรรณ/ธุรการ** | ลงทะเบียนเอกสาร, สร้าง QR code, ติดตามสถานะ | Dashboard, ฟอร์มลงทะเบียน, รายงานสถานะ, สแกน QR |
| **ผู้รับ/ผู้ส่งเอกสาร** | บันทึกการรับ/ส่ง, ติดตามเอกสาร | สแกน QR, ดูประวัติ, ดูสถานะปัจจุบัน |
| **ผู้บริหาร/ผู้ดูแลระบบ** | บริหารจัดการผู้ใช้, ตรวจสอบ compliance, ดูรายงานสรุป | Dashboard สรุป, รายงานเชิงลึก, จัดการสิทธิ์ |

---

## 🏗️ โครงสร้างระบบฝั่งมือถือ (Mobile Architecture)

### 2️⃣ ชั้นการนำเสนอ (Presentation Layer)
**เทคโนโลยี:** LINE/LIFF (Lightweight IAA Framework)

#### หน้าจอหลัก (Primary Screens)
1. **Dashboard/Home Screen**
   - สรุปสถานะเอกสาร
   - จำนวนเอกสารค้าง, สูญหาย, ถึงปลายทาง
   - เมนูนำทางหลัก

2. **QR Scanner Screen**
   - กลอง/สแกน QR code ของเอกสาร
   - ส่วนอินพุท: QR code, ผู้ดำเนินการ, เวลา
   - บันทึกสถานะการส่ง/รับ

3. **Document Registration Form Screen** (สำหรับเจ้าหน้าที่)
   - ช่องกรอกข้อมูล: ชื่อเอกสาร, ประเภท, ผู้ส่ง, ผู้รับ, หมายเลขอ้างอิง
   - ปุ่มบันทึก, ปุ่มสร้าง QR code
   - ส่วนแสดงผล: QR code ที่สร้าง

4. **Document Status Report Screen**
   - ตัวกรอง: วันที่, สถานะ, ผู้รับผิดชอบ
   - รายการเอกสาร: รหัส, ชื่อ, สถานะปัจจุบัน, ผู้รับผิดชอบ
   - ดูรายละเอียด/ประวัติเดินทาง

5. **Document Details Screen**
   - ข้อมูลเอกสารทั้งหมด
   - ประวัติการเปลี่ยนสถานะ (Timeline)
   - ผู้รับผิดชอบในแต่ละขั้นตอน

6. **User Profile/Settings Screen** (สำหรับผู้ดูแลระบบ)
   - จัดการผู้ใช้, กำหนดสิทธิ์
   - ข้อมูลส่วนตัวผู้ใช้

### 3️⃣ ชั้นสูตรสัญญา (API/Business Logic Layer)

**Endpoints ที่ต้องพัฒนา (Backend PHP APIs):**

| HTTP Method | Endpoint | ฟังก์ชัน | Input | Output |
|-------------|----------|--------|-------|--------|
| POST | `/api/documents/register` | ลงทะเบียนเอกสารใหม่ | Title, Type, Sender, Receiver, RefNo | DocumentID, QRCode |
| POST | `/api/documents/qr/generate` | สร้าง QR code | DocumentID | QRCode Image |
| POST | `/api/status/record` | บันทึกสถานะ (สแกน QR) | DocumentID, Status, ActionBy, Timestamp | StatusID, Success |
| GET | `/api/documents/{id}` | ดูรายละเอียดเอกสาร | DocumentID | Document Data |
| GET | `/api/documents/list` | ดึงรายการเอกสาร | Filters (Date, Status, etc) | Document List |
| GET | `/api/documents/{id}/history` | ดูประวัติเดินทาง | DocumentID | Status History Timeline |
| GET | `/api/reports/summary` | รายงานสรุปสถานะ | Filters (Date, Status) | Summary Report |
| POST | `/api/users/create` | เพิ่มผู้ใช้ (Admin) | Name, Department, Role | UserID |
| GET | `/api/users/{id}` | ดึงข้อมูลผู้ใช้ | UserID | User Data |
| POST | `/api/auth/login` | เข้าสู่ระบบ | Username, Password | Token, UserData |
| POST | `/api/auth/logout` | ออกจากระบบ | Token | Success |

### 4️⃣ ชั้นข้อมูล (Data Layer)

**ฐานข้อมูล MySQL - ตารางข้อมูลหลัก:**

#### documents (ข้อมูลทะเบียนเอกสาร)
```sql
- document_id (PK, Auto-increment)
- title (VARCHAR)
- description (TEXT)
- type_id (FK → document_type)
- sender_id (FK → users)
- receiver_id (FK → users)
- reference_no (VARCHAR, Unique)
- qr_code (VARCHAR) -- เก็บ QR code data/path
- created_at (DATETIME)
- updated_at (DATETIME)
```

#### document_status (ประวัติสถานะเอกสาร)
```sql
- status_id (PK, Auto-increment)
- document_id (FK → documents)
- status (ENUM: 'ส่ง', 'รับ', 'ค้าง', 'สูญหาย', 'ถึงปลายทาง')
- action_by (FK → users)
- action_time (DATETIME)
- notes (TEXT)
```

#### users (ข้อมูลผู้ใช้ระบบ)
```sql
- user_id (PK, Auto-increment)
- name (VARCHAR)
- department (VARCHAR)
- role_id (FK → roles)
- email (VARCHAR, Unique)
- phone (VARCHAR)
- username (VARCHAR, Unique)
- password (VARCHAR, Hashed)
- created_at (DATETIME)
- updated_at (DATETIME)
```

#### roles (บทบาท/สิทธิ์)
```sql
- role_id (PK, Auto-increment)
- role_name (ENUM: 'admin', 'staff', 'receiver')
- permissions (JSON) -- เก็บรายละเอียดสิทธิ์
```

#### document_type (ประเภทเอกสาร)
```sql
- type_id (PK, Auto-increment)
- type_name (VARCHAR)
- description (TEXT)
```

---

## 📋 ขั้นตอนการพัฒนา (Development Phases)

### **Phase 1: วางรากฐาน (Foundation - Week 1-2)**

#### 1.1 ตั้งค่าสภาพแวดล้อมพัฒนา
- [ ] ติดตั้ง PHP 7.4+ / 8.x
- [ ] ติดตั้ง MySQL 5.7+
- [ ] ติดตั้ง LINE Developers account สำหรับ LIFF
- [ ] ตั้งค่า LINE Channel สำหรับบอท/LIFF App
- [ ] ตั้งค่า Web Server (Apache/Nginx)

#### 1.2 สร้างโครงสร้างฐานข้อมูล
- [ ] สร้าง Database: `edx_tracer`
- [ ] สร้าง Migration scripts สำหรับตาราง:
  - `documents`
  - `document_status`
  - `users`
  - `roles`
  - `document_type`
- [ ] สร้าง Seed data (ข้อมูลตั้งต้น)
  - ประเภทเอกสาร (หนังสือจัดซื้อจัดจ้าง, หนังสือส่งตัวอักษร, ฯลฯ)
  - บทบาท/สิทธิ์ (admin, staff, receiver)

#### 1.3 ตั้งค่าโครงการ Backend
- [ ] สร้างโฟลเดอร์โครงสร้าง:
  ```
  /backend
    /src
      /config       -- การตั้งค่าฐานข้อมูล, LINE API
      /api          -- API endpoints
      /models       -- Database models
      /controllers  -- Business logic
      /middleware   -- Authentication, Authorization
      /utils        -- Helper functions, QR generation
    /public
      /index.php    -- Entry point
    /tests
      /unit         -- Unit tests
    /docs
      /api          -- API documentation
  ```
- [ ] ติดตั้ง PHP dependencies (Composer):
  - `phpqrcode` หรือ `phpmailer` สำหรับ QR code
  - `jwt` สำหรับ Token authentication
  - `php-line-bot-sdk` สำหรับ LINE API

#### 1.4 ตั้งค่า Frontend (LIFF/Mobile Web)
- [ ] สร้างโฟลเดอร์โครงสร้าง:
  ```
  /frontend
    /public
      /index.html         -- HTML entry point
      /manifest.json      -- PWA manifest
    /src
      /assets             -- รูปภาพ, ไอคอน, ฟอนต์
      /components         -- UI components
      /pages              -- หน้าจอแต่ละหน้า
      /services           -- API integration
      /utils              -- Helper functions
      /styles             -- CSS/SCSS
    /package.json
  ```
- [ ] ติดตั้ง Frontend dependencies:
  - `html5-qrcode` สำหรับสแกน QR code
  - `axios` สำหรับ HTTP requests
  - `line-liff-sdk` สำหรับ LIFF integration
  - `bootstrap` หรือ `tailwindcss` สำหรับ UI framework

---

### **Phase 2: พัฒนา API Backend (Week 3-4)**

#### 2.1 API Authentication & Authorization
- [ ] สร้าง Endpoint: `POST /api/auth/login`
  - Input: username, password
  - Output: JWT token, user role
  - ตรวจสอบสิทธิ์ตามตาราง `users` และ `roles`
- [ ] สร้าง Middleware: ตรวจสอบ Token ในทุก API
- [ ] สร้าง Endpoint: `POST /api/auth/logout`

#### 2.2 API ลงทะเบียนเอกสาร (Document Registration)
- [ ] สร้าง Endpoint: `POST /api/documents/register`
  - Input: title, description, type_id, sender_id, receiver_id, reference_no
  - Validation: ตรวจสอบฟิลด์ที่จำเป็น, reference_no ไม่ซ้ำ
  - Output: document_id, qr_code_data
  - บันทึกลงตาราง `documents`
- [ ] สร้าง Endpoint: `POST /api/documents/qr/generate`
  - Input: document_id
  - Output: QR code image (Base64 หรือ file path)
  - เก็บ QR code ลงตาราง `documents.qr_code`

#### 2.3 API ดึงข้อมูลเอกสาร (Document Retrieval)
- [ ] สร้าง Endpoint: `GET /api/documents/{id}`
  - Input: document_id
  - Output: ข้อมูลเอกสารทั้งหมด (from `documents` table)
- [ ] สร้าง Endpoint: `GET /api/documents/list`
  - Input: Filters (status, date_from, date_to, sender_id, etc.)
  - Output: รายการเอกสารแบบ paginated
  - Query: JOIN กับ `document_status`, `users`, `document_type`

#### 2.4 API บันทึกสถานะ (Status Recording)
- [ ] สร้าง Endpoint: `POST /api/status/record`
  - Input: document_id, status, action_by (user_id), notes (optional)
  - Validation: ตรวจสอบ document_id มีอยู่, user_id มีอยู่
  - Output: status_id, success message
  - บันทึกลงตาราง `document_status`
  - Update `documents.updated_at`

#### 2.5 API ประวัติเดินทาง (Status History)
- [ ] สร้าง Endpoint: `GET /api/documents/{id}/history`
  - Input: document_id
  - Output: รายการสถานะทั้งหมด (Timeline)
  - Query: SELECT FROM `document_status` WHERE document_id = ? ORDER BY action_time DESC
  - JOIN กับ `users` เพื่อแสดงชื่อผู้ดำเนินการ

#### 2.6 API รายงาน (Reports)
- [ ] สร้าง Endpoint: `GET /api/reports/summary`
  - Input: Filters (date_from, date_to, status)
  - Output: สรุปสถานะ (จำนวนเอกสาร: ส่ง, รับ, ค้าง, สูญหาย, ถึงปลายทาง)
  - Query: COUNT GROUP BY status
- [ ] สร้าง Endpoint: `GET /api/reports/pending`
  - Output: เอกสารที่ค้าง (status = 'ค้าง')
- [ ] สร้าง Endpoint: `GET /api/reports/lost`
  - Output: เอกสารที่สูญหาย (status = 'สูญหาย')

#### 2.7 API จัดการผู้ใช้ (User Management) - สำหรับ Admin
- [ ] สร้าง Endpoint: `POST /api/users/create`
  - Input: name, department, email, phone, username, password, role_id
  - Validation: email/username ไม่ซ้ำ, password complexity
  - Output: user_id
  - Hash password ก่อนบันทึกลง DB
- [ ] สร้าง Endpoint: `GET /api/users/{id}`
  - Input: user_id
  - Output: ข้อมูลผู้ใช้
- [ ] สร้าง Endpoint: `PUT /api/users/{id}`
  - Input: name, department, role_id, etc.
  - Output: success message
- [ ] สร้าง Endpoint: `DELETE /api/users/{id}`
  - Soft delete (flag `deleted_at`)

---

### **Phase 3: พัฒนา Frontend Mobile (Week 5-6)**

#### 3.1 ตั้งค่า LIFF Integration
- [ ] เขียน JavaScript initialization สำหรับ LIFF SDK
- [ ] ตั้งค่า LIFF context (User ID, Display Name)
- [ ] ทำการ Authentication กับ Backend โดยใช้ LINE Token

#### 3.2 หน้า Dashboard/Home
- [ ] สร้าง UI Layout:
  - Header: ชื่อแอป, ปุ่มออกจากระบบ
  - Body: สรุปสถานะเอกสาร (summary cards)
  - Footer/Navigation: เมนูหลัก (Scan, Register, Reports, Profile)
- [ ] Integration API:
  - Call `GET /api/reports/summary` เพื่อดึงข้อมูลสรุป
  - แสดงจำนวนเอกสาร: ส่ง, รับ, ค้าง, สูญหาย, ถึงปลายทาง

#### 3.3 หน้าสแกน QR (Scanner)
- [ ] สร้าง UI:
  - พื้นที่แสดงกล้อง/สแกน QR
  - ช่องแสดงผลเอกสารที่สแกน
  - ปุ่มบันทึกสถานะ
- [ ] Integration QR Scanner:
  - ใช้ `html5-qrcode` library
  - เมื่อสแกนสำเร็จ ดึง document_id จาก QR code
- [ ] Integration API:
  - Call `GET /api/documents/{id}` เพื่อดึงข้อมูลเอกสาร
  - เลือกสถานะ (ส่ง/รับ)
  - Call `POST /api/status/record` เพื่อบันทึกสถานะ
  - แสดงข้อความสำเร็จ/ล้มเหลว

#### 3.4 หน้าลงทะเบียนเอกสาร (Registration Form)
- [ ] สร้าง UI:
  - ฟอร์มกรอกข้อมูล: ชื่อ, ประเภท (Dropdown), ผู้ส่ง (Dropdown), ผู้รับ (Dropdown), หมายเลขอ้างอิง
  - ปุ่มบันทึก, ปุ่มล้างฟอร์ม
  - ส่วนแสดง QR code ที่สร้าง
- [ ] Form Validation:
  - ตรวจสอบฟิลด์ที่จำเป็น
  - แสดง Error messages
- [ ] Integration API:
  - Call `POST /api/documents/register` เพื่อลงทะเบียน
  - Call `POST /api/documents/qr/generate` เพื่อสร้าง QR code
  - แสดง QR code ที่สร้าง (ให้ผู้ใช้พิมพ์/ดาวน์โหลด)

#### 3.5 หน้ารายงานสถานะ (Document Status Report)
- [ ] สร้าง UI:
  - Filters: วันที่ (Date picker), สถานะ (Dropdown), ผู้รับผิดชอบ (Dropdown)
  - รายการเอกสาร: รหัส, ชื่อ, สถานะ, ผู้รับผิดชอบ, วันที่อัปเดต
  - ปุ่มดูรายละเอียด/ประวัติ
- [ ] Integration API:
  - Call `GET /api/documents/list` กับ filters
  - แสดงรายการ paginated
  - เมื่อคลิกรายการ: ไปหน้า Document Details

#### 3.6 หน้ารายละเอียดเอกสาร (Document Details)
- [ ] สร้าง UI:
  - ข้อมูลเอกสาร: รหัส, ชื่อ, ประเภท, ผู้ส่ง, ผู้รับ, หมายเลขอ้างอิง, วันสร้าง
  - Timeline ประวัติเปลี่ยนสถานะ: ช่วงเวลา, สถานะ, ผู้ดำเนินการ, หมายเหตุ
  - ปุ่มกลับไปยังรายงาน
- [ ] Integration API:
  - Call `GET /api/documents/{id}` เพื่อดึงข้อมูลเอกสาร
  - Call `GET /api/documents/{id}/history` เพื่อดึงประวัติ
  - แสดงทั้ง Timeline

#### 3.7 หน้าโปรไฟล์ผู้ใช้ (Profile/Settings)
- [ ] สร้าง UI:
  - แสดงข้อมูลผู้ใช้: ชื่อ, หน่วยงาน, บทบาท, อีเมล, เบอร์โทร
  - ปุ่มแก้ไขข้อมูล (สำหรับ Admin)
  - ปุ่มออกจากระบบ
- [ ] Integration API:
  - Call `GET /api/users/{id}` เพื่อดึงข้อมูลผู้ใช้
  - สำหรับ Admin: Call `POST /api/users/create` / `PUT /api/users/{id}` สำหรับจัดการผู้ใช้

---

### **Phase 4: ทดสอบและ QA (Week 7)**

#### 4.1 Unit Testing (Backend)
- [ ] ทดสอบ Authentication & Authorization
- [ ] ทดสอบ Document Registration API
- [ ] ทดสอบ QR Code Generation
- [ ] ทดสอบ Status Recording
- [ ] ทดสอบ Reports API
- [ ] ทดสอบ Validation/Error handling

#### 4.2 Integration Testing (Frontend-Backend)
- [ ] ทดสอบ QR Scanner functionality
- [ ] ทดสอบ Form submission
- [ ] ทดสอบ Data retrieval
- [ ] ทดสอบ Status updates

#### 4.3 User Acceptance Testing (UAT)
- [ ] ทดสอบกับเจ้าหน้าที่สารบรรณจริง
- [ ] ทดสอบใน LINE app (Desktop/Mobile)
- [ ] ปรับแต่ง UI/UX ตามคำแนะนำ

#### 4.4 Performance & Security Testing
- [ ] ทดสอบ Response time (target < 2s)
- [ ] ทดสอบ Load test (จำนวนผู้ใช้พร้อมกัน)
- [ ] ทดสอบ Security: SQL injection, XSS, CSRF
- [ ] ทดสอบ Data Encryption
- [ ] ตรวจสอบ Audit Trail logging

#### 4.5 Compliance Verification
- [ ] ตรวจสอบ PDPA compliance (ข้อมูลส่วนบุคคล)
- [ ] ตรวจสอบ พรบ.ไซเบอร์ 2562 compliance

---

### **Phase 5: Deployment & Maintenance (Week 8+)**

#### 5.1 Deployment
- [ ] Deploy Backend ไปยัง Production Server
- [ ] Deploy Frontend (LIFF) ไปยัง LINE Developers Console
- [ ] ตั้งค่า SSL/HTTPS
- [ ] ตั้งค่า Backup & Recovery plan

#### 5.2 Post-Launch Support
- [ ] Monitor System Performance
- [ ] Fix Bugs/Issues from UAT
- [ ] Train users
- [ ] Documentation handover

#### 5.3 Maintenance & Enhancement
- [ ] Regular backups
- [ ] Security patches
- [ ] Performance optimization
- [ ] Feature enhancements (ขั้นตอนที่สอง)

---

## 🛠️ เครื่องมือและเทคโนโลยี (Technology Stack)

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | HTML5, CSS3, JavaScript | UI/UX ฝั่ง Mobile |
| **Mobile Framework** | LINE LIFF SDK | Integration with LINE Platform |
| **QR Scanner** | html5-qrcode | Scanning QR codes on mobile |
| **Backend API** | PHP 7.4+ | API endpoints |
| **Database** | MySQL 5.7+ | Data storage |
| **Authentication** | JWT | Token-based auth |
| **QR Generation** | phpqrcode / endroid/qr-code | Generate QR codes |
| **HTTP Client** | Axios | Frontend-Backend communication |
| **Testing** | PHPUnit, Jest | Unit/Integration testing |
| **Version Control** | Git | Code management |
| **Deployment** | Docker, Linux Server | Production environment |

---

## 📖 เอกสารที่เกี่ยวข้อง

- **SRS-EDX.md** - Software Requirements Specification
- **API Documentation** - จะสร้างใน Postman/Swagger
- **Database Schema** - DDL scripts
- **UI/UX Mockups** - DrawIO diagrams
- **User Manual** - คู่มือการใช้งาน
- **Admin Guide** - คู่มือผู้ดูแลระบบ

---

## ✅ Checklist ก่อน Launch

- [ ] ทุก API endpoints ทำงานถูกต้อง
- [ ] QR Scanner สแกนได้สำเร็จ
- [ ] Status Recording บันทึกข้อมูลถูกต้อง
- [ ] Reports แสดงข้อมูลถูกต้อง
- [ ] Authentication/Authorization ทำงาน
- [ ] Mobile UI responsive บนทุกขนาด
- [ ] Performance < 2 seconds
- [ ] Security testing passed
- [ ] Compliance verified
- [ ] User training completed
- [ ] Documentation finalized
- [ ] Backup system configured

---

**Last Updated:** December 2024
**Version:** 1.0
**Reference:** SRS-EDX.md