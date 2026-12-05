# AI Cloud Hosting (PaaS)

<p align="center">
  <strong>Self-Hosted AI-Powered Platform-as-a-Service (PaaS)</strong><br />
  <em>Automated container orchestration, Gemini-assisted Dockerfile synthesis, and managed PostgreSQL databases on self-hosted infrastructure.</em>
</p>

<p align="center">
  <a href="https://ai-cloud-hosting.vercel.app/login">
    <img src="https://img.shields.io/badge/Status-Production_Ready-10b981?style=flat-square&logo=vercel&logoColor=white" alt="Production Status" />
  </a>
  <img src="https://img.shields.io/badge/Verification_Suite-23%2F23_PASS-10b981?style=flat-square&logo=checkmarx&logoColor=white" alt="Verification Suite" />
  <img src="https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Docker-Engine_29+-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Google_Gemini-2.5_Flash-8E75C2?style=flat-square&logo=google&logoColor=white" alt="Gemini AI" />
  <img src="https://img.shields.io/badge/License-MIT-gray?style=flat-square" alt="License" />
</p>

<p align="center">
  <a href="#live-production-demo"><strong>Live Production Demo</strong></a> •
  <a href="#1-ปัญหาที่ระบบแก้ไข-business--engineering-pain-points"><strong>Problem Statement</strong></a> •
  <a href="#2-สถาปัตยกรรมระบบ-system-architecture"><strong>Architecture</strong></a> •
  <a href="#3-การจัดการกรณีขอบเขตและความทนทานของระบบ-edge-cases--system-resilience"><strong>Edge Cases &amp; Resilience</strong></a> •
  <a href="#5-rest-api-reference"><strong>API Reference</strong></a>
</p>

---

## Live Production Demo

ระบบให้บริการบน **Multi-cloud Infrastructure** ตลอด 24 ชั่วโมง ภายใต้สถาปัตยกรรมต้นทุนต่ำ (Free Tier):

