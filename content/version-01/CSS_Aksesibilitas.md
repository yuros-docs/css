---
tanggal: 26 Desember 2026
judul: CSS Aksesibilitas
kelompok: ""
jenis: 5
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan CSS Aksesibilitas beserta contoh kode
---

#### General ####

Aksesibilitas CSS adalah cara mengatur tampilan website agar nyaman dan mudah digunakan oleh semua orang, termasuk penyandang disabilitas seperti pengguna dengan gangguan penglihatan, buta warna, sensitivitas terhadap gerakan, atau pengguna yang hanya mengandalkan *keyboard* dan *screen reader*. Website yang aksesibel ditandai dengan warna yang kontras, teks yang terbaca jelas, fokus yang terlihat, struktur HTML yang semantik, serta animasi yang menghormati preferensi pengguna.

#### Attribute ####

* **Kontras Warna**: Menggunakan kombinasi `background-color` dan `color` yang jelas berbeda (misalnya latar `#ffffff` dengan teks `#000000` memiliki rasio kontras 21:1).
* **Tipografi Nyaman**: Memakai `font-family` sederhana (seperti `Arial, sans-serif`), `font-size: 1rem;` yang mengikuti pengaturan browser, dan `line-height: 1.6;` agar jarak baris lega.
* **Indikator Fokus (`:focus`)**: Mempertahankan garis luar (`outline`) yang kontras pada `a:focus`, `button:focus`, dan `input:focus`. Jangan menghapusnya dengan `outline: none;`.
* **HTML Semantik**: Menggabungkan CSS dengan tag yang sesuai fungsinya seperti `<nav>` dan `<aside>` agar mudah dipahami pembaca layar.
* **Preferensi Gerakan**: Menggunakan `@media (prefers-reduced-motion: reduce)` untuk mematikan animasi dan transisi bagi pengguna yang mengaktifkan pengurangan gerakan di perangkatnya.

#### Example ####

##### code snipet 1 #####
```
Contoh kontras warna tinggi:

.info {
  background-color: #003366;
  color: #ffffff;
}

Teks putih di atas latar biru tua sangat jelas dan mudah dibaca.
```

##### code snipet 2 #####
```
Contoh pengaturan teks yang nyaman dibaca:

p {
  font-family: Arial, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
}

Menggunakan huruf tanpa kait yang sederhana, ukuran fleksibel (`rem`), dan jarak baris yang lega.
```

##### code snipet 3 #####
```
Contoh indikator fokus yang terlihat pada kolom input:

<style>
  input:focus {
    outline: 3px solid #0056b3;
  }
</style>

<label for="nama">Nama:</label>
<input type="text" id="nama">

Garis biru tua memberikan penanda jelas saat kolom sedang aktif.
```

##### code snipet 4 #####
```
Contoh menu dengan HTML semantik:

<style>
  nav { background-color: #333333; padding: 10px; }
  nav a { color: white; margin-right: 15px; }
</style>

<nav>
  <a href="#">Beranda</a>
  <a href="#">Profil</a>
</nav>

Tag `<nav>` membantu *screen reader* mengenali area navigasi.
```

##### code snipet 5 #####
```
Contoh mengurangi gerakan sesuai preferensi pengguna:

.kotak:hover { transform: scale(1.2); }
.kotak { transition: transform 0.5s; }

@media (prefers-reduced-motion: reduce) {
  .kotak { transition: none; }
  .kotak:hover { transform: none; }
}

Efek pembesaran dan transisi otomatis dimatikan jika pengguna meminta pengurangan gerakan.
```

#### Security and Privacy ####

* Media query `prefers-reduced-motion` membaca preferensi sistem operasi secara lokal di sisi *client* untuk keperluan kenyamanan visual. Pengembang perlu bijak karena pembacaan banyak preferensi sistem secara bersamaan berpotensi dimanfaatkan dalam teknik *browser fingerprinting*.

#### Technical Summary ####

* Penggunaan satuan relatif (`rem`) memungkinkan ukuran huruf otomatis membesar atau mengecil sesuai pengaturan *default* browser pengguna (umumnya `1rem = 16px`).
* *Pseudo-class* `:focus` dan properti `outline` sangat krusial bagi navigasi berbasis *keyboard* (tombol `Tab`) agar pengguna selalu mengetahui elemen mana yang sedang aktif.
* Penempatan properti `animation: none !important;` dan `transition: none !important;` di dalam `@media (prefers-reduced-motion: reduce)` memastikan semua efek gerak berhenti saat diminta oleh sistem operasi.

#### Spesifications ####

* **Web Content Accessibility Guidelines (WCAG) 2.1 / 2.2 (W3C)**: Standar internasional untuk rasio kontras warna, tipografi, dan navigasi fokus.
* **Media Queries Level 5 (W3C)**: Mendefinisikan *media feature* `prefers-reduced-motion`.
* **HTML Living Standard (WHATWG)**: Mendefinisikan elemen semantik seperti `<nav>`, `<aside>`, dan `<label>`.

#### Compability ####

| Fitur Aksesibilitas | Browser Modern | Screen Reader / Keyboard |
| ----- | ----- | ----- |
| Kontras warna, `rem`, & `line-height` | Didukung penuh | Meningkatkan keterbacaan visual |
| `:focus` & `outline` | Didukung penuh | Wajib untuk navigasi tombol `Tab` |
| `@media (prefers-reduced-motion)` | Didukung penuh | Menyesuaikan otomatis dengan OS pengguna |

#### Reference ####
W3Schools. (t.t.). CSS accessibility. Diakses 26 Desember 2026, dari https://www.w3schools.com/css/css_accessibility.asp
