# Catatan Proyek: Tutorial 7 - Views & Decorators

Ini adalah rangkuman dari tutorial ketujuh. Tujuan utamanya adalah untuk "merapikan" struktur proyek. File `__init__.py` sebelumnya mulai penuh dengan logika *view*, sehingga di langkah ini, semua *view* dipindahkan ke file-nya sendiri, yaitu `views.py`.

## Analisis: Refactoring Besar-besaran

Perubahan terbesar terjadi di dua file:

### 1. `__init__.py` (Menjadi Jauh Lebih Bersih)

File `__init__.py` sekarang menjadi jauh lebih sederhana. Semua fungsi `def hello_world` dan `config.add_view` telah dihilangkan.

Sebagai gantinya, rute (`home` di `/` dan `hello` di `/howdy`) didaftarkan, dan kemudian satu perintah baru digunakan:

`config.scan('.views')`

Perintah ini memberi tahu Pyramid untuk secara otomatis memindai file `views.py` dan mencari *view* apa pun yang telah ditandai.

### 2. `views.py` (File Baru)

Di file baru inilah semua *view* sekarang ditempatkan. *Decorator* `@view_config` digunakan untuk "menandai" fungsi-fungsi tersebut dan menghubungkannya ke `route_name` yang sudah didaftarkan di `__init__.py`.

```python
@view_config(route_name='home')
def home(request):
    # ...

@view_config(route_name='hello')
def hello(request):
    # ...