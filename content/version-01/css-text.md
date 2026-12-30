---
date: 2026-12-27T21:00:00+07:00
title: "CSS TEXT"
group: "CSS"
sorts: 18
terms: "programing, CSS, CSS TEXT"
owner: Habil Aditya Darmawan
description: "Dokumentasi mengenai pengaturan dan pemformatan teks menggunakan CSS"
---

## General
CSS menyediakan berbagai properti untuk mengatur tampilan teks pada halaman web, mulai dari warna, perataan, garis dekorasi, huruf kapital, jarak, sampai bayangan. Pengaturan ini membuat teks lebih mudah dibaca dan membantu membedakan judul, paragraf, serta tautan.
 
### CSS Text Color
 
Properti `color` digunakan untuk menentukan warna teks. Nilainya dapat ditulis dengan nama warna (`red`), kode HEX (`#ff0000`), atau nilai RGB (`rgb(255,0,0)`). Warna teks utama sebuah halaman biasanya diatur pada selector `body`. Properti ini sering dipasangkan dengan `background-color`, sehingga kontras antara warna teks dan latar perlu diperhatikan agar tetap terbaca oleh pengguna dengan gangguan penglihatan.
 
### CSS Text Alignment
 
Properti `text-align` mengatur perataan teks secara horizontal dengan nilai `left`, `right`, `center`, dan `justify`. Nilai `justify` merentangkan baris sehingga tepi kiri dan kanan paragraf terlihat rata seperti pada koran. Baris terakhir paragraf dapat diatur tersendiri dengan `text-align-last`.
 
Selain itu, `vertical-align` mengatur posisi vertikal elemen inline atau sel tabel, misalnya gambar yang berada di tengah kalimat. Arah penulisan diatur dengan `direction`, yang dapat digunakan bersama `unicode-bidi` untuk dokumen dengan lebih dari satu bahasa.
 
### CSS Text Decoration
 
Garis dekorasi pada teks diatur dengan empat properti berikut:
 
- `text-decoration-line` menentukan jenis garis, yaitu `none`, `underline`, `overline`, atau `line-through`.
- `text-decoration-color` menentukan warna garis.
- `text-decoration-style` menentukan gaya garis, yaitu `solid`, `double`, `dotted`, `dashed`, atau `wavy`.
- `text-decoration-thickness` menentukan ketebalan garis.
 
Keempatnya dapat diringkas menjadi satu properti `text-decoration`, dengan jenis garis sebagai nilai yang wajib ditulis. Garis bawah sebaiknya tidak dipakai pada teks yang bukan tautan karena pembaca dapat mengiranya sebagai tautan.
 
### CSS Text Transformation
 
Properti `text-transform` mengubah tampilan huruf menjadi huruf besar (`uppercase`), huruf kecil (`lowercase`), atau huruf besar pada awal setiap kata (`capitalize`). Perubahan ini hanya terjadi pada tampilan, sedangkan isi asli pada HTML tetap sama.
 
### CSS Text Spacing
 
Jarak pada teks diatur dengan beberapa properti:
 
- `text-indent` mengatur indentasi baris pertama.
- `letter-spacing` mengatur jarak antarhuruf.
- `word-spacing` mengatur jarak antarkata.
- `line-height` mengatur tinggi baris dan tidak boleh bernilai negatif.
- `white-space` mengatur cara spasi dan pergantian baris ditangani.
 
### CSS Text Shadow
 
Properti `text-shadow` menambahkan bayangan pada teks. Urutan penulisannya adalah geser horizontal, geser vertikal, radius blur, dan warna. Dua nilai pertama wajib diisi, sedangkan blur dan warna bersifat opsional. Beberapa bayangan dapat digabungkan dengan tanda koma, misalnya untuk membuat efek cahaya neon.
 
## Attribute
 
Tabel berikut berisi informasi pelengkap berupa nilai awal setiap properti dan apakah nilainya diwariskan ke elemen anak.
 
| Properti | Nilai awal | Diwariskan |
|----|----|----|
| `color` | `canvastext` (umumnya hitam) | Ya |
| `text-align` | `start` | Ya |
| `text-align-last` | `auto` | Ya |
| `vertical-align` | `baseline` | Tidak |
| `direction` | `ltr` | Ya |
| `unicode-bidi` | `normal` | Tidak |
| `text-decoration-line` | `none` | Tidak |
| `text-decoration-color` | `currentcolor` | Tidak |
| `text-decoration-style` | `solid` | Tidak |
| `text-decoration-thickness` | `auto` | Tidak |
| `text-transform` | `none` | Ya |
| `text-indent` | `0` | Ya |
| `letter-spacing` | `normal` | Ya |
| `word-spacing` | `normal` | Ya |
| `line-height` | `normal` | Ya |
| `white-space` | `normal` | Ya |
| `text-shadow` | `none` | Ya |
 
