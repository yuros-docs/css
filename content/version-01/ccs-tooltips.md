---
date: 2026-12-28T12:29:00+07:00
title: "CSS Tooltips (Tooltips & Tooltip Arrows)"
group: "CSS"
sorts: 49
terms: "styling"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap mengenai pembuatan, penempatan, animasi, dan penambahan panah (arrows) pada CSS Tooltips."
---

## General

**CSS Tooltip** adalah elemen teks tambahan yang muncul secara otomatis ketika pengguna mengarahkan kursor (*hover*) ke atas suatu elemen HTML tertentu, seperti tombol, tautan, ikon, atau teks. Tooltip sangat berguna untuk memberikan informasi kontekstual, petunjuk penggunaan, atau penjelasan singkat tanpa memenuhi ruang antarmuka halaman web secara permanen.

Pada CSS, tooltip umumnya dibuat tanpa memerlukan JavaScript dengan mengombinasikan properti `position` (`relative` pada elemen pembungkus dan `absolute` pada teks tooltip), `visibility` (`hidden`/`visible`), serta *pseudo-class* `:hover`. Selain itu, **Tooltip Arrow** (panah tooltip) dapat ditambahkan menggunakan *pseudo-element* `::after` dan trik *border* CSS untuk membentuk segitiga kecil yang menunjuk langsung ke elemen pemicu sehingga hubungan visual antar elemen menjadi lebih jelas.

## Attribute

Berikut adalah properti dan *selector* CSS utama yang digunakan dalam membangun *tooltip* beserta panahnya:

- `position: relative;` — Diterapkan pada elemen pembungkus (*container*) agar posisi absolut teks tooltip mengacu pada batas elemen tersebut.
- `position: absolute;` — Diterapkan pada elemen teks tooltip dan *pseudo-element* panah (`::after`) agar posisinya dapat diatur bebas (atas, bawah, kiri, kanan) di sekitar elemen pemicu tanpa mengganggu tata letak elemen lain.
- `visibility: hidden;` / `visibility: visible;` — Menyembunyikan tooltip secara bawaan dan menampilkannya saat kondisi `:hover` terpicu.
- `opacity` & `transition` — Digunakan bersamaan untuk menciptakan efek transisi memudar (*fade-in*) yang halus saat tooltip muncul atau menghilang.
- `z-index` — Mengatur urutan tumpukan elemen agar teks tooltip selalu tampil di lapisan teratas, di atas konten lain.
- `::after` — *Pseudo-element* yang digunakan untuk menggambar **Tooltip Arrow** (panah segitiga).
- `border-width`, `border-style`, `border-color` — Kombinasi properti *border* pada elemen berukuran `0x0` (dengan `content: ""`) untuk membentuk segitiga panah dengan menjadikan tiga sisi berwarna `transparent` dan satu sisi berwarna sesuai latar belakang tooltip.

## Example

Berikut adalah lima contoh implementasi CSS Tooltips dan Tooltip Arrows yang digabung dalam satu kesatuan struktur HTML dan CSS agar dapat langsung dijalankan maupun dipisah per varian:

### code snipet 1

**Kesatuan Lengkap CSS Tooltips & Tooltip Arrows (Semua Posisi, Fade-In, dan Panah)**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CSS Tooltips & Tooltip Arrows</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 100px;
      display: flex;
      gap: 48px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .tooltip {
      position: relative;
      display: inline-block;
      border-bottom: 1px dotted #111;
      cursor: pointer;
    }

    .tooltip .tooltiptext {
      visibility: hidden;
      width: 150px;
      background-color: #111;
      color: #fff;
      text-align: center;
      border-radius: 6px;
      padding: 6px 8px;
      position: absolute;
      z-index: 10;
      opacity: 0;
      transition: opacity 0.35s ease;
      font-size: 13px;
    }

    .tooltip .tooltiptext::after {
      content: "";
      position: absolute;
      border-width: 6px;
      border-style: solid;
    }

    /* Posisi default: Atas (panah di bawah kotak) */
    .tooltip-top .tooltiptext {
      bottom: 145%;
      left: 50%;
      margin-left: -75px;
    }

    .tooltip-top .tooltiptext::after {
      top: 100%;
      left: 50%;
      margin-left: -6px;
      border-color: #111 transparent transparent transparent;
    }

    /* Posisi Bawah (panah di atas kotak) */
    .tooltip-bottom .tooltiptext {
      top: 145%;
      left: 50%;
      margin-left: -75px;
    }

    .tooltip-bottom .tooltiptext::after {
      bottom: 100%;
      left: 50%;
      margin-left: -6px;
      border-color: transparent transparent #111 transparent;
    }

    /* Posisi Kanan (panah di kiri kotak) */
    .tooltip-right .tooltiptext {
      top: 50%;
      left: 115%;
      transform: translateY(-50%);
    }

    .tooltip-right .tooltiptext::after {
      top: 50%;
      right: 100%;
      margin-top: -6px;
      border-color: transparent #111 transparent transparent;
    }

    /* Posisi Kiri (panah di kanan kotak) */
    .tooltip-left .tooltiptext {
      top: 50%;
      right: 115%;
      transform: translateY(-50%);
    }

    .tooltip-left .tooltiptext::after {
      top: 50%;
      left: 100%;
      margin-top: -6px;
      border-color: transparent transparent transparent #111;
    }

    .tooltip:hover .tooltiptext {
      visibility: visible;
      opacity: 1;
    }
  </style>
