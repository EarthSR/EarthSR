Hi, Nuttadol Srichok (Earth) — DevOps

- 📍 Bangkok, Thailand (UTC+7)
- 👀 กำลังมองหา: DevOps (Junior)
- ✉️ earthsrichok31@gmail.com · 🧑‍💻 https://github.com/EarthSR

---

***About me***
สวัสดีครับ ผม Earth สนใจงานสาย DevOps และเทคโนโลยี Cloud พัฒนาทักษะจากการทำโปรเจกต์จริงและการเรียนรู้ด้วยตัวเอง ชอบแก้ปัญหา คิดวิธีเพิ่มประสิทธิภาพระบบ และทำงานร่วมกับทีมให้ส่งงานได้ต่อเนื่อง

เริ่มจากโฮมแลบที่ตั้งเซิร์ฟเวอร์เองบน Ubuntu เพื่อทดลองวางบริการจริง ใช้ **Docker/Compose** จัดการหลายบริการให้ขึ้นพร้อมกัน และเขียน **GitHub Actions** ทำ **CI/CD** สำหรับ build/test/push รวมถึง **autodeployment** เมื่อมีการเปลี่ยนโค้ด ด้านเครือข่ายเคยตั้ง **WireGuard** + **DuckDNS** เพื่อเข้าถึงเครื่องจากภายนอก และใช้ **Nginx reverse proxy** รวมทราฟฟิกเว็บกับ API ใต้โดเมนเดียวกัน

เคยใช้ **AWS** (ระดับพื้นฐาน: EC2/S3) เพื่อให้เห็นภาพตั้งแต่การรันบนเครื่องจริงจนเปิดใช้งานจากภายนอก ตอนนี้กำลังฝึก **Terraform** สำหรับการสร้าง EC2/ Security Group แบบ simple-first และค่อย ๆ เติม **monitoring/alerting** พร้อมวาง **rollback plan** เสมอเพื่อความน่าเชื่อถือเวลาปล่อยงาน

---

***Toolbox***
<div align="left">

<!-- Cloud -->
<img alt="AWS"   src="https://img.shields.io/badge/AWS-232F3E?logo=amazon-aws&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- Containers -->
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="Compose" src="https://img.shields.io/badge/Compose-384D54?logo=docker&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- CI/CD -->
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="GitLab CI" src="https://img.shields.io/badge/GitLab%20CI-FC6D26?logo=gitlab&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- IaC / OS -->
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=111&labelColor=111&style=for-the-badge" />
<img alt="Windows Server" src="https://img.shields.io/badge/Windows%20Server-0078D6?logo=windows&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- Proxy / Network -->
<img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="WireGuard" src="https://img.shields.io/badge/WireGuard-88171A?logo=wireguard&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- DB / Monitoring -->
<img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white&labelColor=111&style=for-the-badge" />

<!-- Languages -->
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="Shell"  src="https://img.shields.io/badge/Shell-4EAA25?logo=gnubash&logoColor=white&labelColor=111&style=for-the-badge" />
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=111&labelColor=111&style=for-the-badge" />

</div>

---

***Projects***
1) Telemedicine (Demo) — Docker + Compose + CI/CD
- แพ็ก **Node.js/Express (JWT)** + **MySQL 8** + **Nginx** ด้วย Docker Compose (แยก `.env` dev/prod)
- ใส่ **health check** และ log rotation ขั้นต้น
- ทำ **GitHub Actions**: build → test เบื้องต้น → Trivy scan (พื้นฐาน) → push → deploy (self-hosted runner)
- ใช้ **Nginx reverse proxy** ให้เว็บกับ API ใช้โดเมนเดียวกัน

2) AI Stock Prediction (US/TH)
- ฝั่ง ML (Python LSTM/GRU, walk-forward) → แพ็กเป็น Docker image → เปิด API ด้วย **Node.js/Express**
- แยก workflow `train/eval` ออกจาก `api build/deploy` เพื่อลดผลกระทบกัน
- เก็บโมเดลเป็น artifacts แบบมีเวอร์ชัน + สคริปต์ **restore** ใช้งานซ้ำ

3) Home-Lab & AWS (IaC/Network พื้นฐาน)
- โฮมแลบ Ubuntu: **WireGuard** (UDP 51820), เปลี่ยนพอร์ต SSH, ตั้ง port-forwarding + **DuckDNS**
- **Terraform (พื้นฐาน)**: สร้าง EC2 + Security Group (นโยบาย **deny-by-default**), ใส่แท็กมาตรฐาน และลอง **import** resource เดิมเข้า state
- วาง **Nginx** หน้าแอปบน EC2, ปรับ SG/ufw เปิดเฉพาะที่จำเป็น

---

***Skills***
- **Containers:** Docker, Docker Compose  
- **CI/CD:** GitHub Actions (cache เบื้องต้น, Trivy scan พื้นฐาน)  
- **IaC/Cloud:** Terraform (EC2, SG, EBS ระดับเริ่มต้น), AWS EC2/S3 พื้นฐาน  
- **Runtime:** Node.js/Express, Python/FastAPI  
- **DB/Cache:** MySQL 8 (schema/pool เบื้องต้น)  
- **Web/Proxy:** Nginx reverse proxy, health check, hardening ขั้นพื้นฐาน  
- **Network:** WireGuard VPN, Port-forwarding, DuckDNS  

---

***ตอนนี้กำลังเรียนรู้เพิ่ม***
Kubernetes (workload/ingress), Helm • OpenTelemetry (tracing) • Terraform modules ที่นำกลับมาใช้ซ้ำได้มากขึ้น • AWS cost basics (spot, schedule on/off)
