# PRODUCT REQUIREMENT DOCUMENT (PRD) & SPESIFIKASI DESAIN DETIL
# Sistem Monitoring Lingkungan Daerah Pemukiman (SiMonLing / Argus)

**Versi Dokumen:** 2.0 (Lengkap & Detil)  
**Tanggal:** 28 Juli 2026  
**Status:** Draft / Final Proposal  
**Revisi dari:** PRD v1.0 (27 Juli 2026)  

---

## DAFTAR ISI

1. [BAB I GAMBARAN UMUM PROYEK](#bab-i-gambaran-umum-proyek)
2. [BAB II KEBUTUHAN FUNGSIONAL & NON-FUNGSIONAL](#bab-ii-kebutuhan-fungsional--non-fungsional)
3. [BAB III ARSITEKTUR SISTEM & TECH STACK](#bab-iii-arsitektur-sistem--tech-stack)
4. [BAB IV DESAIN DATABASE DETIL (ERD & SKEMA TABEL)](#bab-iv-desain-database-detil-erd--skema-tabel)
5. [BAB V DESAIN UI/UX (DESIGN SYSTEM, USER FLOW & WIREFRAME)](#bab-v-desain-uiux-design-system-user-flow--wireframe)
6. [BAB VI KEBUTUHAN HARDWARE & FIRMWARE (ESP32)](#bab-vi-kebutuhan-hardware--firmware-esp32)
7. [BAB VII NOTIFIKASI & STRATEGI KEAMANAN](#bab-vii-notifikasi--strategi-keamanan)
8. [BAB VIII RENCANA IMPLEMENTASI (MILESTONES)](#bab-viii-rencana-implementasi-milestones)
9. [BAB IX RISIKO & MITIGASI](#bab-ix-risiko--mitigasi)
10. [BAB X METRIK KEBERHASILAN](#bab-x-metrik-keberhasilan)
11. [LAMPIRAN: RINGKASAN REFRESI TECKNIS & TABEL DDL](#lampiran-ringkasan-refresi-tecknis--tabel-ddl)

---

## BAB I GAMBARAN UMUM PROYEK

### 1.1 Pernyataan Masalah (Problem Statement)

Dalam lingkungan pemukiman terdapat prasarana publik dan fasilitas warga yang perlu dirawat serta dipantau secara berkala. Namun, karena tidak adanya media terintegrasi untuk menyalurkan informasi secara *real-time* ke seluruh warga, lingkungan berpotensi menjadi tidak terawat, rawan timbul masalah keamanan, dan berisiko tinggi saat terjadi bencana alam (seperti banjir sungai).

Beberapa permasalahan spesifik di lapangan meliputi:
1. **Peringatan Dini Banjir:** Tidak adanya pemantauan otomatis kenaikan air sungai yang melintasi kawasan pemukiman.
2. **Aksesibilitas Keamanan:** Kamera CCTV lingkungan terpasang hanya terhubung ke DVR lokal di pos ronda tanpa akses *remote* terverifikasi untuk warga.
3. **Koordinasi Warga:** Pengumuman kerja bakti dan posyandu sering tertimbun di grup perpesanan WhatsApp.
4. **Pemetaan Fasilitas:** Tidak tersedianya peta digital lingkungan yang memuat titik-titik krusial pemukiman.

Oleh karena itu, diusulkan aplikasi **"SiMonLing" (Sistem Monitoring Lingkungan / Argus)** dengan fitur utama:
1. Integrasi Live Streaming CCTV Pemukiman (Akses Terkontrol)
2. Monitoring Ketinggian Air Sungai Real-Time (ESP32 + Sensor Ultrasonik Waterproof)
3. Manajemen Jadwal Kerja Bakti & Konfirmasi Kehadiran (RSVP)
4. Peta Digital Interaktif Lingkungan (Leaflet.js + OpenStreetMap)
5. Modul Laporan & Aduan Warga

### 1.2 Permintaan Sistem (System Request)

| Elemen | Deskripsi |
|---|---|
| **Project Sponsor** | Pengurus RT/RW & Warga Pemukiman |
| **Business Need** | Menyalurkan informasi real-time kondisi lingkungan secara akurat dan cepat, meningkatkan partisipasi warga, serta membangun sistem kesiapsiagaan bencana. |
| **Business Requirements** | 1) Integrasi stream CCTV RTSP ke HLS;<br>2) Monitoring ketinggian air sungai real-time berbasis IoT;<br>3) Manajemen agenda & RSVP Kerja Bakti;<br>4) Peta digital lingkungan dengan marker dinamis;<br>5) Notifikasi siaga multi-channel (Web Push, Telegram, In-App). |
| **Business Value** | Efisiensi komunikasi pengurus-warga, kesiapsiagaan banjir lebih cepat, transparansi jadwal kegiatan, efisiensi ronda/keamanan. |
| **Constraint / Batasan** | Anggaran RT/RW terbatas (wajib teknologi 100% free/open-source), privasi data CCTV, keandalan koneksi internet outdoor. |

### 1.3 Tujuan Proyek (Project Objectives)

1. Membangun platform web responsif berbasis **Laravel 13** & **Livewire 3** yang mobile-friendly / PWA.
2. Mengintegrasikan node IoT ESP32 + sensor ultrasonik waterproof (JSN-SR04T) untuk deteksi dinamis level air sungai.
3. Menyediakan layanan live streaming CCTV publik lingkungan yang aman via **MediaMTX** (konversi RTSP ke HLS).
4. Memfasilitasi manajemen agenda warga (Kerja Bakti, Posyandu) lengkap dengan fitur RSVP dan notifikasi pengingat otomatis.
5. Menyajikan peta digital interaktif lingkungan (Leaflet.js + OpenStreetMap) tanpa ketergantungan pada API berbayar.

---

## BAB II KEBUTUHAN FUNGSIONAL & NON-FUNGSIONAL

### 2.1 Kebutuhan Fungsional (Functional Requirements)

```mermaid
graph TD
    A[Sistem SiMonLing] --> B[FR-1 Manajemen Pengguna]
    A --> C[FR-2 Integrasi CCTV]
    A --> D[FR-3 Monitoring Sungai IoT]
    A --> E[FR-4 Kerja Bakti & RSVP]
    A --> F[FR-5 Peta Digital]
    A --> G[FR-6 Pengumuman & Laporan]
```

#### Modul FR-1: Manajemen Pengguna & Autentikasi
- **FR-1.1 Registrasi Warga:** Form registrasi (Nama, Email, No HP, Alamat RT/RW, No KK, Password). Akun baru berstatus `pending`.
- **FR-1.2 Verifikasi Admin:** Admin/Pengurus memverifikasi (Approve/Reject) calon pendaftar warga.
- **FR-1.3 Login Multi-Role:** Akses terbatas sesuai role: `super_admin`, `admin` (Pengurus), dan `warga`.
- **FR-1.4 Profile & Reset Password:** Manajemen data mandiri pengguna & pemulihan kata sandi via email.

#### Modul FR-2: Integrasi Stream CCTV
- **FR-2.1 Manajemen CCTV:** Admin dapat menambah URL stream RTSP, koordinat peta, dan lokasi area CCTV.
- **FR-2.2 Stream Viewer:** Penayangan stream HLS responsif (grid 1x1, 2x2, 3x3) dengan pemutar video `hls.js`.
- **FR-2.3 Kontrol Akses & Audit Log:** Hanya warga berstatus `approved` yang dapat memutar stream. Setiap sesi akses di-log di database.

#### Modul FR-3: Monitoring Ketinggian Sungai (IoT)
- **FR-3.1 Ingestion Data Sensor:** Endpoint API menerima data telemetry JSON dari ESP32 (ketinggian cm, RSSI, voltage).
- **FR-3.2 Penentuan Status Siaga:** Kalkulasi status berdasarkan ambang batas:
  - **Normal:** $< 50$ cm
  - **Siaga:** $50 - 100$ cm
  - **Awas:** $100 - 150$ cm
  - **Bahaya:** $> 150$ cm
- **FR-3.3 Dashboard Real-Time:** Visualisasi grafik histori (Chart.js) & gauge meter dengan update real-time via **Laravel Reverb WebSocket**.
- **FR-3.4 Notifikasi Otomatis:** Pemicu notifikasi darurat banjir jika status meningkat via In-App, Web Push (VAPID), dan Telegram Bot.

#### Modul FR-4: Jadwal Kerja Bakti & Kegiatan
- **FR-4.1 Pengelolaan Agenda:** Admin membuat agenda kerja bakti (Judul, Tanggal, Jam, Lokasi, PJ, Kategori).
- **FR-4.2 RSVP Kehadiran:** Warga melakukan konfirmasi kehadiran (`Hadir`, `Tidak Hadir`, `Belum Pasti`).
- **FR-4.3 Pengingat Otomatis:** Notifikasi pengingat otomatis dikirim pada H-1 dan H-0 pagi hari.

#### Modul FR-5: Peta Digital Lingkungan
- **FR-5.1 Peta Interaktif:** Peta berbasis Leaflet.js dengan marker kustom untuk CCTV, sensor sungai, pos ronda, dan fasilitas umum.
- **FR-5.2 Popup Detail:** Klik marker CCTV menampilkan mini live preview; marker sensor menampilkan ringkasan level air & grafik mini.

---

### 2.2 Kebutuhan Non-Fungsional (Non-Functional Requirements)

| Kategori | Tolok Ukur / Spesifikasi |
|---|---|
| **Performance** | Latensi data sensor ke dashboard $\le 5$ detik. Waktu muat halaman pertama $\le 3$ detik. Response time API $\le 500$ ms. |
| **Availability** | Uptime sistem $\ge 99\%$. Graceful degradation: jika sensor offline, sistem menampilkan pembacaan terakhir beserta status *offline*. |
| **Security** | Password ter-hash `bcrypt` (cost factor 12). HTTPS wajib. Autentikasi API via **Laravel Sanctum**. Protection dari CSRF, XSS, & SQL Injection. |
| **Scalability** | Mendukung hingga 20+ titik CCTV dan 10+ node sensor IoT tanpa perubahan arsitektur dasar. |
| **Usability** | Desain Mobile-First responsif (dukungan breakpoint dari 360px hingga 1920px). Antarmuka Bahasa Indonesia. |
| **Cost Efficiency** | 100% software & framework open-source/free tier (Laravel, Leaflet, MediaMTX, Telegram Bot API, Chart.js). |

---

## BAB III ARSITEKTUR SISTEM & TECH STACK

### 3.1 Diagram Arsitektur Sistem (High-Level)

```mermaid
flowchart TD
    subgraph Hardware_IoT [Perangkat Lapangan IoT]
        ESP32[ESP32 + Sensor JSN-SR04T]
        CCTV_CAM[Kamera CCTV RTSP]
    end

    subgraph Streaming_Server [Media Streaming]
        MediaMTX[MediaMTX Server RTSP to HLS]
    end

    subgraph Core_Backend [Laravel 13 Backend]
        API[Laravel REST API & Sanctum]
        Queue[Laravel Queue Worker]
        Reverb[Laravel Reverb WebSocket]
        DB[(MySQL 8 Database)]
    end

    subgraph External_Services [Layanan Notifikasi Gratis]
        Telegram[Telegram Bot API]
        WebPush[Browser Web Push VAPID]
    end

    subgraph Frontend_App [Aplikasi Client / User]
        Web_Warga[Dashboard Web Warga / Livewire]
        Web_Admin[Dashboard Admin / Management]
    end

    ESP32 -- HTTP POST / MQTT --> API
    CCTV_CAM -- RTSP Stream --> MediaMTX
    MediaMTX -- HLS Stream (.m3u8) --> Web_Warga

    API --> DB
    API --> Reverb
    Queue --> Telegram
    Queue --> WebPush

    Reverb -- WebSocket Real-Time --> Web_Warga
    Reverb -- WebSocket Real-Time --> Web_Admin
    API <--> Web_Warga
    API <--> Web_Admin
```

---

## BAB IV DESAIN DATABASE DETIL (ERD & SKEMA TABEL)

### 4.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ SCHEDULE_ATTENDANCES : rsvp
    USERS ||--o{ REPORTS : submits
    USERS ||--o{ REPORT_COMMENTS : writes
    USERS ||--o{ ACTIVITY_LOGS : performs
    USERS ||--o{ CCTV_ACCESS_LOGS : accesses

    CCTV_DEVICES ||--o{ CCTV_ACCESS_LOGS : logged
    RIVER_SENSORS ||--o{ RIVER_READINGS : measures

    WORK_SCHEDULES ||--o{ SCHEDULE_ATTENDANCES : has
    WORK_SCHEDULES ||--o{ SCHEDULE_PHOTOS : documents
    USERS ||--o{ WORK_SCHEDULES : creates

    USERS ||--o{ ANNOUNCEMENTS : creates
    ANNOUNCEMENTS ||--o{ ANNOUNCEMENT_READS : tracked

    REPORTS ||--o{ REPORT_PHOTOS : contains
    REPORTS ||--o{ REPORT_COMMENTS : has

    USERS ||--o{ MAP_MARKERS : creates
```

---

### 4.2 Skema Tabel Database

#### 1. Tabel `users`
Menyimpan seluruh identitas pengguna sistem (Admin, Pengurus RT, Warga).

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('super_admin', 'admin', 'warga') NOT NULL DEFAULT 'warga',
    status ENUM('pending', 'approved', 'rejected', 'suspended') NOT NULL DEFAULT 'pending',
    phone VARCHAR(20) NULL,
    address VARCHAR(255) NULL,
    rt VARCHAR(5) NULL,
    rw VARCHAR(5) NULL,
    no_kk VARCHAR(20) NULL,
    avatar_path VARCHAR(255) NULL,
    telegram_chat_id VARCHAR(50) NULL,
    push_subscription JSON NULL,
    remember_token VARCHAR(100) NULL,
    rejected_reason TEXT NULL,
    last_login_at TIMESTAMP NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    INDEX idx_users_role_status (role, status),
    INDEX idx_users_rt_rw (rt, rw)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 2. Tabel `cctv_devices`
Menyimpan rincian kamera CCTV dan URL streaming RTSP/HLS.

```sql
CREATE TABLE cctv_devices (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    rtsp_url VARCHAR(500) NOT NULL,
    hls_url VARCHAR(500) NULL,
    description TEXT NULL,
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_online BOOLEAN NOT NULL DEFAULT FALSE,
    last_online_at TIMESTAMP NULL,
    created_by BIGINT UNSIGNED NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_cctv_active_online (is_active, is_online)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 3. Tabel `cctv_access_logs`
Mencatat riwayat warga yang mengakses live stream CCTV untuk kebutuhan privasi & keamanan.

```sql
CREATE TABLE cctv_access_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    cctv_id BIGINT UNSIGNED NOT NULL,
    ip_address VARCHAR(45) NULL,
    user_agent VARCHAR(500) NULL,
    accessed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    duration_seconds INT UNSIGNED NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (cctv_id) REFERENCES cctv_devices(id) ON DELETE CASCADE,
    INDEX idx_cctv_log_user (user_id, accessed_at),
    INDEX idx_cctv_log_cctv (cctv_id, accessed_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 4. Tabel `river_sensors`
Menyimpan konfigurasi node sensor air sungai ESP32.

```sql
CREATE TABLE river_sensors (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    device_id VARCHAR(50) NOT NULL UNIQUE,
    description TEXT NULL,
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    installation_height_cm DECIMAL(6, 2) NOT NULL COMMENT 'Tinggi sensor dari dasar sungai',
    threshold_siaga_cm DECIMAL(6, 2) NOT NULL DEFAULT 50.00,
    threshold_awas_cm DECIMAL(6, 2) NOT NULL DEFAULT 100.00,
    threshold_bahaya_cm DECIMAL(6, 2) NOT NULL DEFAULT 150.00,
    reading_interval_seconds INT UNSIGNED NOT NULL DEFAULT 30,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_online BOOLEAN NOT NULL DEFAULT FALSE,
    last_reading_at TIMESTAMP NULL,
    current_status ENUM('normal', 'siaga', 'awas', 'bahaya', 'offline') NOT NULL DEFAULT 'normal',
    created_by BIGINT UNSIGNED NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_sensor_device_id (device_id),
    INDEX idx_sensor_status (current_status, is_active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 5. Tabel `river_readings` (Time-Series Telemetry Data)
Menyimpan histori pembacaan sensor ultrasonik dari ESP32.

```sql
CREATE TABLE river_readings (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    sensor_id BIGINT UNSIGNED NOT NULL,
    ketinggian_cm DECIMAL(6, 2) NOT NULL,
    raw_distance_cm DECIMAL(6, 2) NULL,
    status ENUM('normal', 'siaga', 'awas', 'bahaya') NOT NULL,
    battery_voltage DECIMAL(4, 2) NULL,
    rssi SMALLINT NULL,
    recorded_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sensor_id) REFERENCES river_sensors(id) ON DELETE CASCADE,
    INDEX idx_readings_sensor_time (sensor_id, recorded_at DESC),
    INDEX idx_readings_status (status, recorded_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 6. Tabel `work_schedules`
Menyimpan jadwal kegiatan kerja bakti dan gotong royong warga.

```sql
CREATE TABLE work_schedules (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    description TEXT NULL,
    category ENUM('pembersihan', 'perbaikan', 'tanam_pohon', 'pengecatan', 'lainnya') NOT NULL,
    location_text VARCHAR(255) NOT NULL,
    location_lat DECIMAL(10, 8) NULL,
    location_lng DECIMAL(11, 8) NULL,
    scheduled_date DATE NOT NULL,
    start_time TIME NOT NULL,
    estimated_duration_minutes INT UNSIGNED NULL,
    person_in_charge VARCHAR(100) NULL,
    status ENUM('draft', 'published', 'cancelled', 'completed') NOT NULL DEFAULT 'draft',
    max_participants INT UNSIGNED NULL,
    notes_post_event TEXT NULL,
    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_schedule_date (scheduled_date, status),
    INDEX idx_schedule_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 7. Tabel `schedule_attendances` (RSVP Warga)
```sql
CREATE TABLE schedule_attendances (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    schedule_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    rsvp_status ENUM('hadir', 'tidak_hadir', 'belum_pasti') NOT NULL,
    attended BOOLEAN NULL DEFAULT NULL,
    notes VARCHAR(255) NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (schedule_id) REFERENCES work_schedules(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY uq_schedule_user (schedule_id, user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 8. Tabel `map_markers`
Menyimpan lokasi poin penting di peta digital lingkungan.

```sql
CREATE TABLE map_markers (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type ENUM('cctv', 'sensor', 'pos_ronda', 'masjid', 'fasilitas_umum', 'lainnya') NOT NULL,
    description TEXT NULL,
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    icon VARCHAR(50) NULL,
    color VARCHAR(7) NULL,
    photo_path VARCHAR(500) NULL,
    reference_id BIGINT UNSIGNED NULL,
    reference_type VARCHAR(50) NULL,
    is_visible BOOLEAN NOT NULL DEFAULT TRUE,
    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_marker_type (type, is_visible)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

#### 9. Tabel `reports` (Laporan Warga)
```sql
CREATE TABLE reports (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    report_number VARCHAR(20) NOT NULL UNIQUE,
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    category ENUM('kerusakan', 'kebersihan', 'keamanan', 'lingkungan', 'lainnya') NOT NULL,
    status ENUM('submitted', 'in_progress', 'resolved', 'rejected') NOT NULL DEFAULT 'submitted',
    location_text VARCHAR(255) NULL,
    location_lat DECIMAL(10, 8) NULL,
    location_lng DECIMAL(11, 8) NULL,
    reported_by BIGINT UNSIGNED NOT NULL,
    resolved_at TIMESTAMP NULL,
    resolved_by BIGINT UNSIGNED NULL,
    created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (reported_by) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (resolved_by) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_report_status (status, created_at DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## BAB V DESAIN UI/UX (DESIGN SYSTEM, USER FLOW & WIREFRAME)

### 5.1 Design System & Palette Warna

| Token Warna | Hex Code | Peruntukan / Visual Role |
|---|---|---|
| **Primary** | `#1E40AF` | Topbar Navbar, Button utama, Header Card |
| **Secondary** | `#059669` | Status Normal (Aman), Konfirmasi RSVP "Hadir" |
| **Warning / Siaga** | `#F59E0B` | Status Siaga Kenaikan Air, Warning Toast |
| **Alert / Awas** | `#F97316` | Status Awas Kenaikan Air |
| **Danger / Bahaya** | `#DC2626` | Status Bahaya Banjir, Pengumuman Darurat |
| **Background Base** | `#F9FAFB` | Background Aplikasi Web |
| **Card Container** | `#FFFFFF` | Kontainer Komponen UI |

---

### 5.2 Alur Pengguna (User Flow - Peringatan Banjir)

```mermaid
sequenceDiagram
    autonumber
    participant ESP32 as ESP32 Sensor Sungai
    participant API as Laravel REST API
    participant DB as Database MySQL
    participant Reverb as Laravel Reverb WS
    participant Queue as Queue Worker
    participant Client as Web Dashboard Warga
    participant TG as Telegram Group

    ESP32->>API: HTTP POST /api/sensors/river/data (height=125cm)
    API->>DB: Store river_readings record
    API->>API: Evaluate threshold (125cm > 100cm = AWAS)
    API->>DB: Update current_status = 'awas'
    API->>Reverb: Broadcast SensorStatusUpdated Event
    Reverb-->>Client: Real-Time UI Gauge & Chart update to AWAS (Orange)
    API->>Queue: Dispatch Notification Job
    Queue->>TG: Send Emergency Message to Telegram Group
    Queue->>Client: Send Web Push Notification
```

---

### 5.3 Wireframe Halaman Utama (Mobile-First View)

```
===================================================================
[=] SiMonLing RT 05                         [Notifications 3] (Avatar)
===================================================================
Halo, Pak Hadi!                                    Selasa, 28 Jul 2026

+-----------------------------------------------------------------+
| 🌊 STATUS KETINGGIAN AIR SUNGAI                                 |
|-----------------------------------------------------------------|
| SENSOR UTAMA BANTARAN                                           |
| Status: [  AWAS  ] (Warna Oranye - Blink)                       |
| Ketinggian: 125.4 cm                                            |
| Tren: ▲ Kenaikan +15cm dalam 30 menit                           |
| Update Terakhir: 10:08 WIB                                      |
|                                                                 |
| [ Grafik Sparkline Kenaikan 3 Jam Terakhir ]                     |
|                                                                 |
| < Lihat Detail & Grafik Histori Lengkap >                       |
+-----------------------------------------------------------------+

+-----------------------------------------------------------------+
| 📹 PEMANTAUAN LIVE CCTV LINGKUNGAN                              |
|-----------------------------------------------------------------|
| [ CCTV 01: Jembatan Utama      ]  [ CCTV 02: Pos Ronda RT 05   ]  |
| [ (Live Stream HLS Player)     ]  [ (Live Stream HLS Player)    ]  |
| Status: ● ONLINE                  Status: ● ONLINE              |
+-----------------------------------------------------------------+

+-----------------------------------------------------------------+
| 📅 KERJA BAKTI MENDATANG                                        |
|-----------------------------------------------------------------|
| Pembersihan Saluran Air & Selokan                               |
| 📍 Lokasi: RT 05 Bantaran | 🗓 Minggu, 2 Aug 2026 (07.00 WIB)  |
| Status RSVP Anda: [✓ HADIR]  [ TIDAK HADIR ]  [ RAGU ]          |
| Total Warga Hadir: 28 Orang                                     |
+-----------------------------------------------------------------+

===================================================================
[ 🏠 Beranda ] [ 📹 CCTV ] [ 🌊 Sungai ] [ 📅 Agenda ] [ 🗺 Peta ]
===================================================================
```

---

## BAB VI KEBUTUHAN HARDWARE & FIRMWARE (ESP32)

### 6.1 Rincian Hardware Node Sensor

```
[ Power Source: Adaptor 5V / Solar ] ──► [ ESP32 DevKit V1 Microcontroller ]
                                                │
                                                ├── GPIO 5  ──► Trig (JSN-SR04T)
                                                └── GPIO 18 ◄── Echo (Divider 1k/2k)
```

| Komponen Hardware | Estimasi Harga | Peran & Spesifikasi |
|---|---|---|
| **ESP32 DevKit V1** | Rp 65.000 | Mikrokontroler utama, WiFi 2.4GHz integrated. |
| **JSN-SR04T Waterproof** | Rp 85.000 | Sensor jarak ultrasonik tahan air/outdoor, jangkauan 20cm - 600cm. |
| **IP65 Enclosure Box** | Rp 35.000 | Box casing tahan cuaca hujan dan kelembapan. |
| **Resistor & Wiring** | Rp 10.000 | Voltage divider pin Echo (5V to 3.3V logic level). |

---

## BAB VII NOTIFIKASI & STRATEGI KEAMANAN

### 7.1 Matriks Saluran Notifikasi Gratis

```mermaid
graph LR
    Event[Kenaikan Air Sungai / Pengumuman] --> Engine{Laravel Notification Engine}
    Engine --> Channel1[In-App Database Notification]
    Engine --> Channel2[Web Push API VAPID]
    Engine --> Channel3[Telegram Bot API Group]
```

- **Telegram Bot API:** Mengirimkan alert langsung ke grup WhatsApp/Telegram warga tanpa biaya kuota SMS.
- **Web Push API (VAPID):** Notifikasi pop-up langsung pada browser Android/Desktop warga walau aplikasi web sedang ditutup.

---

## BAB VIII RENCANA IMPLEMENTASI (MILESTONES)

```mermaid
gantt
    title Jadwal Implementasi Sistem SiMonLing (14 Minggu)
    dateFormat  YYYY-MM-DD
    section Fase 1: Desain
    Analisis & Finalisasi PRD         :2026-08-01, 14d
    section Fase 2: Backend & Database
    Setup Laravel 13 & Migration DB   :2026-08-15, 14d
    API Auth & Core Modules           :2026-08-29, 14d
    section Fase 3: IoT & Streaming
    Firmware ESP32 & IoT Endpoint     :2026-09-12, 14d
    Setup MediaMTX & Live CCTV HLS    :2026-09-26, 14d
    section Fase 4: Frontend UI/UX
    Pengembangan Livewire & Leaflet   :2026-10-10, 14d
    section Fase 5: Testing & Deploy
    UAT Warga & Field Deployment      :2026-10-24, 14d
```

---

## BAB IX RISIKO & MITIGASI

1. **Jaringan Internet Lapangan Terputus:** ESP32 dilengkapi memori *buffer EEPROM/SPIFFS* untuk menyimpan sementara data saat *offline* dan mengirimkan kembali saat koneksi terhubung.
2. **Kamera CCTV Offline:** Server menjalankan cron job *ping health check* tiap 5 menit. Jika offline, admin menerima notifikasi otomatis.
3. **Privasi Kamera CCTV:** Menggunakan URL stream bertoken acak (*signed token HLS*) dengan kadaluarsa 1 jam dan membatasi pemutaran khusus user login berstatus `approved`.

---

## BAB X METRIK KEBERHASILAN

1. **Kecepatan Alert Bencana:** Notifikasi status siaga/awas sungai terkirim ke warga $\le 5$ detik setelah terbaca sensor.
2. **Adopsi Pengguna:** Minimally $80\%$ Kepala Keluarga di area RT terdaftar dan terverifikasi dalam 3 bulan pertama.
3. **Partisipasi Warga:** Peningkatan kehadiran kerja bakti sebesar $25\%$ melalui kemudahan RSVP & pengingat notifikasi.

---
*Dokumen ini merupakan spesifikasi lengkap Sistem Monitoring Lingkungan (SiMonLing).*
