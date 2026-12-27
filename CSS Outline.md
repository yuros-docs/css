---
date: 2026-12-27T23:00:00+07:00
title: CSS Outline (Outline style, width, color, shorthand, dan offset)
group: 3C
sorts: 1
terms: programing
owner: Aliffia Fitri Syaqillah
description: Membahas properti CSS Outline untuk mengatur bentuk, ketebalan, warna, dan jarak garis luar elemen.
---

## General
CSS Outline adalah garis yang dibuat di sekitar elemen, tetapi letaknya berada di luar border. Outline digunakan untuk membuat suatu elemen lebih menonjol. Berbeda dengan border, outline tidak memengaruhi ukuran total lebar dan tinggi elemen serta dapat bertumpuk dengan konten lain. CSS memiliki beberapa properti outline, yaitu outline-style, outline-width, outline-color, outline shorthand, dan outline-offset.
1. CSS Outline Style: Properti outline-style digunakan untuk menentukan bentuk atau gaya garis outline pada suatu elemen. Nilai yang dapat digunakan pada properti outline-style adalah:
* dotted : Membuat garis berbentuk titik-titik.
* dashed : Membuat garis berbentuk putus-putus.
* solid : Membuat garis lurus tanpa putus.
* double : Membuat garis ganda.
* groove : Membuat garis dengan efek 3D seperti alur.
* ridge : Membuat garis dengan efek 3D seperti tonjolan.
* inset : Membuat garis dengan efek 3D ke dalam.
* outset : Membuat garis dengan efek 3D ke luar.
* none : Tidak menampilkan garis outline.
* hidden : Menyembunyikan garis outline.
2. CSS Outline Width: Properti outline-width digunakan untuk menentukan ketebalan garis outline pada suatu elemen. Nilai yang dapat digunakan adalah:
* thin : Menghasilkan garis tipis, biasanya 1px.
* medium : Menghasilkan garis sedang, biasanya 3px.
* thick : Menghasilkan garis tebal, biasanya 5px.
* Ukuran tertentu : Ketebalan dapat ditentukan menggunakan satuan seperti px, pt, cm, dan em.
3. CSS Outline Color: Properti outline-color digunakan untuk menentukan warna garis outline pada suatu elemen. Warna outline dapat ditentukan menggunakan beberapa cara, yaitu:
* Color name : Menggunakan nama warna, seperti red.
* HEX : Menggunakan kode warna HEX, seperti #ff0000.
* RGB : Menggunakan nilai RGB, seperti rgb(255,0,0).
* HSL : Menggunakan nilai HSL, seperti hsl(0, 100%, 50%).
* Invert : Membalik warna outline agar tetap terlihat meskipun warna latar belakang berubah.
4. CSS Outline Shorthand: Properti outline merupakan properti singkat (shorthand) yang digunakan untuk mengatur beberapa properti outline sekaligus dalam satu deklarasi. Properti ini dapat menggabungkan tiga pengaturan, yaitu:
* outline-width : Menentukan ketebalan garis.
* outline-style : Menentukan bentuk garis.
* outline-color : Menentukan warna garis.
Urutan penulisan nilai tersebut dapat disesuaikan.
5. CSS Outline Offset: Properti outline-offset digunakan untuk memberikan jarak antara outline dengan tepi atau border suatu elemen. Ruang antara elemen dan outline bersifat transparan. Nilai positif menempatkan outline di luar border, sedangkan nilai negatif menempatkan outline di dalam border.
6. CSS Outline dengan Sudut Melengkung: Outline juga dapat memiliki sudut melengkung dengan menambahkan properti border-radius pada elemen.

## Attribute
- `outline-style`
- `outline-width`
- `outline-color`
- `outline`
- `outline-offset`

## Example
##  code snipet 1
CSS Outline Style
```css
<!DOCTYPE html>
<html>
<head>
<style>
p {
  outline-color: purple;
  padding: 5px;
}

p.dotted {outline-style: dotted;}
p.dashed {outline-style: dashed;}
p.solid {outline-style: solid;}
p.double {outline-style: double;}
p.groove {outline-style: groove;}
</style>
</head>
<body>

<h2>My Learning List</h2>

<p class="dotted">I am learning HTML.</p>
<p class="dashed">I am learning CSS.</p>
<p class="solid">I am learning JavaScript.</p>
<p class="double">I am learning Dart.</p>
<p class="groove">I am learning Kotlin.</p>

</body>
</html>
```
### **Penjelasan**
Kode tersebut memberikan lima gaya outline berwarna ungu pada paragraf, yaitu titik-titik (dotted), putus-putus (dashed), garis utuh (solid), garis ganda (double), dan efek alur (groove). Properti padding: 5px memberikan jarak antara teks dan tepi elemen.

