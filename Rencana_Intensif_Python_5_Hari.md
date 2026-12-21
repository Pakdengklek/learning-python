# Rencana Intensif Python 5 Hari

Rencana ini memadatkan materi inti dari [30 Days of Python](https://github.com/Pakdengklek/learning-python) menjadi lima hari belajar intensif. Targetnya bukan sekadar membaca seluruh materi, melainkan mampu menulis, menjalankan, men-debug, dan menyelesaikan proyek kecil dengan Python.

**Asumsi:** pemula, tersedia sekitar 8–10 jam fokus per hari. Jika sudah pernah coding, lewati latihan dasar setelah memastikan bisa mengerjakannya tanpa melihat contoh.

## Cara belajar setiap hari

Gunakan siklus berikut (sekitar 8–10 jam termasuk jeda):

1. **Pelajari konsep — 2 jam:** baca materi repositori dan ketik ulang contoh.
2. **Latihan terpandu — 2 jam:** ubah contoh, prediksi output sebelum menjalankan kode.
3. **Latihan mandiri — 2–3 jam:** kerjakan soal tanpa menyalin solusi.
4. **Proyek mini — 1–2 jam:** gabungkan materi hari itu dengan materi sebelumnya.
5. **Ulasan — 30 menit:** tulis ringkasan, catat error, dan ulangi bagian yang belum lancar.

Istirahat 10–15 menit setiap 50–60 menit. Jangan mengejar jam belajar dengan membaca pasif; utamakan mengetik kode dan memecahkan masalah.

---

## Hari 1 — Fondasi, tipe data, dan alur program

**Materi repositori:**
- [Day 1 — Introduction](./readme.md)
- [Day 2 — Variables & Built-in Functions](./02_Day_Variables_builtin_functions/02_variables_builtin_functions.md)
- [Day 3 — Operators](./03_Day_Operators/03_operators.md)
- [Day 4 — Strings](./04_Day_Strings/04_strings.md)
- [Day 5 — Lists](./05_Day_Lists/05_lists.md)
- [Day 6 — Tuples](./06_Day_Tuples/06_tuples.md)
- [Day 7 — Sets](./07_Day_Sets/07_sets.md)
- [Day 8 — Dictionaries](./08_Day_Dictionaries/08_dictionaries.md)

**Kuasai:**
- Menjalankan Python dan file `.py`, variabel, `print()`, `input()`, komentar.
- `int`, `float`, `str`, `bool`; konversi tipe dan `type()`.
- Operator aritmetika, perbandingan, logika, dan assignment.
- String: indexing, slicing, method umum, f-string.
- List, tuple, set, dictionary: membuat, membaca, mengubah, dan iterasi dasar.

**Latihan wajib:**
1. Buat kalkulator dua angka untuk tambah, kurang, kali, dan bagi.
2. Buat program biodata yang menerima input lalu menampilkan kalimat dengan f-string.
3. Simpan daftar belanja dalam list; tambah, hapus, cari, dan urutkan item.
4. Buat dictionary profil dengan minimal lima key dan tampilkan isinya.
5. Jelaskan kapan memilih list, tuple, set, atau dictionary.

**Proyek mini:** program pencatat pengeluaran sederhana: input nama transaksi dan nominal, simpan beberapa transaksi, lalu tampilkan total dan rata-rata.

**Syarat lanjut:** bisa menulis program sederhana menggunakan beberapa tipe data tanpa menyalin contoh.

---

## Hari 2 — Logika, perulangan, fungsi, dan pemecahan masalah

**Materi repositori:**
- [Day 9 — Conditionals](./09_Day_Conditionals/09_conditionals.md)
- [Day 10 — Loops](./10_Day_Loops/10_loops.md)
- [Day 11 — Functions](./11_Day_Functions/11_functions.md)
- [Day 12 — Modules](./12_Day_Modules/12_modules.md)
- [Day 13 — List Comprehension](./13_Day_List_comprehension/13_list_comprehension.md)
- [Day 14 — Higher Order Functions](./14_Day_Higher_order_functions/14_higher_order_functions.md)
- [Day 15 — Python Type Errors](./15_Day_Python_type_errors/15_python_type_errors.md)

**Kuasai:**
- `if/elif/else`, operator boolean, kondisi bersarang.
- `for`, `while`, `range()`, `break`, `continue`.
- Fungsi, parameter, argumen, return, default argument, scope.
- Import module dan penggunaan module standar seperti `math`, `random`, dan `datetime`.
- List comprehension secukupnya; pahami kode biasa lebih dahulu.
- Membaca traceback dan membedakan kesalahan sintaks, tipe, nama, dan nilai.

**Latihan wajib:**
1. Buat pemeriksa bilangan ganjil/genap dan positif/negatif.
2. Buat permainan tebak angka dengan batas percobaan.
3. Buat fungsi untuk menghitung faktorial, nilai rata-rata, dan nilai terbesar.
4. Buat fungsi validasi input agar program tidak menerima nominal negatif.
5. Pecah program menjadi beberapa fungsi kecil dan impor satu fungsi dari file lain.

**Proyek mini:** aplikasi kuis terminal dengan minimal 10 pertanyaan, skor, validasi jawaban, dan ringkasan hasil.

**Syarat lanjut:** mampu memecah masalah menjadi fungsi-fungsi kecil dan menjelaskan alur program.

---

## Hari 3 — File, error handling, OOP, dan lingkungan kerja

**Materi repositori:**
- [Day 16 — Date & Time](./16_Day_Python_date_time/16_python_datetime.md)
- [Day 17 — Exception Handling](./17_Day_Exception_handling/17_exception_handling.md)
- [Day 19 — File Handling](./19_Day_File_handling/19_file_handling.md)
- [Day 20 — Package Manager](./20_Day_Python_package_manager/20_python_package_manager.md)
- [Day 21 — Classes and Objects](./21_Day_Classes_and_objects/21_classes_and_objects.md)
- [Day 23 — Virtual Environment](./23_Day_Virtual_environment/23_virtual_environment.md)

**Tambahan yang dipelajari bila waktu cukup:**
- [Day 18 — Regular Expressions](./18_Day_Regular_expressions/18_regular_expressions.md)

**Kuasai:**
- Membaca dan menulis file teks; dasar CSV dan JSON.
- `try/except/else/finally` dan validasi data.
- Tanggal/waktu dengan `datetime`.
- Class, object, attribute, method, constructor, dan inheritance dasar.
- Instalasi package dengan `pip`, serta virtual environment.

**Latihan wajib:**
1. Simpan dan baca kembali daftar tugas dari file.
2. Simpan data transaksi sebagai JSON, lalu muat lagi saat program dibuka.
3. Tangani input salah dan file yang tidak ditemukan tanpa membuat program crash.
4. Buat class `Book` atau `Student` dengan atribut dan method yang relevan.
5. Buat virtual environment dan instal satu package pihak ketiga.

**Proyek mini:** aplikasi manajemen tugas terminal. Fitur: tambah, lihat, tandai selesai, hapus, dan simpan tugas ke JSON sehingga data tetap ada setelah program ditutup.

**Syarat lanjut:** proyek bisa dijalankan ulang tanpa kehilangan data dan menangani input yang keliru.

---

## Hari 4 — Data, API, dan pengolahan informasi

**Materi repositori:**
- [Day 24 — Statistics](./24_Day_Statistics/24_statistics.md)
- [Day 25 — Pandas](./25_Day_Pandas/25_pandas.md)
- [Day 26 — Python Web](./26_Day_Python_web/26_python_web.md)
- [Day 28 — API](./28_Day_API/28_API.md)

**Materi pilihan / pengayaan:**
- [Day 22 — Web Scraping](./22_Day_Web_scraping/22_web_scraping.md)
- [Day 27 — Python with MongoDB](./27_Day_Python_with_mongodb/27_python_with_mongodb.md)

**Kuasai:**
- Statistik dasar: mean, median, modus, rentang.
- Dasar NumPy/Pandas: Series, DataFrame, membaca CSV, memilih kolom/baris, filter, missing values, agregasi.
- Konsep HTTP, request/response, JSON, status code, dan pemanggilan API.
- Dasar web Python sesuai kebutuhan; jangan habiskan waktu pada framework sebelum fondasi kuat.

**Latihan wajib:**
1. Baca dataset CSV sederhana dengan Pandas.
2. Periksa data kosong, tipe kolom, dan statistik deskriptif.
3. Filter data berdasarkan kondisi dan kelompokkan untuk menghitung agregasi.
4. Panggil API publik, periksa status respons, lalu olah JSON.
5. Simpan hasil pengolahan ke CSV.

**Proyek mini:** analisis dataset sederhana (misalnya pengeluaran atau nilai siswa). Buat minimal tiga temuan berbasis data dan ekspor tabel hasilnya.

**Syarat lanjut:** dapat mengambil data, membersihkan bagian sederhana, menganalisis, dan menjelaskan hasilnya.

---

## Hari 5 — Integrasi, pengujian, dan proyek akhir

**Materi repositori:**
- [Day 29 — Building API](./29_Day_Building_API/29_building_API.md)
- [Day 30 — Conclusions](./30_Day_Conclusions/30_conclusions.md)

Hari ini bukan hari untuk menambah banyak teori. Gunakan untuk menggabungkan kemampuan dan membangun satu proyek yang selesai.

**Pilih satu proyek akhir:**
1. **Expense tracker:** CRUD transaksi, kategori, total per kategori, penyimpanan JSON/CSV, dan laporan.
2. **Student grade manager:** data siswa, nilai, rata-rata, peringkat, dan ekspor CSV.
3. **API data explorer:** ambil data dari API publik, tangani error, simpan hasil, dan tampilkan ringkasan.
4. **Task manager:** CRUD tugas, prioritas, tenggat, status, dan penyimpanan permanen.

**Kriteria proyek:**
- Kode dibagi ke fungsi atau class yang masuk akal.
- Input divalidasi dan error umum ditangani.
- Data dapat disimpan dan dimuat kembali.
- Ada README berisi tujuan, cara instalasi, cara menjalankan, dan contoh penggunaan.
- Uji minimal lima skenario: input valid, input tidak valid, data kosong, data tidak ditemukan, dan operasi normal.
- Buat commit Git yang bermakna jika menggunakan Git.

**Jadwal hari kelima:**
- 1 jam: rancang fitur dan struktur program.
- 3–4 jam: implementasi fitur inti.
- 1–2 jam: pengujian dan perbaikan bug.
- 1 jam: README dan rapikan kode.
- 30 menit: demo ulang dari awal tanpa mengikuti tutorial.

---

## Materi yang diprioritaskan dan yang boleh ditunda

**Wajib untuk fondasi:** variabel, tipe data, operator, string, collection, kondisi, loop, fungsi, module, debugging, file, exception, OOP dasar, virtual environment, Pandas dasar, dan API dasar.

**Tunda jika waktu terbatas:** regular expression lanjutan, higher-order function yang kompleks, web scraping, MongoDB, dan pembangunan API web lengkap. Materi ini berguna, tetapi tidak sepenting kemampuan dasar menulis program yang benar dan terstruktur.

## Checklist kelulusan mandiri

Sebelum menyatakan selesai, pastikan bisa melakukan hal-hal berikut tanpa menyalin tutorial:

- [ ] Menulis program Python dari file kosong.
- [ ] Menggunakan list dan dictionary untuk mengelola data.
- [ ] Menggunakan kondisi, loop, dan fungsi untuk menyelesaikan masalah.
- [ ] Membaca traceback dan memperbaiki error umum.
- [ ] Membaca/menulis JSON atau CSV.
- [ ] Membuat class sederhana.
- [ ] Menggunakan virtual environment dan menginstal package.
- [ ] Mengolah CSV dengan Pandas.
- [ ] Memanggil API dan menangani respons gagal.
- [ ] Menyelesaikan satu proyek dengan README dan pengujian dasar.

**Catatan penting:** lima hari cukup untuk membangun fondasi intensif jika benar-benar fokus, tetapi tidak menjamin penguasaan seluruh ekosistem Python. Setelah lima hari, lanjutkan dengan mengembangkan proyek, membaca dokumentasi, dan mengerjakan soal secara rutin.
