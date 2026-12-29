---
date: 2026-12-24T09:00:00+07:00
title: "CSS HOME"
group: "Web Programming"
sorts: 1
terms: "web design"
owner: "Ideta Aicida Nurhaliza"
description: "Dokumentasi pengenalan dasar CSS (Cascading Style Sheets), fungsi utama, serta contoh kode untuk mengatur tampilan halaman web."
---

## General
CSS (*Cascading Style Sheets*) adalah bahasa yang digunakan untuk mengatur tampilan dan desain halaman web. CSS berfungsi untuk mengatur bagaimana elemen HTML ditampilkan pada layar.

Dengan CSS, pengembang dapat mengatur warna, ukuran tulisan, jenis huruf, jarak, dan tata letak halaman web. CSS juga memungkinkan beberapa halaman website menggunakan satu file *stylesheet* yang sama sehingga tampilan lebih konsisten dan mudah dikelola.

## Attribute
- **Separation of Concerns:** Memisahkan struktur konten (HTML) dari presentasi visual (CSS).
- **Reusable Stylesheet:** Satu file CSS dapat diterapkan ke banyak halaman web sekaligus.
- **Visual Control:** Mengatur warna, tipografi, spasi, dan tata letak.
- **Cascading Rule:** Prioritas aturan ditentukan oleh spesifisitas, urutan, dan pewarisan.

## Example

### code snippet 1
Memberikan warna biru muda pada latar belakang halaman.
```
body {
  background-color: lightblue;
}
```

### code snippet 2
Mengubah warna tulisan pada elemen h1 menjadi merah.CSS

```
h1 {
  color: red;
}
```

### code snippet 3
Mengatur ukuran teks paragraf menjadi 20 piksel.CSS

```
p {
  font-size: 20px;
}
```

### code snippet 4
Membuat teks judul berada di tengah.CSS

```
h2 {
  text-align: center;
}
```

### code snippet 5
Menggunakan jenis huruf Arial pada halaman website.CSS

```
body {
  font-family: Arial, sans-serif;
}
````

## Security and Privacy
- CSS murni bersifat deklaratif untuk presentasi visual dan tidak menjalankan logika pemrograman sisi klien seperti JavaScript.
- Tetap berhati-hati terhadap kebocoran informasi melalui external tracking pixels atau pemuatan sumber daya pihak ketiga pada properti seperti background-image.

## Technical Summary
Browser membaca dokumen HTML beserta aturan CSS terkait untuk membangun CSS Object Model (CSSOM), lalu menggabungkannya dengan DOM menjadi Render Tree sebelum proses layout dan painting.

## Specifications
|Aspek|Spesifikasi|
|--------|-------|
|Bahasa|CSS (Cascading Style Sheets)\
|Ekstensi File| ```.css```|
|Properti Contoh|```background-color, color, font-size, text-align, font-family```|
|Unit Contoh|```px```, named colors (```lightblue, red```)|
|Fallback Font|```Arial, sans-serif```|

## Compatibility
|Teknologi / Lingkungan|Status|Catatan|
|---------|--------|--------|
|Chrome/Edge/Firefox/Safari|Didukung penuh|Properti dasar CSS didukung di semua browser modern|
|HTML5|Didukung penuh|Dihubungkan via ```<link rel="stylesheet">, <style>```, atau inline|
|Perangkat Mobile & Desktop|Didukung penuh|Dapat dikombinasikan dengan media queries|

## Reference
- Mozilla Developer Network. (2024). CSS: Cascading Style Sheets. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS
- W3Schools. (2024). CSS Tutorial. Refsnes Data. https://www.w3schools.com/css/
