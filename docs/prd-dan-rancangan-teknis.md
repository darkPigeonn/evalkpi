# PRD & Rancangan Teknis — Sistem Evaluasi KPI Independen Rumah Sakit (Multi-Tenant SaaS)

> **Versi Dokumen:** 1.1 (Diperbarui ke Model Multi-Tenant SaaS + Super Admin)  
> **Stack Teknologi:** Nuxt (Vue 3 + TypeScript + Nitro) · Tailwind CSS · Scope UI *(catatan konfirmasi di Bagian 11)* · MongoDB  
> **Prinsip Utama:** *Multi-Tenant SaaS* · *Zero Integration SIMRS* · *Privacy-by-Design (NIP & Nama Only)* · *360° Multi-Rater* · *Mobile-First*

---

## 1. Ringkasan Eksekutif & Model Bisnis SaaS

Sistem Evaluasi KPI Independen Rumah Sakit adalah platform **SaaS (Software-as-a-Service) Multi-Tenant** berbasis web yang melayani banyak rumah sakit/klinik (*tenant*) dalam satu platform terpusat, namun dengan **isolasi data ketat antar rumah sakit**.

Setiap rumah sakit dapat langsung menggunakan aplikasi dalam hitungan menit tanpa integrasi SIMRS untuk merancang formulir penilaian kinerja dinamis, menjalankan evaluasi multi-sudut (**360°**: *Self-Assessment*, Atasan Langsung, *Peer Review*), serta menghasilkan rekapitulasi skor, grade (A/B/C/D), dan rapor PDF/Excel siap cetak sesuai standar akreditasi (**STARKES/KARS**).

### Batasan Privasi (*Data Minimization Guardrail*)
Meskipun berjalan sebagai SaaS cloud, sistem memiliki profil risiko privasi sangat rendah (*low risk*) karena **tidak menyentuh database SIMRS** dan menerapkan whitelist field ketat:

| Kategori | Status | Detail Field |
| :--- | :--- | :--- |
| **Data Wajib Pegawai** | Diizinkan | `nip` (Nomor Induk Pegawai), `nama` |
| **Metadata Organisasi (Opsional)** | Diizinkan | `divisi` / `unitKerja`, `kategoriProfesi` (Medis, Keperawatan, Penunjang, Administrasi), `statusAktif` |
| **Data Sensitif / PII / Klinis** | **Dilarang Keras** | Rekam medis pasien, NIK/KTP, NPWP, gaji/tunjangan, nomor rekening, alamat rumah, tanggal lahir, nomor telepon pribadi |

---

## 2. Hierarki Aktor & Hak Akses (RBAC Multi-Tenant)

Sistem memisahkan secara tegas antara **Lapisan Platform (SaaS Owner)**, **Lapisan Tenant (Rumah Sakit)**, dan **Lapisan Penilai (Passwordless)**.

| Lapisan | Role | Scope Data | Autentikasi | Tanggung Jawab Utama |
| :--- | :--- | :--- | :--- | :--- |
| **Platform SaaS** | **`SUPER_ADMIN`** | Global (Metadata Tenant & Paket, **bukan** data evaluasi detail RS) | Email + Password (HTTP-only Cookie + opsional 2FA) | Onboarding RS/Tenant baru, kelola paket langganan/kuota/status (`TRIAL`/`ACTIVE`/`SUSPENDED`), kelola **Global Template Library (STARKES/KARS)**, buat/reset Admin HRD RS, pantau metrik platform & audit log. |
| **Tenant (RS)** | **`TENANT_ADMIN`** *(Admin HRD RS)* | Terisolasi hanya pada `tenantId` miliknya | Email + Password (HTTP-only Cookie) | Atur profil & branding kop RS, kelola master pegawai (import Excel), buat/clone Form Builder, kelola periode & matriks 360°, distribusi link penilai, pantau progres, ekspor PDF/Excel, undang staf HRD lain. |
| **Tenant (RS)** | **`TENANT_VIEWER`** *(Direksi / Komite Akreditasi — Opsional)* | Terisolasi *Read-Only* pada `tenantId` miliknya | Email + Password (HTTP-only Cookie) | Melihat dashboard analitik agregat divisi & mengunduh laporan akreditasi STARKES/KARS. |
| **Portal Penilai** | **`EVALUATOR`** *(Staf / Atasan / Peer)* | Terisolasi hanya pada penugasan di `evaluatorToken` miliknya | **Passwordless Magic Link** (`/evaluate/:token`) + verifikasi NIP | Mengisi penilaian via HP/Komputer tanpa buat akun, auto-save draft, dan kirim penilaian final. Halaman otomatis memakai logo & nama RS terkait. |

---

## 3. Product Requirements Document (PRD)

