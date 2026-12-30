---
date: 2026-12-27T09:00:00+07:00
title: "CSS Border Images"
group: "CSS"
sorts: 58 
terms: "border-image"
owner: Susilawati
description: "Fungsi dan cara penggunaan border-image pada CSS untuk membuat bingkai elemen menggunakan gambar."
---

## General
CSS Border Images digunakan untuk menjadikan gambar sebagai bingkai atau garis tepi suatu elemen HTML. Biasanya, border dibuat menggunakan warna dan jenis garis, misalnya `border: 2px solid black;`. Dengan properti `border-image`, bingkai dapat menggunakan pola dari file gambar.

### Cara Kerja Border Image
Menurut W3Schools, gambar bingkai dibagi menjadi **sembilan bagian**, seperti papan permainan tiga kali tiga. Empat bagian sudut digunakan pada sudut bingkai. Bagian tepi dapat diulang atau direntangkan untuk mengisi sisi-sisi elemen. Cara pembagian gambar diatur oleh `border-image-slice`.

### Properti Border Image
`border-image` merupakan shorthand atau penulisan singkat dari lima properti:
1. **`border-image-source`** menentukan sumber gambar, misalnya `url("border.png")`.
2. **`border-image-slice`** menentukan bagian gambar yang dipotong untuk dijadikan bingkai. Nilainya dapat berupa angka atau persentase.
3. **`border-image-width`** menentukan lebar bagian gambar yang dipakai sebagai bingkai.
4. **`border-image-outset`** menentukan seberapa jauh gambar bingkai dapat meluas ke luar area border.
5. **`border-image-repeat`** menentukan cara bagian tepi gambar ditampilkan, misalnya diulang atau direntangkan.

### Round dan Stretch
Nilai `round` membuat bagian tepi gambar diulang dan ukurannya dapat disesuaikan agar pas pada sisi elemen. Nilai `stretch` membuat bagian tepi gambar direntangkan untuk memenuhi ruang. Hasilnya bisa terlihat berbeda meskipun gambar yang digunakan sama.

### Pengaturan Border
W3Schools menekankan bahwa elemen perlu memiliki pengaturan `border` agar border image dapat ditampilkan. Contohnya adalah `border: 10px solid transparent;`. Lebar border menyediakan ruang untuk gambar bingkai, sedangkan `transparent` membuat warna border biasa tidak mengganggu tampilan gambar.

### Nilai Slice
Mengubah `border-image-slice` dapat mengubah hasil bingkai secara jelas. Contohnya, `30`, `50`, `20%`, dan `30%` mengambil bagian gambar dengan ukuran pemotongan berbeda. File gambar yang dirujuk juga harus tersedia pada lokasi yang benar.

## Attributes
| Properti CSS | Fungsi |
| --- | --- |
| `border-image` | Mengatur gambar bingkai dalam satu penulisan singkat. |
| `border-image-source` | Menentukan lokasi gambar bingkai. |
| `border-image-slice` | Menentukan cara gambar dibagi menjadi bagian-bagian bingkai. |
| `border-image-width` | Mengatur lebar gambar bingkai. |
| `border-image-outset` | Mengatur perluasan bingkai ke luar kotak border. |
| `border-image-repeat` | Mengatur cara gambar diulang atau direntangkan. |
| `border` | Menentukan border dasar dan menyediakan ruang bagi gambar bingkai. |
| `padding` | Memberi jarak antara isi elemen dan border. |

## Example
### Code Snippet 1: Border Image dengan Round

```html
<p class="bingkai1">Koleksi Buku</p>
<style>
  .bingkai1 {
    border: 10px solid transparent;
    padding: 15px;
    border-image: url("border.png") 30 round;
  }
</style>
```

**Penjelasan:** `border: 10px solid transparent` menyediakan ruang bingkai. Gambar `border.png` dipotong dengan nilai `30`, lalu bagian tepinya diulang menggunakan `round`.

### Code Snippet 2: Border Image dengan Stretch

```html
<p class="bingkai2">Layanan Perpustakaan</p>
<style>
  .bingkai2 {
    border: 10px solid transparent;
    padding: 15px;
    border-image: url("border.png") 30 stretch;
  }
</style>
```

**Penjelasan:** Contoh ini menggunakan gambar dan nilai potongan yang sama seperti contoh pertama. Bedanya, `stretch` merentangkan bagian tepi gambar, bukan mengulangnya.

### Code Snippet 3: Nilai Slice 50

```html
<p class="bingkai3">Informasi Buku</p>
<style>
  .bingkai3 {
    border: 10px solid transparent;
    padding: 15px;
    border-image: url("border.png") 50 round;
  }
</style>
```

**Penjelasan:** Nilai `50` mengubah posisi pemotongan gambar dibandingkan nilai `30`. Karena bagian gambar yang dipakai berbeda, hasil bingkainya juga bisa berbeda.

### Code Snippet 4: Slice Menggunakan Persentase

```html
<p class="bingkai4">Pengumuman</p>
<style>
  .bingkai4 {
    border: 10px solid transparent;
    padding: 15px;
    border-image: url("border.png") 20% round;
  }
</style>
```

**Penjelasan:** `20%` menentukan pemotongan gambar menggunakan persentase dari ukuran gambar sumber. `round` mengulang bagian tepi yang dihasilkan.

### Code Snippet 5: Properti Border Image Terpisah

```html
<p class="bingkai5">Daftar Koleksi</p>
<style>
  .bingkai5 {
    border: 10px solid transparent;
    padding: 15px;
    border-image-source: url("border.png");
    border-image-slice: 30;
    border-image-repeat: round;
  }
</style>
```

**Penjelasan:** Contoh ini memisahkan pengaturan sumber gambar, nilai potongan, dan cara pengulangan. Hasilnya mengikuti konsep yang sama dengan penulisan singkat `border-image: url("border.png") 30 round;`.

## Security and Privacy
`border-image` hanya mengatur tampilan bingkai, bukan keamanan data. Gunakan gambar dari sumber yang terpercaya dan perhatikan izin penggunaannya.

## Technical Summary
`border-image` memungkinkan gambar dipakai sebagai bingkai elemen. Gambar dibagi menjadi sembilan bagian, lalu bagian tepinya dapat diulang atau direntangkan. Pengaturan utamanya mencakup sumber gambar, nilai pemotongan, lebar bingkai, perluasan, dan cara pengulangan.

## Spesifications
- `border-image` adalah shorthand dari lima properti `border-image-*`.
- `border-image-slice` dapat menggunakan angka atau persentase.
- `round` mengulang gambar dengan penyesuaian ukuran, sedangkan `stretch` merentangkannya.
- Elemen memerlukan pengaturan `border` yang sesuai agar gambar bingkai dapat terlihat.
- File pada `url("border.png")` harus tersedia dan dapat diakses oleh halaman.

## Compability
| Teknologi | Keterangan |
| --- | --- |
| HTML | Menyediakan elemen yang diberi bingkai gambar. |
| CSS | Mengatur gambar bingkai dengan `border-image` dan properti terkait. |

## References
W3Schools. (n.d.). CSS Border Images. Retrieved December 27, 2026, from https://www.w3schools.com/css/css3_border_images.asp

