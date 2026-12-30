---
date: 2026-12-29T09:00:00+07:00
title: "CSS Box Shadow"
group: "CSS"
sorts: 188
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari CSS Box Shadow."
---

## General

**CSS `box-shadow`** adalah properti CSS yang digunakan untuk menambahkan satu atau lebih efek bayangan pada sebuah elemen kotak (*box*), seperti `div`, tombol, gambar, atau wadah kartu (*card*). Dalam bentuk paling dasarnya, Anda cukup menentukan posisi bayangan secara horizontal dan vertikal, sementara parameter lain seperti warna, tingkat keburaman (*blur*), dan penyebaran (*spread*) bersifat opsional.

Dengan memanfaatkan `box-shadow`, pengembang web dapat menciptakan ilusi kedalaman (*elevation*) pada halaman web, membuat elemen tampak melayang seperti kartu kertas (*paper-like cards*), atau memberikan efek cekung ke dalam menggunakan kata kunci `inset`.

## Attribute

Berikut adalah parameter dan atribut utama yang menyusun sintaksis properti `box-shadow`:

* **Horizontal Offset (`h-offset`):** Mengatur pergeseran bayangan secara horizontal (wajib). Nilai positif menggeser ke kanan, nilai negatif ke kiri.
* **Vertical Offset (`v-offset`):** Mengatur pergeseran bayangan secara vertikal (wajib). Nilai positif menggeser ke bawah, nilai negatif ke atas.
* **Blur Radius (`blur`):** Menentukan tingkat kehalusan atau keburaman tepi bayangan (opsional). Nilai default adalah `0` (bayangan tajam).
* **Spread Radius (`spread`):** Menentukan seberapa jauh bayangan melebar atau menyusut dari ukuran asli elemen (opsional). Nilai positif memperbesar bayangan, nilai negatif memperkecilnya.
* **Color (`color`):** Menentukan warna bayangan (opsional). Jika tidak ditentukan, browser biasanya menggunakan warna teks elemen saat ini (`currentColor`).
* **Inset (`inset`):** Kata kunci opsional yang mengubah bayangan luar (*outer shadow*) menjadi bayangan di bagian dalam elemen (*inner shadow*).
* **Multiple Shadows:** Mendukung penambahan beberapa bayangan sekaligus pada satu elemen dengan memisahkan setiap konfigurasi menggunakan tanda koma (`,`).

## Example

Berikut adalah lima contoh implementasi `box-shadow` di CSS yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Bayangan Dasar dengan Warna dan Efek *Blur***

```css
.kotak-dasar {
  width: 200px;
  height: 100px;
  background-color: #f0f8ff;
  /* 6px kanan, 6px bawah, 10px blur, warna abu-abu */
  box-shadow: 6px 6px 10px gray;
}
```

### code snipet 2

**Mengatur Ukuran Penyebaran Bayangan (*Spread Radius*)**

```css
.kotak-spread {
  width: 200px;
  height: 100px;
  background-color: #ffffff;
  /* 0px horizontal, 4px vertikal, 8px blur, 4px spread */
  box-shadow: 0 4px 8px 4px rgba(0, 0, 0, 0.2);
}
```

### code snipet 3

**Membuat Bayangan di Bagian Dalam Elemen (`inset`)**

```css
.kotak-dalam {
  width: 200px;
  height: 100px;
  background-color: #e8f5e9;
  /* Bayangan masuk ke dalam kotak */
  box-shadow: inset 0 0 12px rgba(0, 0, 0, 0.3);
}
```

### code snipet 4

**Menambahkan Bayangan Ganda (*Multiple Shadows*)**

```css
.kotak-ganda {
  width: 200px;
  height: 100px;
  background-color: #fffde7;
  /* Tiga lapisan bayangan dengan warna berbeda */
  box-shadow: 4px 4px 0 #ff9800, 8px 8px 0 #f44336, 12px 12px 0 #3f51b5;
}
```

### code snipet 5

**Membuat Desain Kartu (*Paper-like Card*) dengan `box-shadow`**

```css
.kartu-profil {
  width: 260px;
  padding: 20px;
  border-radius: 8px;
  background-color: white;
  /* Kombinasi dua bayangan halus agar tampak seperti kartu melayang */
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.12), 0 2px 4px rgba(0, 0, 0, 0.08);
}
```

## Security and Privacy

Properti `box-shadow` berjalan sepenuhnya di sisi klien (*browser*) sebagai aturan gaya visual CSS, sehingga tidak memproses data sensitif maupun membuka celah keamanan jaringan secara langsung. Meski demikian, terdapat beberapa praktik terbaik terkait pengalaman pengguna dan keandalan antarmuka:

* **Kinerja Perenderan (*Rendering Performance*):** Menganimasikan `box-shadow` secara langsung pada banyak elemen sekaligus dapat membebani CPU/GPU karena memicu proses *repaint* berulang kali.
* **Kejelasan Visual (*Accessibility*):** Gunakan bayangan secara proporsional dan jangan hanya mengandalkan bayangan tipis untuk membedakan batas elemen interaktif (seperti tombol atau kolom input) agar tetap terlihat jelas pada mode kontras tinggi (*High Contrast Mode*).

## Technical Summary

Secara teknis, `box-shadow` mengikuti bentuk tepi kotak elemen (*border-box*):

1. **Mengikuti `border-radius`:** Jika elemen memiliki sudut melengkung (`border-radius`), bentuk bayangan otomatis akan melengkung mengikuti kontur elemen tersebut.
2. **Tidak Memengaruhi *Box Model*:** Bayangan tidak menambah dimensi lebar atau tinggi elemen dan tidak menggeser elemen lain di sekitarnya (tidak memicu *reflow*).
3. **Urutan Lapisan:** Pada *multiple shadows*, bayangan yang ditulis paling pertama berada di lapisan paling atas, sedangkan bayangan berikutnya berada di belakangnya.

## Spesifications

* **Kategori Teknologi:** Properti Presentasi Visual CSS3 (*Backgrounds and Borders*).
* **Standar W3C:** **CSS Backgrounds and Borders Module Level 3**.
* **Sintaksis Lengkap:** `box-shadow: none | h-offset v-offset blur spread color inset;`
* **Nilai Bawaan (*Default*):** `none`.
* **Pewarisan (*Inherited*):** Tidak (*no*).
* **Dapat Dianimasikan (*Animatable*):** Ya (*yes*).

## Compability

Tabel berikut merangkum dukungan browser modern terhadap properti `box-shadow`:

| Browser | Versi Minimum Dukungan Penuh | Dukungan `inset` & *Multiple Shadows* | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | v10.0+ | Penuh | Mendukung penuh tanpa perlu *vendor prefix* `-webkit-`. |
| **Mozilla Firefox** | v4.0+ | Penuh | Mendukung penuh tanpa perlu *vendor prefix* `-moz-`. |
| **Microsoft Edge** | v12.0+ | Penuh | Kompatibel penuh pada seluruh versi Edge. |
| **Apple Safari** | v5.1+ | Penuh | Mendukung penuh di macOS maupun iOS. |
| **Opera** | v10.5+ | Penuh | Mendukung seluruh parameter standar `box-shadow`. |

## Reference

- W3Schools. (2026). *CSS Box Shadow*. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css3_shadows_box.asp
