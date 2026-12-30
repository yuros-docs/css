---
date: 2026-12-24T09:00:00+07:00
title: "CSS Pseudo-Classes"
group: "CSS"
sorts: 37
terms: "programing"
owner: Muhamad Zulfi Alfa Rhizzi
description: "Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas CSS Pseudo-Classes"
---

## General
Pseudo-class itu kata kunci yang ditempel ke selector pakai titik dua (:) buat ngasih gaya pas elemen lagi ada di kondisi tertentu, misalnya pas kena hover atau lagi fokus. Di tautan (<a>), urutannya juga ngaruh (:link, :visited`, :hover, :active) biar aturan di bawahnya tidak ketiban. Selain interaksi, ada juga yang ngelihat posisi elemen di induknya kayak :first-child.

## Attribute
| Komponen | Peran dalam dokumentasi | Keterangan |
|---|-----|------|
| `:hover` | Gaya pas kursor di atas elemen | Balik lagi saat kursor keluar | 
| `:focus` | Gaya pas elemen lagi aktif/difokuskan | Umum di <'input'> saat diklik atau di-tab |
| `:link`/`:visited` | Membedakan tautan belum/sudah dikunjungi | Taruh sebelum :hover |
| `:active` | Gaya pas tautan/tombol lagi ditekan | Taruh setelah :hover |
| `:first-child` | Memilih anak pertama di induknya | Bandingkan `p:first-child` vs `p:first-child em` |
| `:lang()` | Gaya berdasarkan bahasa atribut lang | Contoh: `q:lang(id)` |

## Example
### Code snippet 1
```
<!DOCTYPE html>
<html>
<head>
<style>
a:link { color: #FF0000; }
a:visited { color: #00FF00; }
a:hover { color: #FF00FF; }
a:active { color: #0000FF; }
</style>
</head>
<body>
<a href="https://example.com" target="_blank">Contoh Tautan</a>
</body>
</html>
```
Contoh 1 ini state tautan (:link, :visited, :hover, :active). Jadi asumsiin ini aturan warna lampu lalu lintas buat <'a'>. Awalnya merah (:link), kalau udah pernah diklik jadi hijau (:visited), pas kursor diem di atasnya jadi ungu/magenta (:hover), dan pas tombol mouse lagi ditekan jadi biru (:active). Urutannya tuh ga boleh asal, biar ga saling nubruk yg atasnya.
### Code snippet 2
```
<!DOCTYPE html>
<html>
<head>
<style>
div:hover { background-color: blue; color: white; }
input:focus { background-color: yellow; }
</style>
</head>
<body>
<div>Arahkan kursor ke sini</div>
<input type="text" placeholder="Klik untuk fokus">
</body>
</html>
```
Contoh 2, interaksi :hover dan :focus. Keduanya tuh berbeda, nah perbedaannya itu ada di cara memicu. div:hover nyala cuma selama kursor ngambang di atas <'div'> pas kursor digeser, balik lagi. Sedangkan kalau input:focus nyala pas kotak isiannya lagi aktif dipakai, misal habis diklik atau lagi diketik pakai keyboard.
### Code snippet 3
```
<!DOCTYPE html>
<html>
<head>
<style>
a.highlight:hover { color: #ff0000; }
p.tip { display: none; background-color: yellow; padding: 12px; }
.wrap:hover p.tip { display: block; }
</style>
</head>
<body>
<a href="#" class="highlight">Link Highlight</a>
<div class="wrap">
  <span>Hover wrapper</span>
  <p class="tip">Muncul saat wrapper di-hover.</p>
</div>
</body>
</html>
```
Contoh 3 ini, gabungan antara class dan tooltip (a.highlight:hover & div:hover p). a.highlight:hover artinya cuma link yang punya class highlight yang berubah merah pas di hover, kalau link biasa tidak ngaruh. Sementara p.tip { display: none; } artinya nyembunyiin catatan dulu, habis itu .wrap:hover p.tip { display: block; } nampilin catatan cuma pas pembungkus .wrap lagi disentuh pakai kursor.
### Code snippet 4
```
<!DOCTYPE html>
<html>
<head>
<style>
p:first-child { color: blue; }
li:last-child { font-weight: bold; }
li:nth-child(2) { color: green; }
</style>
</head>
<body>
<div>
  <p>Anak pertama (biru)</p>
  <p>Anak kedua</p>
</div>
<ul>
  <li>Satu</li>
  <li>Dua (hijau)</li>
  <li>Tiga (tebal)</li>
</ul>
</body>
</html>
```
Contoh 4 ini tentang posisi struktur (:first-child, :last-child, :nth-child). Ini ngitung urutan masuk elemen di dalam parentnya, bukan ngitung jenis tagnya. p:first-child kena kalau <'p'> itu emang anak pertama di dalam parentnya, kalau li:last-child kena di <'li'> paling bawah, sedangkan li:nth-child(2) kena di <'li'> urutan kedua.
### Code snippet 5
```
<!DOCTYPE html>
<html>
<head>
<style>
q:lang(id) { quotes: "«" "»"; }
</style>
</head>
<body>
<p><q lang="id">Kutipan bahasa Indonesia</q></p>
</body>
</html>
```
Contoh 5 ini pakai bahasa atribut (:lang()). Manfaat aturan ini buat ngecek atribut lang di HTML. Kalau ada <'q lang="id">, browser pakai tanda kutip « dan »; kalau tidak ada atau langnya beda, pakainya tanda kutip bawaan.

## Security and Privacy
Tidak ada dampak langsung ke keamanan atau privasi dari pseudo-class itu sendiri, tapi hati-hati aja kalau pakai :visited untuk menebak riwayat klik pengguna di desain lama, dan jangan jadiin private karena tampil CSS sebagai pengganti izin akses diserver.

## Technical Summary
Pseudo-class mencocokkan kondisi atau posisi state elemen di pohon dokumen saat browser mengevaluasi selector

## Spesifications
- Ditulis dengan satu titik dua, contohnya selector:pseudo-class.
- Kelompok interaksi: :hover, :focus, dan :active.
- Kelompok struktur: :first-child, :last-child, dan :nth-child().
- Bisa digabung dengan selector elemen, class, maupun id.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| Browser modern (Chrome, Firefox, Edge, Safari) | Tersedia | Interaksi dan structural pseudo-class jalan normal |
| HTML5 & CSS3 | Tersedia | Standar selector CSS |
| Tailwind CSS/utility CSS | Tersedia | Punya variant seperti hover:, focus:, dan first: |

## Reference
- ref 1: W3Schools. (n.d.). CSS pseudo-classes. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css_pseudo_classes.asp
