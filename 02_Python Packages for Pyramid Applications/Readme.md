# Catatan Proyek: Tutorial 2 - Struktur Package

Ini adalah rangkuman dari tutorial kedua. Tujuan utamanya adalah untuk memindahkan aplikasi "Hello World" saya dari yang tadinya hanya satu file skrip (di tutorial 1) menjadi sebuah "Paket Python" (Python Package) yang terstruktur dan dapat di-install.

Kode aplikasinya sendiri tidak berubah, tapi struktur file-nya berubah total.

## Analisis: Kenapa Repot-Repot?

Inti dari tutorial ini adalah tentang **organisasi proyek**.

Di tutorial 1, `app.py` saya adalah file mandiri. Sekarang, aplikasi ini menjadi bagian dari "proyek" yang lebih besar.

* **`setup.py`**: Ini adalah file baru yang mengubah folder `package` menjadi "Proyek Python". Di dalam file ini, saya mendaftarkan *dependency* (paket yang dibutuhkan) aplikasi, yaitu `pyramid` dan `waitress`.
* **`pip install -e .`**: Ini adalah perintah kunci. Perintah ini membaca file `setup.py` dan meng-install semua *dependency* yang terdaftar. Opsi `-e` (editable/development mode) berarti saya bisa terus mengubah kode tanpa perlu install ulang.
* **`tutorial/`**: Kode aplikasi `app.py` saya sekarang dipindahkan ke dalam sub-folder bernama `tutorial`.
* **`tutorial/__init__.py`**: Dengan menambahkan file ini (meskipun isinya hanya komentar `# package`), saya secara resmi memberitahu Python bahwa folder `tutorial` adalah sebuah "Python Package", bukan cuma folder biasa.

## Cara Menjalankan Aplikasi (yang Agak 'Aneh')

Ada perbedaan besar dalam cara saya menjalankan aplikasi, dan tutorial ini juga mengakuinya:

* **Tutorial 1:** Saya menjalankan `python app.py`
* **Tutorial 2:** Saya menjalankan `python tutorial/app.py`

Seperti yang dijelaskan di tutorial, menjalankan file di dalam *package* secara langsung (`tutorial/app.py`) adalah cara yang "aneh" (an odd duck) dan umumnya tidak disarankan di proyek nyata.

Namun, ini sengaja dilakukan untuk menunjukkan langkah demi langkah bagaimana struktur *package* ini bekerja, sebelum kita beralih ke cara yang "benar" di tutorial selanjutnya.

## Catatan Tambahan & Pengalaman Saya

* **VENV Tetap Aktif**: Saya melanjutkan proses ini dengan *virtual environment* (`env`) yang sudah aktif dari tutorial pertama.
* **Perintah `pip`**: Karena VENV sudah aktif, saya tidak perlu mengetik `$VENV/bin/pip` (perintah Linux). Saya cukup menjalankan `pip install -e .` dan Windows PowerShell mengerti harus menggunakan `pip` dari VENV yang aktif.
* **Kode yang Sama**: Kode di `tutorial/app.py` **sama persis** dengan `app.py` di tutorial pertama, termasuk indentasi `serve(...)` yang sudah benar.
* **Tujuan Utama**: Inti dari langkah ini bukanlah mengubah *fungsionalitas* aplikasi, melainkan mengubah *struktur* proyek agar sesuai dengan standar pengembangan Python yang lebih profesional.