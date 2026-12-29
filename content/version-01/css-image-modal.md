---
date: 2026-12-28T13:10:00+07:00
title: "CSS Image Modal"
group: "CSS"
sorts: 51
terms: "styling"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap mengenai pembuatan dan penggunaan CSS Image Modal (Lightbox) untuk menampilkan gambar dalam tampilan penuh di atas halaman web."
---

## General

**CSS Image Modal** (sering juga disebut *Lightbox Modal*) adalah sebuah kotak dialog atau *popup* yang ditampilkan di bagian atas (menutupi) halaman web saat ini. Ketika pengguna mengklik sebuah gambar berukuran kecil (*thumbnail*), modal akan terbuka dan menampilkan gambar tersebut dalam ukuran penuh dengan latar belakang semi-transparan berwarna gelap agar perhatian pengguna terfokus pada gambar.

Teknik ini tidak hanya mengandalkan CSS untuk pengaturan tata letak, posisi, animasi, dan efek visual (overlay), tetapi juga dikombinasikan dengan HTML sebagai struktur elemen dan JavaScript sederhana untuk menangani interaksi pengguna (seperti membuka modal saat gambar diklik dan menutupnya kembali saat tombol tutup ditekan).

## Attribute

Berikut adalah properti CSS dan atribut HTML utama yang umum digunakan dalam membangun CSS Image Modal:

| Properti / Atribut | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `position: fixed` | CSS | Memastikan elemen modal tetap berada di posisinya menutupi *viewport* meskipun halaman di-*scroll*. |
| `z-index` | CSS | Menentukan urutan tumpukan elemen. Nilai tinggi (misal `1` atau `999`) memastikan modal berada di depan konten lain. |
| `background-color: rgba()` | CSS | Memberikan warna latar belakang *overlay* semi-transparan (contoh: `rgba(0,0,0,0.9)`). |
| `display: none / block` | CSS | Menyembunyikan modal secara *default* (`none`) dan menampilkannya saat dipicu oleh JavaScript (`block`). |
| `object-fit` | CSS | Mengatur cara gambar menyesuaikan ukuran dengan kontainernya tanpa merusak rasio aspek. |
| `animation-name` & `@keyframes` | CSS | Memberikan efek transisi animasi (seperti *zoom-in* atau *fade-in*) saat modal dibuka. |
| `id` / `class` | HTML | Mengidentifikasi elemen gambar pemicu, wadah modal, konten gambar, keterangan (*caption*), dan tombol tutup. |
| `alt` | HTML | Teks alternatif gambar yang sering dimanfaatkan oleh JavaScript untuk mengisi teks *caption* di dalam modal. |

## Example

Berikut adalah contoh implementasi kode untuk membuat CSS Image Modal yang fungsional dan responsif.

### code snipet 1

Struktur dasar HTML yang mencakup gambar *thumbnail*, wadah modal, tombol tutup, elemen gambar modal, dan area keterangan (*caption*).

```html
<!-- Gambar Pemicu (Thumbnail) -->
<img id="myImg" src="pemandangan.jpg" alt="Pemandangan Gunung di Pagi Hari" style="width:100%;max-width:300px">

<!-- Elemen Modal -->
<div id="myModal" class="modal">
  <!-- Tombol Tutup -->
  <span class="close">&times;</span>

  <!-- Konten Modal (Gambar) -->
  <img class="modal-content" id="img01">

  <!-- Keterangan Gambar (Caption) -->
  <div id="caption"></div>
</div>
```

### code snipet 2

Styling CSS untuk gambar *thumbnail* agar memberikan efek interaktif saat kursor diarahkan ke atasnya (*hover*).

```css
/* Mengatur tampilan gambar pemicu */
#myImg {
  border-radius: 5px;
  cursor: pointer;
  transition: 0.3s;
}

#myImg:hover {
  opacity: 0.7;
}
```

### code snipet 3

Styling CSS untuk latar belakang *overlay* modal, tata letak gambar di tengah layar, dan area *caption*.

```css
/* Latar belakang Modal (Overlay) */
.modal {
  display: none; /* Disembunyikan secara default */
  position: fixed;
  z-index: 1000;
  padding-top: 100px;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  overflow: auto; /* Mengaktifkan scroll jika layar terlalu kecil */
  background-color: rgba(0, 0, 0, 0.9);
}

/* Konten Modal (Gambar) */
.modal-content {
  margin: auto;
  display: block;
  width: 80%;
  max-width: 700px;
}

/* Keterangan Gambar */
#caption {
  margin: auto;
  display: block;
  width: 80%;
  max-width: 700px;
  text-align: center;
  color: #ccc;
  padding: 10px 0;
  height: 150px;
}
```

### code snipet 4

Penambahan animasi *zoom-in* menggunakan CSS `@keyframes`, styling tombol tutup (`×`), serta aturan *media query* agar tampilan tetap rapi pada perangkat seluler.

```css
/* Animasi Zoom */
.modal-content, #caption {
  animation-name: zoom;
  animation-duration: 0.6s;
}

@keyframes zoom {
  from { transform: scale(0); }
  to { transform: scale(1); }
}

/* Tombol Tutup */
.close {
  position: absolute;
  top: 15px;
  right: 35px;
  color: #f1f1f1;
  font-size: 40px;
  font-weight: bold;
  transition: 0.3s;
}

.close:hover,
.close:focus {
  color: #bbb;
  text-decoration: none;
  cursor: pointer;
}

/* Responsivitas untuk layar di bawah 700px */
@media only screen and (max-width: 700px) {
  .modal-content {
    width: 100%;
  }
}
```

### code snipet 5

Skrip JavaScript untuk menghubungkan interaksi klik pada gambar *thumbnail* agar membuka modal dan tombol tutup agar menyembunyikan modal kembali.

```javascript
// Mengambil elemen modal
var modal = document.getElementById("myModal");

// Mengambil elemen gambar dan memasukkannya ke dalam modal
var img = document.getElementById("myImg");
var modalImg = document.getElementById("img01");
var captionText = document.getElementById("caption");

img.onclick = function() {
  modal.style.display = "block";
  modalImg.src = this.src;
  captionText.innerHTML = this.alt;
}

// Mengambil elemen <span> untuk menutup modal
var span = document.getElementsByClassName("close")[0];

// Menutup modal saat tombol (x) diklik
span.onclick = function() {
  modal.style.display = "none";
}

// Opsional: Menutup modal saat area luar gambar diklik
modal.onclick = function(event) {
  if (event.target == modal) {
    modal.style.display = "none";
  }
}
```

## Compability

Tabel berikut menunjukkan tingkat kompatibilitas fitur-fitur CSS utama (`position: fixed`, `rgba()`, `@keyframes`, dan `transition`) yang digunakan dalam CSS Image Modal pada berbagai peramban web modern:

| Fitur CSS | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `position: fixed` | Versi 1+ | Versi 1+ | Versi 1+ | Versi 12+ | Versi 7+ |
| `rgba()` | Versi 1+ | Versi 3+ | Versi 3.1+ | Versi 12+ | Versi 10+ |
| `transition` | Versi 26+ | Versi 16+ | Versi 9+ | Versi 12+ | Versi 12.1+ |
| `@keyframes` / `animation` | Versi 43+ | Versi 16+ | Versi 9+ | Versi 12+ | Versi 30+ |
| `@media` queries | Versi 1+ | Versi 3.5+ | Versi 3+ | Versi 12+ | Versi 9+ |

## Reference

- W3Schools. (n.d.). *How To Create a Modal Image*. W3Schools Online Web Tutorials. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/howto/howto_css_modal_images.asp