</head>
<body>
  <div class="tooltip tooltip-top">Atas
    <span class="tooltiptext">Tooltip di atas</span>
  </div>
  <div class="tooltip tooltip-bottom">Bawah
    <span class="tooltiptext">Tooltip di bawah</span>
  </div>
  <div class="tooltip tooltip-right">Kanan
    <span class="tooltiptext">Tooltip di kanan</span>
  </div>
  <div class="tooltip tooltip-left">Kiri
    <span class="tooltiptext">Tooltip di kiri</span>
  </div>
</body>
</html>
```

### code snipet 2

**Variasi Posisi Saja (Atas, Bawah, Kiri, Kanan)**

```css
.tooltip-top .tooltiptext { bottom: 125%; left: 50%; margin-left: -75px; }
.tooltip-bottom .tooltiptext { top: 125%; left: 50%; margin-left: -75px; }
.tooltip-right .tooltiptext { top: 50%; left: 110%; transform: translateY(-50%); }
.tooltip-left .tooltiptext { top: 50%; right: 110%; transform: translateY(-50%); }
```

### code snipet 3

**Variasi Animasi Fade-In Saja**

```css
.tooltip .tooltiptext {
  opacity: 0;
  transition: opacity 0.35s ease;
}
.tooltip:hover .tooltiptext {
  opacity: 1;
}
```

### code snipet 4

**Variasi Panah Menunjuk ke Bawah (Bottom Arrow)**

```css
.tooltip .tooltiptext::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  margin-left: -6px;
  border-width: 6px;
  border-style: solid;
  border-color: #111 transparent transparent transparent;
}
```

### code snipet 5

**Variasi Panah Menunjuk ke Kiri, Kanan, dan Atas**

```css
.tooltip-bottom .tooltiptext::after {
  bottom: 100%;
  left: 50%;
  margin-left: -6px;
  border-color: transparent transparent #111 transparent;
}

.tooltip-right .tooltiptext::after {
  top: 50%;
  right: 100%;
  margin-top: -6px;
  border-color: transparent #111 transparent transparent;
}

