---
date: 2026-12-27T20:00:00+07:00
title: "CSS Lists dan CSS Tables"
group: "CSS"
sorts: 22, 24
terms: "markup language"
owner: puja rahma andini
description: "Dokumentasi gabungan penataan daftar (CSS Lists) dan tabel (borders, ukuran, perataan, gaya, serta tabel responsif) di CSS beserta 5 contoh kode dari materi acuan."
---

## General
CSS LIST: dalam HTML ada dua jenis daftar utama yaitu daftar tidak berurutan (item daftar ditandai dengan poin-poin) dan daftar berurutan (item dalam daftar ditandai dengan angka atau huruf).
CSS memiliki properti berikut untuk menata tampilan daftar HTML:
list-style-type - Menentukan jenis penanda item daftar
list-style-image - Menentukan gambar sebagai penanda item daftar
list-style-position - Menentukan posisi penanda item daftar
list-style - Singkatan dari properti di atas
CSS dengan warna: dapat memberi gaya pada daftar dengan warna, margin, dan padding, agar terlihat sedikit lebih menarik.

CSS TABLE: 
Batas tabel css: Properti CSS digunakan untuk menentukan lebar, gaya, dan warna batas tabel. Properti ini merupakan singkatan dari: border
border-width- mengatur lebar batas
border-style- mengatur gaya batas (wajib)
border-color- mengatur warna batas  
border-collapse- menentukan apakah batas tabel harus menyatu menjadi satu batas atau dipisahkan seperti pada HTML standar.
border-spacing- mengatur jarak antara batas sel yang berdekatan.
ukuran tabel CSS: lebar tabel CSS dapat diatur: dalam persen (%) sebagai panjang tetap (px) dengan autokata kunci
penyelarasan tabel CSS: Properti CSS text-alignini digunakan untuk mengatur perataan horizontal Properti ini dapat memiliki salah satu nilai berikut: left- Menyelaraskan teks ke kiri right- Menyelaraskan teks ke kanan center- Memusatkan teks.
Penataan tabel CSS: gunakan properti paddingpada elemen <td> dan <th>. Untuk membuat pembatas horizontal untuk tabel, tambahkan border-bottomproperti ke elemen <th> dan <td>. Gunakan pemilih CSS :hoverpada <tr> untuk menyorot baris tabel saat kursor diarahkan ke atasnya.
tabel responsive CSS: Tabel responsif akan menampilkan bilah gulir horizontal jika layar terlalu kecil untuk menampilkan seluruh konten. Cara melakukannya: Bungkus elemen <table> di dalam wadah <div> Atur properti untuk elemen <div>:  overflow-x auto.

## Attribute
Dokumentasi ini disusun pada tingkat dasar hingga menengah dengan fokus pada penataan komponen semantik HTML (`ul`, `ol`, dan `table`) melalui CSS. Cakupan materinya menggabungkan styling daftar, batas dan jarak tabel, perataan sel, efek visual, serta responsivitas melalui 5 contoh kode dari materi acuan.

## Example
### contoh 1: Hapus penanda item daftar
```ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
}
```
###  contoh 2 warna batas tabel
```table, th, td {
  border: 1px solid green;
}
```
###  Contoh 3: lebar tabel dalam persen
```table {
  width: 100%;
}
```
###  Contoh 4: membuat pembatas horizontal
```th, td {
  border-bottom: 1px solid #ddd;
}
```
###  Contoh 5: Ratakan tengah elemen
```td {
  text-align: center;
}
```
## Security and Privacy
Properti styling daftar dan tabel pada contoh ini tidak memproses data secara langsung sehingga tidak memicu kebocoran data pada halaman statis. Namun pada aplikasi web nyata, nilai yang dirender ke dalam sel tabel atau daftar dinamis tetap perlu disanitasi untuk mencegah HTML/XSS injection, dan lapisan overlay transparan perlu dihindari agar tidak memicu clickjacking.

## Technical Summary
Peramban menghitung marker box untuk list-style-* pada elemen daftar, sedangkan tata letak tabel mengevaluasi model border (collapse vs separate), padding sel, dan scroll container (overflow-x: auto) saat lebar konten melebihi lebar viewport.

## Spesifications
Mengacu pada properti standar CSS (list-style-type, list-style-image, list-style-position, list-style, border, border-collapse, border-spacing, width, height, text-align, vertical-align, padding, border-bottom, :hover, :nth-child(), dan overflow-x) untuk elemen HTML ul, ol, li, table, tr, th, dan td. 

## Compability

| Lingkungan / Versi | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Properti *list* dan *table* standar bekerja normal |
| Firefox | Didukung penuh | Konsisten untuk *layout* tabel dan daftar |
| Safari (iOS / macOS) | Didukung penuh | Cek ulang *overflow* / *border-collapse* pada layar kecil |

## Reference
W3Schools. (n.d.). CSS Lists. W3Schools.

W3Schools. (n.d.). CSS Tables. W3Schools.
