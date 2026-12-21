# Halo Semuanya! 👋 [Buka SI TONG PINTAR](https://rplunit032026.github.io/Kelompok-3-Sitong-Pintar/), silakan masuk ya

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=600&lines=Welcome+guys+di+Profile+kami!;Selamat+datang+di+SI+TONG+PINTAR;Digital+Twin+Monitoring+Tong+Sampah" alt="Welcome guys di Profile kami!" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5F8A8B,100:A8D5BA&height=200&section=header&text=Selamat%20Datang!%20%F0%9F%91%8B&fontSize=42&fontColor=ffffff&animation=fadeIn" width="100%" alt="Selamat Datang" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2500&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Kami+Sarah%2C+Riska%2C+dan+Nabila;Pantau+kepenuhan%2C+kelola+sampah+lebih+efisien" alt="Kami Sarah, Riska, dan Nabila" />

![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

</div>

## 🚀 Kelompok 3 — SI TONG PINTAR

> 💙 **BISMILLAH NILAI BAGUS** 💙
> *Mohon maaf ya Ibu kalau masih banyak kekurangan. Semoga proyek kami bermanfaat dan mendapatkan hasil yang baik.*

## ✨ Tentang Proyek

**SI TONG PINTAR** (Sistem Tong Sampah Pintar) adalah aplikasi web berkonsep Digital Twin yang menampilkan kondisi tong sampah pada peta kota 2.5D. Data sensor IoT masih berupa **simulasi**, belum memakai perangkat fisik.

## 🔗 Tautan

| Keterangan | Tautan |
| --- | --- |
| 🌐 Aplikasi | [Buka aplikasi](https://rplunit032026.github.io/Kelompok-3-Sitong-Pintar/) |
| 💻 Repository | [GitHub](https://github.com/RPLUNIT032026/Kelompok-3-Sitong-Pintar) |
| 🎨 Desain | [Figma](https://www.figma.com/design/efb31swhfuk1ibFMtWZhba/si--tong-pintar?node-id=3-2&t=7wug9OKCpgBiBg7j-1) |

## 🎯 Fitur Utama

| Fitur | Deskripsi |
| --- | --- |
| 🔐 Login | Dua peran: *Field Ranger* (petugas) dan *City Architect* (admin) |
| 🗺️ Digital Twin | Peta kota 2.5D dengan lokasi tong sampah |
| 📊 Monitoring | Persentase isi, jarak sensor, status, dan riwayat/grafik sensor |
| 🔔 Notifikasi | Peringatan saat tong penuh |
| 🚛 Pengangkutan | Kirim truk dan konfirmasi pengosongan |
| 🔄 Diagram | State Diagram dan Sequence Message Tracer |

## 🚦 Alur Status Tong

```mermaid
stateDiagram-v2
    direction LR
    Normal --> HampirPenuh
    HampirPenuh --> Penuh
    Penuh --> MenungguPengosongan : Kirim Truk
    MenungguPengosongan --> Normal : Konfirmasi Pengosongan
    HampirPenuh : Hampir Penuh
    MenungguPengosongan : Menunggu Pengosongan
```

## 🗓️ Roadmap

- [x] **Sprint 1:** Perencanaan, desain, dan backlog
- [x] **Sprint 2:** Product Release 1
- [x] **Sprint 3:** Product Release 2, bug fixing, dan penyempurnaan UI/UX
- [x] **Sprint 4:** Product Release 3 dan integration testing
- [x] **Sprint 5:** Final testing dan deployment

## 👥 Tim Pengembang

| Nama | NIM | GitHub | Tanggung Jawab |
| --- | --- | --- | --- |
| Sarah Tri Aulyah | 240504065 | [@sarahtriaulyah](https://github.com/sarahtriaulyah) | Project Charter & Project Setup |
| Riska Shofiyah | 240504093 | [@shofiyahriska2-glitch](https://github.com/shofiyahriska2-glitch) | Product Backlog & System Design |
| Siti Nabila Zuhra | 240504078 | [@nabilazuhra318-design](https://github.com/nabilazuhra318-design) | Function Point & Desain UI/UX |

<div align="center">

**Universitas Samudra** · Program Studi Informatika
Rekayasa Perangkat Lunak · 2026

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A8D5BA,100:5F8A8B&height=110&section=footer" width="100%" alt="" />

</div>
