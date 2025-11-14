# Catatan Proyek: Tutorial 6 - Functional Testing

Ini adalah rangkuman dari tutorial keenam. Di sini, saya naik satu level dari *Unit Testing* ke *Functional Testing*.

Tujuannya adalah untuk berhenti menguji fungsi (`hello_world`) secara terisolasi, dan mulai menguji **seluruh aplikasi** saya seolah-olah *browser* sungguhan yang mengaksesnya.

Alat yang saya gunakan untuk ini adalah `webtest`.

## Analisis: Unit Test vs. Functional Test

Ini adalah perbedaan utamanya:

* **Unit Test (Tutorial 5):** Saya memanggil fungsi `hello_world()` secara langsung dan memeriksa `response.status_code`. Ini cepat dan bagus untuk logika internal.
* **Functional Test (Tutorial 6):** Saya mengimpor `main` dari `__init__.py`, mendapatkan objek aplikasi `app` saya yang sebenarnya, dan membungkusnya dengan `TestApp` dari `webtest`.

Perintah `self.testapp.get('/', status=200)` kemudian mensimulasikan *browser* sungguhan yang membuat request `GET /` ke aplikasi saya.

Ini memungkinkan saya melakukan pemeriksaan yang jauh lebih mendalam. Alih-alih hanya memeriksa *status code*, saya sekarang bisa memeriksa isi dari HTML yang dikembalikan: `self.assertIn(b'<h1>Hello World!</h1>', res.body)`.

## Catatan Troubleshooting (Perjalanan yang Sebenarnya)

Proses ini tidak berjalan mulus, yang justru mengajarkan saya lebih banyak:

1.  **Masalah Folder (Lagi):** Awalnya, tes saya hanya menunjukkan `1 passed`. Ini karena saya masih menjalankan perintah dari folder tutorial sebelumnya (`05_unit_testing`).
2.  **`webtest` Tidak Ditemukan:** Setelah saya `cd` ke folder `06_functional_testing` yang benar, VS Code saya error: `Import "webtest" could not be resolved`.
3.  **Akar Masalah:** Ini terjadi karena saya belum meng-install `webtest`. Perintah `pip install -e ".[dev]"` yang saya jalankan sebelumnya terjadi di folder yang salah, sehingga `pip` membaca `setup.py` yang salah (yang belum ada `webtest`).
4.  **Solusi Instalasi:** Saya menjalankan `pip install -e ".[dev]"` **di dalam folder `06_functional_testing`**. Ini membaca `setup.py` yang benar dan akhirnya meng-install `webtest`.

## "Aha!" Momen: Tes Menemukan Bug!

Setelah `webtest` ter-install, saya menjalankan tes lagi. Kali ini saya tidak mendapat error impor, tetapi tes saya **GAGAL** (`1 failed, 1 passed`).

Ini adalah bagian terbaiknya. Terminal menunjukkan:

`AssertionError: b'<h1>Hello World!</h1>' not found in b'<body><h1>Hello Worldddd</h1></body>'`

Tes fungsional saya **berhasil menemukan *bug* di kode saya!**

Di tutorial sebelumnya (mungkin saat menguji `--reload`), saya tidak sengaja mengubah "Hello World!" menjadi "Hello Worldddd" di file `__init__.py` saya.

*Unit test* saya lolos karena *unit test* itu hanya memeriksa `status_code 200`, bukan konten HTML-nya. Tetapi *functional test* saya (yang memeriksa konten) langsung menangkapnya.

Saya kemudian memperbaiki *bug* (`ddd`) di `__init__.py`, menyimpan file, dan menjalankan tes lagi.

## Hasil Akhir

```powershell
python -m pytest tutorial/tests.py -q