Nilai pada `white-space` memiliki perilaku sebagai berikut:
 
| Nilai | Spasi berurutan | Baris baru di kode | Pindah baris otomatis |
|----|----|----|----|
| `normal` | Digabung | Diabaikan | Ya |
| `nowrap` | Digabung | Diabaikan | Tidak |
| `pre` | Dipertahankan | Dipertahankan | Tidak |
| `pre-line` | Digabung | Dipertahankan | Ya |
| `pre-wrap` | Dipertahankan | Dipertahankan | Ya |
 
## Example
 
###  code snipet 1
 
Mengatur warna teks dan warna latar:
 
```css
body {
  background-color: lightgrey;
  color: #1a1a1a;
}
 
h1 {
  background-color: black;
  color: white;
}
```
 
###  code snipet 2
 
Meratakan judul di tengah dan paragraf rata kanan-kiri dengan baris terakhir di tengah:
 
```css
h1 {
  text-align: center;
}
 
p {
  text-align: justify;
  text-align-last: center;
}
```
 
###  code snipet 3
 
Menghapus garis bawah tautan dan memberi garis bergelombang pada subjudul:
 
```css
a {
  text-decoration: none;
}
 
h2 {
  text-decoration: underline red wavy 2px;
}
```
 
###  code snipet 4
 
Mengubah judul menjadi huruf besar serta mengatur jarak pada paragraf:
 
```css
h1 {
  text-transform: uppercase;
  letter-spacing: 3px;
}
 
p {
  text-indent: 40px;
  line-height: 1.8;
  word-spacing: 2px;
}
```
 
###  code snipet 5
 
Memberi bayangan pada judul berwarna putih:
 
```css
h1 {
  color: white;
  text-shadow: 1px 1px 2px black, 0 0 25px blue, 0 0 5px red;
}
```
 
## Security and Privacy
Halaman sumber tidak membahas keamanan maupun privasi secara khusus.
 
## Technical Summary
Properti teks CSS dipakai dengan cara memilih elemen melalui selector, lalu memberikan nilai pada properti yang diinginkan. Sebagian besar properti teks diwariskan ke elemen anak, sehingga pengaturan umum cukup ditulis pada `body`. Properti dekorasi tidak diwariskan, tetapi garis yang dibuat pada elemen induk tetap tergambar melewati teks anaknya. Untuk keterbacaan, gunakan kontras warna yang cukup, nilai `line-height` tanpa satuan seperti `1.5` agar mengikuti ukuran huruf, dan bayangan secukupnya.
 
## Spesifications
Dokumentasi ini tidak memiliki spesifikasi teknis yang khusus
 
## Compability
 
| Teknologi | Kompatibilitas | Keterangan |
|----|----|----|
| HTML | Didukung | Dapat diterapkan melalui external, internal, atau inline CSS. |
| JavaScript | Didukung | Properti dapat diubah melalui objek `style`, misalnya `element.style.textAlign`. |
| Sass | Didukung | Sass dikompilasi menjadi CSS sehingga properti teks dapat digunakan seperti biasa. |
| Framework CSS (Bootstrap, W3.CSS) | Didukung | Menyediakan class siap pakai dan dapat ditimpa dengan CSS sendiri. |
| Peramban modern | Umumnya didukung | Dukungan untuk nilai tertentu perlu diperiksa kembali. |
| Peramban lama | Sebagian | Properti yang lebih baru seperti `text-decoration-thickness` mungkin tidak berjalan. |
 
## Reference
- W3Schools. (n.d.). *CSS text color*. https://www.w3schools.com/css/css_text.asp
- W3Schools. (n.d.). *CSS text alignment and text direction*. https://www.w3schools.com/css/css_text_align.asp
- W3Schools. (n.d.). *CSS text decoration*. https://www.w3schools.com/css/css_text_decoration.asp
- W3Schools. (n.d.). *CSS text decoration styles*. https://www.w3schools.com/css/css_text_decoration_styles.asp
- W3Schools. (n.d.). *CSS text indentation and spacing*. https://www.w3schools.com/css/css_text_spacing.asp
- W3Schools. (n.d.). *CSS text shadow*. https://www.w3schools.com/css/css_text_shadow.asp
- W3Schools. (n.d.). *CSS text transformation*. https://www.w3schools.com/css/css_text_transformation.asp
