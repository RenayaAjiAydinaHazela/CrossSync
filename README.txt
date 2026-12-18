# CrossSync
### Integrated Traffic & Railway Crossing Control
**Different Paths. One System.**
*Protect. Connect. Recover. Evolve.*

CrossSync merupakan proyek pengembangan sistem kendali lalu lintas terintegrasi dengan prioritas perlintasan kereta api berbasis Programmable Logic Controller (PLC). Proyek ini dikembangkan oleh mahasiswa Program Studi Teknik Elektronika, Politeknik Elektronika Negeri Surabaya (PENS), dalam mata kuliah Sistem Manufaktur Terpadu tahun 2026.

## About CrossSync
Ketika kereta api melintas, dampaknya tidak hanya terjadi pada perlintasan, tetapi juga dapat memengaruhi pelayanan kendaraan di persimpangan sekitarnya. CrossSync menawarkan pendekatan pengendalian terintegrasi yang mengoordinasikan lampu lalu lintas, pendeteksian kereta, pengoperasian palang, serta pemulihan pelayanan kendaraan dalam satu sistem kendali. Sistem direalisasikan melalui miniatur fisik, antarmuka HMI, simulasi virtual Unity 6, dan website edukatif yang dapat diakses oleh masyarakat umum.

## Core Features
| Fitur | Deskripsi |
|---|---|
| Sequential Traffic Control | Mengatur pelayanan kendaraan dalam tiga fase secara berurutan. |
| Railway Preemption | Memberikan prioritas otomatis ketika kereta terdeteksi dari salah satu arah. |
| Selective Traffic Service | Mempertahankan pelayanan pergerakan kendaraan yang tidak berkonflik dengan rel melalui indikator khusus. |
| Service-Aware Recovery | Melanjutkan sisa waktu pelayanan tanpa mengulang fase dari awal. |
| Physical–Virtual Integration | Mengintegrasikan PLC, HMI, miniatur fisik, dan simulasi Unity. |
| Interactive Learning | Menyediakan media pembelajaran melalui simulator website, dokumentasi, dan Ladder Explorer. |

## How It Works
1. **Normal Operation** — Lampu lalu lintas melayani tiga wilayah secara bergantian.
2. **Train Detection** — Sensor photoelectric mendeteksi kedatangan kereta.
3. **Railway Preemption** — PLC menginterupsi siklus normal dan mengaktifkan perintah penutupan palang.
4. **Selective Service** — Pergerakan lurus AB dan BA tetap memperoleh izin melalui indikator khusus.
5. **Service Recovery** — Setelah prioritas kereta berakhir, PLC melanjutkan akumulasi waktu pelayanan sebelumnya.

### Operating Parameters
| Parameter | Value |
|---|---:|
| Green Time | 18 seconds |
| Yellow Time | 2 seconds |
| Normal Red Time | 40 seconds |
| Normal Cycle | 60 seconds |
| Normal Phases | 3 |
| PLC Networks | 14 |

## Technology Stack
### Industrial Automation
- Siemens SIMATIC S7-1500 — CPU 1513-1 PN
- TIA Portal
- Ladder Diagram (LAD)
- Retentive Timer (TONR)
- Omron HMI NB10W-TW01B
- NB-Designer
- Autonics Photoelectric Sensor
- Continuous Rotation Servo
- Traffic Light Indicators

### Digital Simulation & Communication
- Unity 6
- C#
- S7 Protocol
- S7.Net Plus
- Ethernet TCP/IP
- Client–Server Communication

### Web Technology
- HTML5
- CSS3
- JavaScript
- SVG Visualization
- GitHub Pages

## System Architecture
PLC Siemens S7-1500 berperan sebagai pusat pengendalian yang memproses masukan sensor, menentukan fase pelayanan, mengatur lampu lalu lintas, serta memberikan perintah kepada aktuator palang. HMI digunakan sebagai antarmuka pengoperasian dan pemantauan, sedangkan Unity 6 menyediakan representasi virtual tiga dimensi yang berkomunikasi dengan PLC melalui S7 Protocol. Website berfungsi sebagai media dokumentasi, pembelajaran, dan simulasi edukatif mandiri.