##  code snipet 2
CSS Outline Width
```css
<!DOCTYPE html>
<html>
<head>
<style>
p {
  padding: 5px;
  outline-style: solid;
  outline-color: orange;
}

p.small {
  outline-width: thin;
}

p.normal {
  outline-width: medium;
}

p.large {
  outline-width: thick;
}

p.custom {
  outline-width: 7px;
}
</style>
</head>
<body>

<h2>My Box Sizes</h2>

<p class="small">This is a small box.</p>
<p class="normal">This is a normal box.</p>
<p class="large">This is a large box.</p>
<p class="custom">This is a custom box.</p>

</body>
</html>
```
### **Penjelasan**
Kode tersebut mengatur ketebalan outline berwarna oranye pada empat paragraf, yaitu thin (tipis), medium (sedang), thick (tebal), dan ukuran tertentu 7px.

##  code snipet 3
CSSOutline Color
```css
<!DOCTYPE html>
<html>
<head>
<style>
p {
  border: 1px solid gray;
  padding: 5px;
}

p.name {
  outline-style: solid;
  outline-color: purple;
}

p.hex {
  outline-style: dotted;
  outline-color: #ff8800;
}

p.rgb {
  outline-style: dashed;
  outline-color: rgb(0, 128, 128);
}

p.hsl {
  outline-style: double;
  outline-color: hsl(330, 80%, 50%);
  outline-width: 5px;
}
</style>
</head>
<body>

<h2>My Favorite Colors</h2>

<p class="name">This is a purple outline.</p>
<p class="hex">This is an orange outline.</p>
<p class="rgb">This is a teal outline.</p>
<p class="hsl">This is a pink outline.</p>

</body>
</html>
```
### **Penjelasan**
Kode tersebut memberikan warna outline dengan empat cara, yaitu nama warna (purple), HEX (#ff8800), RGB (teal), dan HSL (pink). Properti border membuat garis tepi abu-abu di bagian dalam outline.

##  code snipet 4
CSS Outline Shorthand
```css
<!DOCTYPE html>
<html>
<head>
<style>
p {
  padding: 5px;
}

p.first {outline: solid;}
p.second {outline: dashed blue;}
p.third {outline: 4px dotted green;}
p.fourth {outline: thick groove orange;}
</style>
</head>
<body>

<h2>My Daily Activities</h2>

<p class="first">I wake up early.</p>
<p class="second">I go to campus.</p>
<p class="third">I study programming.</p>
<p class="fourth">I take a rest.</p>

</body>
</html>
```
### **Penjelasan**
Kode tersebut mengatur outline dengan satu properti outline. Contoh pertama hanya berisi gaya garis, contoh kedua berisi gaya dan warna, sedangkan contoh ketiga dan keempat berisi ketebalan, gaya, dan warna.

##  code snipet 5
CSS Outline Offset
```css
<!DOCTYPE html>
<html>
<head>
<style>
p {
  margin: 20px;
  padding: 10px;
  background: lightblue;
  border: 1px solid gray;
  outline: 2px dashed navy;
  outline-offset: -6px;
}
</style>
</head>
<body>

<h2>My Name Card</h2>

<p>This card has a navy outline inside its border.</p>

</body>
</html>
```
### **Penjelasan**
Kode tersebut digunakan untuk memberikan outline di dalam border elemen paragraf. margin: 20px memberikan jarak luar, padding: 10px memberikan jarak antara teks dan border, background: lightblue memberikan warna latar biru muda, dan border: 1px solid gray membuat garis tepi abu-abu. Properti outline: 2px dashed navy membuat garis putus-putus berwarna biru tua dengan ketebalan 2px. Sementara itu, outline-offset: -6px menempatkan outline 6px di dalam tepi border karena nilainya negatif.

## Security and Privacy
CSS outline tidak memiliki dampak langsung pada keamanan dan privasi

## Technical Summary
Tidak ada ringkasan teknis khusus untuk materi CSS Outline ini.

## Spesifications
Tidak terdapat spesifikasi khusus pada CSS outline.

## Compability
CSS Outline dapat digunakan pada browser modern seperti Google Chrome, Microsoft Edge, Mozilla Firefox, dan Safari. Properti outline dan outline-offset didukung oleh browser tersebut tanpa memerlukan alat tambahan. Namun, nilai invert pada outline-color tidak didukung oleh browser modern, sehingga sebaiknya menggunakan warna lain.

## Reference
W3Schools. (n.d.). CSS outline. https://www.w3schools.com/css/css_outline.asp 
  


