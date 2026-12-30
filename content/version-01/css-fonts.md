---
date: 2026-12-24T09:00:00+07:00
title: "CSS Fonts"
group: "CSS"
sorts: 17
terms: "styling"
owner: Mohandes Faiz Ezzati
description: "Dokumentasi penggunaan properti CSS Fonts meliputi jenis huruf, gaya, ukuran, font eksternal, dan penulisan singkat."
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

###  code snipet 1
```css
.teks-sans {
  font-family: Arial, Helvetica, sans-serif;
}
```

###  code snipet 2
```css
.teks-miring-tebal {
  font-style: italic;
  font-weight: bold;
}
```

###  code snipet 3
```css
.judul-besar {
  font-size: 32px;
}
```

###  code snipet 4
```css
.paragraf-standar {
  font-size: 1.125rem;
}
```

###  code snipet 5
```css
.font-ringkas {
  font: italic bold 18px Georgia, serif;
}
```

## Security and Privacy
• Pelacakan Pihak Ketiga (Google Fonts): Memuat font eksternal dari server pihak ketiga secara otomatis mengirimkan alamat IP dan informasi User-Agent pengunjung ke penyedia layanan font. Untuk menjaga privasi pengguna (seperti kepatuhan GDPR), disarankan mengunduh berkas font dan menghostingnya secara mandiri (self-hosted) menggunakan aturan @font-face.<br>
• Keamanan Integritas Sumber Daya: Selalu gunakan protokol https:// saat memanggil lembar gaya font eksternal untuk mencegah penyisipan kode berbahaya (Man-in-the-Middle attack).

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
- Refsnes Data. (2026). CSS Fonts. W3Schools. w3schools.com
