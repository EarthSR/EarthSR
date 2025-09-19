# <Nuttadol Srichok> — DevOps

- 📍 Bangkok, Thailand (UTC+7)
- 👋 สนใจงาน: DevOps
- 📧 <earthsrichok31@gmail.com> · 🧑‍💻 GitHub: <https://github.com/EarthSR>

---

## สรุปตัวเอง (TL;DR)
ทำระบบให้ **ขึ้นเครื่องจริง** ตั้งแต่เขียน Dockerfile/Compose, วาง **GitHub Actions** ทำ CI/CD, ลองใช้ **Terraform** ปั้นทรัพยากรบน AWS, จนถึงวาง **Nginx reverse proxy** ในโฮมแลบ/EC2 เพื่อให้แอปใช้งานได้จริงและมีทาง rollback ถ้าพลาด

---

## Project
### 1) Telemedicine (Demo stack) — Docker + Compose + CI/CD
- แพ็กบริการ **Node.js/Express (JWT)**, **MySQL 8**, **Nginx** ด้วย Docker Compose
- ตั้ง **healthcheck**, จัดการ env ผ่านไฟล์ `.env` (แยก dev/prod), log rotation ขั้นต้น
- ทำ **GitHub Actions**: build → test (เบื้องต้น) → image scan (Trivy แบบพื้นฐาน) → push → deploy (self-hosted runner)
- วาง **Nginx reverse proxy** ให้ API/เว็บเข้าผ่านโดเมนเดียวกัน

### 2) AI Stock Prediction (US/TH) 
- ทำ pipeline ฝั่ง ML (Python LSTM/GRU) → **แพ็กเป็น Docker image** → เปิด API ด้วย **Node.js/Express**
- สร้าง workflow แยก `train/eval` กับ `api build/deploy` เพื่อไม่ให้รบกวนกัน
- เก็บ artifacts/โมเดลเป็นไฟล์ versioned และสคริปต์ restore ใช้งานซ้ำ

### 3) Home-Lab & AWS (พื้นฐาน IaC/Network)
- โฮมแลบ Ubuntu: **WireGuard** (UDP 51820), SSH เปลี่ยนพอร์ต, พอร์ตฟอร์เวิร์ดบนเร้าเตอร์ + **DuckDNS** สำหรับ dynamic DNS
- **Terraform (พื้นฐาน)**: สร้าง EC2 + Security Group (principle: deny-by-default), ผูกแท็กมาตรฐาน และลอง **import** resource เดิมเข้า state
- วาง **Nginx** หน้าแอปบน EC2, ปรับ security group/ufw ให้เปิดเฉพาะที่จำเป็น

---

## Skill
- **Containers:** Docker, Docker Compose
- **CI/CD:** GitHub Actions 
- **IaC/Cloud:** Terraform (EC2, SG, EBS เบื้องต้น), AWS EC2/S3 พื้นฐาน
- **Runtime/Backend:** Node.js/Express, Python/FastAPI
- **DB/Cache:** MySQL 8 (pool, schema เบื้องต้น)
- **Web/Proxy:** Nginx reverse proxy, health checks, basic hardening
- **Net/Infra:** WireGuard VPN, Port-forwarding, DuckDNS

---
