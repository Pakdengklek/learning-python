# Roadmap 7 Hari: Python untuk Machine Learning

Roadmap ini mengadaptasi materi dari [learning-python](https://github.com/Pakdengklek/learning-python) agar tujuan belajarnya jelas: memahami fondasi Python dan membangun model machine learning pertama menggunakan scikit-learn.

Materi repository menjadi fondasi Python, file, package, statistik, NumPy, dan Pandas. Repository belum menyediakan kurikulum machine learning lengkap; karena itu Hari 6–7 dilengkapi materi ML tambahan dari dokumentasi resmi.

**Asumsi:** pemula Python, punya waktu luang, dan belajar 6–8 jam fokus per hari. Ini sprint pengenalan, bukan jaminan menjadi ahli ML dalam seminggu. Jika belum paham, tambah waktu sebelum lanjut.

## Pola belajar harian

1. Konsep dan membaca materi: 1,5 jam.
2. Coding mengikuti contoh dan mengubahnya: 1,5 jam.
3. Latihan mandiri tanpa menyalin: 2 jam.
4. Mini project: 1–2 jam.
5. Review dan catatan: 30 menit.

Ambil jeda 10–15 menit setiap 50–60 menit. Utamakan latihan aktif, bukan membaca pasif.

---

## Hari 1 — Dasar Python dan cara berpikir komputasional

**Materi repository:**
- [Day 1 — Introduction](./readme.md)
- [Day 2 — Variables & Built-in Functions](./02_Day_Variables_builtin_functions/02_variables_builtin_functions.md)
- [Day 3 — Operators](./03_Day_Operators/03_operators.md)
- [Day 4 — Strings](./04_Day_Strings/04_strings.md)
- [Day 5 — Lists](./05_Day_Lists/05_lists.md)
- [Day 6 — Tuples](./06_Day_Tuples/06_tuples.md)
- [Day 7 — Sets](./07_Day_Sets/07_sets.md)
- [Day 8 — Dictionaries](./08_Day_Dictionaries/08_dictionaries.md)

**Fokus untuk ML:** menjalankan Python dan file .py; variabel dan tipe data; operator; string; list, tuple, set, dictionary; indexing, slicing, dan iterasi. Pahami bahwa dataset tersusun dari baris, kolom, fitur, dan target.

**Latihan:**
1. Buat program yang menerima beberapa nilai lalu menghitung rata-rata.
2. Buat list angka dan hitung jumlah, minimum, maksimum, dan rata-rata.
3. Buat dictionary yang merepresentasikan satu baris data (umur, jam belajar, nilai).
4. Ambil nilai tertentu menggunakan indexing dan slicing.
5. Konversi string angka ke numerik dan tangani input tidak valid.

**Mini project:** analisis nilai kelas dari list dictionary. Tampilkan rata-rata kelas, nilai tertinggi, dan siswa yang nilainya di atas rata-rata.
**Checkpoint:** mampu membuat program kecil dari file kosong dan menjelaskan tipe data yang dipilih.

---

## Hari 2 — Logika, perulangan, fungsi, dan debugging

**Materi repository:**
- [Day 9 — Conditionals](./09_Day_Conditionals/09_conditionals.md)
- [Day 10 — Loops](./10_Day_Loops/10_loops.md)
- [Day 11 — Functions](./11_Day_Functions/11_functions.md)
- [Day 12 — Modules](./12_Day_Modules/12_modules.md)
- [Day 13 — List Comprehension](./13_Day_List_comprehension/13_list_comprehension.md)
- [Day 14 — Higher Order Functions](./14_Day_Higher_order_functions/14_higher_order_functions.md)
- [Day 15 — Python Type Errors](./15_Day_Python_type_errors/15_python_type_errors.md)

**Fokus untuk ML:** kondisi dan loop untuk memproses data; fungsi reusable; module/import; debugging traceback dan kesalahan tipe/indeks/nama; list comprehension dasar.

**Latihan:**
1. Buat fungsi mean(values) untuk menghitung rata-rata.
2. Buat fungsi untuk menghitung jumlah nilai kosong atau invalid.
3. Gunakan loop untuk menormalisasi angka dengan rumus (x - min) / (max - min); tangani kasus semua nilai sama.
4. Buat fungsi yang membagi data menjadi dua kelompok berdasarkan ambang.
5. Pecah program Hari 1 menjadi fungsi-fungsi kecil dan uji beberapa input.

**Mini project:** program ringkasan dataset kecil: jumlah baris, rata-rata, minimum, maksimum, dan jumlah nilai yang memenuhi kondisi.
**Checkpoint:** mampu menulis fungsi reusable, memvalidasi input, dan memperbaiki error umum.

---

## Hari 3 — File, package, environment, dan OOP secukupnya

**Materi repository:**
- [Day 16 — Date & Time](./16_Day_Python_date_time/16_python_datetime.md)
- [Day 17 — Exception Handling](./17_Day_Exception_handling/17_exception_handling.md)
- [Day 19 — File Handling](./19_Day_File_handling/19_file_handling.md)
- [Day 20 — Package Manager](./20_Day_Python_package_manager/20_python_package_manager.md)
- [Day 21 — Classes and Objects](./21_Day_Classes_and_objects/21_classes_and_objects.md)
- [Day 23 — Virtual Environment](./23_Day_Virtual_environment/23_virtual_environment.md)

Materi pilihan: [Day 18 — Regular Expressions](./18_Day_Regular_expressions/18_regular_expressions.md), cukup dipindai.

**Fokus untuk ML:** membaca/menulis CSV dan JSON; exception handling; virtual environment; pip; Jupyter Notebook/JupyterLab; OOP dasar saja.

**Setup environment:**

    python -m venv .venv
    # Windows PowerShell:
    .venv\\Scripts\\Activate.ps1
    # macOS/Linux:
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn
    jupyter lab

**Latihan:** baca CSV dan tampilkan beberapa baris; simpan dan muat JSON; tangani file tidak ditemukan; buat notebook dengan penjelasan Markdown; simpan dependensi ke requirements.txt.

**Mini project:** buat pipeline yang membaca CSV, memeriksa kolom wajib, menangani data invalid, dan menyimpan data bersih.
**Checkpoint:** mampu membuat environment terisolasi, memasang library, membaca CSV, dan menjalankan notebook.

---

## Hari 4 — NumPy dan matematika inti untuk ML

**Materi repository:** [NumPy notes](./numpy.md) dan [Day 24 — Statistics](./24_Day_Statistics/24_statistics.md).

**Fokus:** array, shape, dimension, dtype, indexing, slicing, vectorization, operasi element-wise, broadcasting dasar; mean, median, variance, standard deviation, quantile; scalar, vector, matrix, dot product, transpose; probabilitas dan sampling; skala fitur.

**Latihan:**
1. Buat array 1D dan 2D; periksa shape, ndim, dan dtype.
2. Hitung mean, median, standard deviation, minimum, dan maksimum.
3. Lakukan operasi element-wise tanpa loop Python.
4. Hitung dot product dua vector dan perkalian matrix sederhana.
5. Buat data acak dengan seed tetap dan hitung statistiknya.
6. Normalisasi satu kolom numerik dan jelaskan perubahannya.

**Mini project:** simulasi dataset nilai dan jam belajar. Gunakan NumPy untuk statistik dan korelasi sederhana.
**Checkpoint:** nyaman membaca shape array dan memahami operasi pada angka, vector, dan matrix.

---

## Hari 5 — Pandas, eksplorasi data, dan visualisasi

**Materi repository:** [Day 25 — Pandas](./25_Day_Pandas/25_pandas.md), ulangi [Day 24 — Statistics](./24_Day_Statistics/24_statistics.md) bila perlu.

**Materi tambahan:** Matplotlib dan Seaborn untuk visualisasi.

**Fokus:** Series dan DataFrame; membaca CSV; head, info, describe, shape; memilih kolom/baris; filtering, sorting, groupby; missing values, duplikasi, tipe data, outlier sederhana; histogram, scatter plot, box plot, heatmap korelasi; fitur X dan target y; data leakage.

**Latihan:**
1. Ambil dataset tabular publik dengan kolom numerik dan kategorikal.
2. Periksa tipe data, missing values, duplikasi, dan distribusi target.
3. Buat tiga grafik dan tulis satu insight dari tiap grafik.
4. Pilih fitur yang masuk akal untuk memprediksi target.
5. Identifikasi kolom yang berpotensi membocorkan jawaban.

**Mini project:** EDA pada dataset Titanic atau dataset hasil belajar. Catat pertanyaan, temuan, dan keputusan pembersihan data dalam notebook.
**Checkpoint:** mampu menjelaskan isi dataset, kualitas data, distribusi fitur/target, dan fitur yang akan digunakan.

---

## Hari 6 — Dasar machine learning dengan scikit-learn

**Materi repository pendukung:** [Statistics](./24_Day_Statistics/24_statistics.md), [Pandas](./25_Day_Pandas/25_pandas.md), [Package Manager](./20_Day_Python_package_manager/20_python_package_manager.md), dan [Virtual Environment](./23_Day_Virtual_environment/23_virtual_environment.md).

**Materi ML tambahan:** supervised vs unsupervised learning; regression vs classification; features (X), target (y), train/test; baseline; train_test_split; preprocessing; fit/predict; Linear Regression, Logistic Regression, Decision Tree; metrik MAE, MSE/RMSE, R², accuracy, precision, recall, F1, confusion matrix; overfitting, underfitting, generalisasi, dan data leakage.

**Contoh alur regresi pertama:**

    from sklearn.datasets import load_diabetes
    from sklearn.model_selection import train_test_split
    from sklearn.linear_model import LinearRegression
    from sklearn.metrics import mean_absolute_error, r2_score

    data = load_diabetes(as_frame=True)
    X = data.data
    y = data.target
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    model = LinearRegression()
    model.fit(X_train, y_train)
    predictions = model.predict(X_test)
    print('MAE:', mean_absolute_error(y_test, predictions))
    print('R2:', r2_score(y_test, predictions))

**Latihan:** jalankan contoh dan jelaskan tiap tahap; ubah test_size; bandingkan Linear Regression dan Decision Tree Regressor; untuk klasifikasi gunakan Logistic Regression dan confusion matrix; jelaskan mengapa test set tidak boleh dipakai untuk melatih model.

**Mini project:** pilih dataset bawaan scikit-learn, tentukan regresi atau klasifikasi, buat baseline, latih dua model, dan bandingkan metrik yang sesuai.
**Checkpoint:** mampu menjalankan split → fit → predict → evaluate dan menjelaskan arti metrik.

---

## Hari 7 — Proyek machine learning end-to-end pertama

Pilih satu proyek, jangan mengejar banyak algoritma:
1. Prediksi nilai numerik atau biaya (regression).
2. Klasifikasi spesies bunga Iris.
3. Klasifikasi Titanic untuk memprediksi survival.
4. Prediksi churn sederhana jika menemukan dataset yang sesuai.

**Langkah proyek:**
1. Tulis pertanyaan dan definisi target.
2. Muat data dengan Pandas; pahami ukuran, tipe kolom, missing values, dan distribusi target.
3. Pisahkan train/test sebelum mempelajari parameter preprocessing dari data.
4. Tentukan fitur numerik dan kategorikal.
5. Gunakan SimpleImputer dan StandardScaler untuk fitur numerik; OneHotEncoder untuk kategorikal bila perlu.
6. Gabungkan preprocessing dan model menggunakan Pipeline dan ColumnTransformer.
7. Latih baseline dan satu model pembanding.
8. Evaluasi pada test set dengan metrik yang sesuai.
9. Tinjau kesalahan model dan tulis keterbatasan.
10. Simpan notebook dan README; jangan menilai model dari satu angka saja.

**Contoh pola pipeline untuk data campuran:**

    from sklearn.compose import ColumnTransformer
    from sklearn.impute import SimpleImputer
    from sklearn.pipeline import Pipeline
    from sklearn.preprocessing import OneHotEncoder, StandardScaler
    from sklearn.linear_model import LogisticRegression

    numeric_features = ['age', 'fare']
    categorical_features = ['sex', 'embarked']
    numeric_pipeline = Pipeline([
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler()),
    ])
    categorical_pipeline = Pipeline([
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(handle_unknown='ignore')),
    ])
    preprocessor = ColumnTransformer([
        ('num', numeric_pipeline, numeric_features),
        ('cat', categorical_pipeline, categorical_features),
    ])
    model = Pipeline([
        ('preprocess', preprocessor),
        ('classifier', LogisticRegression(max_iter=1000)),
    ])

