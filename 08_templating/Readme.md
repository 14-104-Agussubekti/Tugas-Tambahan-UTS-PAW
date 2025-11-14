# Catatan Proyek: Tutorial 8 - Templating

Ini adalah rangkuman dari tutorial kedelapan. Langkah ini merupakan perubahan besar dari cara kerja sebelumnya. Semua HTML yang ditulis secara manual (*hardcoded*) di dalam file `.py` telah dihilangkan dan diganti dengan sistem *templating* profesional menggunakan `pyramid_chameleon`.

## Analisis: Memisahkan Logika dan Presentasi

Ini adalah perubahan yang sangat melegakan. *View* sekarang fokus hanya pada kode Python, dan *template* fokus pada HTML.

* `@view_config` di `views.py` sekarang memiliki parameter `renderer` yang menunjuk ke file *template* (`home.pt`).
* Fungsi *view* itu sendiri tidak lagi membuat objek `Response`. Sebaliknya, *view* hanya mengembalikan *data* (sebuah *dictionary* Python).
* Data ini kemudian secara otomatis dimasukkan ke dalam *template* oleh Pyramid untuk menghasilkan HTML akhir.
* Menariknya, kedua *view* (`home` dan `hello`) bisa menggunakan *template* yang sama (`home.pt`), hanya dengan memasukkan data yang berbeda.

## Perubahan Konfigurasi

Untuk membuat ini berfungsi, beberapa file konfigurasi perlu diubah:

1.  **`setup.py`**: `pyramid_chameleon` ditambahkan ke `requires`. Ini adalah *dependency* utama, bukan lagi *dependency* `dev`, karena aplikasi membutuhkannya untuk berjalan di produksi.
2.  **`pip install -e .`**: Perintah ini dijalankan lagi untuk meng-install `pyramid_chameleon` ke VENV.
3.  **`__init__.py`**: Perintah `config.include('pyramid_chameleon')` ditambahkan untuk mengaktifkan *renderer template* saat aplikasi dimulai.
4.  **`development.ini`**: Baris `pyramid.reload_templates = true` ditambahkan. Ini adalah fitur kenyamanan (seperti `--reload` untuk kode), yang membuat server otomatis memuat ulang file `.pt` jika ada perubahan.

## Dampak pada Testing

Perubahan ini juga berdampak besar pada cara *testing* dilakukan, seperti yang disebutkan dalam analisis:

* **Unit Tests (`TutorialViewTests`)**: Tes ini sekarang jauh lebih sederhana dan bersih. Alih-alih memeriksa `res.body`, tes ini sekarang berfokus pada "kontrak" *data*. Tes ini hanya perlu memeriksa apakah *view* mengembalikan *dictionary* yang benar.
    * `self.assertEqual('Home View', response['name'])`

* **Functional Tests (`TutorialFunctionalTests`)**: Tes ini masih melakukan hal yang sama (memeriksa HTML akhir). Namun, sekarang tes ini memverifikasi HTML yang *dihasilkan oleh template*, bukan *string* mentah dari *view*.
    * `self.assertIn(b'<h1>Hi Home View', res.body)`

## Hasil Akhir

Proses *refactoring* ini divalidasi oleh `pytest`:

`4 passed, 2 warnings in 3.28s`

Ini mengonfirmasi bahwa kedua *unit test* (yang memeriksa *data*) dan kedua *functional test* (yang memeriksa HTML yang di-*render*) semuanya lulus. Server kemudian berhasil dijalankan, menampilkan "Hi Home View" dan "Hi Hello View" dengan benar dari *template* `home.pt`.