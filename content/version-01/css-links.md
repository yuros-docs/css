---
date: 2026-12-28T20:38:00+07:00
title: "CSS Links"
group: "CSS"
sorts: 26
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Styling HTML links with CSS"
---

## General

**1. Styling Links**

- Link HTML (`<a>`) dapat diberi gaya menggunakan berbagai properti CSS.
- Properti yang dapat digunakan:
  - `color`: mengubah warna teks link.
  - `background-color`: mengubah warna latar belakang.
  - `text-decoration`: mengatur dekorasi teks, seperti garis bawah.
  - `font-size`: mengatur ukuran teks.
  - `font-weight`: mengatur ketebalan teks.
  - `font-family`: mengatur jenis font.

Contoh:

```css
a {
  color: hotpink;
  background-color: yellow;
  font-weight: bold;
}
```

**2. Styling Links Berdasarkan Status**

Link dapat memiliki tampilan berbeda berdasarkan kondisinya menggunakan *pseudo-class*:

- `:link` → link yang belum dikunjungi.
- `:visited` → link yang sudah dikunjungi.
- `:hover` → link saat kursor diarahkan ke atasnya.
- `:active` → link saat sedang diklik.

**Aturan urutan penulisan:**

- `:hover` harus ditulis setelah `:link` dan `:visited`.
- `:active` harus ditulis setelah `:hover`.

Contoh:

```css
a:link {
  color: red;
}

a:visited {
  color: green;
}

a:hover {
  color: hotpink;
}

a:active {
  color: blue;
}
```

**3. CSS Links – Text Decoration**

- Properti `text-decoration` digunakan untuk mengatur dekorasi teks pada link.
- Nilai `none` digunakan untuk menghilangkan garis bawah.
- Nilai `underline` digunakan untuk menampilkan garis bawah.

Contoh:

```css
a:link {
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}
```

**4. CSS Links – Background Color**

- Properti `background-color` digunakan untuk mengatur warna latar belakang link.
- Warna latar belakang dapat berubah sesuai kondisi link.

Contoh:

```css
a:link {
  background-color: yellow;
}

a:hover {
  background-color: lightgreen;
}

a:active {
  background-color: hotpink;
}
```


## Attribute
---

## Example

### code snipet 1

Warna dan huruf tebal

```html
<style>
a { color: hotpink; font-weight: bold; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 2

Warna sesuai status

```html
<style>
a:link { color: red; }
a:visited { color: green; }
a:hover { color: hotpink; }
a:active { color: blue; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 3

Garis bawah saat disorot

```html
<style>
a { text-decoration: none; }
a:hover { text-decoration: underline; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 4

Warna latar

```html
<style>
a { background-color: yellow; }
a:hover { background-color: lightgreen; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 5

Membesar saat disorot

```html
<style>
a:hover { font-size: 150%; cursor: pointer; }
</style>

<a href="https://google.com">Buka Google</a>
```

## Security and Privacy
---

## Technical Summary
---

## Spesifications
---

## Compability

HTML : CSS diterapkan pada elemen link `<a>`

## Reference
1. CSS styling links. (n.d.). Www.W3schools.Com. Diakses pada Desember 29, 2026, dari https://www.w3schools.com/css/css_link.asp
2. CSS link buttons. (2026). W3schools.Com. https://www.w3schools.com/Css/css_link_buttons.asp
