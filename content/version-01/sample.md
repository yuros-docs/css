# 5. Materi CSS


## 5.1. CSS HOME

**Sumber:** [https://www.w3schools.com/css/](https://www.w3schools.com/css/)

CSS adalah bahasa untuk memberi gaya pada dokumen HTML. W3Schools menyediakan contoh editor, tutorial berurutan, latihan, template, dan referensi property serta selector CSS.


### Contoh 1 — Gaya body

```html/css
body { background-color: lightblue; }
```

> Penjelasan: Mengubah warna latar halaman.


### Contoh 2 — Gaya heading

```html/css
h1 { color: white; text-align: center; }
```

> Penjelasan: Mengatur warna dan perataan heading.


### Contoh 3 — Gaya paragraf

```html/css
p { font-family: Verdana; font-size: 20px; }
```

> Penjelasan: Mengatur font dan ukuran teks.


### Contoh 4 — Class reusable

```html/css
.kartu { padding: 16px; border: 1px solid #ccc; }
```

> Penjelasan: Class dapat dipakai pada banyak elemen.


### Contoh 5 — Menghubungkan CSS eksternal

```html/css
<link rel="stylesheet" href="style.css">
```

> Penjelasan: Menghubungkan file HTML dengan stylesheet.


## 5.2. CSS INTRODUCTION

**Sumber:** [https://www.w3schools.com/css/css_intro.asp](https://www.w3schools.com/css/css_intro.asp)

CSS adalah singkatan dari Cascading Style Sheets. CSS mendeskripsikan tampilan HTML pada layar, kertas, atau media lain. External stylesheet menghemat pekerjaan karena satu file dapat mengatur banyak halaman.


### Contoh 1 — External stylesheet

```html/css
<link rel="stylesheet" href="styles.css">
```

> Penjelasan: HTML mengambil aturan dari file CSS terpisah.


### Contoh 2 — Warna dan ukuran

```html/css
h1 { color: navy; font-size: 32px; }
```

> Penjelasan: Property color dan font-size mengubah tampilan heading.


### Contoh 3 — Layout sederhana

```html/css
main { width: 80%; margin: auto; }
```

> Penjelasan: Lebar dan margin membuat konten berada di tengah.


### Contoh 4 — Class pada HTML

```html/css
<p class="info">Informasi</p>
.info { color: green; }
```

> Penjelasan: Selector class menargetkan elemen dengan class info.


### Contoh 5 — Id selector

```html/css
<div id="utama">Konten</div>
#utama { background-color: yellow; }
```

> Penjelasan: Selector id menargetkan elemen dengan id utama.


## 5.3. CSS SYNTAX

**Sumber:** [https://www.w3schools.com/css/css_syntax.asp](https://www.w3schools.com/css/css_syntax.asp)

Satu aturan CSS terdiri dari selector dan declaration block. Declaration block berisi satu atau lebih deklarasi. Setiap deklarasi memiliki property dan value yang dipisahkan titik dua serta diakhiri titik koma.


### Contoh 1 — Selector elemen

```css
p { color: red; text-align: center; }
```

> Penjelasan: p adalah selector, color dan text-align adalah property.


### Contoh 2 — Selector class

```css
.judul { color: blue; }
```

> Penjelasan: Titik digunakan sebelum nama class.


### Contoh 3 — Selector id

```css
#banner { padding: 20px; }
```

> Penjelasan: Tanda pagar digunakan sebelum nama id.


### Contoh 4 — Beberapa deklarasi

```css
body { margin: 0; padding: 10px; background: white; }
```

> Penjelasan: Beberapa deklarasi dipisahkan titik koma.


### Contoh 5 — Gabungan selector

```css
h1, h2 { font-family: Arial; color: #333; }
```

> Penjelasan: Koma menerapkan aturan yang sama ke h1 dan h2.



