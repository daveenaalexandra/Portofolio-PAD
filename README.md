Sistem Portofolio Proyek (API Backend)Ini adalah backend REST API yang komprehensif yang dibangun menggunakan Laravel. Sistem ini dirancang untuk mengelola portofolio proyek digital untuk sebuah organisasi atau universitas (seperti Proyek "PAD" UGM).API ini menangani manajemen data untuk pengguna (mahasiswa), proyek, perusahaan rekanan, dan komentar, serta menyediakan otentikasi yang aman menggunakan Laravel Sanctum.Fitur unik dari API ini adalah:Otentikasi Google: Login dibatasi hanya untuk email yang berdomain @mail.ugm.ac.id atau @ugm.ac.id.Relasi Tim yang Detail: Menggunakan tabel pivot many-to-many (user_projects) yang menyimpan peran spesifik (role) untuk setiap anggota tim dalam sebuah proyek (misalnya, 'pm', 'fe', 'be').Data Seeder: Dilengkapi dengan database seeder untuk mengisi data palsu (proyek, pengguna, komentar) secara otomatis, ideal untuk testing dan pengembangan frontend.Arsitektur DatabaseStruktur database dirancang untuk menjadi relasional dan efisien, berpusat pada proyek dan pengguna.users: Menyimpan data mahasiswa/anggota (info profil, kontak, peran 'admin' atau 'member').projects: Menyimpan detail setiap proyek (judul, deskripsi, tautan video, tipe proyek).companies: Menyimpan daftar perusahaan rekanan.comments: Menyimpan komentar yang terkait dengan user_id dan project_id.user_projects: Tabel pivot Many-to-Many yang menghubungkan users dan projects, serta menyimpan kolom role untuk setiap anggota tim.Fitur UtamaOtentikasi Sanctum: Login & Logout berbasis token.Manajemen Proyek: Membuat proyek baru dan menugaskan anggota tim (students) dengan peran mereka dalam satu request atomik.Manajemen Komentar: Menambahkan komentar pada proyek.Validasi Data: Menggunakan Form Request (DataProjectRequest) untuk validasi backend yang kuat.Eager Loading: Endpoint (seperti detail proyek) dioptimalkan dengan eager loading untuk menghindari masalah N+1 query.Seeding Data: Termasuk Factory dan Seeder untuk Users, Projects, Companies, dan Comments.Instalasi & SetupUntuk menjalankan proyek ini di lingkungan lokal:Clone repositori:git clone [URL_REPO_ANDA]
cd [NAMA_FOLDER_PROYEK]
Install dependensi PHP:composer install
Setup Environment:Salin file .env.example menjadi .env.Atur koneksi database Anda (DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD).Jalankan Perintah Laravel:# Buat application key
php artisan key:generate

# Jalankan migrasi DAN seeder
# (Ini akan menghapus database Anda dan mengisinya dengan data palsu)
php artisan migrate:fresh --seed
Jalankan Server:php artisan serve
API Anda sekarang berjalan di http://localhost:8000.Panduan Endpoint APISemua endpoint diawali dengan /api.1. Otentikasi (AuthController)POST /login/googleMencoba login atau mendaftar (register) pengguna baru menggunakan email Google.Validasi: Email wajib berakhiran @mail.ugm.ac.id atau @ugm.ac.id.Body (JSON):{
  "email": "nama.anda@mail.ugm.ac.id"
}
Respons Sukses (200):{
  "status": "success",
  "message": "Login Success",
  "user": { ... },
  "authorisation": {
    "token": "12|ABC...",
    "type": "bearer"
  }
}
POST /logoutMembutuhkan Otentikasi (Bearer Token).Menghapus (revoke) token yang sedang digunakan.Respons Sukses (200):{
  "status": "success",
  "message": "Successfully logged out. Token revoked."
}
GET /userMembutuhkan Otentikasi (Bearer Token).Mendapatkan data pengguna yang sedang login.2. Proyek & Komentar (ProjectController, NavProjectController, CommentController)POST /addprojectMembutuhkan Otentikasi (Bearer Token).Membuat proyek baru dan menugaskan anggota tim (mahasiswa).Body (JSON) (Validasi oleh DataProjectRequest):{
  "title": "Judul Proyek Baru",
  "description": "Deskripsi lengkap proyek.",
  "cover_image_url": "[https://example.com/cover.jpg](https://example.com/cover.jpg)",
  "youtube_video_url": "[https://www.youtube.com/watch?v=](https://www.youtube.com/watch?v=)...",
  "project_year": 2025,
  "project_type": "pad1",
  "students": [
    { "user_id": 1, "role": "pm" },
    { "user_id": 2, "role": "be" },
    { "user_id": 3, "role": "fe" }
  ]
}
POST /project/{project_id}/commentsMembutuhkan Otentikasi (Bearer Token).Menambahkan komentar baru ke sebuah proyek.Parameter URL: {project_id} (ID proyek, misal: 1)Body (JSON):{
  "content": "Ini adalah isi komentar saya."
}
GET /projectRute publik untuk mendapatkan daftar proyek (dipaginasi, 6 per halaman).Query Params (Opsional): ?page=2GET /project/{id}Rute publik untuk mendapatkan detail lengkap dari satu proyek, termasuk daftar anggota tim (users) dan semua komentarnya (comments).Parameter URL: {id} (ID proyek, misal: 1)3. Mahasiswa & Data Pendukung (NavMahasiswaController, NavHomeController)GET /mahasiswaRute publik untuk mendapatkan daftar semua pengguna (mahasiswa).GET /mahasiswa/{id}Rute publik untuk mendapatkan profil detail satu mahasiswa, termasuk daftar proyek yang pernah diikutinya (projects).Parameter URL: {id} (ID user, misal: 1)GET /companyRute publik untuk mendapatkan daftar semua perusahaan rekanan.GET /homeRute publik gabungan untuk dashboard utama. Mengembalikan data companies dan projects (paginasi).GET /studentsRute publik sederhana, mengembalikan user_id dan fullname dari semua user. Dirancang untuk mengisi dropdown di frontend saat akan menambahkan anggota tim ke proyek baru.
