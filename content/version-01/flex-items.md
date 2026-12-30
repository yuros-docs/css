---
date: 2026-12-24T09:00:00+07:00
title: "flex items"
group: "styling"
sorts: 37
terms: "programing"
owner: Aston Kelana Untara
description: "dokumentasi flex items"
---

## General

Flex Items adalah elemen anak langsung Flex Container. Setiap item dapat memiliki urutan tampilan, faktor pertumbuhan, faktor penyusutan, ukuran awal, dan alignment sendiri.

FUNGSI
- order: mengubah urutan visual item.
- flex-grow: menentukan proporsi pertumbuhan saat container memiliki ruang kosong.
- flex-shrink: menentukan proporsi penyusutan saat ruang tidak cukup.
- flex-basis: menentukan ukuran awal item pada sumbu utama.
- flex: shorthand flex-grow, flex-shrink, dan flex-basis.
- align-self: mengatur alignment satu item dan mengesampingkan align-items container.

## Attribute

```
order
    Nilai angka; default 0. Angka lebih kecil tampil lebih dahulu.

flex-grow
    Faktor pertumbuhan; default 0. Nilai lebih besar memperoleh proporsi ruang kosong lebih besar.

flex-shrink
    Faktor penyusutan; default 1. Nilai 0 mencegah item menyusut berdasarkan faktor ini.

flex-basis
    Ukuran awal pada sumbu utama. Dapat memakai satuan panjang, persentase, atau nilai intrinsik CSS.

flex
    Shorthand dengan urutan umum: flex-grow flex-shrink flex-basis. Contoh: flex: 1 0 150px;

align-self
    Nilai umum: auto, flex-start, flex-end, center, baseline, stretch.
```

## Example

1. mengubah urutan dengan order
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; }
.container div { padding: 18px; margin: 5px; background: lightsteelblue; }
.a { order: 3; } .b { order: 1; } .c { order: 2; }
</style></head><body>
<div class="container"><div class="a">A</div><div class="b">B</div><div class="c">C</div></div>
</body></html>
```

2. pertumbuhan flex-grow
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; width: 100%; }
.container div { padding: 16px; margin: 4px; background: lightsteelblue; }
.satu { flex-grow: 1; } .dua { flex-grow: 1; } .tiga { flex-grow: 4; }
</style></head><body>
<div class="container"><div class="satu">1</div><div class="dua">2</div><div class="tiga">3</div></div>
</body></html>
```

3. penyusutan flex-shrink
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; width: 300px; }
.container div { width: 140px; padding: 10px; margin: 3px; background: lightsteelblue; }
.kecilkan { flex-shrink: 2; }
</style></head><body>
<div class="container"><div>Item 1</div><div>Item 2</div><div class="kecilkan">Item 3</div></div>
</body></html>
```

4. ukuran awal flex-basis
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; }
.container div { padding: 12px; margin: 5px; background: lightsteelblue; }
.lebar { flex-basis: 250px; }
</style></head><body>
<div class="container"><div>Biasa</div><div class="lebar">Basis 250px</div><div>Biasa</div></div>
</body></html>
```

5. alignment item dan baris
```
<!DOCTYPE html>
<html><head><style>
.container { display: flex; align-items: stretch; height: 180px; }
.container div { margin: 5px; padding: 12px; background: lightsteelblue; }
.fleksibel { flex: 1 0 150px; align-self: center; }
</style></head><body>
<div class="container"><div>Normal 1</div><div class="fleksibel">Fleksibel</div><div>Normal 2</div></div>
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
| Aspek | Detail |
| --- | --- |
| Dukungan browser modern | Didukung oleh Google Chrome, Microsoft Edge, Mozilla Firefox, Safari, Opera, iOS Safari, dan browser Android modern |
| Dukungan global (Can I Use) | Sekitar 97.54% untuk CSS Flexible Box Layout Module (diakses 29 Desember 2026); angka dapat berubah mengikuti versi browser dan statistik penggunaan |
| Sintaks & prefix modern | Chrome, Edge, Firefox, dan Safari versi modern mendukung Flexbox tanpa prefix vendor |
| Browser lama (umum) | Dapat memakai implementasi awal yang memerlukan prefix vendor dan memiliki perilaku berbeda |
| Internet Explorer (IE 10 & IE 11) | IE 10 memakai sintaks lama dengan prefix `-ms-` (tidak sepenuhnya sama dengan sintaks modern); IE 11 mendukung Flexbox namun bug implementasi lama perlu diuji jika masih menjadi target |
| Rekomendasi pengujian | Untuk browser lama, periksa tabel kompatibilitas tiap properti dan uji layout pada browser target |

| Properti / Fitur | Status Kompatibilitas | Catatan |
| --- | --- | --- |
| `display: flex`, `display: inline-flex` | Didukung browser modern | Dasar Flexbox modern |
| `flex-direction`, `flex-wrap`, `flex-flow`, `justify-content`, `align-items`, `align-content` | Didukung browser modern | Properti container Flexbox |
| `order`, `flex-grow`, `flex-shrink`, `flex-basis`, `flex`, `align-self` | Didukung browser modern | Properti item Flexbox |
| `@media`, `max-width` | Didukung browser modern | Fitur CSS Media Queries |
| Perilaku detail di browser lawas | Berpotensi berbeda | Perhatikan perhitungan ukuran minimum item, overflow, dan kombinasi `flex-basis` dengan ukuran konten |
| Prefix vendor | Umumnya tidak diperlukan | Hindari prefix lama tanpa kebutuhan kompatibilitas yang jelas |

## Reference

Can I Use. (n.d.). *CSS Flexible Box Layout Module*. https://caniuse.com/flexbox

MDN Web Docs. (n.d.). *Content-Security-Policy: style-src*. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src

MDN Web Docs. (2026). *CSS flexible box layout*. https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout

OWASP Foundation. (n.d.). *Testing for CSS injection (WSTG-CLNT-05)*. OWASP Web Security Testing Guide. https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Client_Side_Testing/05-Testing_for_CSS_Injection

W3Schools. (n.d.). *CSS flex container*. https://www.w3schools.com/css/css3_flexbox_container.asp

W3Schools. (n.d.). *CSS flex items*. https://www.w3schools.com/css/css3_flexbox_items.asp

W3Schools. (n.d.). *CSS flexbox / flexbox intro*. https://www.w3schools.com/css/css3_flexbox.asp

W3Schools. (n.d.). *CSS responsive flexbox*. https://www.w3schools.com/css/css3_flexbox_responsive.asp

World Wide Web Consortium. (n.d.). *CSS Flexible Box Layout Module Level 1*. https://www.w3.org/TR/css-flexbox
