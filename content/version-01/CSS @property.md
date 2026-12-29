---
date: 2026-12-28T19:20:00+07:00
title: "CSS @property"
group: "CSS"
sorts: 83
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap aturan CSS @property dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup tabel deskriptor, 5 contoh kode, keamanan dan privasi, ringkasan teknis, spesifikasi, kompatibilitas, serta daftar referensi APA."
---

## General

Aturan **`@property`** adalah bagian dari spesifikasi *CSS Houdini* yang digunakan untuk mendaftarkan *custom property* (variabel CSS) secara eksplisit dengan tipe data (*syntax*), nilai awal (*initial-value*), serta aturan pewarisan (*inherits*).

Berbeda dengan variabel CSS biasa yang diperlakukan browser sebagai teks mentah, `@property` memungkinkan browser memahami jenis data variabel tersebut (misalnya `<color>`, `<length>`, atau `<angle>`). Hal ini membuat variabel CSS **dapat dianimasikan secara mulus** menggunakan `transition` atau `@keyframes` serta memiliki *fallback* otomatis jika nilai yang diberikan tidak valid.

## Attribute

Berikut deskriptor wajib yang digunakan di dalam aturan **`@property`** berdasarkan referensi W3Schools:

| Descriptor | Description | Parameter / Value | Description |
| --- | --- | --- | --- |
| `syntax` | Menentukan tipe data yang diizinkan untuk *custom property* tersebut. | `'<color>'`, `'<length>'`, `'<angle>'`, `'<percentage>'`, `'<integer>'`, `'<number>'`, `'*'`, dll. | (syntax) Wajib. String tipe data CSS yang valid; tanda `'*'` mengizinkan tipe apa pun. |
| `inherits` | Menentukan apakah nilai *custom property* akan diwariskan ke elemen anak atau tidak. | `true` / `false` | (inherits) Wajib. Nilai boolean (`true` = diwariskan, `false` = tidak diwariskan). |
| `initial-value` | Menetapkan nilai awal (*default*) bagi *custom property* yang juga berfungsi sebagai *fallback* bila nilai tidak valid. | Nilai sesuai `syntax` | (initial-value) Wajib (kecuali jika `syntax` bernilai `'*'`). Contoh: `#c0ffee`, `0deg`, `100px`. |

## Example

Berikut lima contoh sederhana penggunaan **`@property`** pada CSS:

### code snipet 1

Mendefinisikan `@property` bertipe `<color>` dan menggunakannya pada elemen:

```
@property --my-bg-color {
  syntax: "<color>";
  inherits: true;
  initial-value: lightgray;
}

div {
  background-color: var(--my-bg-color);
  padding: 20px;
}
```

### code snipet 2

Menganimasikan warna latar belakang menggunakan `transition` pada `@property`:

```
@property --box-color {
  syntax: "<color>";
  inherits: false;
  initial-value: #ff6347;
}

.box {
  width: 150px;
  height: 150px;
  background-color: var(--box-color);
  transition: --box-color 0.5s ease;
}

.box:hover {
  --box-color: #1e90ff;
}
```

### code snipet 3

Menganimasikan sudut (`<angle>`) pada gradien *conic-gradient*:

```
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.spinner {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: conic-gradient(from var(--angle), #1e90ff, #00ff7f, #1e90ff);
  animation: rotate 3s linear infinite;
}

@keyframes rotate {
  to {
    --angle: 360deg;
  }
}
```

### code snipet 4

Menangani nilai tidak valid secara otomatis (otomatis kembali ke `initial-value`):

```
@property --card-padding {
  syntax: "<length>";
  inherits: false;
  initial-value: 16px;
}

.card {
  /* Nilai tidak valid karena bukan <length>, sehingga memakai 16px */
  --card-padding: "bukan-ukuran";
  padding: var(--card-padding);
  background: #f4f4f4;
}
```

### code snipet 5

Mengontrol pewarisan nilai dengan `inherits: false` agar elemen anak tidak ikut mewarisi perubahan:

```
@property --border-size {
  syntax: "<length>";
  inherits: false;
  initial-value: 2px;
}

.parent {
  --border-size: 6px;
  border: var(--border-size) solid navy;
  padding: 10px;
}

.child {
  /* Tetap menggunakan 2px karena inherits: false */
  border: var(--border-size) solid crimson;
  padding: 10px;
}
```

## Security and Privacy

* **Pencegahan Nilai Tidak Valid:** Dengan mendeklarasikan `syntax`, browser langsung menolak nilai yang tidak sesuai tipe sehingga mengurangi risiko kerusakan tata letak akibat nilai CSS dinamis yang keliru.
* **Tidak Ada Risiko Privasi Khusus:** `@property` hanya mengatur metadata tipe dan perilaku pewarisan di lapisan tampilan CSS.

## Technical Summary

* **Animasi Properti Kustom:** Tanpa `@property`, browser tidak bisa melakukan interpolasi pada `var(--nama)` di dalam `transition` atau `@keyframes`. Dengan `@property`, interpolasi warna, angka, dan sudut berjalan mulus.
* **Pendaftaran via JavaScript:** Alternatif selain aturan CSS `@property` adalah menggunakan `CSS.registerProperty({ name, syntax, inherits, initialValue })`.

## Spesifications

* **Spesifikasi W3C:** CSS Properties and Values API Level 1 (bagian dari CSS Houdini).
* **Tiga Deskriptor:** `syntax`, `inherits`, dan `initial-value`.

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | --- | --- | --- | --- | --- |
| **`@property` Rule** | 85+ | 85+ | 128+ | 15.4+ | 71+ |

## Reference

* MDN Web Docs. (n.d.). *@property*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/@property
* W3Schools. (n.d.). *CSS @property*. https://www.w3schools.com/css/css3_property.asp