### 3.1 Modul 0 — Platform Super Admin & Manajemen Multi-Tenant (SaaS)
* **Onboarding & Manajemen Tenant (Rumah Sakit)**:
  * Tambah RS baru (`namaRS`, `slug`, `plan`, kuota pegawai/admin, masa berlaku langganan) sekaligus membuat akun **`TENANT_ADMIN` (Admin HRD) pertama** secara otomatis.
  * Ubah status tenant secara instan: `TRIAL` → `ACTIVE` → `SUSPENDED` / `EXPIRED`.
  * Saat status `SUSPENDED` atau `EXPIRED`: Admin RS masuk ke mode terkunci (atau *read-only* untuk unduh arsip lama) dan link penilaian baru tidak dapat dipublikasikan sampai langganan diperpanjang.
* **Manajemen Paket, Kuota & Feature Flags**:
  * Contoh tier paket: `TRIAL`, `BASIC`, `PRO`, `ENTERPRISE`.
  * Enforcement kuota otomatis di sisi server: `maxEmployees` (batas pegawai aktif), `maxActiveCycles` (jumlah periode aktif bersamaan), `maxAdminUsers` (batas akun HRD RS).
  * Feature flags per tenant: mis. `enable360Peer`, `enablePdfExport`, `enableCustomBranding`, `enableAuditLogs`.
* **Global Template Library (STARKES/KARS)**:
  * Super Admin dapat menyusun & memelihara template KPI standar nasional (Medis, Keperawatan, Penunjang, Administrasi).
  * Setiap RS dapat meng-**clone** template global tersebut ke ruang kerja mereka lalu memodifikasinya sesuai kebutuhan internal RS (*mempercepat onboarding RS baru*).
* **Dashboard Platform & Audit**:
  * Ringkasan jumlah RS aktif/trial/akan kadaluarsa (*expiring in 14 days*), total utilisasi kuota pegawai (agregat), riwayat perubahan paket (`subscriptionLogs`), dan log keamanan platform.
  * **Privasi Antar-Lapisan**: Super Admin tidak memiliki akses langsung ke skor/komentar individu pegawai RS tanpa mekanisme *support access* yang tercatat di `auditLogs`.

### 3.2 Modul 1 — Manajemen Data Pegawai (NIP-Based, Per Tenant)
* **Import Massal Excel/CSV**: HRD mengunduh template `.xlsx` baku (`NIP`, `Nama`, opsional `Divisi` dan `Kategori Profesi`).
* **Validasi Kuota & Pratinjau**:
  * Memeriksa sisa kuota `maxEmployees` milik RS sebelum commit ke database.
  * Deteksi duplikasi NIP di file, baris kosong, serta mode **Upsert** (NIP unik per RS; dua RS berbeda boleh memiliki NIP yang sama tanpa konflik).
* **Status Aktif/Non-Aktif**: Pegawai resign di-*soft-deactivate* (tidak memakan kuota pegawai aktif dan tidak menghapus arsip laporan akreditasi).

### 3.3 Modul 2 — Form Builder Dinamis (Standar STARKES/KARS)
* **Template Per Divisi/Profesi + Clone Global Library**: HRD dapat membuat template dari nol, menduplikasi template internal, atau mengambil dari *Global Template Library* milik platform.
* **Struktur Hierarkis Template**:
  1. **Seksi / Dimensi KPI** dengan **Bobot Persentase (%)** (validasi live total bobot = `100%`).
  2. **Pertanyaan / Indikator**: Skala **Likert** (default `1–5` label kustom, atau `1–4`), **Numerik/Persentase**, dan **Essay / Uraian Kualitatif**.
  3. **Target Peran Per Pertanyaan** *(opsional)*: Tampil untuk semua (`ALL`) atau khusus peran tertentu (`SELF`, `SUPERVISOR`, `PEER`).
* **Template Snapshot (Versioning)**: Saat periode dipublikasikan (*Published*), struktur form dibekukan (*snapshot*) ke dalam dokumen periode sehingga perubahan template di masa depan tidak merusak data historis.

### 3.4 Modul 3 — Periode Evaluasi & Konfigurasi 360°
* **Pengaturan Periode & Bobot 360°**: HRD mengatur jadwal, template, serta bobot persentase per sudut pandang (mis. Atasan `50%`, Peer `30%`, Self `20%` — atau `100%` Atasan saja; validasi total = `100%`).
* **Anonimitas Peer Review**: Opsi menyembunyikan nama/NIP rekan penilai pada rapor individu (hanya tampil rata-rata skor & kumpulan komentar anonim).
* **Matriks Penugasan (Assignment Matrix)**: Atur relasi `evaluateeNip` ↔ `evaluatorNip` + `role` via UI, tombol **Generate Otomatis Self-Assessment**, atau **Import Excel Matriks 360°**.
* **Distribusi Link Cerdas (1 Link Per Penilai Per Periode)**:
  * Seorang Kepala Ruangan yang menilai 15 perawat menerima **1 link portal unik** berisi 15 kartu target penilaian.
  * Ekspor daftar link (`NIP`, `Nama Penilai`, `Jumlah Target`, `URL Unik`) ke Excel atau salin template pesan WhatsApp internal RS.

