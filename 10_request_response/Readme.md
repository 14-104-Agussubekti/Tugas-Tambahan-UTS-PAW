Tutorial 10: Menangani Request dan Response Web
Tutorial ini mendemonstrasikan bagaimana Pyramid menangani objek request yang masuk dan membuat objek response kustom untuk keluar.

Analisis
1. HTTP Redirect
View home (di rute /) tidak lagi me-render template. Sebaliknya, ia mengembalikan objek HTTPFound, yang merupakan respons redirect HTTP 302. Ini secara otomatis mengarahkan browser pengguna ke rute /plain.

2. Mengakses Data Request
Di view plain, kami mengakses dua bagian dari request yang masuk:

self.request.url: Digunakan untuk mendapatkan URL lengkap yang sedang diakses (misalnya, http://localhost:6543/plain?name=alice).

self.request.params.get('name', ...): Digunakan untuk mengambil nilai dari query parameter name di URL. Jika parameter tidak ada, default yang ditentukan akan digunakan.

3. Membuat Response Kustom
Daripada mengembalikan dictionary untuk di-render oleh template, view plain membuat objek Response secara manual. Ini memberi kami kontrol penuh atas respons HTTP:

content_type='text/plain': Kami memberi tahu browser untuk memperlakukan respons ini sebagai teks biasa, bukan HTML.

body=body: Kami membuat string untuk body respons dan meneruskannya secara langsung.

4. Pembaruan Tes
Unit test dan functional test diperbarui secara signifikan untuk memvalidasi fungsionalitas baru ini:

Tes test_home now sekarang memeriksa apakah status respons adalah 302 Found.

Tes baru untuk /plain memverifikasi dua skenario:

Saat parameter name tidak diberikan (mengharapkan "No Name Provided").

Saat parameter name diberikan (mengharapkan nilai tersebut ada di body).