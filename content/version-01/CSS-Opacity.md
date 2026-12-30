---
date: 25-12-2026T09:00:00+07:00.
title: CSS Opacity
group: CSS
sorts: 5
terms: programing
owner: Nabila Zahra
description: Penjelasan CSS opacity untuk transparansi gambar, kotak, dan warna latar beserta contohnya
---

## General

Properti `opacity` mengatur tingkat transparansi sebuah elemen, dari `0` (tidak terlihat) sampai `1` (tidak transparan).

```css
selector {
  opacity: value;
}
```

- `selector`: elemen yang dituju.
- `opacity`: properti transparansi.
- `value`: angka `0` sampai `1`.

Materi ini terbagi menjadi tiga bagian.

### 1. Gambar Transparan
`opacity` dipakai untuk membuat gambar tembus pandang, dan bisa digabung dengan `:hover` agar berubah saat disorot.

### 2. Kotak Transparan
`opacity` pada sebuah kotak juga memengaruhi teks dan elemen anak di dalamnya.

### 3. Transparansi dengan RGBA
`rgba()` membuat warna latar saja yang transparan, sehingga teks tetap jelas.

## Attribute

| Nilai / fitur | Fungsi |
|---|---|
| `opacity: 0` | Tidak terlihat |
| `opacity: 0.5` | Setengah transparan |
| `opacity: 1` | Tidak transparan (bawaan) |
| `:hover` | Mengubah opacity saat disorot |
| `rgba()` | Mengatur transparansi warna lewat nilai alpha |

## Example

Ganti `foto.jpg` dengan gambarmu sendiri.

###  code snipet 1
Gambar setengah transparan.
```html
<img src="foto.jpg" alt="Pemandangan">
<style>
  img { opacity: 0.5; }
</style>
```

###  code snipet 2
Gambar menjadi jelas saat disorot.
```html
<img class="galeri" src="foto.jpg" alt="Pemandangan">
<style>
  .galeri { opacity: 0.4; }
  .galeri:hover { opacity: 1; }
</style>
```

###  code snipet 3
Kotak beserta teksnya transparan.
```html
<div class="kotak">Teks ini ikut transparan.</div>
<style>
  .kotak { background: green; padding: 20px; opacity: 0.3; }
</style>
```
- `background`: warna latar.
- `padding`: jarak teks ke tepi.
- `opacity: 0.3`: latar dan teks hanya 30% terlihat.

###  code snipet 4
Teks di dalam kotak transparan.
```html
<div class="latar">
  <div class="transbox"><p>Teks di dalam kotak.</p></div>
</div>
<style>
  .latar { background: url("foto.jpg"); padding: 30px; border: 2px solid black; }
  .transbox { background: white; border: 1px solid black; opacity: 0.6; }
  .transbox p { margin: 5%; font-weight: bold; color: black; }
</style>
```
- `.latar`: kotak luar dengan gambar latar.
- `.transbox`: kotak dalam yang agak tembus pandang.
- `<p>`: teks yang ikut transparan bersama kotaknya.

###  code snipet 5
Hanya latar yang transparan.
```html
<div class="kartu">Teks ini tetap jelas.</div>
<style>
  .kartu { background: rgba(0, 128, 0, 0.3); padding: 20px; }
</style>
```

## Security and Privacy

- `opacity: 0` hanya menyembunyikan tampilan. Isinya tetap ada di HTML, jadi jangan dipakai untuk menyembunyikan data rahasia.
- Elemen transparan masih bisa diklik, sehingga dapat disalahgunakan untuk *clickjacking*.

## Technical Summary

- Nilai bawaan `opacity` adalah `1`.
- Elemen anak tidak bisa dibuat lebih jelas daripada induknya.
- Teks yang terlalu transparan sulit dibaca.

## Spesifications

`opacity` diatur dalam *CSS Color Module Level 4* dari W3C.

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Internet Explorer |
|---|---|---|---|---|---|
| `opacity` | 1 | 12 | 1 | 2 | 9 |
| `rgba()` | 1 | 12 | 3 | 3.1 | 9 |

## Reference
W3Schools. (n.d.). *CSS opacity / transparency*. https://www.w3schools.com/css/css_image_transparency.asp
