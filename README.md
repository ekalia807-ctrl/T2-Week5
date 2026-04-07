1. Penggunaan Bootstrap
--digunakan untuk membantu pembuatan layout dan komponen secara cepat. Beberapa bagian yang menggunakan Bootstrap antara lain:
a. Navbar untuk navigasi yang sudah responsif
b. Grid system (container, row, col) untuk mengatur tampilan menu menjadi 3 kolom
c. Flexbox (d-flex, align-items-center) untuk memposisikan konten di hero section agar berada di tengah
d. Utility class seperti margin dan padding untuk mengatur jarak antar elemen
f. img-fluid agar gambar menyesuaikan ukuran layar

2. Penggunaan CSS Sendiri
--Selain Bootstrap, digunakan juga CSS eksternal untuk memberikan tampilan dominan berwarna pastel. CSS ini digunakan untuk:
Mengatur warna navbar, hero, dan footer
Mendesain tombol, card menu, dll. 

3. Implementasi Box Model
Konsep box model diterapkan melalui penggunaan:
Padding untuk memberi ruang di dalam elemen
Margin untuk mengatur jarak antar elemen
Border pada card untuk memperjelas batas elemen
(Hal ini membuat tampilan lebih rapi dan tidak saling menempel).

4. Efek Hover dan Transition
a. Hover pada tombol membuat warna berubah dan sedikit membesar
b. Hover pada card memberikan efek zoom dan bayangan
c. Transition digunakan pada card dan tombol untuk membuat perubahan efek menjadi halus (smooth) saat hover

5. Responsive Design
--Website sudah responsif dengan:
a. Bootstrap grid (col-md-4) → otomatis berubah menjadi 1 kolom di layar kecil
b. img-fluid → gambar menyesuaikan ukuran layar
c. Media query pada CSS (max-width: 768px) → mengatur tinggi hero agar lebih kecil di layar mobile

tampilan website:
![Tampilan Website](assets/images/tampilan-web.png)
