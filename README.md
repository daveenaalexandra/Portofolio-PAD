API Backend Portofolio Proyek SIMPAD Ini adalah backend REST API yang komprehensif, dibangun menggunakan Laravel 10, untuk sistem manajemen portofolio proyek. API ini dirancang untuk menangani semua kebutuhan data untuk aplikasi frontend (seperti React/Vue), yang menampilkan proyek-proyek mahasiswa (mirip dengan portofolio PAD UGM).Fitur utama dari API ini mencakup otentikasi aman berbasis token (Sanctum), manajemen relasi tim yang detail (lengkap dengan peran per proyek), dan database seeder canggih untuk menghasilkan data dummy yang realistis untuk pengembangan dan presentasi.Fitur UtamaOtentikasi Sanctum: Sistem login (POST /login/google) dan logout (POST /logout) berbasis token yang aman.Validasi Email Khusus: Otentikasi dibatasi hanya untuk email yang berdomain @mail.ugm.ac.id atau @ugm.ac.id.Manajemen Tim & Peran: Menggunakan tabel pivot (user_projects) untuk membuat relasi many-to-many antara users dan projects, dengan kolom role khusus untuk mencatat peran setiap anggota (misal: 'pm', 'fe', 'be').Validasi Form Request: Menggunakan Form Request kustom (DataProjectRequest) untuk validasi backend yang bersih dan kuat saat membuat proyek baru.Database Seeder & Factory: Dilengkapi dengan seeder dan factory untuk Users, Projects, Companies, dan Comments. Seeder secara otomatis membuat relasi tim dan komentar yang realistis.Optimasi Kueri: Endpoint untuk detail data (seperti GET /project/{id}) menggunakan eager loading (with()) untuk mencegah masalah N+1 query dan memastikan performa API tetap cepat.Arsitektur DatabaseAPI ini menggunakan 5 tabel utama untuk mengelola data:users: Menyimpan data mahasiswa/anggota, termasuk info profil, kontak, dan peran (admin atau member).projects: Menyimpan semua detail proyek, seperti judul, deskripsi, tautan video, dan tipe proyek (pad1, pad2, pad12).companies: Menyimpan daftar perusahaan rekanan.comments: Menyimpan komentar dari pengguna yang terkait dengan proyek tertentu.user_projects: Tabel pivot penting yang menghubungkan users dan projects. Ini adalah inti dari fitur manajemen tim, karena tabel ini juga menyimpan kolom role (pm, uiux, fe, be, dev).Instalasi & Setup LokalPanduan ini untuk menjalankan API di lingkungan lokal Anda.1. Persiapan AwalClone repositori ini:git clone [URL_REPO_ANDA]
cd [NAMA_FOLDER_PROYEK]
Install dependensi PHP (Composer):composer install
Salin file environment dan buat app key:cp .env.example .env
php artisan key:generate
2. Setup DatabaseBuka file .env yang baru saja Anda buat.Perbarui variabel DB_ dengan kredensial database MySQL lokal Anda:DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
3. Migrasi & Seeding (PENTING)Jalankan perintah ini di terminal Anda. Perintah ini akan:migrate:fresh: Menghapus semua tabel lama (jika ada) dan menjalankan semua file migrasi Anda untuk membangun struktur database yang baru dan bersih.--seed: Menjalankan file DatabaseSeeder.php untuk mengisi database Anda dengan data dummy yang realistis (users, projects, companies, comments, dan relasi tim).php artisan migrate:fresh --seed
4. Jalankan Serverphp artisan serve
API Anda sekarang berjalan dan siap diuji di http://localhost:8000Panduan Endpoint API (Dokumentasi)Semua endpoint diawali dengan prefiks /api.Rute OtentikasiPOST /login/googleMencoba login atau mendaftar (register) pengguna. Jika email belum ada, pengguna baru akan dibuat (firstOrCreate).Otentikasi: PublikCatatan: Email wajib berakhiran @mail.ugm.ac.id atau @ugm.ac.id.Body (JSON):{
  "email": "nama.anda@mail.ugm.ac.id"
}
Respons Sukses (200 OK):{
  "status": "success",
  "message": "Login Success",
  "user": {
    "user_id": 1,
    "username": "nama.anda",
    "email": "nama.anda@mail.ugm.ac.id",
    ...
  },
  "authorisation": {
    "token": "1|aBcDeFgHiJkLmNoPqRsTuVwXyZ...",
    "type": "bearer"
  }
}
POST /logoutMenghapus (revoke) token yang sedang digunakan untuk request.Otentikasi: Membutuhkan Bearer TokenGET /userMendapatkan detail pengguna yang sedang login (berdasarkan token).Otentikasi: Membutuhkan Bearer TokenRute Proyek & KomentarPOST /addprojectMembuat proyek baru dan langsung menugaskan anggota tim (mahasiswa) beserta peran mereka.Otentikasi: Membutuhkan Bearer TokenValidasi: Menggunakan DataProjectRequest untuk memastikan semua data valid.Body (JSON):{
  "title": "Proyek Baru Saya",
  "description": "Ini adalah deskripsi dari proyek baru saya.",
  "cover_image_url": "[https://example.com/cover.jpg](https://example.com/cover.jpg)",
  "youtube_video_url": "[https://www.youtube.com/watch?v=dQw4w9WgXcQ](https://www.youtube.com/watch?v=dQw4w9WgXcQ)",
  "project_year": 2025,
  "project_type": "pad1",
  "students": [
    { "user_id": 1, "role": "pm" },
    { "user_id": 2, "role": "be" },
    { "user_id": 3, "role": "fe" }
  ]
}
POST /project/{project_id}/commentsMenambahkan komentar baru ke sebuah proyek.Otentikasi: Membutuhkan Bearer TokenParameter URL: {project_id} (misal: /api/project/1/comments)Body (JSON):{
  "content": "Ini adalah isi komentar saya."
}
GET /projectMengambil daftar semua proyek (dipaginasi, 6 proyek per halaman).Otentikasi: PublikQuery Params (Opsional): ?page=2GET /project/{id}Mengambil data detail dari satu proyek, lengkap dengan daftar anggota tim (users) dan semua komentarnya (comments).Otentikasi: PublikParameter URL: {id} (misal: /api/project/1)Rute Navigasi & Data PendukungGET /mahasiswaMengambil daftar semua pengguna (mahasiswa) dalam sistem.Otentikasi: PublikGET /mahasiswa/{id}Mengambil profil detail dari satu mahasiswa, lengkap dengan daftar proyek yang pernah diikutinya (projects).Otentikasi: PublikParameter URL: {id} (misal: /api/mahasiswa/1)GET /companyMengambil daftar semua perusahaan rekanan.Otentikasi: PublikGET /homeEndpoint gabungan untuk dashboard utama. Mengembalikan data companies dan projects (paginasi).Otentikasi: PublikGET /studentsEndpoint ringan untuk mengambil user_id dan fullname semua user. Didesain untuk mengisi dropdown di frontend (misalnya saat memilih anggota tim untuk POST /addproject).Otentikasi: Publik
