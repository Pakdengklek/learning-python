# Roadmap 9 Hari: Python untuk Machine Learning

Roadmap ini mengadaptasi materi dari [learning-python](https://github.com/Pakdengklek/learning-python) untuk pemula yang ingin membangun fondasi Python, memahami data, dan membuat proyek Machine Learning tabular pertama dengan scikit-learn.

**Durasi:** 9 hari × 5 jam efektif = 45 jam. Ini sprint fondasi dan proyek pertama, bukan jaminan menjadi ahli ML dalam sembilan hari. Istirahat tidak dihitung dalam lima jam.

## Pola belajar harian (300 menit)

- Konsep dan membaca materi: 45 menit.
- Praktik mengikuti contoh, lalu memodifikasi kode: 90 menit.
- Latihan mandiri tanpa menyalin solusi: 90 menit.
- Mini-project atau integrasi materi: 60 menit.
- Review, catatan, dan commit Git: 15 menit.

Ambil jeda 10–15 menit setiap 50–60 menit. Jika checkpoint belum tercapai, gunakan waktu hari berikutnya untuk memperkuat materi; jangan mengejar jadwal dengan menghafal.

---

## Hari 1 — Python pertama: variabel, tipe data, dan ekspresi

**Materi repository:** [Day 1 — Introduction](./readme.md), [Day 2 — Variables & Built-in Functions](./02_Day_Variables_builtin_functions/02_variables_builtin_functions.md), [Day 3 — Operators](./03_Day_Operators/03_operators.md).

**Fokus:** menjalankan Python dan file .py; print/input; variabel; int, float, str, bool; konversi tipe; operator aritmetika, perbandingan, dan logika; komentar; membaca pesan error sederhana.

**Latihan:**
1. Buat program yang meminta nama dan umur.
2. Hitung luas persegi panjang dan konversi suhu.
3. Ubah string angka menjadi int/float dan amati error input tidak valid.
4. Buat kalkulator sederhana dengan dua angka dan beberapa operator.

**Mini-project:** kalkulator pengeluaran harian yang menerima beberapa komponen biaya dan menghitung total serta rata-rata.
**Checkpoint:** mampu menulis program pendek dari file kosong, menggunakan tipe data yang tepat, dan menjelaskan hasil setiap ekspresi.

---

## Hari 2 — String, koleksi data, dan struktur data Python

**Materi repository:** [Day 4 — Strings](./04_Day_Strings/04_strings.md), [Day 5 — Lists](./05_Day_Lists/05_lists.md), [Day 6 — Tuples](./06_Day_Tuples/06_tuples.md), [Day 7 — Sets](./07_Day_Sets/07_sets.md), [Day 8 — Dictionaries](./08_Day_Dictionaries/08_dictionaries.md).

**Fokus:** string methods, indexing, slicing; list, tuple, set, dictionary; operasi koleksi; nested data; representasi satu baris dataset sebagai dictionary dan kumpulan baris sebagai list.

**Latihan:**
1. Bersihkan spasi dan samakan kapitalisasi beberapa string.
2. Buat list angka lalu hitung jumlah, minimum, maksimum, dan rata-rata.
3. Hilangkan duplikasi menggunakan set.
4. Buat dictionary untuk satu data siswa dan akses nilainya.
5. Ambil elemen menggunakan indexing dan slicing.

**Mini-project:** analisis nilai kelas dari list berisi dictionary. Tampilkan rata-rata, nilai tertinggi, dan siswa di atas rata-rata.
**Checkpoint:** mampu memilih list, tuple, set, atau dictionary sesuai kebutuhan dan mengolah datanya.

---

## Hari 3 — Logika, perulangan, fungsi, dan debugging

**Materi repository:** [Day 9 — Conditionals](./09_Day_Conditionals/09_conditionals.md), [Day 10 — Loops](./10_Day_Loops/10_loops.md), [Day 11 — Functions](./11_Day_Functions/11_functions.md), [Day 12 — Modules](./12_Day_Modules/12_modules.md), [Day 13 — List Comprehension](./13_Day_List_comprehension/13_list_comprehension.md), [Day 15 — Python Type Errors](./15_Day_Python_type_errors/15_python_type_errors.md).

**Fokus:** if/elif/else; for dan while; fungsi, parameter, return; scope dasar; import/module; list comprehension; membaca traceback dan memperbaiki error nama, tipe, indeks, serta logika.

**Latihan:**
1. Buat fungsi mean(values) dan pastikan input kosong ditangani.
2. Hitung jumlah nilai yang lolos ambang tertentu menggunakan loop.
3. Buat fungsi untuk memisahkan data valid dan invalid.
4. Ubah loop sederhana menjadi list comprehension.
5. Pecah program Hari 2 menjadi beberapa fungsi dan uji dengan input berbeda.

**Mini-project:** program ringkasan dataset kecil dengan fungsi untuk menghitung jumlah baris, rata-rata, nilai minimum/maksimum, dan jumlah data yang memenuhi kondisi.
**Checkpoint:** mampu menulis fungsi reusable, menggunakan kondisi dan loop, serta mendiagnosis error umum.

---

## Hari 4 — File, exception, package, environment, dan OOP secukupnya

**Materi repository:** [Day 17 — Exception Handling](./17_Day_Exception_handling/17_exception_handling.md), [Day 19 — File Handling](./19_Day_File_handling/19_file_handling.md), [Day 20 — Package Manager](./20_Day_Python_package_manager/20_python_package_manager.md), [Day 21 — Classes and Objects](./21_Day_Classes_and_objects/21_classes_and_objects.md), [Day 23 — Virtual Environment](./23_Day_Virtual_environment/23_virtual_environment.md). Materi tambahan: [Day 16 — Date & Time](./16_Day_Python_date_time/16_python_datetime.md).

**Fokus:** membaca/menulis file teks, CSV, dan JSON; try/except; path; pip; virtual environment; Jupyter; OOP dasar saja.

**Setup environment:**

    python -m venv .venv
    # Windows PowerShell:
    .venv\\Scripts\\Activate.ps1
    # macOS/Linux:
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn
    jupyter lab

**Latihan:** baca CSV; simpan dan muat JSON; tangani file yang tidak ditemukan; buat notebook dengan Markdown; simpan dependensi ke requirements.txt.
**Mini-project:** pipeline sederhana untuk membaca CSV, memeriksa kolom wajib, menangani baris invalid, dan menyimpan data bersih.
**Checkpoint:** mampu mengaktifkan environment, memasang library, menjalankan notebook, dan membaca/menulis file.

---

## Hari 5 — NumPy dan matematika inti untuk ML

**Materi repository:** [NumPy notes](./numpy.md), [Day 24 — Statistics](./24_Day_Statistics/24_statistics.md).

**Fokus:** array, shape, ndim, dtype, indexing, slicing, vectorization, operasi element-wise, broadcasting dasar; mean, median, variance, standard deviation, quantile; scalar, vector, matrix, dot product, transpose; probabilitas dan sampling dasar; skala fitur.

**Latihan:**
1. Buat array 1D dan 2D; periksa shape, ndim, dan dtype.
2. Hitung mean, median, standard deviation, minimum, dan maksimum.
3. Lakukan operasi element-wise tanpa loop Python.
4. Hitung dot product dua vector dan operasi matrix sederhana.
5. Buat data acak dengan seed tetap dan hitung statistiknya.
6. Normalisasi satu kolom numerik dan jelaskan perubahannya.

**Mini-project:** simulasi dataset nilai dan jam belajar; gunakan NumPy untuk statistik dan korelasi sederhana.
**Checkpoint:** nyaman membaca shape array dan memahami operasi dasar pada vector/matrix.

---

## Hari 6 — Pandas, pembersihan data, EDA, dan visualisasi

**Materi repository:** [Day 25 — Pandas](./25_Day_Pandas/25_pandas.md), ulangi [Day 24 — Statistics](./24_Day_Statistics/24_statistics.md) bila perlu. Tambahkan tutorial Matplotlib dan Seaborn.

**Fokus:** Series dan DataFrame; read_csv; head, info, describe, shape; memilih kolom/baris; filtering, sorting, groupby; missing values, duplikasi, tipe data, outlier sederhana; histogram, scatter plot, box plot, heatmap korelasi; fitur X, target y, dan data leakage.

**Latihan:**
1. Muat dataset tabular dengan kolom numerik dan kategorikal.
2. Periksa tipe data, missing values, duplikasi, dan distribusi target.
3. Buat tiga grafik dan tulis satu insight dari masing-masing grafik.
4. Kelompokkan data dengan groupby dan rangkum hasilnya.
5. Pilih fitur yang masuk akal dan identifikasi kolom yang berpotensi membocorkan target.

**Mini-project:** EDA pada dataset Titanic atau dataset lain yang sederhana. Catat pertanyaan, temuan, dan keputusan pembersihan dalam notebook.
**Checkpoint:** mampu menjelaskan kualitas data, distribusi fitur/target, insight utama, dan pilihan fitur.

---

## Hari 7 — Fondasi Machine Learning dan regresi

**Materi ML tambahan:** dokumentasi [scikit-learn Getting Started](https://scikit-learn.org/stable/getting_started.html). Repository mendukung prasyarat melalui materi NumPy, statistik, Pandas, package manager, dan virtual environment.

**Fokus:** apa itu ML; supervised vs unsupervised; regression vs classification; features (X) dan target (y); train/test split; baseline; fit/predict; Linear Regression dan Decision Tree Regressor; MAE, MSE/RMSE, R²; overfitting dan data leakage.

**Contoh alur regresi:**

    from sklearn.datasets import load_diabetes
    from sklearn.model_selection import train_test_split
    from sklearn.linear_model import LinearRegression
    from sklearn.metrics import mean_absolute_error, r2_score

    data = load_diabetes(as_frame=True)
    X, y = data.data, data.target
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    model = LinearRegression()
    model.fit(X_train, y_train)
    predictions = model.predict(X_test)
    print("MAE:", mean_absolute_error(y_test, predictions))
    print("R2:", r2_score(y_test, predictions))

**Latihan:** jalankan contoh; jelaskan tiap tahap; bandingkan Linear Regression dengan Decision Tree Regressor; ubah test_size dan amati perubahan hasil.
**Mini-project:** pilih dataset regresi bawaan scikit-learn, buat baseline, latih dua model, dan bandingkan metrik.
**Checkpoint:** mampu menjalankan split → fit → predict → evaluate dan menjelaskan metrik regresi.

---

## Hari 8 — Klasifikasi, preprocessing, dan evaluasi model

**Materi tambahan:** [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html), khusus supervised learning, preprocessing, model selection, dan metrics.

**Fokus:** Logistic Regression dan Decision Tree Classifier; accuracy, precision, recall, F1, confusion matrix; class imbalance; missing values; scaling fitur numerik; encoding fitur kategorikal; Pipeline dan ColumnTransformer; train/test leakage; validasi silang sebagai pengantar.

**Latihan:**
1. Gunakan dataset Iris untuk klasifikasi.
2. Pisahkan train/test sebelum melatih model.
3. Latih Logistic Regression dan Decision Tree.
4. Buat confusion matrix dan hitung precision, recall, serta F1.
5. Bandingkan accuracy dengan metrik lain dan jelaskan kapan accuracy bisa menyesatkan.
6. Bangun Pipeline sederhana agar preprocessing dilakukan dengan benar.

**Mini-project:** buat notebook klasifikasi Iris atau Titanic. Bandingkan baseline dan satu model, tampilkan metrik, lalu analisis beberapa kesalahan prediksi.
**Checkpoint:** mampu memilih metrik yang sesuai, menjelaskan confusion matrix, dan menghindari data leakage dasar.

---

## Hari 9 — Proyek Machine Learning end-to-end

Pilih satu proyek yang ukurannya terjangkau:
1. Prediksi nilai numerik/biaya (regression).
2. Klasifikasi spesies bunga Iris.
3. Klasifikasi Titanic untuk memprediksi survival.

**Langkah proyek:**
1. Tulis pertanyaan dan definisi target.
2. Muat data dengan Pandas; pahami ukuran, tipe kolom, missing values, dan distribusi target.
3. Pisahkan train/test sebelum mempelajari parameter preprocessing dari data.
4. Tentukan fitur numerik dan kategorikal.
5. Gunakan SimpleImputer dan StandardScaler untuk fitur numerik; OneHotEncoder untuk kategorikal bila perlu.
6. Gabungkan preprocessing dan model menggunakan Pipeline dan ColumnTransformer.
7. Latih baseline dan satu model pembanding.
8. Evaluasi pada test set dengan metrik yang sesuai.
9. Tinjau kesalahan prediksi dan tulis keterbatasan model.
10. Simpan notebook, requirements.txt, dan README yang menjelaskan tujuan, dataset, cara menjalankan, dan hasil.

**Contoh pola pipeline klasifikasi untuk data campuran:**

    from sklearn.compose import ColumnTransformer
    from sklearn.impute import SimpleImputer
    from sklearn.pipeline import Pipeline
    from sklearn.preprocessing import OneHotEncoder, StandardScaler
    from sklearn.linear_model import LogisticRegression

    numeric_features = ["age", "fare"]
    categorical_features = ["sex", "embarked"]
    numeric_pipeline = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
    ])
    categorical_pipeline = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("onehot", OneHotEncoder(handle_unknown="ignore")),
    ])
    preprocessor = ColumnTransformer([
        ("num", numeric_pipeline, numeric_features),
        ("cat", categorical_pipeline, categorical_features),
    ])
    model = Pipeline([
        ("preprocess", preprocessor),
        ("classifier", LogisticRegression(max_iter=1000)),
    ])

