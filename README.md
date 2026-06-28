# jopito-homelab # 
Jopito HomeLab

> **One Command HomeLab Deployment**
> Platform Docker berbasis Debian untuk membangun HomeLab modern yang sederhana, modular, dan mudah dipelihara.

---

# Tentang Proyek

Jopito HomeLab adalah kumpulan layanan Docker yang dirancang untuk menyediakan lingkungan server pribadi (HomeLab) yang lengkap. Proyek ini mengintegrasikan berbagai layanan infrastruktur, Artificial Intelligence (AI), otomasi, penyimpanan, pengembangan aplikasi, GIS, dan monitoring ke dalam satu repository yang mudah dikelola.

Fokus utama proyek ini adalah:

* Sederhana
* Konsisten
* Mudah diinstal
* Mudah di-upgrade
* Mudah di-backup
* Mudah dipulihkan (restore)

Seluruh layanan dijalankan menggunakan **Docker Compose** dengan struktur direktori yang rapi dan seragam.

---

# Arsitektur

```
Internet
     │
     ▼
Cloudflare Tunnel
     │
     ▼
Traefik Reverse Proxy
     │
     ▼
Docker Networks
     │
     ├── Foundation
     ├── AI
     ├── Automation
     ├── Storage
     ├── Development
     ├── GIS
     └── Monitoring
```

---

# Struktur Repository

```
jopito-homelab/
│
├── README.md
├── LICENSE
├── .env.example
│
├── install.sh
├── deploy.sh
├── update.sh
├── backup.sh
├── restore.sh
├── health.sh
├── menu.sh
│
├── compose/
│   ├── foundation/
│   ├── ai/
│   ├── automation/
│   ├── storage/
│   ├── development/
│   ├── gis/
│   └── monitoring/
│
├── config/
├── backup/
├── logs/
└── scripts/
```

---

# Project Phases

## Phase 1 — Foundation

Layanan dasar yang menjadi fondasi seluruh HomeLab.

* Traefik
* Cloudflare Tunnel
* Portainer

---

## Phase 2 — AI Platform

Platform Artificial Intelligence lokal.

* Ollama
* OpenClaw
* Open WebUI
* SearXNG

---

## Phase 3 — Automation

Platform otomasi workflow.

* n8n
* PostgreSQL
* Redis
* WAHA

---

## Phase 4 — Storage

Penyimpanan data dan sinkronisasi.

* Nextcloud
* Immich
* Syncthing

---

## Phase 5 — Development

Platform pengembangan aplikasi.

* Gitea
* Code Server

---

## Phase 6 — GIS

Platform Geographic Information System.

* GeoNode

---

## Phase 7 — Monitoring

Monitoring dan observabilitas server.

* Grafana
* Prometheus
* Dozzle
* Node Exporter
* cAdvisor
* Glances
* Uptime Kuma

---

# Persyaratan Minimum

## Sistem Operasi

* Debian 13 (Trixie)

## Docker

* Docker Engine
* Docker Compose Plugin

## RAM

* Minimum 16 GB
* Direkomendasikan 32 GB+

## Penyimpanan

* SSD/NVMe untuk sistem operasi
* HDD terpisah untuk data Docker dan backup

---

# Instalasi

Clone repository:

```bash
git clone https://github.com/<username>/jopito-homelab.git
```

Masuk ke direktori proyek:

```bash
cd jopito-homelab
```

Salin konfigurasi:

```bash
cp .env.example .env
```

Jalankan instalasi:

```bash
./install.sh
```

---

# Manajemen

Deploy seluruh layanan:

```bash
./deploy.sh all
```

Deploy hanya AI Platform:

```bash
./deploy.sh ai
```

Update seluruh layanan:

```bash
./update.sh
```

Backup:

```bash
./backup.sh
```

Restore:

```bash
./restore.sh
```

Health Check:

```bash
./health.sh
```

Menu interaktif:

```bash
./menu.sh
```

---

# Filosofi Desain

Jopito HomeLab dibangun berdasarkan prinsip berikut:

* **Simple over Complex** — Lebih sederhana lebih baik.
* **One Service, One Directory** — Setiap layanan memiliki direktori sendiri.
* **Infrastructure as Code** — Seluruh konfigurasi tersimpan di Git.
* **Repeatable Deployment** — Instalasi dapat diulang dengan hasil yang konsisten.
* **Easy Maintenance** — Struktur mudah dipahami dan dipelihara.

---

# Roadmap

* ✅ Foundation
* ✅ AI Platform
* ✅ Automation
* ✅ Storage
* ✅ Development
* ✅ GIS
* ✅ Monitoring
* ⏳ Backup & Disaster Recovery
* ⏳ Dokumentasi Lengkap

---

# Lisensi

Proyek ini menggunakan lisensi MIT.

---

# Kontributor

**Jopito HomeLab**

Dikembangkan sebagai platform HomeLab pribadi yang modular, terdokumentasi, dan mudah dikembangkan untuk kebutuhan pembelajaran, eksperimen, serta penggunaan sehari-hari.
