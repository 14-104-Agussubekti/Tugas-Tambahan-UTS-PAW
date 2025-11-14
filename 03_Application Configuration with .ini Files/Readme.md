# Catatan Proyek: Tutorial 3 - Konfigurasi .ini

Ini adalah rangkuman dari tutorial ketiga, dan ini adalah langkah besar! Saya beralih dari cara menjalankan aplikasi yang "aneh" (`python tutorial/app.py`) ke cara yang profesional menggunakan file konfigurasi `.ini` dan perintah `pserve`.

## Analisis: Bagaimana `pserve` Tahu Apa yang Harus Dilakukan?

File `development.ini` yang saya buat adalah "panel kontrol" baru untuk aplikasi. Perintah `pserve` membacanya, dan inilah yang terjadi di balik layar:

1.  `pserve` membuka `development.ini` dan mencari bagian `[app:main]`.
2.  Di sana, ia menemukan `use = egg:tutorial`. Ini memberi tahu `pserve` untuk mencari proyek Python yang ter-install dengan nama `tutorial`.
3.  `pserve` lalu memeriksa "papan petunjuk" proyek itu, yaitu file `setup.py` saya.
4.  Di `setup.py`, saya sudah menambahkan `entry_point` yang berbunyi: `'main = tutorial:main'`.
5.  Ini adalah instruksi kunci. `tutorial:main` berarti: "Cari di dalam paket `tutorial`, dan temukan fungsi bernama `main`".
6.  Fungsi `main` di dalam `tutorial/__init__.py` saya kemudian dieksekusi, dan fungsi inilah yang merakit dan mengembalikan aplikasi WSGI.

### Fungsi Lain dari `.ini`

File `.ini` ini melakukan dua hal penting lainnya:

* **Mengatur Server:** Bagian `[server:main]` memberi tahu `pserve` server mana yang harus digunakan (`use = egg:waitress#main`) dan di mana harus mendengarkan (`listen = localhost:6543`). Ini jauh lebih rapi daripada menuliskannya langsung (*hardcode*) di dalam kode Python.
* **Mengatur Logging:** `pserve` menggunakan file `.ini` ini untuk mengkonfigurasi *logging* standar Python. Inilah yang membuat saya melihat pesan *startup* dan log permintaan di terminal.

### Perubahan Kode

Saya memindahkan semua logika *startup* dari `app.py` ke dalam fungsi `main` di `tutorial/__init__.py`. File `app.py` itu sendiri saya hapus. Ini adalah pola umum di Pyramid untuk memisahkan kode "perakitan" dari logika aplikasi.

### Fitur Terbaik: `--reload`

Menjalankan `pserve development.ini --reload` adalah perubahan terbesar. Server sekarang otomatis *restart* setiap kali saya menyimpan perubahan pada file `.py`. Ini sangat menghemat waktu dan tenaga selama pengembangan.

---

## Jawaban "Extra Credit"

**1. Bisakah saya melakukan ini tanpa file `.ini`?**

Tentu saja. Pada akhirnya, `pserve` dan `.ini` hanyalah "pembantu" yang nyaman. Saya bisa saja membuat file `run.py` sendiri, lalu di dalamnya:
```python
from waitress import serve
from tutorial import main 

app = main({}, **{})
serve(app, host='localhost', port=6543)