Contoh ini menunjukkan struktur umum; sesuaikan nama kolom, target, dan metrik dengan dataset. Jangan menganggap pipeline selesai hanya karena kode berhasil dijalankan.

**Kriteria selesai:** notebook berjalan dari atas ke bawah; ada EDA; split benar; tidak ada data leakage; ada baseline, model, dan metrik; ada analisis kesalahan dan keterbatasan; README jelas; Anda mampu menjelaskan kode dan keputusan model.
**Checkpoint akhir:** presentasikan proyek dalam 3–5 menit tanpa membaca kode baris demi baris.

---

## Prioritas materi

**Jangan dilewati:** variabel dan tipe data, koleksi, kondisi/loop/fungsi, debugging, file dan environment, NumPy, statistik, Pandas, EDA, train/test split, evaluasi, dan pipeline dasar.

**Boleh ditunda:** web development (Day 26), MongoDB (Day 27), API building (Day 29), web scraping (Day 22), regular expression lanjutan (Day 18), OOP kompleks. Materi tersebut berguna untuk jalur lain, tetapi bukan prasyarat awal ML tabular.

## Referensi tambahan

- [scikit-learn — Getting Started](https://scikit-learn.org/stable/getting_started.html)
- [scikit-learn — User Guide](https://scikit-learn.org/stable/user_guide.html)
- [NumPy — Learn](https://numpy.org/learn/)
- [Pandas — Getting Started](https://pandas.pydata.org/docs/getting_started/index.html)
- [Matplotlib — Tutorials](https://matplotlib.org/stable/tutorials/index.html)

## Checklist akhir

- [ ] Saya bisa menulis program dan fungsi Python tanpa menyalin tutorial.
- [ ] Saya memahami list, dictionary, loop, fungsi, dan error umum.
- [ ] Saya bisa membuat virtual environment dan memasang package.
- [ ] Saya bisa membaca dan membersihkan CSV dengan Pandas.
- [ ] Saya memahami array, shape, dan operasi NumPy.
- [ ] Saya memahami statistik dasar dan korelasi.
- [ ] Saya bisa membuat visualisasi eksplorasi data.
- [ ] Saya bisa memisahkan fitur dan target.
- [ ] Saya bisa melatih model regresi dan klasifikasi dengan scikit-learn.
- [ ] Saya bisa memilih metrik evaluasi yang sesuai.
- [ ] Saya memahami overfitting dan data leakage.
- [ ] Saya menyelesaikan satu proyek ML dan mampu menjelaskan hasilnya.

**Setelah sembilan hari:** lanjutkan aljabar linear, probabilitas, cross-validation, feature engineering, hyperparameter tuning, lalu deep learning dengan PyTorch setelah nyaman dengan ML klasik.
