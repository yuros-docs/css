---
date: 2026-12-29T09:00:00+07:00
title: "CSS Shadow Effects"
group: "CSS"
sorts: 187
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari CSS Shadow Effects."
---

## General

**CSS Shadow Effects** adalah fitur pada CSS3 yang memungkinkan pengembang menambahkan efek bayangan pada teks maupun elemen kotak (*box*) secara langsung tanpa perlu menggunakan gambar. Kehadiran bayangan ini membantu menciptakan kedalaman visual (*visual depth*), mempertegas hierarki konten, serta membuat tampilan antarmuka web terlihat lebih modern dan hidup.

Dalam CSS, terdapat dua properti utama untuk membuat efek bayangan:

* **`text-shadow`:** Digunakan khusus untuk menambahkan bayangan pada teks.
* **`box-shadow`:** Digunakan untuk menambahkan bayangan pada elemen wadah atau kotak (seperti `div`, tombol, atau kartu).

## Attribute

Berikut adalah parameter dan atribut utama yang membentuk nilai pada properti `text-shadow` dan `box-shadow`:

* **Horizontal Shadow (*h-shadow*):** Menentukan posisi bayangan secara horizontal (wajib). Nilai positif menggeser bayangan ke kanan, sedangkan nilai negatif ke kiri.
* **Vertical Shadow (*v-shadow*):** Menentukan posisi bayangan secara vertikal (wajib). Nilai positif menggeser bayangan ke bawah, sedangkan nilai negatif ke atas.
* **Blur Radius (*blur*):** Menentukan tingkat keburaman bayangan (opsional). Semakin besar angkanya, semakin halus dan menyebar efek bayangannya.
* **Spread Radius (*spread*):** Khusus pada `box-shadow` (opsional), menentukan seberapa jauh bayangan melebar atau menyusut.
* **Color:** Menentukan warna bayangan (opsional). Mendukung nama warna, kode HEX, RGB, maupun RGBA (untuk transparansi).
* **Multiple Shadows:** Baik `text-shadow` maupun `box-shadow` dapat menerima lebih dari satu bayangan sekaligus dengan memisahkan setiap deklarasi menggunakan tanda koma (`,`).

## Example

Berikut adalah lima contoh implementasi efek bayangan di CSS yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Efek `text-shadow` Sederhana (Posisi dan Warna)**

```css
h1 {
  /* 2px ke kanan, 2px ke bawah, warna abu-abu */
  text-shadow: 2px 2px gray;
}
```

### code snipet 2

**Menambahkan Efek Kabur (*Blur*) pada `text-shadow`**

```css
h2 {
  /* 3px horizontal, 3px vertikal, 6px blur, warna biru tua */
  text-shadow: 3px 3px 6px navy;
}
```

### code snipet 3

**Membuat Efek Cahaya Neon dengan Bayangan Ganda (*Multiple Shadows*)**

```css
.teks-neon {
  color: white;
  text-shadow: 0 0 5px #00e5ff, 0 0 15px #0077ff;
}
```

### code snipet 4

**Membuat Garis Tepi (*Outline*) di Sekeliling Teks dengan `text-shadow`**

```css
.teks-border {
  color: #ffeb3b;
  text-shadow: -1px 0 black, 0 1px black, 1px 0 black, 0 -1px black;
}
```

### code snipet 5

**Menambahkan Bayangan Elemen Kotak (*Card*) dengan `box-shadow`**

```css
.kartu {
  width: 250px;
  padding: 16px;
  background-color: white;
  /* 0px horizontal, 4px vertikal, 10px blur, warna hitam transparan */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
}
```

## Security and Privacy

Properti `text-shadow` dan `box-shadow` murni merupakan aturan presentasi visual CSS yang dieksekusi di sisi klien (*browser*), sehingga tidak memproses data pengguna dan tidak menimbulkan risiko keamanan jaringan maupun privasi secara langsung. Namun, perlu diperhatikan beberapa aspek aksesibilitas dan keandalan antarmuka:

* **Keterbacaan & Kontras:** Penggunaan *blur* yang berlebihan atau warna bayangan yang terlalu mencolok dapat menurunkan kontras teks sehingga sulit dibaca oleh pengguna dengan gangguan penglihatan.
* **Kinerja Render (*Performance*):** Menumpuk terlalu banyak lapisan bayangan (*multiple shadows*) dengan radius *blur* besar pada banyak elemen sekaligus dapat memperlambat proses *rendering* di perangkat berspesifikasi rendah.

## Technical Summary

Secara teknis, mesin perender browser (*rendering engine*) memproses `text-shadow` dan `box-shadow` pada tahap pengecatan (*painting*):

1. **Tidak Memengaruhi Tata Letak (*Layout*):** Efek bayangan tidak mengubah ukuran kotak (*box model*) dan tidak menggeser elemen lain di sekitarnya.
2. **Urutan Penumpukan:** Pada deklarasi bayangan ganda yang dipisahkan koma, bayangan yang ditulis paling awal akan dirender di lapisan paling atas, sedangkan bayangan berikutnya berada di belakangnya.
3. **Akselerasi Transparansi:** Penggunaan fungsi warna `rgba()` sangat disarankan untuk bayangan agar warna bayangan dapat menyatu secara alami dengan warna latar belakang di bawahnya.

## Spesifications

* **Kategori Teknologi:** Properti Presentasi Visual & Efek CSS3.
* **Standar W3C:**
  * `text-shadow`: Bagian dari **CSS Text Decoration Module Level 3**.
  * `box-shadow`: Bagian dari **CSS Backgrounds and Borders Module Level 3**.
* **Nilai Bawaan (*Default*):** `none`.
* **Pewarisan (*Inherited*):** `text-shadow` bersifat diwariskan (*yes*) ke elemen anak, sedangkan `box-shadow` tidak diwariskan (*no*).

## Compability

Tabel berikut merangkum dukungan browser modern terhadap properti `text-shadow` dan `box-shadow`:

| Browser | Dukungan `text-shadow` | Dukungan `box-shadow` | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | Penuh (sejak v4.0) | Penuh (sejak v10.0) | Mendukung penuh tanpa perlu *vendor prefix*. |
| **Mozilla Firefox** | Penuh (sejak v3.5) | Penuh (sejak v4.0) | Mendukung bayangan ganda dan *blur radius* secara konsisten. |
| **Microsoft Edge** | Penuh (sejak v12.0) | Penuh (sejak v12.0) | Kompatibel penuh pada seluruh versi Edge. |
| **Apple Safari** | Penuh (sejak v4.0) | Penuh (sejak v5.1) | Mendukung penuh di macOS maupun iOS. |
| **Opera** | Penuh (sejak v9.6) | Penuh (sejak v10.5) | Mendukung seluruh fitur standar bayangan CSS3. |

## Reference

- W3Schools. (2026). *CSS Shadow Effects*. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css3_shadows.asp
