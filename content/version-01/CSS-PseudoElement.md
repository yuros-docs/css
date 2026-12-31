---
date: 25-12-2026T09:00:00+07:00.
title: CSS Pseudo-Element
group: CSS
sorts: 5
terms: programing
owner: Nabila Zahra
description: Penjelasan CSS pseudo-element untuk teks dan konten beserta contohnya
---

## General

Pseudo-element dipakai untuk memberi gaya pada bagian tertentu dari sebuah elemen, atau menyisipkan konten tanpa menambah tag HTML.

```css
selector::pseudo-element-name {
  CSS properties
}
```

- `selector`: elemen yang dituju.
- `::`: penanda pseudo-element.
- `pseudo-element-name`: nama pseudo-element.
- `CSS properties`: deklarasi berbentuk `property: value;`.

Materi ini terbagi menjadi dua cabang.

### 1. Pseudo-Element untuk Teks (Text)
Mengatur gaya baris pertama dan huruf pertama. Hanya berlaku pada elemen blok seperti `<p>` atau `<div>`.

### 2. Pseudo-Element untuk Konten (Content)
Menyisipkan konten serta mengatur penanda daftar, teks yang disorot, dan latar dialog.

## Attribute

| Pseudo-element / properti | Cabang | Fungsi |
|---|---|---|
| `::first-line` | Text | Gaya baris pertama |
| `::first-letter` | Text | Gaya huruf pertama |
| `::before` | Content | Menyisipkan konten sebelum isi elemen |
| `::after` | Content | Menyisipkan konten sesudah isi elemen |
| `::marker` | Content | Gaya penanda daftar |
| `::selection` | Content | Gaya teks yang disorot |
| `::backdrop` | Content | Gaya latar di belakang dialog atau popover |
| `content` | Content | Isi untuk `::before` dan `::after` |

## Example

### A. Contoh Pseudo-Element Teks

###  code snipet 1
Baris pertama berwarna.
```html
<p>CSS digunakan untuk mengatur tampilan halaman web, mulai dari warna hingga tata letak.</p>
<style>
  p::first-line { color: navy; font-weight: bold; }
</style>
```

###  code snipet 2
Huruf pertama diperbesar.
```html
<p>Belajar CSS itu menyenangkan.</p>
<style>
  p::first-letter { color: crimson; font-size: 2.5em; }
</style>
```

###  code snipet 3
*Drop cap* seperti di majalah.
```html
<p class="artikel">Pada suatu pagi, seorang siswa mulai belajar membuat situs web pertamanya.</p>
<style>
  .artikel::first-letter { float: left; font-size: 3.5em; line-height: 1; margin-right: 8px; }
</style>
```

###  code snipet 4
Digabung dengan class.
```html
<p class="intro">Paragraf pembuka.</p>
<p>Paragraf biasa.</p>
<style>
  p.intro::first-letter { color: orange; font-size: 200%; }
</style>
```

###  code snipet 5
Menggabungkan dua pseudo-element.
```html
<p class="berita">Hari ini kelas kami mempelajari pseudo-element dan langsung mempraktikkannya.</p>
<style>
  .berita::first-letter { color: red; font-size: xx-large; }
  .berita::first-line { color: blue; font-variant: small-caps; }
</style>
```

### B. Contoh Pseudo-Element Konten

###  code snipet 1
`::before`
```html
<h3>Pengumuman</h3>
<style>
  h3::before { content: "📢 "; }
</style>
```

###  code snipet 2
`::after`
```html
<label class="wajib">Nama</label>
<style>
  .wajib::after { content: " *"; color: red; }
</style>
```

###  code snipet 3
`::marker`
```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
<style>
  li::marker { color: green; font-size: 1.4em; }
</style>
```

###  code snipet 4
`::selection`
```html
<p>Coba sorot kalimat ini.</p>
<style>
  p::selection { color: white; background: purple; }
</style>
```

###  code snipet 5
`::backdrop`
```html
<button onclick="document.getElementById('info').showModal()">Buka</button>
<dialog id="info">
  <p>Halo!</p>
  <form method="dialog"><button>Tutup</button></form>
</dialog>
<style>
  dialog::backdrop { background: rgba(0, 0, 0, 0.6); }
</style>
```

## Security and Privacy

- Jangan menaruh data rahasia di `content`, karena CSS bisa dibaca siapa saja yang membuka halaman.
- Jangan menaruh informasi penting hanya di `::before` atau `::after`, karena dukungan pembaca layar tidak selalu konsisten.

## Technical Summary

- Pseudo-element tidak menambah elemen baru di HTML.
- `::before` dan `::after` tidak tampil tanpa `content`.
- `::marker` hanya mendukung sebagian properti, misalnya `color` dan `font-size`.

## Spesifications

Pseudo-element dibahas dalam *CSS Pseudo-Elements Module Level 4* dari W3C. Sebagian fitur terkait diatur di modul CSS lain.

## Compability

| Fitur | Chrome | Edge | Firefox | Safari |
|---|---|---|---|---|
| `::first-line`, `::first-letter` | 1 | 12 | 1 | 1 |
| `::before`, `::after` | 1 | 12 | 1.5 | 4 |
| `::marker` | 86 | 86 | 68 | 11.1 (sebagian) |
| `::selection` | 1 | 12 | 62 | 1.1 (cek iOS) |
| `::backdrop` (dialog) | 37 | 79 | 98 | 15.4 |

## Reference
- W3Schools. (n.d.). *CSS pseudo-elements for content*. https://www.w3schools.com/css/css_pseudo_elements_content.asp
- W3Schools. (n.d.). *CSS pseudo-elements for text*. https://www.w3schools.com/css/css_pseudo_elements_text.asp
