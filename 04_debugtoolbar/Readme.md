# Catatan Proyek: Tutorial 4 - Debug Toolbar

Ini adalah rangkuman dari tutorial keempat. Tutorial ini tidak mengubah logika aplikasi saya, melainkan fokus pada peningkatan alur kerja *development* dengan menambahkan `pyramid_debugtoolbar`.

## Analisis: Mengapa Ini Berbeda?

`pyramid_debugtoolbar` adalah paket Python biasa, tetapi juga merupakan "add-on" Pyramid. Ini berarti saya tidak hanya perlu meng-install-nya, tetapi saya juga perlu "mengaktifkannya" di dalam aplikasi saya.

Ada dua cara untuk mengaktifkannya:
1.  Secara imperatif di `__init__.py` (menggunakan `config.include(...)`).
2.  Secara deklaratif di file `.ini` (yang saya lakukan).

Dengan menambahkan baris sederhana di `development.ini`:

```ini
pyramid.includes =
    pyramid_debugtoolbar


**lAMPIRAN**
![alt text](<Screenshot 2025-11-14 193606.png>)