.tooltip-left .tooltiptext::after {
  top: 50%;
  left: 100%;
  margin-top: -6px;
  border-color: transparent transparent transparent #111;
}
```

## Security and Privacy

Secara bawaan, implementasi *tooltip* berbasis CSS murni tidak melibatkan eksekusi skrip di sisi klien maupun pengiriman data pengguna ke server, sehingga memiliki risiko keamanan dan privasi yang sangat rendah. Namun, beberapa hal berikut tetap perlu diperhatikan:

- **Hindari Konten Sensitif di Dalam Tooltip:** Teks yang disimpan di dalam elemen `.tooltiptext` tetap berada di dalam DOM (*Document Object Model*) meskipun disembunyikan menggunakan `visibility: hidden;` atau `opacity: 0;`. Jangan pernah menaruh informasi rahasia seperti token, kata sandi, atau data pribadi sensitif di dalam tooltip.
- **Pencegahan UI Redressing (Clickjacking/Overlay Abuse):** Penggunaan `position: absolute;` dan `z-index` yang terlalu tinggi secara tidak terkendali dapat menutupi elemen interaktif penting lain di halaman. Pastikan posisi dan ukuran tooltip tidak menghalangi tombol utama atau tautan keamanan.
- **Sanitasi Input Dinamis:** Jika teks tooltip diisi secara dinamis dari *database* atau input pengguna (melalui *backend* maupun JavaScript), pastikan teks tersebut telah melalui proses *escaping*/sanitasi HTML untuk mencegah celah *Cross-Site Scripting* (XSS).

## Technical Summary

Secara teknis, mekanisme kerja CSS Tooltips dan Tooltip Arrows memanfaatkan alur *rendering* dan *stacking context* pada CSS:

- **Mekanisme Penempatan (*Positioning Context*):** Elemen induk (`.tooltip`) diberikan `position: relative;` untuk menciptakan batas koordinat baru. Elemen anak (`.tooltiptext`) diberikan `position: absolute;` agar keluar dari alur dokumen normal (*normal document flow*), sehingga saat muncul tidak menggeser elemen di sekitarnya.
- **Mekanisme Pemicu & Transisi:** Perubahan status visual dipicu oleh *pseudo-class* `:hover`. Penggunaan kombinasi `visibility: hidden` dengan `opacity: 0` memungkinkan properti `transition` bekerja untuk efek *fade-in*, berbeda dengan `display: none` yang tidak mendukung transisi animasi langsung.
- **Geometri Panah (*CSS Border Triangle Hack*):** *Pseudo-element* `::after` memiliki dimensi konten `0x0` (`content: ""`). Ketika keempat sisi diberi `border-width: 6px;` dan `border-style: solid;`, peramban memotong setiap sisi *border* secara diagonal di sudutnya. Dengan membuat tiga sisi berwarna `transparent` dan satu sisi berwarna solid (`#111`), hanya satu segitiga yang terlihat sebagai panah penunjuk.
- **Aksesibilitas (*Accessibility*):** Untuk pengguna *keyboard* dan pembaca layar (*screen reader*), sebaiknya tambahkan dukungan *pseudo-class* `:focus` atau `:focus-within` serta atribut ARIA (`role="tooltip"`, `aria-describedby`) agar tooltip tetap dapat diakses tanpa kursor tetikus.

## Spesifications

Berikut adalah spesifikasi teknis dan standar yang mendasari penggunaan CSS Tooltips dan Tooltip Arrows:

- **Teknologi Inti:** HTML5 dan CSS (CSS2.1 / CSS3).
- **Modul CSS Terkait:**
  - *CSS Positioned Layout Module Level 3* (`position`, `top`, `right`, `bottom`, `left`, `z-index`).
  - *CSS Pseudo-Elements Module Level 4* (`::after`).
  - *Selectors Level 3/4* (`:hover`).
  - *CSS Transitions Level 1* (`transition`, `opacity`).
  - *CSS Backgrounds and Borders Module Level 3* (`border-width`, `border-style`, `border-color`, `border-radius`).
  - *CSS Transforms Module Level 1* (`transform: translateY()`).
- **Ketergantungan Skrip:** Tidak memerlukan JavaScript (*zero-JS*).
- **Satuan & Penataan Letak:** Menggunakan kombinasi persentase (`%`), piksel (`px`), dan margin negatif atau `translateY(-50%)` untuk pemusatan (*centering*) horizontal dan vertikal.

## Compability

CSS Tooltips dan Tooltip Arrows menggunakan properti CSS2/CSS3 standar yang didukung secara luas oleh seluruh peramban web modern.

| Browser / Platform | Dukungan `position` & `visibility` | Dukungan `::after` (Arrow) | Dukungan `transition` (Fade-in) |
| :--- | :--- | :--- | :--- |
| Google Chrome | Didukung penuh | Didukung penuh | Didukung penuh |
| Mozilla Firefox | Didukung penuh | Didukung penuh | Didukung penuh |
| Microsoft Edge | Didukung penuh | Didukung penuh | Didukung penuh |
| Safari (Desktop & iOS) | Didukung penuh | Didukung penuh | Didukung penuh |
| Opera | Didukung penuh | Didukung penuh | Didukung penuh |

*Catatan: Pada perangkat layar sentuh (*mobile*), efek `:hover` mungkin memerlukan ketukan (*tap*) pada elemen agar tooltip muncul.*

## Reference

- W3Schools. (n.d.). *CSS Tooltip*. W3Schools Online Web Tutorials. https://www.w3schools.com/css/css_tooltip.asp
- MDN Web Docs. (n.d.). *::after - CSS: Cascading Style Sheets*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/::after
- MDN Web Docs. (n.d.). *position - CSS: Cascading Style Sheets*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/CSS/position