Contoh ini menunjukkan struktur umum. Sesuaikan nama kolom, target, dan metrik dengan dataset yang digunakan.

**Kriteria selesai:** notebook berjalan dari atas ke bawah; ada EDA; train/test split benar; tidak ada data leakage; ada baseline, model, dan metrik; ada analisis kesalahan dan keterbatasan; README menjelaskan tujuan, dataset, cara menjalankan, dan hasil; Anda dapat menjelaskan kode.

---

## Prioritas materi

**Jangan dilewati:** Python dasar, kondisi/loop/fungsi, debugging, CSV, environment, NumPy, statistik, Pandas, EDA, train/test split, evaluasi, dan pipeline dasar.

**Boleh ditunda:** web development (Day 26), MongoDB (Day 27), API building (Day 29), web scraping (Day 22), regular expression lanjutan (Day 18), dan OOP kompleks. Materi tersebut berguna untuk jalur lain, tetapi bukan prasyarat awal ML tabular.

## Referensi tambahan untuk ML

Repository ini kuat untuk fondasi Python dan data, tetapi tidak membahas ML mendalam. Lengkapi Hari 6–7 dengan dokumentasi resmi:
- [scikit-learn — Getting Started](https://scikit-learn.org/stable/getting_started.html)
- [scikit-learn — User Guide](https://scikit-learn.org/stable/user_guide.html)
- [NumPy — Learn](https://numpy.org/learn/)
- [Pandas — Getting Started](https://pandas.pydata.org/docs/getting_started/index.html)
- [Matplotlib — Tutorials](https://matplotlib.org/stable/tutorials/index.html)

## Checklist akhir

- [ ] Saya bisa menulis fungsi Python tanpa menyalin tutorial.
- [ ] Saya memahami list, dictionary, loop, fungsi, dan error umum.
- [ ] Saya bisa membuat virtual environment dan memasang package.
- [ ] Saya bisa membaca dan membersihkan CSV dengan Pandas.
- [ ] Saya memahami array, shape, dan operasi dasar NumPy.
- [ ] Saya memahami mean, variance, standard deviation, dan korelasi.
- [ ] Saya bisa membuat visualisasi eksplorasi data.
- [ ] Saya bisa memisahkan fitur dan target.
- [ ] Saya bisa melatih model dengan scikit-learn.
- [ ] Saya bisa memilih metrik evaluasi sesuai masalah.
- [ ] Saya memahami overfitting dan data leakage.
- [ ] Saya menyelesaikan satu proyek ML dan mampu menjelaskan hasilnya.

**Langkah setelah 7 hari:** lanjutkan aljabar linear, probabilitas, cross-validation, feature engineering, hyperparameter tuning, dan model lain. Setelah nyaman dengan ML klasik, lanjutkan ke deep learning menggunakan PyTorch.