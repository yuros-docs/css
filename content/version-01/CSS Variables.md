---
date: 2026-12-28T19:20:00+07:00
title: "CSS Variables"
group: "CSS"
sorts: 82
terms: "programing"
owner: Fakhrul Rozi Armadani
description: "Rangkuman lengkap CSS Variables dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup fungsi var(), Overriding, Variables dengan JavaScript, dan Variables dalam Media Queries."
---

## General

**CSS Variables** (secara resmi disebut *CSS Custom Properties*) adalah entitas yang didefinisikan oleh pengembang CSS untuk menyimpan nilai tertentu yang dapat digunakan kembali di seluruh dokumen stylesheet. Variabel CSS diawali dengan dua tanda hubung (`--nama-variabel`) dan diakses menggunakan fungsi `var(--nama-variabel)`.

Penggunaan CSS Variables memudahkan pengelolaan tema warna, ukuran tipografi, spasi, serta membuat kode CSS lebih mudah dirawat. Pembahasan pada materi ini mencakup:
1. **`var()`**: Menyisipkan nilai *custom property* ke dalam deklarasi CSS lain (dengan opsi nilai cadangan/*fallback*).
2. **Overriding**: Menimpa nilai variabel global di dalam selektor lokal tertentu.
3. **Variables & JavaScript**: Membaca dan mengubah nilai variabel CSS secara dinamis menggunakan JavaScript.
4. **Variables in Media Queries**: Mengubah nilai variabel CSS secara responsif berdasarkan ukuran layar (*viewport*).

## Attribute

Berikut daftar properti, fungsi, dan metode yang terkait dengan **CSS Variables** berdasarkan referensi W3Schools:

| Attribute / Function | Description | Parameter | Description |
| --- | --- | --- | --- |
| `--*` | Mendefinisikan *custom property* (variabel CSS) dengan nama yang diawali dua tanda hubung (`--`). Bersifat peka huruf besar/kecil (*case-sensitive*). | `value` | (value) Wajib. Nilai CSS valid yang ingin disimpan (warna, panjang, font, dll.). |
| `var()` | Menyisipkan nilai dari sebuah variabel CSS ke dalam properti CSS. | `name` <br> `value` | (name) Wajib. Nama variabel (diawali dengan `--`). <br> (value) Opsional. Nilai cadangan (*fallback*) yang dipakai jika variabel tidak ditemukan atau tidak valid. |
| `:root` | *Pseudo-class* yang mencocokkan elemen akar dokumen (`<html>`). Tempat umum untuk mendeklarasikan variabel CSS berskala global. | - | Tidak memiliki parameter. |
| `getComputedStyle()` | Metode JavaScript untuk membaca nilai variabel CSS yang sedang diterapkan pada suatu elemen. | `element` | (element) Wajib. Elemen DOM target (contoh: `document.querySelector(':root')`). |
| `style.setProperty()` | Metode JavaScript untuk mengubah atau menambahkan nilai variabel CSS secara dinamis. | `propertyName` <br> `value` | (propertyName) Wajib. Nama variabel CSS (contoh: `'--blue'`). <br> (value) Wajib. Nilai baru yang akan diterapkan. |

## Example

Berikut lima contoh sederhana penggunaan **CSS Variables**:

### code snipet 1

Mendeklarasikan variabel global pada `:root` dan menggunakannya dengan `var()` beserta nilai *fallback*:

```
:root {
  --blue: #1e90ff;
  --white: #ffffff;
}

body {
  background-color: var(--blue);
}

.container {
  color: var(--blue);
  background-color: var(--white, #f0f0f0);
  padding: 15px;
}
```

### code snipet 2

**Overriding**: Menimpa nilai variabel global di dalam elemen tertentu (lokal):

```
:root {
  --blue: #1e90ff;
  --white: #ffffff;
}

button {
  background-color: var(--white);
  color: var(--blue);
  border: 1px solid var(--blue);
  padding: 8px 16px;
}

/* Overriding variabel khusus di dalam .container */
.container {
  --blue: #00008b;
}
```

### code snipet 3

**Variables & JavaScript**: Membaca nilai variabel CSS dengan `getComputedStyle()`:

```
const r = document.querySelector(':root');

function myFunction_get() {
  const rs = getComputedStyle(r);
  alert("Nilai --blue adalah: " + rs.getPropertyValue('--blue'));
}
```

### code snipet 4

**Variables & JavaScript**: Mengubah nilai variabel CSS secara dinamis dengan `style.setProperty()`:

```
const r = document.querySelector(':root');

function myFunction_set() {
  r.style.setProperty('--blue', 'lightblue');
}
```

### code snipet 5

**Variables in Media Queries**: Mengubah nilai variabel CSS secara responsif saat lebar layar berubah:

```
:root {
  --fontsize: 25px;
  --bg-color: #1e90ff;
}

.container {
  font-size: var(--fontsize);
  background-color: var(--bg-color);
  color: white;
  padding: 20px;
}

@media screen and (min-width: 450px) {
  :root {
    --fontsize: 50px;
    --bg-color: #2e8b57;
  }
}
```

## Security and Privacy

* **Sanitasi Nilai dari Input Pengguna:** Jika aplikasi mengubah variabel CSS melalui `element.style.setProperty()` menggunakan input pengguna, validasi nilainya terlebih dahulu agar tidak merusak tampilan (*UI spoofing* atau *CSS injection*).
* **Bukan Penyimpanan Data Sensitif:** Jangan pernah menyimpan token, kunci API, atau informasi rahasia di dalam variabel CSS karena seluruh stylesheet dapat dibaca secara terbuka di sisi klien (*DevTools*).

## Technical Summary

* **Bersifat Pewarisan (*Inheritable*):** Variabel CSS mewariskan nilainya dari elemen induk ke elemen anak mengikuti struktur DOM.
* **Peka Huruf Besar/Kecil:** `--color` dan `--Color` dianggap sebagai dua variabel yang berbeda.
* **Evaluasi saat *Runtime*:** Berbeda dari variabel *preprocessor* (SASS/LESS) yang dikompilasi menjadi nilai statis, CSS Variables hidup di browser dan dapat diubah langsung dengan JavaScript maupun *media query*.

## Spesifications

* **Spesifikasi W3C:** CSS Custom Properties for Cascading Variables Module Level 1.
* **Awalan Wajib:** Dua tanda hubung (`--`).
* **Fungsi Pengakses:** `var(--nama-variabel, fallback)`.

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Opera |
| --- | ---| --- | --- | --- | --- |
| **`var()` & `:root`** | 49+ | 15+ | 31+ | 9.1+ | 36+ |
| **Overriding & MQ** | 49+ | 15+ | 31+ | 9.1+ | 36+ |

## Reference

* MDN Web Docs. (n.d.). *Using CSS custom properties (variables)*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties
* W3Schools. (n.d.). *CSS Variables*. https://www.w3schools.com/css/css3_variables.asp
