# คู่มือการติดตั้ง Paperless-ngx บน Windows 11 Pro
### สำหรับระบบจัดเก็บและค้นหาหนังสือเวียนราชการ (ใช้งานภายในหน่วยงาน)

**เวอร์ชันคู่มือ:** 1.0
**Paperless-ngx เวอร์ชันที่อ้างอิง:** 2.x
**ระบบปฏิบัติการ:** Windows 11 Pro
**รูปแบบการติดตั้ง:** Docker Desktop (แนะนำที่สุดสำหรับ Windows)

---

## สารบัญ

1. [ภาพรวมและสถาปัตยกรรมระบบ](#1-ภาพรวมและสถาปัตยกรรมระบบ)
2. [สิ่งที่ต้องเตรียมก่อนติดตั้ง](#2-สิ่งที่ต้องเตรียมก่อนติดตั้ง)
3. [ขั้นตอนที่ 1: ติดตั้ง Docker Desktop](#3-ขั้นตอนที่-1-ติดตั้ง-docker-desktop)
4. [ขั้นตอนที่ 2: เตรียมโฟลเดอร์โครงการ](#4-ขั้นตอนที่-2-เตรียมโฟลเดอร์โครงการ)
5. [ขั้นตอนที่ 3: ดาวน์โหลดไฟล์ Configuration](#5-ขั้นตอนที่-3-ดาวน์โหลดไฟล์-configuration)
6. [ขั้นตอนที่ 4: ตั้งค่าไฟล์ .env](#6-ขั้นตอนที่-4-ตั้งค่าไฟล์-env)
7. [ขั้นตอนที่ 5: ตั้งค่า OCR ภาษาไทย](#7-ขั้นตอนที่-5-ตั้งค่า-ocr-ภาษาไทย)
8. [ขั้นตอนที่ 6: เริ่มการติดตั้งระบบ](#8-ขั้นตอนที่-6-เริ่มการติดตั้งระบบ)
9. [ขั้นตอนที่ 7: สร้างผู้ดูแลระบบ (Superuser)](#9-ขั้นตอนที่-7-สร้างผู้ดูแลระบบ-superuser)
10. [ขั้นตอนที่ 8: เข้าใช้งานระบบครั้งแรก](#10-ขั้นตอนที่-8-เข้าใช้งานระบบครั้งแรก)
11. [ขั้นตอนที่ 9: เปิดให้เครื่องอื่นในวง LAN เข้าถึงได้](#11-ขั้นตอนที่-9-เปิดให้เครื่องอื่นในวง-lan-เข้าถึงได้)
12. [การตั้งค่าหลังติดตั้ง (แนะนำสำหรับหนังสือเวียนราชการ)](#12-การตั้งค่าหลังติดตั้ง)
13. [การสำรองข้อมูล (Backup)](#13-การสำรองข้อมูล-backup)
14. [การแก้ปัญหาที่พบบ่อย](#14-การแก้ปัญหาที่พบบ่อย)
15. [คำสั่งที่ใช้บ่อย (Cheat Sheet)](#15-คำสั่งที่ใช้บ่อย-cheat-sheet)

---

## 1. ภาพรวมและสถาปัตยกรรมระบบ

Paperless-ngx ทำงานผ่าน **Docker** ซึ่งเป็นเทคโนโลยีที่จำลองสภาพแวดล้อมขนาดเล็กให้โปรแกรมรันได้โดยไม่ต้องติดตั้งทุกอย่างลงเครื่องจริงโดยตรง ระบบจะประกอบด้วย "containers" (เหมือนกล่องโปรแกรมแยกส่วน) ทำงานร่วมกัน ดังภาพ:

![สถาปัตยกรรมระบบ Paperless-ngx บน Windows 11](./assets/paperless-ngx-architecture.svg)

จากภาพ ระบบมีโครงสร้างเป็นชั้นๆ ดังนี้: เครื่อง **Windows 11 Pro** เป็นเครื่องแม่ที่ติดตั้ง **Docker Desktop** ไว้ภายใน ซึ่งจัดการ Container ทั้ง 3 ตัวให้ทำงานร่วมกัน

**ส่วนประกอบหลัก:**

| Container | หน้าที่ |
|---|---|
| `webserver` | เว็บแอปพลิเคชันหลักที่ใช้งานผ่านเบราว์เซอร์ |
| `db` (PostgreSQL) | เก็บข้อมูล metadata เช่น Tag, ชื่อเรื่อง, วันที่ |
| `broker` (Redis) | จัดการคิวงาน OCR และงานเบื้องหลัง |
| `gotenberg` *(ตัวเลือก)* | แปลงไฟล์ Office เป็น PDF |
| `tika` *(ตัวเลือก)* | ดึงข้อมูลจากไฟล์ Office |

> **หมายเหตุ:** เอกสารจริง (PDF) จะถูกเก็บไว้ในโฟลเดอร์บนเครื่อง Windows ของคุณ ไม่ได้เก็บอยู่ "ในตัว Docker" เท่านั้น ดังนั้นสามารถ Backup และเข้าถึงไฟล์ได้โดยตรง

---

## 2. สิ่งที่ต้องเตรียมก่อนติดตั้ง

### 2.1 ข้อกำหนดของเครื่อง (Hardware)

| รายการ | ขั้นต่ำ | แนะนำ |
|---|---|---|
| CPU | 2 cores | 4 cores ขึ้นไป (OCR ใช้ CPU มาก) |
| RAM | 4 GB | 8 GB ขึ้นไป |
| พื้นที่จัดเก็บ | 50 GB | 100 GB+ (ขึ้นกับปริมาณเอกสาร) |
| ระบบปฏิบัติการ | Windows 11 Pro | Windows 11 Pro (รองรับ Hyper-V/WSL2) |

### 2.2 ซอฟต์แวร์ที่ต้องติดตั้งก่อน

- [ ] **Docker Desktop for Windows** (จะติดตั้งในขั้นตอนที่ 1)
- [ ] **WSL2** (Windows Subsystem for Linux 2) — Docker Desktop จะติดตั้งให้อัตโนมัติ
- [ ] สิทธิ์ **Administrator** บนเครื่อง Windows

### 2.3 ตรวจสอบ Virtualization เปิดอยู่หรือไม่

Docker Desktop บน Windows ต้องใช้ฟีเจอร์ Virtualization ของ CPU ตรวจสอบได้ดังนี้:

1. กด `Ctrl + Shift + Esc` เปิด Task Manager
2. ไปที่แท็บ **Performance** → เลือก **CPU**
3. ดูที่ช่อง **Virtualization** ต้องแสดงว่า **Enabled**

> ⚠️ ถ้าแสดง **Disabled** ต้องเข้าไปเปิดใน BIOS/UEFI ของเครื่องก่อน (ปรึกษาฝ่าย IT หรือผู้ผลิตเมนบอร์ด)

---

## 3. ขั้นตอนที่ 1: ติดตั้ง Docker Desktop

### 3.1 ดาวน์โหลด

1. เปิดเบราว์เซอร์ไปที่: `https://www.docker.com/products/docker-desktop/`
2. คลิกปุ่ม **Download for Windows**
3. รอดาวน์โหลดไฟล์ `Docker Desktop Installer.exe`

### 3.2 ติดตั้ง

1. ดับเบิลคลิกไฟล์ที่ดาวน์โหลดมา
2. ในหน้าต่างติดตั้ง ให้ติ๊กถูกที่:
   - ✅ **Use WSL 2 instead of Hyper-V** (แนะนำ ทำงานเร็วกว่า)
   - ✅ **Add shortcut to desktop**
3. คลิก **Ok** แล้วรอการติดตั้ง
4. เมื่อเสร็จแล้วระบบจะขอ **Restart เครื่อง** ให้กด Restart

### 3.3 เปิดใช้งานครั้งแรก

1. หลัง Restart เครื่องแล้ว เปิดโปรแกรม **Docker Desktop**
2. หากมีหน้าต่างขอ **Accept Service Agreement** ให้กด Accept
3. รอจนกว่าจะเห็นสถานะที่มุมซ้ายล่างเป็นวงกลมสีเขียว พร้อมคำว่า **Engine running**

### 3.4 ทดสอบว่า Docker ทำงานถูกต้อง

เปิด **PowerShell** (ไม่ต้อง Run as Administrator ก็ได้) แล้วพิมพ์:

```powershell
docker --version
docker compose version
```

ถ้าได้ผลลัพธ์เป็นเลขเวอร์ชัน เช่น `Docker version 27.x.x` แสดงว่าติดตั้งสำเร็จ

---

## 4. ขั้นตอนที่ 2: เตรียมโฟลเดอร์โครงการ

เราจะสร้างโฟลเดอร์หลักไว้เก็บไฟล์ตั้งค่าและเอกสารทั้งหมด แนะนำให้สร้างนอก `C:\Program Files` เพื่อหลีกเลี่ยงปัญหาสิทธิ์การเข้าถึง

### 4.1 สร้างโฟลเดอร์

เปิด PowerShell แล้วรันคำสั่ง:

```powershell
mkdir C:\paperless-ngx
cd C:\paperless-ngx
```

> 💡 **คำแนะนำ:** หากต้องการเก็บเอกสารบน Drive อื่นที่มีพื้นที่มากกว่า (เช่น D:) ให้เปลี่ยนเป็น `mkdir D:\paperless-ngx` แทน

### 4.2 โครงสร้างโฟลเดอร์ที่จะได้

```
C:\paperless-ngx\
│
├── docker-compose.yml      ← ไฟล์กำหนดค่า container ทั้งหมด
├── docker-compose.env      ← ไฟล์ตั้งค่าฐานข้อมูล (Postgres)
├── .env                    ← ไฟล์ตั้งค่าหลักของ Paperless
│
└── (โฟลเดอร์เก็บข้อมูลจะถูกสร้างอัตโนมัติตอนรันครั้งแรก)
```

---

## 5. ขั้นตอนที่ 3: ดาวน์โหลดไฟล์ Configuration

Paperless-ngx มีทีมพัฒนาเตรียมไฟล์ตั้งค่าให้ดาวน์โหลดได้ตรง จากหน้า docker/compose ของโปรเจกต์ โดยต้องดาวน์โหลดไฟล์ docker-compose สำหรับฐานข้อมูลที่ต้องการ พร้อมกับไฟล์ docker-compose.env และ .env ไว้ในโฟลเดอร์เดียวกัน

### 5.1 ดาวน์โหลดผ่าน PowerShell (วิธีที่แนะนำ)

ใน PowerShell ที่อยู่ในโฟลเดอร์ `C:\paperless-ngx` รันคำสั่งต่อไปนี้ทีละบรรทัด:

```powershell
# ดาวน์โหลด docker-compose.yml (ใช้ PostgreSQL ตามที่แนะนำสำหรับการติดตั้งใหม่)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/docker/compose/docker-compose.postgres.yml" -OutFile "docker-compose.yml"

# ดาวน์โหลด docker-compose.env
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/docker/compose/docker-compose.env" -OutFile "docker-compose.env"

# ดาวน์โหลด .env
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/docker/compose/.env" -OutFile ".env"
```

> **เพราะอะไรใช้ PostgreSQL?** สำหรับการติดตั้งใหม่ แนะนำให้ใช้ PostgreSQL เป็นฐานข้อมูลหลัก เนื่องจากรองรับผู้ใช้งานหลายคนพร้อมกันได้ดีกว่า SQLite

### 5.2 ตรวจสอบว่าดาวน์โหลดครบ

```powershell
dir
```

ควรเห็นไฟล์ 3 ไฟล์: `docker-compose.yml`, `docker-compose.env`, `.env`

---

## 6. ขั้นตอนที่ 4: ตั้งค่าไฟล์ .env

ไฟล์นี้เป็นไฟล์ตั้งค่าหลักที่กำหนดพฤติกรรมของระบบ เปิดไฟล์ `.env` ด้วย Notepad:

```powershell
notepad .env
```

### 6.1 รายการตั้งค่าสำคัญที่ควรแก้ไข

ค้นหาและแก้ไข/เพิ่มบรรทัดต่อไปนี้ในไฟล์:

```env
# ===== การตั้งค่าพื้นฐาน =====

# Timezone ของประเทศไทย (สำคัญมาก เพื่อให้วันที่เอกสารถูกต้อง)
PAPERLESS_TIME_ZONE=Asia/Bangkok

# ภาษาที่ใช้แสดงผลหน้าเว็บ
PAPERLESS_OCR_LANGUAGE=tha+eng

# URL ที่อนุญาตให้เข้าถึง (จะตั้งค่าเพิ่มในขั้นตอนที่ 9)
PAPERLESS_URL=http://localhost:8000

# ชื่อหน่วยงานที่จะแสดงบนหน้าเว็บ (ตั้งชื่อหน่วยงานของคุณ)
PAPERLESS_APP_TITLE=ระบบจัดเก็บหนังสือเวียน

# จำนวนงาน OCR ที่ประมวลผลพร้อมกัน (ปรับตามจำนวน CPU core)
PAPERLESS_TASK_WORKERS=2
PAPERLESS_THREADS_PER_WORKER=2
```

> ⚠️ **ข้อควรระวัง:** ห้ามมีช่องว่างรอบเครื่องหมาย `=` เช่น `PAPERLESS_TIME_ZONE = Asia/Bangkok` (ผิด) ต้องเป็น `PAPERLESS_TIME_ZONE=Asia/Bangkok` (ถูก)

### 6.2 บันทึกไฟล์

กด `Ctrl + S` แล้วปิด Notepad

---

## 7. ขั้นตอนที่ 5: ตั้งค่า OCR ภาษาไทย

Paperless-ngx ใช้ Tesseract OCR engine ซึ่งรองรับการรู้จำข้อความมากกว่า 100 ภาษา รวมถึงภาษาไทย แต่จำเป็นต้องระบุให้ชัดเจนในไฟล์ตั้งค่า

### 7.1 ทำไมต้องตั้งเพิ่ม

โดย Default ระบบจะติดตั้งเฉพาะภาษาอังกฤษ (`eng`) มาให้ ต้องเพิ่มภาษาไทยเองผ่านการแก้ไข `docker-compose.yml`

### 7.2 แก้ไขไฟล์ docker-compose.yml

เปิดไฟล์ด้วย Notepad:

```powershell
notepad docker-compose.yml
```

มองหาส่วนของ service `webserver` แล้วเพิ่มตัวแปร `PAPERLESS_OCR_LANGUAGES` ในส่วน `environment:` ดังนี้:

```yaml
services:
  webserver:
    image: ghcr.io/paperless-ngx/paperless-ngx:latest
    # ... (ส่วนอื่นคงเดิม) ...
    environment:
      PAPERLESS_OCR_LANGUAGES: tha
      # ... (ตัวแปรอื่นที่มีอยู่แล้วคงเดิมไว้) ...
```

> 📌 **คำอธิบาย:**
> - `PAPERLESS_OCR_LANGUAGES` (พหูพจน์) = ภาษาที่จะ**ติดตั้งเพิ่ม** ลงใน container
> - `PAPERLESS_OCR_LANGUAGE` (เอกพจน์ ที่ตั้งในขั้นตอนที่ 6) = ภาษาที่จะ**ใช้งานจริง** ตอนทำ OCR
>
> ต้องตั้งทั้งสองตัว เพราะตัวแรกคือ "ติดตั้ง" ตัวที่สองคือ "เลือกใช้"

### 7.3 บันทึกไฟล์

กด `Ctrl + S` แล้วปิด Notepad

---

## 8. ขั้นตอนที่ 6: เริ่มการติดตั้งระบบ

### 8.1 ดึงไฟล์ Image จาก GitHub

ใน PowerShell ที่อยู่ในโฟลเดอร์ `C:\paperless-ngx` รันคำสั่ง:

```powershell
docker compose pull
```

คำสั่งนี้จะ ดึง image จาก GitHub Container Registry มาเตรียมไว้ใช้งาน ขั้นตอนนี้อาจใช้เวลา 5-15 นาที ขึ้นอยู่กับความเร็วอินเทอร์เน็ต

### 8.2 เริ่มรันระบบ

```powershell
docker compose up -d
```

> 📌 `-d` หมายถึง "detached mode" คือรันแบบเบื้องหลัง ไม่ต้องเปิดหน้าต่าง PowerShell ค้างไว้ตลอด

คำสั่งนี้จะสร้างและเริ่มต้น container ที่จำเป็นทั้งหมด

### 8.3 ตรวจสอบสถานะ

```powershell
docker compose ps
```

ควรเห็น container ทั้งหมดมีสถานะ **Up** หรือ **running** เช่น:

```
NAME                    STATUS
paperless-webserver-1   Up (healthy)
paperless-db-1          Up
paperless-broker-1      Up
```

> ⏳ หากเพิ่งรันครั้งแรก container `webserver` อาจใช้เวลา 1-2 นาทีในการ "warm up" ก่อนสถานะจะเปลี่ยนเป็น healthy

---

## 9. ขั้นตอนที่ 7: สร้างผู้ดูแลระบบ (Superuser)

เนื่องจากบัญชี Superuser มีสิทธิ์เข้าถึงเอกสารและการตั้งค่าทั้งหมด แนะนำให้สร้างบัญชีแยกสำหรับใช้งานทั่วไป หรือลดสิทธิ์บัญชี Superuser ลงเป็นผู้ใช้ทั่วไปหลังตั้งค่าเสร็จแล้ว

### 9.1 สร้างบัญชีผู้ดูแลระบบ

รันคำสั่ง:

```powershell
docker compose run --rm webserver createsuperuser
```

### 9.2 กรอกข้อมูลตามที่ระบบถาม

```
Username: admin
Email address: [email ของผู้ดูแลระบบ]
Password: [ตั้งรหัสผ่านที่แข็งแรง]
Password (again): [ยืนยันรหัสผ่าน]
```

> 🔒 **คำแนะนำด้านความปลอดภัย:** ใช้รหัสผ่านที่มีความยาวอย่างน้อย 12 ตัวอักษร ผสมตัวเลข ตัวอักษรพิมพ์ใหญ่-เล็ก และสัญลักษณ์ และ**ห้ามใช้ Username ว่า `admin` ในระบบจริง** ให้ใช้ชื่อที่เดายาก เช่น ชื่อเฉพาะของผู้ดูแลระบบ

---

## 10. ขั้นตอนที่ 8: เข้าใช้งานระบบครั้งแรก

### 10.1 เปิดเว็บเบราว์เซอร์

ไปที่: `http://localhost:8000`

### 10.2 เข้าสู่ระบบ

ใช้ Username/Password ที่สร้างไว้ในขั้นตอนที่ 9

### 10.3 สิ่งที่ควรเห็น

หากติดตั้งสำเร็จ จะเห็นหน้า Dashboard ของ Paperless-ngx พร้อมเมนูด้านซ้าย เช่น Documents, Tags, Correspondents, Document Types

🎉 **ติดตั้งสำเร็จแล้ว!**

---

## 11. ขั้นตอนที่ 9: เปิดให้เครื่องอื่นในวง LAN เข้าถึงได้

ขั้นตอนนี้สำคัญมาก เพราะคุณต้องการให้ **บุคลากรในหน่วยงานเข้าถึงผ่าน Network ภายใน** ไม่ใช่แค่เครื่องที่ติดตั้งเท่านั้น

### 11.1 หาค่า IP Address ของเครื่องที่ติดตั้ง

ใน PowerShell รันคำสั่ง:

```powershell
ipconfig
```

มองหาบรรทัด **IPv4 Address** ภายใต้ส่วน "Ethernet adapter" หรือ "Wireless LAN adapter" เช่น:

```
IPv4 Address. . . . . . . . . . . : 192.168.1.50
```

> 📝 จดค่านี้ไว้ — นี่คือ IP ที่เครื่องอื่นในหน่วยงานจะใช้เข้าถึงระบบ

### 11.2 ตั้ง IP แบบ Static (แนะนำอย่างยิ่ง)

หากเครื่องนี้ใช้ IP แบบ DHCP (เปลี่ยนทุกครั้งที่เปิดเครื่องใหม่) ควรตั้งเป็น IP ตายตัว ไม่เช่นนั้นเครื่องอื่นจะเข้าไม่ถึงระบบเมื่อ IP เปลี่ยน — ปรึกษาฝ่าย IT ของหน่วยงานเพื่อจองและตั้งค่า IP Static ที่เหมาะสม

### 11.3 อนุญาต Windows Firewall ให้ Port 8000

```powershell
New-NetFirewallRule -DisplayName "Paperless-ngx" -Direction Inbound -LocalPort 8000 -Protocol TCP -Action Allow
```

> คำสั่งนี้ต้องรันใน PowerShell แบบ **Run as Administrator**

### 11.4 ทดสอบจากเครื่องอื่น

จากเครื่องอื่นในวง LAN เดียวกัน เปิดเบราว์เซอร์ไปที่:

```
http://192.168.1.50:8000
```

(แทนที่ `192.168.1.50` ด้วย IP ของเครื่องที่ติดตั้งจริง)

### 11.5 เปลี่ยน Hostname ให้จำง่าย (ทางเลือก)

แทนที่จะให้พนักงานจำ IP Address ตัวเลข สามารถตั้งชื่อที่จำง่ายผ่าน DNS ภายในหน่วยงาน เช่น `http://docs.หน่วยงาน.local:8000` — ขั้นตอนนี้ต้องประสานงานกับฝ่าย IT ที่ดูแล DNS Server ภายใน

---

## 12. การตั้งค่าหลังติดตั้ง

### 12.1 สร้างโครงสร้าง Tag สำหรับหนังสือราชการ

เข้าเมนู **Tags** แล้วสร้าง Tag ตามตัวอย่างนี้:

| หมวด | ตัวอย่าง Tag |
|---|---|
| ประเภทเอกสาร | `หนังสือเวียน`, `คำสั่ง`, `ประกาศ`, `บันทึกข้อความ` |
| ความเร่งด่วน | `ด่วนที่สุด`, `ด่วนมาก`, `ด่วน`, `ปกติ` |
| ปีงบประมาณ | `ปีงบ-2569`, `ปีงบ-2568` |
| สถานะ | `รอดำเนินการ`, `ดำเนินการแล้ว` |

### 12.2 สร้าง Correspondent (ต้นทาง/หน่วยงานที่ส่งมา)

เข้าเมนู **Correspondents** เพิ่มชื่อหน่วยงานที่ส่งหนังสือมาบ่อย เช่น กรม/กระทรวงต้นทาง

### 12.3 ตั้งค่าสิทธิ์ผู้ใช้งาน (Groups & Permissions)

1. เข้าเมนู **Settings → Users & Groups**
2. สร้าง **Group** ตามฝ่าย เช่น `ฝ่ายบุคคล`, `ฝ่ายการเงิน`, `ผู้บริหาร`
3. กำหนดสิทธิ์การเข้าถึงเอกสารตาม Tag ให้สอดคล้องกับแต่ละ Group
4. สร้าง **User** แยกตามรายบุคคล (ห้ามใช้บัญชีกลาง) เพื่อให้ตรวจสอบย้อนหลังได้ว่าใครเข้าถึงเอกสารใด

### 12.4 ตั้งค่าโฟลเดอร์ Consume สำหรับนำเข้าเอกสารจาก NAS

หากต้องการให้ระบบดึงไฟล์จาก NAS อัตโนมัติ ให้แก้ไข `docker-compose.yml` ในส่วน `volumes:` ของ `webserver` เพื่อ mount โฟลเดอร์ที่แชร์จาก NAS เข้ามาเป็นโฟลเดอร์ consume — รายละเอียดขั้นตอนนี้ขึ้นอยู่กับยี่ห้อ NAS ที่ใช้ (Synology/QNAP) แจ้งได้หากต้องการคู่มือเฉพาะส่วนนี้

---

## 13. การสำรองข้อมูล (Backup)

⚠️ Paperless-ngx เก็บเอกสารแบบไม่มีการเข้ารหัสโดย default จึงควรรันบนเซิร์ฟเวอร์ที่เชื่อถือได้ภายในองค์กรเท่านั้น และต้องมีการสำรองข้อมูลอย่างเหมาะสม

### 13.1 Backup แบบใช้เครื่องมือในตัว (Document Exporter)

```powershell
docker compose exec webserver document_exporter ../export
```

คำสั่งนี้จะ Export เอกสารทั้งหมดพร้อม metadata, Tag, Correspondent ออกมาเป็นไฟล์ที่ใช้กู้คืนได้ในอนาคต

### 13.2 ตั้งเวลา Backup อัตโนมัติ (แนะนำ)

ใช้ **Windows Task Scheduler** ตั้งให้รันคำสั่งข้างต้นทุกสัปดาห์ พร้อมคัดลอกไฟล์ผลลัพธ์ไปเก็บไว้นอกเครื่อง (เช่น NAS หรือ External Drive ที่ไม่ online ตลอดเวลา)

### 13.3 สิ่งที่ควร Backup ทั้งหมด

- [ ] โฟลเดอร์ Export จาก Document Exporter
- [ ] ไฟล์ `docker-compose.yml`, `docker-compose.env`, `.env`
- [ ] โฟลเดอร์เอกสารต้นฉบับ (media)

---

## 14. การแก้ปัญหาที่พบบ่อย

### 14.1 เปิด `http://localhost:8000` แล้วไม่ขึ้นหน้าเว็บ

```powershell
docker compose ps
docker compose logs webserver
```

ตรวจสอบว่า container `webserver` มีสถานะ Up หรือไม่ และดู log ว่ามี error อะไร

### 14.2 OCR ภาษาไทยอ่านไม่ถูกต้อง

- ตรวจสอบว่าตั้งทั้ง `PAPERLESS_OCR_LANGUAGES=tha` และ `PAPERLESS_OCR_LANGUAGE=tha+eng` ถูกต้อง
- ลองรัน `docker compose down` แล้ว `docker compose up -d` ใหม่เพื่อให้ค่าตั้งใหม่มีผล
- เอกสารสแกนที่คุณภาพต่ำ (เอียง, เบลอ) จะลดความแม่นยำของ OCR ลงมาก ควรสแกนที่ความละเอียดอย่างน้อย 300 DPI

### 14.3 Docker Desktop เปิดไม่ขึ้น / ค้างที่ "Starting"

- ตรวจสอบว่าเปิด WSL2 และ Virtualization ใน BIOS แล้ว
- รัน PowerShell แบบ Administrator แล้วพิมพ์: `wsl --update`

### 14.4 เครื่องอื่นในวง LAN เข้าระบบไม่ได้

- ตรวจสอบ Firewall Rule ตามขั้นตอน 11.3
- ตรวจสอบว่า Windows Network Profile เป็น **Private** ไม่ใช่ **Public** (Settings → Network & Internet)
- ลอง ping IP เครื่องที่ติดตั้งจากเครื่องอื่นก่อน เพื่อตรวจสอบว่าเชื่อมต่อ Network ถึงกันหรือไม่

### 14.5 ต้องการเปลี่ยน Port จาก 8000 เป็นอย่างอื่น

แก้ไขใน `docker-compose.yml` ส่วน `ports:` ของ `webserver` เช่นเปลี่ยนจาก `8000:8000` เป็น `8010:8000` แล้วรัน `docker compose up -d` ใหม่

---

## 15. คำสั่งที่ใช้บ่อย (Cheat Sheet)

รันคำสั่งทั้งหมดนี้ใน PowerShell จากโฟลเดอร์ `C:\paperless-ngx`

| คำสั่ง | ใช้ทำอะไร |
|---|---|
| `docker compose up -d` | เริ่มระบบ (เปิดใช้งาน) |
| `docker compose down` | ปิดระบบทั้งหมด |
| `docker compose restart` | รีสตาร์ทระบบ |
| `docker compose ps` | ดูสถานะ container ทั้งหมด |
| `docker compose logs webserver` | ดู log ของเว็บแอป (เวลาเกิดปัญหา) |
| `docker compose pull` | ดึงเวอร์ชันล่าสุดมาเตรียมไว้ (สำหรับอัปเดต) |
| `docker compose exec webserver document_exporter ../export` | สำรองข้อมูลทั้งหมด |
| `docker compose run --rm webserver createsuperuser` | สร้างผู้ดูแลระบบเพิ่ม |

---

## ภาคผนวก: การอัปเดตเวอร์ชัน

เมื่อมีเวอร์ชันใหม่ของ Paperless-ngx ออกมา:

```powershell
cd C:\paperless-ngx
docker compose pull
docker compose up -d
```

> 🔒 **ก่อนอัปเดตทุกครั้ง ควร Backup ข้อมูลตามขั้นตอนที่ 13 ก่อนเสมอ**

---

*คู่มือนี้จัดทำขึ้นเพื่อใช้เป็นแนวทางการติดตั้ง Paperless-ngx สำหรับระบบจัดเก็บหนังสือเวียนราชการแบบใช้งานภายในหน่วยงาน (Internal Network เท่านั้น) หากต้องการเปิดให้เข้าถึงจากภายนอกหน่วยงาน จำเป็นต้องมีมาตรการความปลอดภัยเพิ่มเติม (HTTPS, VPN, Reverse Proxy) ซึ่งไม่ครอบคลุมในคู่มือฉบับนี้*
