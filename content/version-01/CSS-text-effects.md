---
date: 2026-12-29T09:00:00+07:00
title: "CSS Text Effects"
group: "CSS"
sorts: 190
terms: "styling"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari CSS Text Effects."
---

## General

**CSS Text Effects** adalah sekumpulan properti pada CSS3 yang memberikan kendali lebih mendalam atas cara teks ditampilkan di dalam sebuah wadah (*container*). Jika sebelumnya tata letak teks sering mengalami masalah seperti kata yang terlalu panjang hingga keluar dari kotak (*overflow*) atau keterbatasan arah penulisan, fitur efek teks CSS modern hadir untuk mengatasi kendala tersebut secara rapi.

Melalui properti-properti ini, pengembang dapat menentukan bagaimana teks yang meluap harus ditandai (misalnya dipotong atau diberi tanda elipsis `...`), memaksa kata yang sangat panjang agar turun ke baris baru, mengatur aturan pemecahan baris antar karakter, hingga mengubah orientasi teks menjadi vertikal.

## Attribute

Berikut adalah empat properti utama dalam *CSS Text Effects* beserta nilai pentingnya:

* **`text-overflow`:** Menentukan cara menampilkan sinyal bahwa terdapat teks yang terpotong (*overflow*) dan tidak terlihat oleh pengguna. Agar properti ini bekerja, elemen harus memiliki `white-space: nowrap;` dan `overflow: hidden;`.
  * `clip` — Memotong teks secara langsung tanpa tanda tambahan.
  * `ellipsis` — Menampilkan tanda titik tiga (`...`) untuk menandakan ada teks yang tersembunyi.
* **`word-wrap` (atau `overflow-wrap`):** Mengizinkan kata yang sangat panjang untuk dipecah dan dilanjutkan ke baris berikutnya agar tidak menembus batas wadah.
  * `normal` — Hanya memecah kata pada titik pemisah normal (seperti spasi).
  * `break-word` — Memecah kata panjang secara paksa ke baris baru bila melebihi lebar wadah.
* **`word-break`:** Menentukan aturan pemecahan baris (*line breaking rules*) pada teks.
  * `keep-all` — Memecah baris hanya pada tanda hubung (*hyphen*) atau spasi.
  * `break-all` — Memungkinkan pemecahan baris di antara karakter mana pun untuk mencegah *overflow*.
* **`writing-mode`:** Menentukan apakah baris teks disusun secara horizontal atau vertikal.
  * `horizontal-tb` — Teks mengalir secara horizontal dari atas ke bawah (standar).
  * `vertical-rl` — Teks mengalir secara vertikal dari kanan ke kiri.

## Example

Berikut adalah lima contoh implementasi *CSS Text Effects* yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Menampilkan Tanda Elipsis (`...`) pada Teks Panjang dengan `text-overflow`**

```css
.judul-pendek {
  width: 180px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  border: 1px solid #ccc;
}
```

### code snipet 2

**Memotong Teks yang Meluap secara Langsung dengan `text-overflow: clip`**

```css
.label-potong {
  width: 150px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: clip;
  background-color: #f4f4f4;
}
```

### code snipet 3

**Memecah Kata Sangat Panjang dengan `word-wrap: break-word`**

```css
.kotak-komentar {
  width: 160px;
  border: 1px solid #333;
  word-wrap: break-word;
}
```

### code snipet 4

**Mengatur Pemecahan Karakter dengan `word-break: break-all`**

```css
.kode-unik {
  width: 140px;
  border: 1px solid #0077cc;
  word-break: break-all;
}
```

### code snipet 5

**Mengubah Arah Teks Menjadi Vertikal dengan `writing-mode`**

```css
.teks-vertikal {
  writing-mode: vertical-rl;
  font-weight: bold;
  color: #2c3e50;
}
```

## Security and Privacy

Properti dalam *CSS Text Effects* bekerja murni di sisi klien (*browser*) untuk pengaturan tata letak visual, sehingga tidak memproses data pribadi maupun menimbulkan kerentanan keamanan jaringan secara langsung. Meski demikian, ada beberapa hal penting terkait keterbacaan dan integritas tampilan:

* **Mencegah Kerusakan Tata Letak (*UI Breakage*):** Penggunaan `word-wrap: break-word` atau `overflow-wrap` membantu mencegah input pengguna yang berisi string panjang tanpa spasi (seperti tautan panjang atau teks acak) merusak tata letak halaman web.
* **Aksesibilitas Teks Terpotong:** Ketika menggunakan `text-overflow: ellipsis`, pastikan pengguna tetap memiliki cara untuk membaca teks lengkapnya (misalnya melalui atribut HTML `title`, *tooltip*, atau memperluas teks saat di-*hover*) agar informasi penting tidak hilang.

## Technical Summary

Secara teknis, mesin perender browser memproses properti *CSS Text Effects* pada tahap penataan tata letak teks (*text layout & line breaking*):

1. **Syarat Wajib `text-overflow`:** Properti `text-overflow` tidak akan memberikan efek apa pun apabila teks dibiarkan turun ke baris baru secara normal atau jika `overflow` bernilai `visible`. Oleh karena itu, kombinasi `white-space: nowrap;` dan `overflow: hidden;` (atau `scroll`/`auto`) wajib disertakan.
2. **Standarisasi `overflow-wrap`:** Properti `word-wrap` awalnya diperkenalkan oleh Microsoft dan kemudian diadopsi ke dalam standar W3C dengan nama resmi **`overflow-wrap`**, namun browser tetap mendukung `word-wrap` sebagai alias demi kompatibilitas mundur.
3. **Arah Aliran Dokumen:** Properti `writing-mode` tidak hanya memutar teks, tetapi juga mengubah sumbu arah blok (*block flow direction*) dan arah *inline* pada elemen tersebut.

## Spesifications

* **Kategori Teknologi:** Properti Tipografi & Tata Letak Teks CSS3.
* **Standar W3C:**
  * `text-overflow`: Bagian dari **CSS Overflow Module Level 3**.
  * `word-wrap` / `overflow-wrap` & `word-break`: Bagian dari **CSS Text Module Level 3**.
  * `writing-mode`: Bagian dari **CSS Writing Modes Level 3**.
* **Nilai Bawaan (*Default*):** `text-overflow: clip`, `word-wrap: normal`, `word-break: normal`, dan `writing-mode: horizontal-tb`.

## Compability

Tabel berikut merangkum dukungan browser modern terhadap properti utama dalam *CSS Text Effects*:

| Browser | `text-overflow` | `word-wrap` | `word-break` | `writing-mode` |
| :--- | :--- | :--- | :--- | :--- |
| **Google Chrome** | Penuh (v4.0+) | Penuh (v23.0+) | Penuh (v4.0+) | Penuh (v48.0+) |
| **Mozilla Firefox** | Penuh (v7.0+) | Penuh (v3.5+) | Penuh (v15.0+) | Penuh (v41.0+) |
| **Microsoft Edge** | Penuh (v12.0+) | Penuh (v12.0+) | Penuh (v12.0+) | Penuh (v12.0+) |
| **Apple Safari** | Penuh (v3.1+) | Penuh (v6.1+) | Penuh (v3.1+) | Penuh (v10.1+) |
| **Opera** | Penuh (v11.0+) | Penuh (v12.1+) | Penuh (v15.0+) | Penuh (v35.0+) |

## Reference

- W3Schools. (2026). *CSS Text Effects*. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css3_text_effects.asp
