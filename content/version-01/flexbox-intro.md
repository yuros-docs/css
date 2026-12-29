---
date: 2026-12-24T09:00:00+07:00
title: "flexbox intro"
group: "css"
sorts: 37
terms: "programing"
owner: Aston Kelana Untara
description: "content description"
---

## General

CSS Flexbox (Flexible Box Layout) adalah model tata letak CSS untuk mengatur elemen dalam satu dimensi, yaitu satu baris (row) atau satu kolom (column). Flexbox membuat ukuran dan posisi item menyesuaikan ruang di dalam container. Flexbox cocok untuk susunan satu arah, sedangkan CSS Grid menangani tata letak dua dimensi berupa baris dan kolom.

Flexbox memiliki dua komponen:
- Flex Container: elemen induk dengan display: flex atau display: inline-flex.
- Flex Items: elemen anak langsung dari Flex Container. Browser menjadikannya flex items secara otomatis.

FUNGSI / KONSEP
- display: flex: membuat container Flexbox dengan perilaku block-level.
- display: inline-flex: membuat container Flexbox dengan perilaku inline-level.
- Flex Container: mengatur tata letak anak langsung.
- Flex Items: elemen yang menerima aturan ukuran, urutan, pertumbuhan, penyusutan, dan alignment.


## Attribute

```
display
    Nilai yang membentuk Flex Container: flex dan inline-flex.

Flex Container
    Elemen induk yang memakai display: flex atau display: inline-flex.

Flex Item
    Anak langsung Flex Container. Elemen cucu tidak otomatis menjadi flex item container terluar, kecuali induknya juga menjadi flex container.
```

## Example