- **Frontend UI (Vercel):** [https://ai-cloud-hosting.vercel.app/login](https://ai-cloud-hosting.vercel.app/login)
- **API Gateway (Azure VM · Direct HTTPS):** `https://ai-cloud-kan.japaneast.cloudapp.azure.com/api`
- **Demo Admin Account:**
  - **Email:** `admin@aicloud.dev`
  - **Password:** `admin1234`
  - *(สามารถลงทะเบียนสร้างบัญชีผู้ใช้งานใหม่ได้ผ่านหน้า Sign Up)*

### Interface Preview

| Active Deployments Dashboard | Managed PostgreSQL 16 & Storage |
| :---: | :---: |
| <img src="./docs/deployments-dashboard.png" alt="AI Cloud Active Deployments" width="100%" /> | <img src="./docs/managed-databases.png" alt="AI Cloud Managed PostgreSQL 16" width="100%" /> |

---

## 1. ปัญหาที่ระบบแก้ไข (Business & Engineering Pain Points)

### 1.1 ต้นทุนบริการ Cloud แบบ Managed และข้อจำกัดด้าน Vendor Lock-in
- **ปัญหา:** บริการ PaaS เชิงพาณิชย์ เช่น Vercel Pro, AWS ECS หรือ Heroku มีโครงสร้างค่าบริการที่เพิ่มขึ้นอย่างรวดเร็วตามขนาดทีมและจำนวนคอนเทนเนอร์ รวมถึงมีข้อจำกัดในการย้ายโครงสร้างพื้นฐาน
- **แนวทางแก้ไข:** ออกแบบเป็น **Self-Hosted PaaS** ที่สามารถติดตั้งบน Virtual Machine (Azure, DigitalOcean, AWS) หรือ Bare-metal Server ใดก็ได้ ช่วยควบคุมต้นทุนให้อยู่ในระดับต่ำ พร้อมสิทธิ์ในการควบคุมเซิร์ฟเวอร์และข้อมูลอย่างสมบูรณ์

### 1.2 ภาระงานด้าน DevOps และการตั้งค่า Containerization
- **ปัญหา:** การจัดทำ `Dockerfile`, `docker-compose.yml`, การกำหนดค่า Reverse Proxy, การจัดการ Environment Variables และใบรับรอง SSL/TLS ต้องอาศัยความเชี่ยวชาญเฉพาะทางและใช้เวลาในการตั้งค่า
- **แนวทางแก้ไข:** ใช้ **Google Gemini 2.5 Flash** วิเคราะห์โครงสร้าง Git Repository โดยอัตโนมัติ (รองรับ React, Go, Node.js, Python และ Monorepo) เพื่อสร้าง Multi-stage Dockerfile ที่ปลอดภัยและขนาดเหมาะสม พร้อมเชื่อมต่อ Dynamic Reverse Proxy โดยอัตโนมัติ

### 1.3 ความซับซ้อนในการจัดการฐานข้อมูลและการสำรองข้อมูล
- **ปัญหา:** การจัดเตรียมฐานข้อมูลสำหรับแต่ละบริการ การกำหนดสิทธิ์ผู้ใช้ การทำ Snapshot สำรองข้อมูล และการตรวจสอบข้อมูลในตารางต้องอาศัยหลายเครื่องมือแยกจากกัน
- **แนวทางแก้ไข:** พัฒนาระบบ **Managed PostgreSQL 16 Engine** ในตัว รองรับการ Provision ฐานข้อมูลอัตโนมัติ การสร้างและกู้คืน Point-in-Time Snapshot รวมถึง **Web SQL Studio** สำหรับเรียกดูและคิวรีข้อมูลผ่านเบราว์เซอร์โดยตรง

---

## 2. สถาปัตยกรรมระบบ (System Architecture)

ระบบออกแบบตามหลักการ **Decoupled Cloud Architecture** โดยแยกส่วนแสดงผล (Frontend Edge) ออกจากส่วนประมวลผลและจัดการคอนเทนเนอร์ (Backend & Docker Engine):

```mermaid
flowchart TD
    User(["Developer / User"]) -->|HTTPS / Global Edge CDN| Vercel["Frontend UI: React 19 + Vite<br/>Deployed on Vercel"]
    Vercel -->|Direct HTTPS API :443| Caddy["Caddy Reverse Proxy + Auto TLS<br/>Azure Linux VM (Japan East)"]
    Caddy -->|Localhost IPC :8080| Backend["Backend Core API: Go 1.22 + Gin<br/>Systemd Service (24/7)"]

    Backend -->|Unix Socket| DockerEngine["Host Docker Engine Daemon<br/>/var/run/docker.sock"]
    Backend -->|Transaction Pooler| Supabase[("Primary DB: Supabase<br/>PostgreSQL 16 Multi-Tenant")]
    Backend -->|Repository Analysis| GeminiAI["Google Gemini 2.5 Flash<br/>Dockerfile & Monorepo Synthesizer"]

    DockerEngine --> UserContainers["Application Containers<br/>React, Go, Node, Python, Next.js"]
    DockerEngine --> ManagedDatabases["Managed PostgreSQL 16 Containers<br/>Snapshots & SQL Studio"]
    DockerEngine --> TraefikGateway["Traefik v3 Dynamic Reverse Proxy<br/>Automated Subdomain & Port Routing"]
```

### โครงสร้างพื้นฐาน (Infrastructure Topology)
| Layer | เทคโนโลยี / ผู้ให้บริการ | บทบาทและรายละเอียดทางเทคนิค |
| :--- | :--- | :--- |
| **Frontend UI** | **Vercel** | React 19, Vite, Tailwind CSS และ Lucide Icons ให้บริการผ่าน Global Edge CDN |
| **API Gateway** | **Caddy Server (v2)** | ติดตั้งบน Azure VM จัดการใบรับรอง Let's Encrypt อัตโนมัติ รองรับ HTTP/2 และ Streaming Logs |
| **Backend API** | **Microsoft Azure (Ubuntu)** | Go 1.22 + Gin Framework ทำงานเป็น Systemd Service ตลอด 24 ชั่วโมง ใช้หน่วยความจำประมาณ 5–25 MB |
| **Container Engine** | **Docker Engine (Native)** | เชื่อมต่อผ่าน `/var/run/docker.sock` รองรับ BuildKit, Container Lifecycle และ Persistent Volumes |
| **Primary Database** | **Supabase** | Managed PostgreSQL 16 รองรับ Transaction Connection Pooling |
| **AI Synthesis** | **Google Gemini 2.5 Flash** | วิเคราะห์ซอร์สโค้ด สังเคราะห์ Multi-stage Dockerfile และตรวจจับโครงสร้าง Monorepo |

---

## 3. การจัดการกรณีขอบเขตและความทนทานของระบบ (Edge Cases & System Resilience)

ระบบได้รับการออกแบบให้รองรับข้อจำกัดและปัญหาที่เกิดขึ้นจริงในสภาพแวดล้อม Production:

### 3.1 การรองรับโครงสร้าง Monorepo (Frontend/Backend Split)
- **ปัญหา:** โปรเจกต์ Full-stack จำนวนมากจัดเก็บโค้ด `/frontend` และ `/backend` ไว้ใน Repository เดียวกัน ซึ่งการสร้างเป็นคอนเทนเนอร์เดียวก่อให้เกิดปัญหาพอร์ตชนกันและขนาด Image ใหญ่เกินความจำเป็น
- **แนวทางแก้ไข:** พัฒนา **Monorepo Detection Engine** สำหรับตรวจจับโครงสร้างโฟลเดอร์อัตโนมัติ แยกการ Build ออกเป็น 2 Services บน Docker Internal Network พร้อมกำหนดค่า Reverse Proxy ภายในเพื่อให้เชื่อมต่อกันได้โดยไม่เกิดปัญหา CORS

### 3.2 การจัดการหน่วยความจำบนเซิร์ฟเวอร์ทรัพยากรจำกัด (1 GB RAM)
- **ปัญหา:** กระบวนการคอมไพล์ของ Go หรือ `npm run build` บน VM ขนาด 1 GB RAM มีความเสี่ยงต่อภาวะ Out-of-Memory (OOM Killer)
- **แนวทางแก้ไข:**
  - กำหนด **Swap Memory ขนาด 2 GB** เพื่อรองรับช่วง Peak Memory ระหว่างการ Build
  - ปรับแต่งกระบวนการ Build ของ Go โดยระบุตำแหน่ง `main.go` อย่างแม่นยำแทนการคอมไพล์ทั้งโปรเจกต์ พร้อมใช้ `-ldflags="-s -w"` เพื่อลดขนาด Binary ลงประมาณ 50% และลดการใช้หน่วยความจำขณะคอมไพล์

### 3.3 ข้อจำกัด Timeout ของ Serverless Proxy และความล่าช้าจาก IPv6
- **ปัญหา:** (1) การส่งคำขอผ่าน Vercel Serverless Function ถูกจำกัด Timeout ที่ 60 วินาที ทำให้กระบวนการ Build Docker ที่ใช้เวลานานกว่าถูกตัดการเชื่อมต่อ (2) การเชื่อมต่อออกไปยังบริการภายนอกผ่าน IPv6 ที่ไม่สมบูรณ์ก่อให้เกิด Latency สูง
- **แนวทางแก้ไข:**
  - เชื่อมต่อตรงไปยัง **Caddy HTTPS Gateway** ที่รองรับ Chunked Transfer-Encoding สำหรับการสตรีม Build Logs แบบต่อเนื่องโดยไม่ติดข้อจำกัดเวลา
  - กำหนดค่า `/etc/gai.conf` เพื่อให้ระบบปฏิบัติการจัดลำดับความสำคัญ **IPv4 Prioritization** ลดเวลาตอบสนองในการตรวจสอบ Session จาก 115 วินาที เหลือประมาณ 1.5 วินาที

### 3.4 ความเข้ากันได้กับ Supabase Connection Pooler (PgBouncer)
- **ปัญหา:** PgBouncer ในโหมด Transaction Pooling ไม่รองรับ Prepared Statement Caching ข้ามการเชื่อมต่อของ GORM ส่งผลให้เกิดข้อผิดพลาด `prepared statement already exists`
- **แนวทางแก้ไข:** กำหนดค่าการเชื่อมต่อฐานข้อมูลด้วย `PreferSimpleProtocol: true` และปิด `PrepareStmt` เพื่อให้ทำงานร่วมกับ Connection Pooler ได้อย่างเสถียร

### 3.5 การป้องกันพื้นที่ดิสก์เต็มจาก Orphan Volumes และ Dangling Images
- **ปัญหา:** การสร้างและลบ Deployment อย่างต่อเนื่องก่อให้เกิด Docker Images และ Volumes ที่ไม่ได้ใช้งานตกค้างบนโฮสต์
- **แนวทางแก้ไข:** พัฒนา **Background Garbage Collection Service** สำหรับตรวจสอบและเก็บกวาด Dangling Images และ Phantom Deployments พร้อมฟังก์ชัน Reclaim Storage ผ่านหน้าแดชบอร์ด

---

## 4. ชุดทดสอบความสมบูรณ์ของระบบ (Verification Suite)

ระบบประกอบด้วยสคริปต์ Automated Smoke Test ที่ตรวจสอบการทำงานแบบ End-to-End ครอบคลุม **19 ระบบย่อย (23 Assertions ผ่านทั้งหมด 100%)**:

```bash
./scripts/verify_features.sh
```

```text
====================================================================
  Running Full 19-Subsystem End-to-End Platform Verification Suite
====================================================================
[1/19]  Server Host Health & System Metrics         [PASS]
[2/19]  Authentication & User Accounts (JWT)        [PASS]
[3/19]  Workspaces & Multi-tenancy Scoping          [PASS]
[4/19]  Team Members & 4-Tier RBAC Permissions      [PASS]
[5/19]  Git Inspection & Branch Detection           [PASS]
[6/19]  Git Error Handling & Non-Crash Translation  [PASS]
[7/19]  Persistent Storage & Host Docker Volumes    [PASS]
[8/19]  Managed Databases Engine (PostgreSQL 16)    [PASS]
[9/19]  Database Snapshots & Backup Engine          [PASS]
[10/19] Web SQL Studio & Schema Introspection       [PASS]
[11/19] Containers & Microservices Registry         [PASS]
[12/19] Project Configuration & Build Settings      [PASS]
[13/19] Environment Variables Management            [PASS]
[14/19] Outgoing Webhook Alerts (Discord / Slack)   [PASS]
[15/19] Central Audit Log & Activity Trail          [PASS]
[16/19] In-App Notifications & Unread Counter       [PASS]
[17/19] API Tokens (Personal Access Keys)           [PASS]
[18/19] Frontend Dual-Mode Bulk .env Editor         [PASS]
[19/19] Frontend Production Compilation             [PASS]
====================================================================
  Platform Verification Summary: 23 Passed, 0 Failed (100% PASS)
====================================================================
```

---

## 5. REST API Reference

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | ลงทะเบียนผู้ใช้งานใหม่ | No |
| `POST` | `/api/auth/login` | เข้าสู่ระบบและออก JWT Token | No |
| `GET` | `/api/auth/me` | ดึงข้อมูลโปรไฟล์ผู้ใช้งานปัจจุบัน | Bearer Token |
| `GET` | `/api/workspaces` | แสดงรายการ Workspace ที่ผู้ใช้งานมีสิทธิ์เข้าถึง | Bearer Token |
| `POST` | `/api/inspect-repo` | วิเคราะห์ Git Repository, ภาษา และ Environment Variables | Bearer Token |
| `POST` | `/api/test-deploy` | สั่ง Deploy โปรเจกต์พร้อมสตรีม Build Logs แบบเรียลไทม์ | Bearer Token |
| `GET` | `/api/containers` | แสดงรายการคอนเทนเนอร์และสถานะการทำงาน | Bearer Token |
| `POST` | `/api/containers/:id/stop` | หยุดการทำงานของคอนเทนเนอร์ | Bearer Token |
| `POST` | `/api/containers/:id/start` | เริ่มต้นการทำงานของคอนเทนเนอร์ | Bearer Token |
| `DELETE` | `/api/containers/:id` | ลบคอนเทนเนอร์และยกเลิก Routing จาก Gateway | Bearer Token |
| `GET` | `/api/databases` | แสดงรายการฐานข้อมูล Managed PostgreSQL | Bearer Token |
| `POST` | `/api/databases` | สร้างฐานข้อมูล PostgreSQL 16 Instance ใหม่ | Bearer Token |
| `POST` | `/api/databases/:id/snapshots` | สร้าง Point-in-Time Snapshot สำหรับสำรองข้อมูล | Bearer Token |
| `POST` | `/api/databases/:id/restore` | กู้คืนฐานข้อมูลจาก Snapshot ที่เลือก | Bearer Token |
| `GET` | `/api/volumes` | แสดงรายการ Storage Volumes บนโฮสต์ | Bearer Token |
| `POST` | `/api/volumes` | สร้าง Storage Volume ใหม่ | Bearer Token |
| `GET` | `/api/system/health` | ตรวจสอบสถิติ CPU, RAM และ Disk แบบเรียลไทม์ | Bearer Token |
| `POST` | `/api/system/prune` | ล้าง Docker Cache และ Images ที่ไม่ได้ใช้งาน | Bearer Token |
| `GET` | `/api/audit-logs` | ตรวจสอบประวัติการใช้งานย้อนหลัง (Audit Trail) | Bearer Token |
| `POST` | `/api/alerts/webhooks` | เชื่อมต่อ Discord / Slack Webhook สำหรับแจ้งเตือน | Bearer Token |
| `POST` | `/api/webhooks/deploy/:id` | รับ Webhook สำหรับ GitHub Auto-deploy | HMAC Secret |

---

## 6. การติดตั้งสำหรับการพัฒนา (Local Development)

### 6.1 Clone Repository
```bash
git clone https://github.com/thanawat-c/ai-cloud-hosting.git
cd ai-cloud-hosting
```

### 6.2 ติดตั้งและรัน Backend (Go)
```bash
cd backend
cp .env.example .env
# กำหนดค่า DB_URL และ GEMINI_API_KEY ใน backend/.env
go run main.go
```

### 6.3 ติดตั้งและรัน Frontend (React)
```bash
cd ../frontend
cp .env.example .env
npm install
npm run dev
```
เข้าใช้งานที่ `http://localhost:5173` โดยใช้บัญชีเริ่มต้น `admin@aicloud.dev` / `admin1234`

---

## 7. License

This project is open-source software licensed under the [MIT License](LICENSE).
