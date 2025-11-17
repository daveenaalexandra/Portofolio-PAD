# 📁 Project Portfolio API – Laravel Backend  REST API

Sistem REST API komprehensif untuk mengelola proyek sistem informasi manajemen proyek aplikasi dasar mahasiswa teknologi rekayasa perangkat lunak UGM.  
Dibangun menggunakan **Laravel**, otentikasi **Google Login**, dan **Laravel Sanctum**.

---

## ✨ Fitur Utama

### 🔐 Otentikasi Google (Domain Tertentu)
- Hanya menerima email **@mail.ugm.ac.id** atau **@ugm.ac.id**.
- Login + registrasi otomatis.
- Token berbasis **Laravel Sanctum**.

### 👥 Relasi Tim Proyek (Many-to-Many Pivot)
- Tabel pivot **user_projects** menyimpan kolom **role**  
  (misal: `"pm"`, `"fe"`, `"be"`).

### 🧪 Database Seeder & Factory
- Seeder untuk Users, Projects, Companies, Comments.
- Memudahkan testing & pengembangan frontend.

### ⚡ Optimisasi Query
- Menggunakan **Eager Loading** pada endpoint detail.
- Menghindari masalah N+1 Query.

---

## 🗄️ Arsitektur Database

### **users**
Menyimpan data mahasiswa (profil, kontak, role).

### **projects**
Detail proyek seperti judul, deskripsi, video, tahun, tipe.

### **companies**
Daftar perusahaan rekanan.

### **comments**
Komentar terkait proyek (relasi `user_id` dan `project_id`).

### **user_projects** (Pivot)
- Menghubungkan users ↔ projects  
- Menyimpan role tiap user dalam proyek.

---

## 🚀 Instalasi & Setup

### 1️⃣ Clone Repository
```bash
git clone [URL_REPO_ANDA]
cd [NAMA_FOLDER_PROYEK]
