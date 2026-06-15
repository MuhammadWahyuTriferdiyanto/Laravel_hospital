# 🏥 RS MediCare — Hospital Management System

<div align="center">

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-FB70A9?style=for-the-badge)
![TailwindCSS](https://img.shields.io/badge/Tailwind-CDN-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Midtrans](https://img.shields.io/badge/Midtrans-Payment-00AED6?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Sistem manajemen rumah sakit lengkap berbasis web dengan 5 role pengguna, rekam medis digital, antrian otomatis, dan pembayaran Midtrans.**

[✨ Fitur](#-fitur) · [🚀 Instalasi](#-instalasi) · [🔑 Akun Demo](#-akun-demo)

</div>

---

## 👥 Role & Akses

| Role | Dashboard | Akses Utama |
|------|-----------|-------------|
| 🛡 **Superadmin** | `/admin/dashboard` | Semua fitur |
| 👔 **Admin** | `/admin/dashboard` | Dokter, pasien, kamar, obat, jadwal, pembayaran |
| 👨‍⚕️ **Dokter** | `/doctor/dashboard` | Jadwal pasien, rekam medis, resep obat |
| 👩‍⚕️ **Perawat** | `/nurse/dashboard` | Antrian pasien, input tanda vital |
| 🧑 **Pasien** | `/patient/dashboard` | Booking janji, rekam medis, pembayaran |

---

## ✨ Fitur

### 🛡 Admin Panel
- 📊 Dashboard statistik real-time (pasien, dokter, revenue, kamar)
- 👨‍⚕️ Manajemen dokter — CRUD + jadwal praktik per hari
- 🧑 Manajemen pasien — riwayat lengkap, rekam medis, alergi
- 🛏 Manajemen kamar & rawat inap — VIP, Kelas 1-3, ICU, IGD
- 💊 Farmasi & stok obat — alert stok menipis & kadaluarsa
- 📅 Monitor jadwal & antrian semua dokter
- 💳 Laporan pembayaran & pendapatan bulanan

### 👨‍⚕️ Dokter
- 📅 Jadwal pasien hari ini dengan nomor antrian
- 📋 Input rekam medis — anamnesis, diagnosis, kode ICD-10, tindakan
- 💊 Resep obat digital — pilih obat, dosis, instruksi
- 🔄 Tindak lanjut pasien (1 minggu, 2 minggu, 1 bulan)
- 📜 Riwayat rekam medis semua pasien

### 👩‍⚕️ Perawat
- 📋 Antrian pasien hari ini
- 🩺 Input tanda vital — tekanan darah, suhu, nadi, pernapasan, BB, TB
- ✅ Update status pasien otomatis ke "Sedang Diperiksa"

### 🧑 Pasien
- 📅 Booking janji online — **wizard 4 langkah** (Livewire real-time)
- 💳 Pembayaran via **Midtrans** — transfer bank, e-wallet, QRIS
- 📋 Lihat rekam medis & hasil pemeriksaan
- 💊 Lihat resep obat dari dokter

---

## 🗄️ Database (13 Tabel)

```
users · doctors · doctor_schedules · nurses · patients
appointments · medical_records · prescriptions
rooms · inpatients · medicines · payments · notifications
```

---

## 🔄 Alur Sistem

```
Pasien booking janji (Livewire 4-step wizard)
    ↓ Admin konfirmasi
    ↓ Perawat input tanda vital
    ↓ Dokter isi rekam medis + resep
    ↓ Sistem generate tagihan
    ↓ Pasien bayar via Midtrans Snap
    ↓ Admin monitor di dashboard
```

---

## 🚀 Instalasi

```bash
# 1. Clone & install
git clone https://github.com/USERNAME/hospital-management.git
cd hospital-management
composer install
composer require livewire/livewire midtrans/midtrans-php

# 2. Setup environment
cp .env.example .env
php artisan key:generate
```

### Konfigurasi `.env`
```env
APP_NAME="RS MediCare"
APP_URL=http://127.0.0.1:8000
DB_DATABASE=hospital_db
DB_USERNAME=root
DB_PASSWORD=
SESSION_DRIVER=file
CACHE_STORE=file
QUEUE_CONNECTION=sync
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxx
MIDTRANS_IS_PRODUCTION=false
```

### Daftarkan Middleware di `bootstrap/app.php`
```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'role' => \App\Http\Middleware\RoleMiddleware::class,
    ]);
})
```

### Daftarkan Livewire di `AppServiceProvider.php`
```php
use Livewire\Livewire;

public function boot(): void {
    Livewire::component('patient.appointment-booking',
        \App\Http\Livewire\Patient\AppointmentBooking::class);
    Livewire::component('doctor.medical-record-form',
        \App\Http\Livewire\Doctor\MedicalRecordForm::class);
}
```

```bash
# 3. Migrasi & jalankan
php artisan migrate:fresh --seed
php artisan storage:link
php artisan serve
```

Buka: **http://127.0.0.1:8000/login** 🎉

---

## 🔑 Akun Demo

| Role | Email | Password |
|------|-------|----------|
| 🛡 Superadmin | superadmin@hospital.com | password |
| 👔 Admin | admin@hospital.com | password |
| 👨‍⚕️ Dokter | budi@hospital.com | password |
| 👩‍⚕️ Perawat | siti@hospital.com | password |
| 🧑 Pasien | pasien@hospital.com | password |

---

## 💳 Testing Midtrans Sandbox

```
Nomor Kartu : 4811 1111 1111 1114
CVV         : 123  |  Expired : 01/25  |  OTP : 112233
```

---

## 🧰 Tech Stack

| Teknologi | Kegunaan |
|-----------|---------|
| Laravel 12 | Backend framework |
| PHP 8.2+ | Server-side language |
| Livewire 3 | Real-time interaktif |
| Tailwind CSS | UI styling (CDN) |
| MySQL | Database |
| Midtrans | Payment gateway |

---

## 📜 Lisensi

MIT License

---

<div align="center">
Dibuat dengan ❤️ untuk pelayanan kesehatan Indonesia 🇮🇩

⭐ Kasih bintang kalau project ini membantu!
</div>