### 3.5 Modul 4 — Portal Penilaian Web (Mobile-First, Branded Per RS)
* **Branding Otomatis Tenant**: Saat penilai membuka `/evaluate/:token`, halaman otomatis menampilkan nama & logo RS sesuai `tenantId` dari token tersebut.
* **Verifikasi NIP Ringan**: Penilai memasukkan NIP miliknya untuk membuka daftar tugas (dilindungi rate-limit).
* **Pengalaman Seluler Optimal**: Daftar tugas dengan badge peran & progres, **Auto-Save Draft** berkala (aman bila sinyal RS terputus), tombol Likert besar ramah sentuh jempol, validasi wajib isi, dan kunci jawaban saat *Submit Final*.

### 3.6 Modul 5 — Kalkulasi, Grading, Pengaturan RS & Ekspor Laporan
* **Kalkulasi Real-Time & Grading (A/B/C/D)**: Skor dihitung otomatis setiap ada submission masuk dengan ambang grade yang dapat diatur per RS/periode (default: A ≥ 85, B 70–84.99, C 55–69.99, D < 55).
* **Pengaturan Profil & Kop RS**: HRD RS mengunggah logo RS, alamat/kop cetak rapor PDF, serta melihat informasi paket & pemakaian kuota SaaS.
* **Ekspor Excel (`.xlsx`)**: Multi-sheet (Rekap Akhir & Grade, Detail Skor per Seksi, Rekap Komentar dengan aturan anonimitas *peer*).
* **Ekspor PDF Siap Cetak**:
  * **Rapor KPI Individu**: Berkop & berlogo RS masing-masing, NIP/Nama/Divisi, skor akhir & badge grade, rincian skor per dimensi, perbandingan 360°, rangkuman catatan pengembangan, dan blok tanda tangan (Pegawai, Atasan, HRD).
  * **Laporan Eksekutif Divisi/RS**: Ringkasan statistik, sebaran grade A/B/C/D, dan rata-rata performa tiap dimensi.

---

## 4. Arsitektur Sistem Multi-Tenant SaaS

Sistem menggunakan arsitektur **Full-Stack Monolith Nuxt (Nitro Server)** + **MongoDB** dengan **isolasi logis berbasis `tenantId`** yang ditegakkan secara terpusat di lapisan middleware & repository server.

```mermaid
flowchart TB
    subgraph Clients["Lapisan Klien (Browser HP & Desktop)"]
        SA["Console Super Admin SaaS (/superadmin)"]
        HRD["Dashboard Admin HRD RS (/admin)"]
        EVAL["Portal Penilaian 360° Mobile-First (/evaluate/:token)"]
    end

    subgraph NuxtApp["Aplikasi Full-Stack Nuxt (Vue 3 + Nitro Server)"]
        AUTH["Middleware Auth, RBAC & Tenant Context Resolver"]
        QUOTA["Middleware Subscription Status & Quota Guard"]
        API_SA["API Platform SaaS (Tenants, Plans, Global Templates)"]
        API_TENANT["API Tenant Scoped (Employees, Form Builder, Cycles, Settings)"]
        API_PORTAL["API Portal Penilai (Verify NIP, Draft, Submit)"]
        CALC["Engine Kalkulasi Skor & Grading 360°"]
        DOC["Engine Laporan (ExcelJS & PDF Branded per RS)"]
    end

    subgraph Storage["Penyimpanan Data Terisolasi (Shared DB + tenantId Scoping)"]
        MONGO[("MongoDB Database (Strict tenantId Index & Isolation)")]
        OBJ["Object Storage / Disk (Logo RS & Aset Kop PDF)"]
    end

    SA --> AUTH
    HRD --> AUTH
    EVAL --> AUTH

    AUTH -->|"role = SUPER_ADMIN"| API_SA
    AUTH -->|"role = TENANT_*"| QUOTA
    AUTH -->|"evaluatorToken -> tenantId"| API_PORTAL

    QUOTA --> API_TENANT
    API_PORTAL --> CALC
    API_SA --> MONGO
    API_TENANT --> MONGO
    API_PORTAL --> MONGO
    CALC --> MONGO
    DOC --> MONGO
    DOC --> OBJ
    HRD -.->|"Unduh .xlsx / .pdf"| DOC
```

### Strategi Isolasi Multi-Tenant (Keamanan Kritis)
1. **Context Injection di Nitro Middleware**: Setiap request `/api/admin/**` wajib membaca `tenantId` dari sesi JWT/cookie server-side (bukan mempercayai `tenantId` dari body/query klien!).
2. **Scoped Repository Helper**: Semua query MongoDB untuk data operasional melewati helper wajib `withTenant(tenantId, filter)` agar query tanpa `tenantId` tidak pernah lolos.
3. **Compound Unique Index**: Seluruh kunci unik bisnis diawali `tenantId` (contoh: `{ tenantId: 1, nip: 1 }`), sehingga dua rumah sakit berbeda sepenuhnya independen.
4. **Upgrade Path Enterprise**: Karena seluruh data sudah terpartisi rapi berdasarkan `tenantId`, RS kelas enterprise di masa depan tetap dapat dipindahkan ke instance/database terdedikasi (*single-tenant deployment*) dengan usaha minimal.

---

## 5. Desain Skema Database (MongoDB Multi-Tenant)