1. flex container dasar
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; background: dodgerblue; }
.container div { background: #f1f1f1; margin: 10px; padding: 20px; }
</style></head><body>
<div class="container"><div>Item 1</div><div>Item 2</div><div>Item 3</div></div>
</body></html>
```

2. inline flex container
```
<!DOCTYPE html>
<html><head><style>
.container { display: inline-flex; background: steelblue; }
.container div { padding: 16px; margin: 6px; background: white; }
</style></head><body>
<div class="container"><div>A</div><div>B</div><div>C</div></div>
</body></html>
```

3. dual flex container
```
<!DOCTYPE html>
<html><head><style>
.grup { display: flex; margin-bottom: 12px; }
.grup div { padding: 12px; margin-right: 8px; background: lightsteelblue; }
</style></head><body>
<div class="grup"><div>Atas 1</div><div>Atas 2</div></div>
<div class="grup"><div>Bawah 1</div><div>Bawah 2</div></div>
</body></html>
```

4. flex container bersarang
```
<!DOCTYPE html>
<html><head><style>
.luar { display: flex; padding: 12px; background: steelblue; }
.dalam { display: flex; margin: 8px; padding: 12px; background: white; }
</style></head><body>
<div class="luar"><div class="dalam"><span>A</span><span>B</span></div>
<div class="dalam"><span>C</span><span>D</span></div></div>
</body></html>
```

5. item beda konten
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; background: #dbeafe; }
.container > div { margin: 8px; padding: 16px; background: white; }
</style></head><body>
<div class="container"><div>Menu</div><div>Konten utama dengan teks panjang</div><div>Profil</div></div>
</body></html>
```


## Security and Privacy

- CSS tidak boleh menjadi mekanisme kontrol akses. Menyembunyikan tombol atau elemen dengan display: none tidak mencegah pengguna mengakses data atau endpoint melalui jaringan.
- Jangan memasukkan CSS dari pengguna langsung ke stylesheet atau cssText tanpa validasi dan pembatasan. CSS injection dapat memengaruhi tampilan situs tepercaya dan, pada kondisi tertentu, membantu pencurian informasi atau serangan lain.
- Batasi sumber stylesheet menggunakan Content Security Policy (CSP), terutama directive style-src. Izinkan hanya sumber stylesheet yang diperlukan dan hindari inline style secara luas jika aplikasi tidak membutuhkannya.
- Jangan menaruh token, password, API key, atau data pribadi di CSS, custom properties, komentar stylesheet, nama class, atau URL stylesheet. CSS dapat diunduh dan diperiksa melalui browser.
- order mengubah urutan visual, tetapi tidak mengubah urutan dokumen atau pembacaan teknologi bantu. Susun HTML sesuai alur informasi.
- Jangan mengandalkan warna atau posisi saja untuk menyampaikan informasi. Sediakan teks, label, dan struktur semantik.
- Gunakan alt text yang sesuai pada gambar galeri. Pastikan konten tetap dapat dijangkau dengan keyboard dan screen reader.
- Media query menyesuaikan tampilan berdasarkan viewport. Media query tidak memberi perlindungan privasi atau identitas pengguna.
- Uji layout pada layar kecil, pembesaran teks, orientasi perangkat, keyboard navigation, dan screen reader.

## Technical Summary

```
Materi              | Properti/konsep       | Fungsi utama
--------------------|-----------------------|----------------------------------------
Flexbox Intro       | display               | Membuat Flex Container
Flexbox Intro       | Container / Item      | Hubungan induk dan anak langsung
Flex Container      | flex-direction        | Mengatur arah item
Flex Container      | flex-wrap             | Mengatur pembungkusan item
Flex Container      | flex-flow             | Shorthand direction dan wrap
Flex Container      | justify-content       | Distribusi pada sumbu utama
Flex Container      | align-items           | Alignment item pada sumbu silang
Flex Container      | align-content         | Distribusi beberapa flex lines
Flex Items          | order                 | Urutan visual item
Flex Items          | flex-grow             | Pertumbuhan item
Flex Items          | flex-shrink            | Penyusutan item
Flex Items          | flex-basis            | Ukuran awal item
Flex Items          | flex                  | Shorthand grow, shrink, basis
Flex Items          | align-self            | Alignment item tertentu
Flex Responsive     | @media                | Aturan pada breakpoint
Flex Responsive     | max-width             | Kondisi lebar viewport
Flex Responsive     | flex-direction        | Perubahan arah layout
Flex Responsive     | flex-wrap / flex      | Penyesuaian baris dan ukuran item
```
Pola kerja:
1. Tentukan elemen induk sebagai Flex Container melalui display: flex atau inline-flex.
2. Browser memperlakukan elemen anak langsung sebagai Flex Items.
3. Atur arah, wrapping, dan alignment pada container.
4. Atur urutan serta ukuran setiap item sesuai kebutuhan.
5. Gunakan media query untuk mengganti aturan pada breakpoint tertentu.

## Spesifications
```
Teknologi utama : CSS (Cascading Style Sheets).
Modul           : CSS Flexible Box Layout Module Level 1.
Standar         : Spesifikasi W3C CSS Flexible Box Layout Module Level 1.
Markup          : HTML untuk menyusun elemen container dan item.
Layout          : One-dimensional layout, pada sumbu utama dan sumbu silang.
At-rule         : @media untuk menerapkan aturan berdasarkan kondisi viewport/media.
Selector        : Selector CSS seperti .container, .item, dan selector anak langsung.
Nilai display   : flex dan inline-flex untuk membentuk Flex Container.
Arah layout     : row, column, row-reverse, column-reverse.
Wrapping        : nowrap, wrap, wrap-reverse.
Alignment       : justify-content, align-items, align-content, align-self.
Sizing          : flex-grow, flex-shrink, flex-basis, dan flex.
Urutan          : order.
Breakpoint      : Contoh W3Schools memakai 600px; breakpoint dapat ditentukan sesuai desain.
Runtime         : Diproses layout engine browser. Tidak memerlukan JavaScript atau package tambahan.
Framework       : Dapat digunakan tanpa framework CSS. Framework dapat menyediakan class yang memanfaatkan Flexbox.
Aksesibilitas   : Urutan sumber HTML tetap penting karena order hanya mengubah tampilan visual.
Keamanan        : CSP style-src dapat membatasi sumber stylesheet; validasi diperlukan untuk CSS dari input pengguna.
```
## Compability
```
Kompatibilitas browser:
- Flexbox didukung browser modern seperti Google Chrome, Microsoft Edge, Mozilla Firefox, Safari, Opera, iOS Safari, dan browser Android modern.
- Data Can I Use yang diakses pada 29 Desember 2026 menunjukkan dukungan global sekitar 97.54% untuk CSS Flexible Box Layout Module. Angka dapat berubah mengikuti versi browser dan statistik penggunaan.
- Chrome, Edge, Firefox, dan Safari versi modern mendukung sintaks Flexbox tanpa prefix vendor.
- Browser lama dapat memakai implementasi Flexbox versi awal yang memerlukan prefix vendor dan memiliki perilaku berbeda.
- Internet Explorer 10 memakai sintaks Flexbox lama dengan prefix -ms- dan tidak sepenuhnya sama dengan sintaks modern. Internet Explorer 11 memiliki dukungan Flexbox, tetapi bug implementasi lama perlu diuji jika masih menjadi target.
- Untuk browser lama, periksa tabel kompatibilitas tiap properti dan uji layout pada browser target.

Kompatibilitas properti:
- display: flex dan display: inline-flex merupakan dasar Flexbox modern.
- flex-direction, flex-wrap, flex-flow, justify-content, align-items, dan align-content didukung browser modern.
- order, flex-grow, flex-shrink, flex-basis, flex, dan align-self didukung browser modern.
- @media dan max-width merupakan fitur CSS Media Queries yang didukung browser modern.
- Perilaku detail dapat berbeda pada browser lawas, terutama perhitungan ukuran minimum item, overflow, dan kombinasi flex-basis dengan ukuran konten.
- Prefix vendor biasanya tidak diperlukan untuk browser modern. Hindari prefix lama tanpa kebutuhan kompatibilitas yang jelas.
```
## Reference

1. CSS Flexbox / Flexbox Intro
   https://www.w3schools.com/css/css3_flexbox.asp

2. CSS Flex Container
   https://www.w3schools.com/css/css3_flexbox_container.asp

3. CSS Flex Items
   https://www.w3schools.com/css/css3_flexbox_items.asp

4. CSS Responsive Flexbox
   https://www.w3schools.com/css/css3_flexbox_responsive.asp

SUMBER PENDUKUNG TEKNIS

5. MDN - CSS Flexible Box Layout
   https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout

6. W3C - CSS Flexible Box Layout Module Level 1
   https://www.w3.org/TR/css-flexbox/

7. Can I Use - CSS Flexible Box Layout Module
   https://caniuse.com/flexbox

8. OWASP - CSS Injection
   https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Client_Side_Testing/05-Testing_for_CSS_Injection

9. MDN - Content-Security-Policy: style-src
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src
