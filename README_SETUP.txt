LANGKAH SETUP PROJECT MODUL 10 (UNTUK LANJUT KE MODUL 11)
==========================================================

1. Buat project Laravel baru bernama modul10:
   composer create-project laravel/laravel modul10
   cd modul10

2. Pasang paket Bootstrap & Sass, lalu hapus Tailwind:
   npm install
   npm install bootstrap @popperjs/core bootstrap-icons
   npm install -D sass
   npm uninstall tailwindcss @tailwindcss/vite

3. Hapus file bawaan resources/css/app.css.

4. Buat folder resources/images dan letakkan gambar bernama laravel.png di dalamnya (resources/images/laravel.png).

5. Copy dan timpa seluruh file dari arsip ZIP ini ke dalam folder project modul10 sesuai struktur foldernya:
   - vite.config.js
   - routes/web.php
   - app/Http/Controllers/HomeController.php
   - app/Http/Controllers/ProfileController.php
   - app/Http/Controllers/EmployeeController.php
   - resources/sass/app.scss
   - resources/js/app.js
   - resources/views/welcome.blade.php
   - resources/views/home.blade.php
   - resources/views/profile.blade.php
   - resources/views/employee/index.blade.php
   - resources/views/employee/create.blade.php

6. Jalankan server di dua terminal terpisah:
   Terminal 1: npm run dev
   Terminal 2: php artisan serve
