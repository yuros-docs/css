---
date: 2026-12-24T09:00:00+07:00
title: "CSS Combinators"
group: "CSS"
sorts: 36
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas CSS Combinators"
---

## General
CSS combinator itu penghubung buat nentuin hubungan antar selector di CSS, jadi kita bisa milih elemen HTML yang lebih spesifik tanpa harus ngasih class satu per satu. Ada empat jenis utamanya: 

- descendant (spasi) buat semua turunan di dalamnya
- child (>) buat anak langsung
- next sibling (+) buat elemen yang nempel persis setelahnya dalam satu induk
- subsequent-sibling (~) buat semua saudara kandung setelahnya dalam satu induk.

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
| (spasi) | Descendant combinator | Memilih semua turunan kayak anak, cucu, dst. | Termasuk yang terbungkus tag lain di dalam induk |
| `>` | Child combinator | Memilih anak langsung saja | Lebih ketat daripada spasi |
| `+` | Next sibling combinator | Memilih elemen yang nempel tepat setelahnya | Harus satu induk atau satu parent yang sama |
| `~` | Subsequent-sibling combinator | Memilih semua saudara kandung setelahnya | Tetap dalam satu induk atau satu parent yang sama |

## Example
### Code snippet 1
```
<!DOCTYPE html>
<html>
<head>
<style>
.card p {
  color: #1d4ed8;
  font-family: sans-serif;
}
</style>
</head>
<body>

<div class="card">
  <p>Judul catatan di dalam kartu.</p>
  <section>
    <p>Isi detail yang dibungkus section di dalam kartu.</p>
  </section>
</div>
<p>Paragraf di luar kartu (tidak berubah).</p>

</body>
</html>
```
Contoh1 ini selector .card p menargetkan semua elemen <'p'> yang berada di dalam .card, baik yang langsung menjadi anaknya maupun yang terbungkus tag lain seperti <'section'>. Sedangkan, paragraf di luar .card tidak ikut terkena warna biru.
### Code snippet 2
```
<!DOCTYPE html>
<html>
<head>
<style>
.menu > li {
  font-weight: bold;
  color: #0f766e;
}
</style>
</head>
<body>

<ul class="menu">
  <li>Beranda</li>
  <li>Katalog
    <ul>
      <li>Buku Fiksi</li>
      <li>Buku Referensi</li>
    </ul>
  </li>
</ul>

</body>
</html>
```
Contoh 2 ini nebelin item di menu utama aja. Selector .menu > li cuma milih <'li'> yang emang anak langsung dari <'ul class="menu"'>, yaitu Beranda dan Katalog. Sub menu (Buku Fiksi dan Buku Referensi) tetap normal karena keduanya anak dari <'ul'> bagian dalam, bukan anak langsung .menu.
### Code snippet 3
```
<!DOCTYPE html>
<html>
<head>
<style>
h2 + p {
  background-color: #fef3c7;
  padding: 6px;
}
</style>
</head>
<body>

<h2>Pengumuman Penting</h2>
<p>Paragraf pertama tepat setelah judul h2.</p>
<p>Paragraf kedua (tidak terkena aturan +).</p>

</body>
</html>
```
contoh 3 ini ngasih akses pas dibawah judul. Selector h2 + p cuma milih satu elemen <'p'> yang nempel persis setelah <'h2'> dalam satu parent yang sama. Karena itu cuma paragraf pertama yang ngasih latar kuning muda, sedangkan kalau paragraf kedua dibiarkan polos.
### Code snippet 4
```
<!DOCTYPE html>
<html>
<head>
<style>
.peringatan ~ p {
  color: #b91c1c;
  font-style: italic;
}
</style>
</head>
<body>

<p>Teks sebelum peringatan (tidak berubah).</p>
<div class="peringatan"><strong>Stok rak hampir habis!</strong></div>
<p>Segera cek gudang belakang.</p>
<p>Buat catatan permintaan barang baru.</p>

</body>
</html>
```
Contoh 4 ini nandain semua daftar setelah status peringatan. Jadi, selector .peringatan ~ p milih semua elemen <'p'> yang muncul setelah <'div class="peringatan"'> selama masih berada dalam satu parent yang sama. Jadi teks sebelum peringatan tidak berubah, sedangkan semua paragraf setelahnya menjadi merah dan miring.
### Code snippet 5
```
<!DOCTYPE html>
<html>
<head>
<style>
.daftar > p + p {
  border-top: 1px solid #9ca3af;
  padding-top: 8px;
}
</style>
</head>
<body>

<div class="daftar">
  <p>Item 1 (tanpa garis atas)</p>
  <p>Item 2 (punya garis atas)</p>
  <p>Item 3 (punya garis atas)</p>
</div>

</body>
</html>
```
Contoh 5 ini cuma ngasih garis pemisah antar baris daftar tanpa garis di item pertama. Jadi, selector .daftar > p + p mencari elemen <'p'> yang adalah anak langsung .daftar sekaligus berada tepat setelah <'p'> lainnya. Hasilnya, Item 1 tetap bersih tanpa garis atas, sedangkan Item 2 dan Item 3 otomatis diberi garis pemisah di atasnya.

## Security and Privacy
Tidak ada dampak langsung ke keamanan atau privasi data dari combinator CSS sendiri, karena kalau selector dipakai untuk sembunyiin elemen sensitif di tampilan, itu cuma efek visual dan bukan pengaman data di server.

## Technical Summary
Combinator menyaring elemen berdasarkan relasi pohon DOM (turunan, anak langsung, atau saudara kandung) sebelum properti CSS diterapkan.  

## Spesifications
- Ada empat combinator: spasi, >, +, dan ~.
- Ditulis di antara dua selector.
- Target gaya adalah elemen yang cocok dengan selector paling kanan.
- + dan ~ cuma memilih saudara yang posisinya setelah elemen acuan.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| Browser modern (Chrome, Firefox, Edge, Safari) | Tersedia | Spasi, >, +, dan ~ jalan normal |
| HTML5 & CSS3 | Tersedia | Bagian standar selector CSS |
| Tailwind CSS/utility CSS | Tersedia | Bisa dipakai di custom CSS atau variant turunan |

## Reference
- ref 1: W3Schools. (n.d.). CSS combinators. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css_combinators.asp
