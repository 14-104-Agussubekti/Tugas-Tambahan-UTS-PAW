# Catatan Proyek: Tutorial 5 - Unit Testing

Ini adalah rangkuman dari tutorial kelima, di mana saya menambahkan *unit test* ke proyek saya untuk pertama kalinya. Tujuannya adalah untuk memverifikasi bahwa kode saya (khususnya *view* `hello_world`) berfungsi seperti yang diharapkan.

Saya menggunakan `pytest`, sebuah *test runner* populer di komunitas Python, yang direkomendasikan oleh developer Pyramid.

## Analisis: Menambahkan Jaring Pengaman

Sesuai dengan tutorial, "kode yang tidak diuji adalah kode yang rusak." Langkah ini adalah tentang membuat jaring pengaman. Daripada terus-menerus me-refresh *browser* untuk melihat apakah ada yang rusak, saya sekarang bisa menjalankan satu perintah (`pytest`) untuk memeriksa fungsionalitas inti.

Prosesnya melibatkan beberapa langkah:

1.  **Menambahkan `pytest`**: Saya menambahkan `'pytest'` ke daftar `dev_requires` di `setup.py`. Ini logis, karena *testing* adalah sesuatu yang hanya saya perlukan saat *development*, sama seperti `pyramid_debugtoolbar`.
2.  **Install Dependensi**: Saya menjalankan `pip install -e ".[dev]"` untuk meng-install `pytest`.
3.  **Membuat File Tes**: Saya membuat file baru di `tutorial/tests.py`.
4.  **Menulis Tes**: Di dalam file itu, saya membuat `TutorialViewTests` yang mewarisi dari `unittest.TestCase`.
    * `setUp` dan `tearDown` menggunakan `pyramid.testing` untuk membuat "lingkungan palsu" agar tes saya bisa berjalan tanpa server sungguhan.
    * `test_hello_world` adalah tes yang sebenarnya. Ini mengimpor *view* `hello_world`, membuat `DummyRequest` (request palsu), dan memanggil *view* secara langsung.
    * Pemeriksaan utamanya adalah `self.assertEqual(response.status_code, 200)`, yang memastikan *view* mengembalikan respons "OK".

## Catatan Troubleshooting (Penting)

Proses menjalankan tes tidak berjalan mulus pada percobaan pertama. Saya menghadapi dua masalah utama, yang keduanya terkait dengan lingkungan Windows/PowerShell saya:

1.  **Error `No module named pytest`**:
    * **Masalah**: Setelah saya menambahkan `pytest` ke `setup.py` dan membuat file `tests.py`, saya mencoba menjalankan tes tetapi mendapat error `No module named pytest`.
    * **Solusi**: Ini terjadi karena saya lupa (atau gagal) menjalankan `pip install -e ".[dev]"` **setelah** mengedit `setup.py`. Menjalankan perintah instalasi itu lagi memaksa `pip` untuk membaca `setup.py` yang baru dan meng-install `pytest` yang hilang.

2.  **Error `CommandNotFoundException`**:
    * **Masalah**: Bahkan setelah `pytest` ter-install, mengetik `pytest ...` di terminal saya terkadang gagal dengan error `CommandNotFoundException`.
    * **Solokusi**: Solusi yang paling ampuh di PowerShell adalah dengan **tidak** memanggil `pytest` secara langsung, melainkan menjalankannya sebagai *modul* Python. Perintah yang akhirnya berhasil adalah:
        ```powershell
        python -m pytest tutorial/tests.py -q
        ```

## Hasil Akhir

Setelah mengatasi masalah instalasi, tes saya berjalan dengan sukses!

`1 passed, 2 warnings in 0.33s`

Ini mengonfirmasi bahwa *view* `hello_world` saya berfungsi dengan benar. Peringatan (`warnings`) yang muncul adalah `pkg_resources` yang sama seperti sebelumnya, dan saya bisa abaikan dengan aman.