### 5.1 Relasi Antar Koleksi

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "has admins/viewers"
    TENANTS ||--o{ SUBSCRIPTION_LOGS : "tracks plan changes"
    TENANTS ||--o{ EMPLOYEES : owns
    TENANTS ||--o{ FORM_TEMPLATES : owns
    TENANTS ||--o{ EVALUATION_CYCLES : runs
    TENANTS ||--o{ EVALUATOR_TOKENS : issues
    TENANTS ||--o{ EVALUATION_ASSIGNMENTS : contains
    TENANTS ||--o{ EVALUATION_SUMMARIES : aggregates

    FORM_TEMPLATES ||--o{ EVALUATION_CYCLES : "snapshotted into"
    EMPLOYEES ||--o{ EVALUATION_ASSIGNMENTS : "evaluated as"
    EMPLOYEES ||--o{ EVALUATION_ASSIGNMENTS : "assesses as"
    EVALUATION_CYCLES ||--o{ EVALUATOR_TOKENS : scopes
    EVALUATION_CYCLES ||--o{ EVALUATION_ASSIGNMENTS : contains
    EVALUATOR_TOKENS ||--o{ EVALUATION_ASSIGNMENTS : unlocks
    EVALUATION_ASSIGNMENTS ||--o| EVALUATION_RESPONSES : produces
    EVALUATION_CYCLES ||--o{ EVALUATION_SUMMARIES : aggregates
```

### 5.2 Detail Koleksi & Indeks Multi-Tenant

#### 1. `tenants` (Master Rumah Sakit / Pelanggan SaaS)
```json
{
  "_id": "ObjectId",
  "name": "RS Harapan Sehat",
  "slug": "rs-harapan-sehat",
  "status": "ACTIVE",
  "plan": "PRO",
  "branding": {
    "logoUrl": "/uploads/tenants/rs-harapan-sehat/logo.png",
    "headerSubtitle": "Jl. Kesehatan No. 10, Surabaya",
    "primaryColor": "#0F766E"
  },
  "limits": {
    "maxEmployees": 500,
    "maxActiveCycles": 5,
    "maxAdminUsers": 5
  },
  "features": {
    "enable360Peer": true,
    "enablePdfExport": true,
    "enableCustomBranding": true
  },
  "subscriptionEndsAt": "ISODate",
  "createdBy": "ObjectId(users)",
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```
* **Indeks**: `slug` (unique), `status`, `subscriptionEndsAt`.

#### 2. `subscriptionLogs` (Riwayat Paket & Kuota SaaS)
```json
{
  "_id": "ObjectId",
  "tenantId": "ObjectId(tenants)",
  "action": "EXTEND_PLAN",
  "previousPlan": "TRIAL",
  "newPlan": "PRO",
  "previousEndsAt": "ISODate",
  "newEndsAt": "ISODate",
  "notes": "Aktivasi kontrak tahunan RS Harapan Sehat",
  "actorUserId": "ObjectId(users)",
  "createdAt": "ISODate"
}
```
* **Indeks**: `{ tenantId: 1, createdAt: -1 }`.

#### 3. `users` (Super Admin Platform & Admin/Viewer RS)
```json
{
  "_id": "ObjectId",
  "tenantId": "ObjectId(tenants) | null",
  "email": "hrd@rsharapan.id",
  "passwordHash": "argon2id_hash",
  "fullName": "Admin HRD RS Harapan",
  "role": "TENANT_ADMIN",
  "isActive": true,
  "lastLoginAt": "ISODate",
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```
* **Aturan Role**: `SUPER_ADMIN` memiliki `tenantId: null`; `TENANT_ADMIN` dan `TENANT_VIEWER` wajib memiliki `tenantId`.
* **Indeks**: `email` (unique), `{ tenantId: 1, role: 1 }`.

#### 4. `employees` (Master Pegawai Per RS — Zero Sensitive PII)
```json
{
  "_id": "ObjectId",
  "tenantId": "ObjectId(tenants)",
  "nip": "198904122015012001",
  "nama": "Ns. Siti Rahmawati, S.Kep",
  "divisi": "Rawat Inap Bedah",
  "kategoriProfesi": "KEPERAWATAN",
  "isActive": true,
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```
* **Indeks**: `{ tenantId: 1, nip: 1 }` (unique), `{ tenantId: 1, isActive: 1 }`, `{ tenantId: 1, divisi: 1 }`.
* **Validasi Schema**: `strict: true` (menolak field sensitif seperti `nik`, `gaji`, `noHp`, `rekamMedis`).

#### 5. `formTemplates` (Template Global Platform & Template Khusus RS)
```json
{
  "_id": "ObjectId",
  "tenantId": "ObjectId(tenants) | null",
  "isGlobalTemplate": false,
  "clonedFromTemplateId": "ObjectId(formTemplates) | null",
  "name": "KPI Keperawatan Standar STARKES 2026",
  "targetCategory": "KEPERAWATAN",
  "version": 2,
  "isArchived": false,
  "sections": [
    {
      "sectionId": "sec_klinis",
      "title": "Mutu Asuhan & Keselamatan Pasien",
      "weightPercent": 50,
      "order": 1,
      "questions": [
        {
          "questionId": "q_01",
          "text": "Kepatuhan terhadap 6 Sasaran Keselamatan Pasien (SKP)",
          "type": "LIKERT",
          "required": true,
          "targetRoles": ["SELF", "SUPERVISOR", "PEER"],
          "scale": { "min": 1, "max": 5, "labels": { "1": "Sangat Kurang", "2": "Kurang", "3": "Cukup", "4": "Baik", "5": "Sangat Baik" } }
        }
      ]
    }
  ],
  "createdBy": "ObjectId(users)",
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```
* **Aturan**: Jika `isGlobalTemplate: true`, maka `tenantId: null` (dikelola Super Admin, bisa dibaca & di-clone oleh semua tenant).
* **Indeks**: `{ tenantId: 1, isArchived: 1 }`, `{ isGlobalTemplate: 1, targetCategory: 1 }`.

#### 6. `evaluationCycles` (Periode Penilaian & Snapshot Form Per RS)
```json
{
  "_id": "ObjectId",
  "tenantId": "ObjectId(tenants)",
  "title": "Evaluasi KPI Semester I 2026 — Keperawatan",
  "startDate": "ISODate",
  "endDate": "ISODate",
  "status": "ACTIVE",
  "sourceTemplateId": "ObjectId(formTemplates)",
  "formSnapshot": { "...salinan lengkap sections & questions saat publish..." },
  "roleWeights": { "SUPERVISOR": 50, "PEER": 30, "SELF": 20 },
  "anonymizePeer": true,
  "gradeRules": [
    { "grade": "A", "label": "Sangat Baik", "minScore": 85 },
    { "grade": "B", "label": "Baik", "minScore": 70 },
    { "grade": "C", "label": "Cukup", "minScore": 55 },
    { "grade": "D", "label": "Perlu Pembinaan", "minScore": 0 }
  ],
  "createdBy": "ObjectId(users)",
  "createdAt": "ISODate",
  "updatedAt": "ISODate"
}
```
* **Indeks**: `{ tenantId: 1, status: 1 }`, `{ tenantId: 1, startDate: -1 }`.

#### 7. `evaluatorTokens` (Link Unik Portal Per Penilai Per Periode)
* Field: `_id`, `tenantId`, `cycleId`, `evaluatorNip`, `tokenHash` (SHA-256), `expiresAt`, `isRevoked`, `failedNipAttempts`, `lockedUntil`, `lastAccessedAt`.
* **Indeks**: `tokenHash` (unique), `{ tenantId: 1, cycleId: 1, evaluatorNip: 1 }` (unique).

#### 8. `evaluationAssignments` (Matriks Relasi 360° Per RS)
* Field: `_id`, `tenantId`, `cycleId`, `evaluateeNip`, `evaluatorNip`, `role` (`SELF`|`SUPERVISOR`|`PEER`), `status` (`PENDING`|`DRAFT`|`SUBMITTED`), `submittedAt`.
* **Indeks**: `{ tenantId: 1, cycleId: 1, evaluateeNip: 1, evaluatorNip: 1, role: 1 }` (unique), `{ tenantId: 1, cycleId: 1, evaluatorNip: 1 }`.

#### 9. `evaluationResponses` (Jawaban Detail & Draft Auto-Save)
* Field: `_id`, `tenantId`, `cycleId`, `assignmentId` (unique), `evaluateeNip`, `evaluatorNip`, `role`, `answers[]`, `computedSectionScores[]`, `computedTotalScore`, `isFinal`, `submittedAt`.
* **Indeks**: `assignmentId` (unique), `{ tenantId: 1, cycleId: 1, evaluateeNip: 1 }`.

#### 10. `evaluationSummaries` (Rekapitulasi Agregat 360° Per Pegawai Per RS)
* Field: `_id`, `tenantId`, `cycleId`, `evaluateeNip`, `evaluateeSnapshot` (`nama`, `divisi`, `kategoriProfesi`), `roleBreakdown`, `sectionBreakdown`, `finalScore`, `grade`, `gradeLabel`, `completionPercent`, `calculatedAt`.
* **Indeks**: `{ tenantId: 1, cycleId: 1, evaluateeNip: 1 }` (unique), `{ tenantId: 1, cycleId: 1, grade: 1 }`.

#### 11. `auditLogs` (Log Audit Platform & Tenant)
* Field: `_id`, `scope` (`PLATFORM`|`TENANT`), `tenantId` (`ObjectId | null`), `actorUserId`, `action`, `metadata`, `createdAt`.
* **Indeks**: `{ scope: 1, createdAt: -1 }`, `{ tenantId: 1, createdAt: -1 }`.

---

## 6. Alur Kerja SaaS & Kalkulasi Penilaian 360°

### 6.1 Alur Onboarding SaaS & Evaluasi End-to-End

```mermaid
flowchart LR
    S0["0. Super Admin Buat Tenant RS, Atur Paket/Kuota & Akun HRD"]
    S1["1. HRD RS Upload Pegawai (NIP & Nama via Excel)"]
    S2["2. HRD Buat / Clone Form STARKES/KARS (Likert, Bobot %, Essay)"]
    S3["3. HRD Buat Periode, Matriks 360° & Bagikan Link Unik"]
    S4["4. Penilai Isi via Link Branded RS (Verifikasi NIP + Auto-Save)"]
    S5["5. Kalkulasi Otomatis 360°, Grade A/B/C/D & Export PDF/Excel"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5
```

### 6.2 Sequence Diagram Penilaian 360° (Multi-Tenant Scoped)

```mermaid
sequenceDiagram
    actor SA as Super Admin SaaS
    actor HRD as Admin HRD RS (Tenant)
    participant API as Nuxt Nitro Server
    participant DB as MongoDB
    actor Eval as Penilai (Self / Atasan / Peer)

    SA->>API: Buat Tenant RS + Paket/Kuota + Akun Admin HRD
    API->>DB: Insert tenants & users (role TENANT_ADMIN)

    HRD->>API: Login & Publikasikan Periode + Matriks 360°
    API->>API: Cek Tenant Status (ACTIVE) & Quota Guard
    API->>DB: Snapshot Form + Buat Assignments & Evaluator Tokens (ber-tenantId)
    API-->>HRD: Daftar Link Unik per Penilai

    HRD-->>Eval: Kirim Link Portal (/evaluate/:token)
    Eval->>API: Buka Link & Input NIP Verifikasi
    API->>DB: Resolve tokenHash -> tenantId + Validasi Status Tenant & NIP
    API-->>Eval: Tampilkan Portal Branded RS & Daftar Tugas Penilaian

    loop Pengisian Formulir
        Eval->>API: Auto-Save Draft Jawaban
        API->>DB: Upsert evaluationResponses (scoped tenantId, isFinal false)
    end

    Eval->>API: Klik Submit Final
    API->>API: Validasi Kelengkapan & Hitung Skor Submission
    API->>DB: Kunci Jawaban & Hitung Ulang evaluationSummaries (360° + Grade)
    API-->>Eval: Konfirmasi Penilaian Berhasil Disimpan

    HRD->>API: Unduh Rapor PDF Individu / Rekap Excel
    API->>DB: Query evaluationSummaries (scoped tenantId) + Branding Kop RS
    API-->>HRD: File PDF / Excel Siap Cetak
```

### 6.3 Rumus Kalkulasi Skor & Grading

1. **Normalisasi Indikator Likert ke Skala 0–100** (nilai pilihan $x$, skala maksimum $S_{\max}$, default 5):
   $$\text{SkorIndikator}_{100} = \frac{x}{S_{\max}} \times 100$$

2. **Skor Seksi & Skor Per Submission**:
   Untuk setiap seksi $k$ dengan $n_k$ indikator kuantitatif dan bobot seksi $w_k$ ($\sum w_k = 100\%$):
   $$\text{SkorSeksi}_k = \frac{1}{n_k} \sum_{i=1}^{n_k} \text{SkorIndikator}_{k,i}, \qquad \text{SkorSubmission} = \sum_{k} \left(\text{SkorSeksi}_k \times \frac{w_k}{100}\right)$$

3. **Agregasi 360° dengan *Proportional Weight Rebalancing***:
   Untuk sudut pandang aktif $r \in \{\text{SELF}, \text{SUPERVISOR}, \text{PEER}\}$ dengan rata-rata skor $\bar{S}_r$ dan bobot $W_r$:
   $$\text{SkorAkhir} = \frac{\sum_{r \in R_{\text{aktif}}} \left(\bar{S}_r \times W_r\right)}{\sum_{r \in R_{\text{aktif}}} W_r}$$
   *(Bila suatu peran tidak tersedia pada pegawai tertentu, bobot peran aktif diseimbangkan proporsional agar skor maksimal tetap 100, sambil tetap menampilkan persentase kelengkapan penilai.)*

4. **Grade Default (Dapat Dikonfigurasi Per RS/Periode)**:
   * **A** (*Sangat Baik*): $\text{SkorAkhir} \ge 85$
   * **B** (*Baik*): $70 \le \text{SkorAkhir} < 85$
   * **C** (*Cukup*): $55 \le \text{SkorAkhir} < 70$
   * **D** (*Perlu Pembinaan*): $\text{SkorAkhir} < 55$

---

## 7. Scope UI & Peta Halaman (Nuxt Pages)

### 7.1 Area Platform Super Admin (`/superadmin/**`)
| Route | Halaman | Komponen & Fungsi Utama |
| :--- | :--- | :--- |
| `/superadmin` | Dashboard Platform SaaS | Metrik RS aktif/trial/expired, daftar langganan segera habis, total pemakaian kuota platform. |
| `/superadmin/tenants` | Manajemen Rumah Sakit | Tabel RS, tombol **Tambah RS Baru** (sekaligus buat Admin HRD pertama), filter status/paket, aksi cepat Suspend/Aktifkan. |
| `/superadmin/tenants/[id]` | Detail Tenant RS | Edit paket, batas kuota (`maxEmployees`, `maxActiveCycles`, `maxAdminUsers`), perpanjang tanggal langganan, toggle feature flags, daftar admin RS & reset password, riwayat `subscriptionLogs`. |
| `/superadmin/global-templates` | Library Template STARKES/KARS | Buat & kelola template KPI global standar RS (Medis, Keperawatan, Penunjang, Administrasi) yang dapat di-clone semua tenant. |
| `/superadmin/audit-logs` | Log Audit Platform | Filter & telusuri aktivitas administratif penting di seluruh platform. |

### 7.2 Area Admin HRD Rumah Sakit (`/admin/**`)
| Route | Halaman | Komponen & Fungsi Utama |
| :--- | :--- | :--- |
| `/login` | Login Terpadu | Login untuk Super Admin & Admin RS; redirect otomatis ke `/superadmin` atau `/admin` berdasarkan role. |
| `/admin` | Dashboard HRD RS | KPI cards (periode aktif, % progres, pemakaian kuota pegawai), grafik sebaran grade A/B/C/D per divisi. |
| `/admin/employees` | Master Pegawai RS | Tabel pencarian/filter (NIP, Nama, Divisi, Status), modal **Import Excel** dengan preview validasi & indikator sisa kuota paket. |
| `/admin/templates` | Template Form RS | Daftar template milik RS + modal **"Ambil dari Library STARKES/KARS"** untuk clone template global. |
| `/admin/templates/[id]` | **Form Builder Dinamis** | Editor seksi & pertanyaan, indikator live total bobot (`100%`), *Live Preview* HP/Desktop. |
| `/admin/cycles` | Manajemen Periode | Daftar siklus evaluasi, wizard buat periode (template, bobot 360°, aturan grade). |
| `/admin/cycles/[id]` | Detail & Matriks 360° | Matriks penugasan + import Excel, daftar & ekspor link penilai, monitor progres, re-open submission. |
| `/admin/cycles/[id]/reports` | Rekap & Ekspor Laporan | Tabel skor/grade, filter divisi, **Export Excel**, **Cetak PDF Individu & Divisi** (dengan kop RS). |
| `/admin/settings` | Profil RS, Tim & Paket | Upload logo RS & kop surat PDF, kelola akun HRD/Viewer tambahan RS, lihat detail paket & pemakaian kuota SaaS. |

### 7.3 Area Portal Penilai (`/evaluate/**` — Mobile-First)
| Route | Halaman | Komponen & Fungsi Utama |
| :--- | :--- | :--- |
| `/evaluate/[token]` | Verifikasi NIP (Branded RS) | Logo & nama RS otomatis dari token, nama periode, input NIP penilai. |
| `/evaluate/[token]/tasks` | Daftar Target Penilaian | Progress bar, kartu staf yang harus dinilai dengan badge peran & status. |
| `/evaluate/[token]/form/[assignmentId]` | **Formulir Penilaian** | Sticky header, tombol Likert ramah jempol, indikator auto-save draft, essay, dialog konfirmasi submit final. |

---

## 8. Keamanan Multi-Tenant & Ketahanan Operasional

1. **Isolasi Tenant Ketat**: Tidak ada endpoint `/api/admin/**` yang menerima `tenantId` dari klien; `tenantId` mutlak diambil dari sesi terverifikasi di server. Pengujian otomatis (*integration test*) wajib memverifikasi skenario *cross-tenant access denial* (Tenant A tidak dapat membaca/mengubah resource ID milik Tenant B).
2. **Proteksi Magic Link**: Token acak 256-bit (`crypto.randomBytes(32)`), hash SHA-256 di DB, rate-limit verifikasi NIP (maks 5 kali gagal / 15 menit), otomatis tidak aktif saat periode `CLOSED` atau tenant `SUSPENDED`.
3. **Autentikasi Admin & Super Admin**: Password hash `argon2id`/`bcrypt`, cookie HTTP-only (`SameSite=Lax`, `Secure`), pemisahan middleware role (`requireSuperAdmin`, `requireTenantAdmin`, `requireTenantAccess`).
4. **Backup & Recovery**: Backup harian MongoDB terenkripsi; dukungan ekspor arsip data per `tenantId` bila suatu RS berhenti berlangganan (*data portability*).

---

## 9. Rencana Struktur Proyek Nuxt & Roadmap Implementasi

### 9.1 Struktur Direktori Proyek
```text
evalkpi/
├── docker-compose.yml
├── nuxt.config.ts
├── app/
│   ├── layouts/
│   │   ├── superadmin.vue        # Sidebar console platform SaaS
│   │   ├── admin.vue             # Sidebar + Topbar HRD RS (branded)
│   │   └── portal.vue            # Layout bersih mobile-first penilai
│   ├── pages/
│   │   ├── login.vue
│   │   ├── superadmin/
│   │   │   ├── index.vue
│   │   │   ├── tenants/index.vue
│   │   │   ├── tenants/[id].vue
│   │   │   ├── global-templates/index.vue
│   │   │   └── audit-logs/index.vue
│   │   ├── admin/
│   │   │   ├── index.vue
│   │   │   ├── employees/index.vue
│   │   │   ├── templates/index.vue
│   │   │   ├── templates/[id].vue
│   │   │   ├── cycles/
│   │   │   │   ├── index.vue
│   │   │   │   ├── [id]/index.vue
│   │   │   │   └── [id]/reports.vue
│   │   │   └── settings/index.vue
│   │   └── evaluate/
│   │       └── [token]/
│   │           ├── index.vue
│   │           ├── tasks.vue
│   │           └── form/[assignmentId].vue
│   └── components/
│       ├── superadmin/           # TenantFormModal, QuotaBadge, PlanEditor
│       ├── form-builder/         # Editor seksi, bobot, pertanyaan Likert/Essay
│       ├── evaluation/           # LikertPicker, AutoSaveBadge, ProgressHeader
│       └── reports/              # GradeBadge, ScoreBreakdownTable
├── server/
│   ├── api/
│   │   ├── auth/                 # login, logout, me
│   │   ├── superadmin/           # tenants, subscriptions, global-templates, stats, logs
│   │   ├── admin/
│   │   │   ├── settings/         # profil RS, upload logo, kelola tim HRD
│   │   │   ├── employees/        # CRUD + import-excel (quota-checked)
│   │   │   ├── templates/        # CRUD + clone-global
│   │   │   └── cycles/           # CRUD, publish, assignments, tokens, reports
│   │   └── portal/               # verify-nip, tasks, draft, submit
│   ├── models/                   # Mongoose schemas (strict mode + tenantId)
│   ├── services/
│   │   ├── tenantGuard.ts        # Enforcement isolasi tenant & cek kuota paket
│   │   ├── kpiCalculator.ts      # Engine kalkulasi & normalisasi 360°
│   │   ├── excelService.ts       # Import pegawai/matriks & export rekap
│   │   └── pdfService.ts         # Generator rapor PDF berkop RS
│   └── utils/                    # auth, crypto/token, rateLimiter, validation
└── docs/
    └── prd-dan-rancangan-teknis.md
```

### 9.2 Roadmap Implementasi Bertahap
* **Fase 1 — Fondasi Multi-Tenant, Auth & Super Admin**: Inisialisasi Nuxt + Tailwind + UI Library + MongoDB, seed Super Admin pertama, RBAC & Tenant Guard Middleware, Console Super Admin (CRUD Tenant RS, paket/kuota, aktivasi/suspend, buat Admin HRD pertama).
* **Fase 2 — Profil RS, Master Pegawai & Global/Tenant Form Builder**: Halaman `/admin/settings` (branding & logo RS), CRUD + Import Excel Pegawai (cek kuota `maxEmployees`), Form Builder Dinamis + *Global Template Library* STARKES/KARS yang bisa di-clone.
* **Fase 3 — Siklus Evaluasi & Portal 360°**: Pembuatan periode (snapshot form, bobot 360°, aturan grade), Matriks Penugasan + Import Excel, generasi link unik, Portal Penilai mobile-first berlogo RS (verifikasi NIP + auto-save draft + submit).
* **Fase 4 — Kalkulasi, Dashboard & Export Laporan**: Engine skor & grading 360°, dashboard progres HRD & dashboard metrik Super Admin, ekspor Excel multi-sheet, dan cetak PDF Rapor Individu & Divisi berkop RS.
* **Fase 5 — Hardening, Uji Isolasi Tenant & Packaging**: Pengujian *cross-tenant security*, uji skenario 360° lengkap, Docker Compose produksi, serta dokumentasi operasional.

---

## 10. Poin Konfirmasi Sebelum Implementasi

Mohon konfirmasi singkat atas 5 poin berikut sebelum kita masuk ke tahap coding:
1. **"Scope UI"**: Apakah yang dimaksud adalah **cakupan halaman/UI** (Bagian 7), atau merujuk pada **library komponen UI tertentu** (misalnya `@nuxt/ui`, `shadcn-vue`, atau design system khusus bernama *Scope UI*)?
2. **Alur Registrasi RS (Tenant)**: Apakah RS baru dibuat secara **manual oleh Super Admin** saja (*B2B sales-led onboarding*), atau perlu halaman **self-signup trial publik** di landing page?
3. **Kolom Opsional Master Pegawai**: Apakah import Excel pegawai boleh menyertakan kolom opsional **Divisi/Unit** & **Kategori Profesi** di samping `NIP` & `Nama`, atau mutlak hanya 2 kolom (`NIP` & `Nama`)?
4. **Engine PDF**: Lebih memilih **`pdfmake`** (ringan & cepat di server) atau **Playwright HTML-to-PDF** (tampilan cetak identik dengan halaman Tailwind + grafik radar)?
5. **Rumus Normalisasi Likert 1–5**: Gunakan skala lurus ($\frac{x}{5}\times 100$, nilai 1 = 20) atau rentang penuh ($\frac{x-1}{4}\times 100$, nilai 1 = 0)?
