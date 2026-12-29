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
