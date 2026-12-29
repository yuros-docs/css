---
Date: 2026-12-28
Title: "CSS Fonts"
Group: "CSS"
Sorts: 17
Terms: "Programing"
Owner: Mohandes Faiz Ezzati
Description: "Dokumentasi penggunaan properti CSS Fonts meliputi jenis huruf, gaya, ukuran, font eksternal, dan penulisan singkat."
---

## General
Properti CSS Fonts digunakan untuk mengatur tipografi dan tampilan huruf pada halaman web. Pengaturan ini mencakup pemilihan jenis huruf (font family), font cadangan (fallback), gaya cetak miring, tingkat ketebalan, ukuran teks yang responsif, hingga pemanggilan font eksternal seperti Google Fonts agar konten mudah dibaca.

## Attribute
Beberapa properti utama dalam modul CSS Fonts meliputi:<br>
• font-family: Menentukan daftar nama font atau kategori umum huruf (serif, sans-serif, monospace, cursive, fantasy).<br>
• font-style: Mengatur gaya kemiringan teks (normal, italic, oblique).<br>
• font-weight: Mengatur ketebalan huruf menggunakan kata kunci (normal, bold) atau skala angka (100 hingga 900).<br>
• font-size: Menentukan ukuran huruf menggunakan satuan absolut (px) maupun relatif (em, rem, %, vw).<br>
• font-variant: Mengatur tampilan huruf kapital kecil (small-caps).<br>
• font: Properti singkat (shorthand) untuk menggabungkan beberapa aturan font dalam satu baris deklarasi.<br>

## Example

Conain of example of code

###  Contoh 1
![CSS-Fonts 1](https://github.com/fais-lib/remed-algo/blob/main/css/images/css-fonts1.png)

###  Contoh 2
![CSS-Fonts 2](https://github.com/fais-lib/remed-algo/blob/main/css/images/css-fonts2.png)

###  Contoh 3
![CSS-Fonts 3](https://github.com/fais-lib/remed-algo/blob/main/css/images/css-fonts3.png)

###  Contoh 4
![CSS-Fonts 4](https://github.com/fais-lib/remed-algo/blob/main/css/images/css-fonts4.png)

###  Contoh 5
![CSS-Fonts 5](https://github.com/fais-lib/remed-algo/blob/main/css/images/css-fonts5.png)

## Technical Summary
• Mekanisme Fallback: Browser membaca nilai font-family dari kiri ke kanan. Jika font pertama tidak terpasang di sistem operasi pengguna, browser akan mencoba font berikutnya hingga menemukan yang tersedia, dengan nama keluarga generik (generic family) wajib diletakkan di urutan paling akhir.<br>
• Skala Ukuran Relatif: Penggunaan satuan rem (root em) merujuk langsung pada ukuran font elemen <html> (default 16px), sehingga memudahkan penskalaan antarmuka tanpa terpengaruh pewarisan ukuran dari elemen induknya.

## Spesifications

• CSS Fonts Module Level 3 — W3C Recommendation (Spesifikasi standar untuk pemilihan font dasar, ketebalan, gaya, dan ukuran).<br>
• CSS Fonts Module Level 4 — W3C Working Draft (Penambahan dukungan untuk variable fonts dan kontrol tipografi lanjutan).

## Compability

| Properti CSS | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `font-family` | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| `font-style` | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| `font-weight` | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| `font-size` | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| `font` (Shorthand) | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |

## Reference

• Refsnes Data. (2026). CSS Fonts. W3Schools. w3schools.com<br>