## Explore CrossSync
Melalui website CrossSync, pengunjung dapat mempelajari:
- Permasalahan persimpangan dan perlintasan kereta api.
- Teknologi otomasi industri yang digunakan.
- Arsitektur dan strategi pengendalian.
- Simulator lalu lintas interaktif.
- Penjelasan Ladder Diagram Network 1–14.
- Dokumentasi implementasi fisik dan virtual.
- Konsep pengembangan sistem masa depan.

## Project Documentation
Dokumentasi resmi proyek tersedia melalui repository ini.
| Document | Access |
|---|---|
| Laporan Resmi CrossSync | [Read PDF](documents/laporan-crosssync.pdf) |
| Presentasi CrossSync | [Read PDF](documents/presentasi-crosssync.pdf) |
| Poster CrossSync | [Read PDF](documents/poster-crosssync.pdf) |
| Program Ladder Diagram | [Read PDF](documents/program-lad-crosssync.pdf) |
| PLC Technical Documentation | [Explore Datasheets](documents/datasheet/) |

## Future Development
CrossSync dirancang sebagai fondasi pengembangan sistem transportasi cerdas melalui empat pilar teknologi.
### Intelligent Control
- Predictive Railway
- Adaptive Traffic
### Data Intelligence
- Traffic Analytics
- Computer Vision
### Digital Integration
- Advanced Digital Twin
- Connected Control
### System Reliability
- Smart Maintenance
- Enhanced System Reliability
Seluruh konsep tersebut merupakan arah pengembangan lanjutan, bukan fitur yang telah diimplementasikan pada prototipe saat ini.

## Project Scope & Limitations
CrossSync merupakan prototipe akademik yang dikembangkan untuk tujuan pembelajaran, penelitian, dan eksplorasi teknologi sistem kendali terintegrasi. Implementasi saat ini terbatas pada miniatur persimpangan T, pengendalian berbasis waktu tetap, pendeteksian kereta berbasis sensor titik, serta pengujian fungsional. Sistem belum dirancang atau disertifikasi untuk digunakan secara langsung pada infrastruktur perlintasan kereta api maupun jalan raya sebenarnya.

## Repository Structure
- `index.html` — Website utama CrossSync
- `assets/` — Aset visual dan dokumentasi implementasi
- `documents/` — Dokumentasi resmi proyek
- `documents/datasheet/` — Dokumen teknis perangkat
- `README.md` — Informasi dan pengenalan proyek

## Open Collaboration
CrossSync dikembangkan dengan semangat keterbukaan pengetahuan, kolaborasi, dan pembelajaran teknologi. Kami menyambut diskusi, masukan, serta gagasan pengembangan dari mahasiswa, akademisi, praktisi industri, dan masyarakat yang memiliki ketertarikan terhadap:
- Industrial Automation
- Intelligent Transportation Systems
- PLC Programming
- Digital Simulation
- Industrial Communication
- Smart Infrastructure
Gunakan fitur GitHub Issues untuk menyampaikan saran, pertanyaan, maupun laporan permasalahan.

## Project Team
**Kelompok 03 — 4 STr Teknik Elektronika**
| Name | Student ID |
|---|---|
| Fakhrihans Ardianto | 2123600015 |
| Ibrahim Fansori | 2123600016 |
| Muhammad Subhki | 2123600020 |
| Yan Choirul Susanto | 2123600023 |
| Renaya Aji Aydina Hazela | 2123600055 |

### Supervising Lecturer
**Taufiqurrahman, S.ST., M.T.**
NIP. 19830920.200812.1.001

### Institution
Politeknik Elektronika Negeri Surabaya (PENS)
Program Studi Teknik Elektronika
Sistem Manufaktur Terpadu — 2026

## License & Attribution
Dokumentasi dan karya asli CrossSync dikembangkan oleh Kelompok 03 Sistem Manufaktur Terpadu PENS 2026. Merek, logo, datasheet, dan dokumentasi teknis pihak ketiga tetap menjadi milik pemegang hak masing-masing. Ketentuan penggunaan, modifikasi, dan distribusi source code mengikuti lisensi yang ditetapkan dalam repository.

---

**CROSSSYNC © 2026**
Different Paths. One System.
*Engineering Today. Connecting Tomorrow.*
