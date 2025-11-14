Tutorial 9: Mengorganisir Views Dengan View Classes

Tutorial ini berfokus pada refactoring (penataan ulang) kode view kami dari fungsi yang berdiri sendiri menjadi method di dalam sebuah class.

Analisis

Tujuan dari langkah ini adalah untuk mengorganisir kode kami dengan lebih baik tanpa mengubah fungsionalitas yang ada.

1. Pengelompokan Logis

Dengan memindahkan fungsi home dan hello ke dalam class TutorialViews, kami telah mengelompokkan view yang terkait secara logis. Ini membuat kode lebih mudah dikelola saat aplikasi tumbuh lebih besar.

2. Konfigurasi Terpusat dengan @view_defaults

Sebelumnya, setiap view (@view_config) mendefinisikan renderer-nya sendiri. Karena kedua view di class ini menggunakan template yang sama, kami memindahkannya ke dekorator @view_defaults di level class:

@view_defaults(renderer='home.pt')
class TutorialViews:
    # ...
    @view_config(route_name='home')
    def home(self):
        return {'name': 'Home View'}

    @view_config(route_name='hello')
    def hello(self):
        return {'name': 'Hello View'}


Ini mengurangi duplikasi dan membuat konfigurasi tetap konsisten.

3. Pembaruan Unit Test

Perubahan terbesar terlihat di unit test (tests.py). Alih-alih mengimpor dan memanggil fungsi secara langsung, test sekarang harus:

Mengimpor TutorialViews.

Membuat DummyRequest().

*Membuat instance dari class dengan memasukkan request: inst = TutorialViews(request).

Memanggil method pada instance tersebut: response = inst.home().

Functional test tidak perlu diubah karena mereka menguji rute HTTP dari luar, bukan detail implementasi internal.