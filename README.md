#  Data Center Analysis & Troubleshooting Report

## 1. Overview: Data Center System and Processes

### 🔹 Definition
Data Center adalah fasilitas yang digunakan untuk menampung sistem komputer dan komponen terkait seperti penyimpanan data, jaringan, dan sistem keamanan. Tujuannya adalah memastikan **operasional TI berjalan 24/7 dengan tingkat keandalan tinggi**.

### 🔹 Key Components
- **Server:** Tempat menjalankan aplikasi dan layanan utama.
- **Storage System:** Media penyimpanan data (SAN, NAS, DAS).
- **Networking Equipment:** Router, switch, firewall untuk konektivitas antar server.
- **Power System:** UPS dan generator sebagai cadangan daya.
- **Cooling System:** Menjaga suhu ruangan agar stabil (18–27°C).
- **Security System:** CCTV, akses biometrik, alarm, fire suppression system.

### 🔹 Standard Processes
1. **Monitoring & Maintenance**
   - Pengecekan suhu, daya, dan status perangkat dilakukan rutin.
   - Menggunakan tools seperti *Nagios*, *Zabbix*, atau *PRTG*.

2. **Backup & Recovery**
   - Backup data harian/mingguan untuk mencegah kehilangan data.

3. **Change Management**
   - Setiap perubahan konfigurasi atau hardware harus melalui persetujuan dan pencatatan (*Change Request*).

4. **Incident Response**
   - Jika ada alarm/error, teknisi melakukan analisis cepat untuk menentukan penyebab dan tindakan perbaikan.

5. **Documentation & Audit**
   - Semua aktivitas dicatat dalam log untuk keperluan audit keamanan dan troubleshooting di masa depan.


---

## ⚠️ 2. Case Study: HP DL360 Server with Red Indicator

### 📍 Observation
Pada saat pengecekan rutin, indikator **merah** terlihat menyala pada salah satu server **HP DL360 (2 CPU)**.

### 🔍 Possible Causes
- **Hardware Failure**: Salah satu komponen (CPU, RAM, Hard Disk, PSU, atau Fan) mengalami error.
- **Overheating**: Suhu internal melebihi batas aman.
- **Power Issue**: Salah satu power supply gagal atau tidak tersambung dengan baik.
- **Firmware/BIOS Error**: Kesalahan pada firmware dapat memicu indikator merah.

### 🧭 Recommended Actions
1. **Periksa iLO (Integrated Lights-Out)**  
   Gunakan remote management untuk membaca log hardware:
4. **Tindakan Lanjut**
- Jika kerusakan minor → lakukan restart & monitoring ulang.
- Jika hardware rusak → ganti komponen atau klaim garansi.
- Catat dalam **Incident Report** dan laporkan ke **Data Center Supervisor**.


---

## 🧩 3. SQL Case Analysis: Problem ATM Database

### 📜 Query
```sql
SELECT TicketId, TerminalId, Problem, Status, CreatedDate
FROM ProblemATM
WHERE Status = 'Open';
