---
date: 2026-12-27T22:00:00+07:00
title: "CSS Selectors, Comments, Errors"
group: "CSS"
sorts: 5
terms: "Markup Language" 
owner: Aulia Hersyafira Harahap 
description: "Penjelasan singkat mengenai CSS Selectors (Selectors, Grouping Selectors), CSS Comments, CSS Errors" 
---

## General
CSS adalah bahasa stylesheet yang digunakan untuk mengatur tampilan dan tata letak elemen pada halaman web. Selectors adalah pola yang digunakan untuk memilih elemen HTML mana yang ingin diberi gaya, seperti pemilih elemen, ID, class, atau universal selector. Grouping Selectors adalah cara menggabungkan beberapa selector dengan koma agar berbagi deklarasi gaya yang sama sehingga kode lebih ringkas. Comments adalah teks di dalam file CSS yang diabaikan oleh browser dan berguna untuk memberi catatan penjelasan atau menonaktifkan aturan sementara. Errors pada CSS umumnya terjadi karena kesalahan sintaks, tanda baca yang hilang, atau properti maupun nilai yang tidak dikenali sehingga aturan terkait gagal diterapkan. 

## Attribute
Cakupan materi pada CSS ini meliputi Selectors, Grouping Selectors, Comments, dan Errors. Format keluaran utamanya adalah rendering visual elemen HTML pada browser. Penulisan aturan CSS menggunakan pasangan properti dan nilai di dalam kurung kurawal {} dengan pemisah titik koma (;), serta umumnya bersifat case-insensitive pada nama properti standar meskipun nama class atau ID dapat sensitif terhadap penulisan.

## Example

1. Contoh Element, ID, dan class selector
```
p {
  text-align: center;
  color: red;
}

#para1 {
  text-align: center;
  color: red;
}

.center {
  text-align: center;
  color: red;
}
```  
2. Contoh Element dengan class tertentu
```
/* Hanya elemen <p> dengan class="center" */
p.center {
  text-align: center;
  color: red;
}
```   
3. Contoh Universal dan grouping selector
```
* {
  text-align: center;
  color: blue;
}

h1, h2, p {
  text-align: center;
  color: red;
}
```
4. Contoh Comments
```
/* Komentar satu baris */
p {
  color: red; /* Mengatur warna teks menjadi merah */
}

/* Komentar
   banyak baris */
```
5. Contoh kesalahan CSS
```
/* Kode di bawah ini sengaja dibuat salah */
.bad {
  color: red              /* titik koma hilang */
  background-color: yellow;
}

.bad {
  colr: blue;             /* nama property salah */
  width: -100px;          /* value tidak valid */
}

.bad {
  color:: blue;           /* titik dua berlebih */
}

.bad {
  padding: 20px;          /* kurung kurawal tidak ditutup */
```

## Security and Privacy 
Topik dasar ini tidak memproses kredensial, sesi autentikasi, atau data pribadi secara langsung. Meski demikian, hindari menuliskan informasi sensitif seperti URL internal, token, atau catatan rahasia di dalam komentar CSS karena file stylesheet dapat diakses publik di sisi klien.

## Technical Summary 
Secara teknis, browser mengurai berkas CSS secara berurutan dan mencocokkan selector terhadap pohon DOM sebelum menghitung gaya akhir. Jika terjadi kesalahan pada sebuah deklarasi atau blok aturan, parser CSS cenderung mengabaikan bagian yang tidak valid tersebut dan melanjutkan pemrosesan aturan berikutnya, sementara komentar di dalam /* ... */ dilewati saat proses parsing.

## Specifications
Materi ini mengacu pada standar Cascading Style Sheets (CSS) yang bekerja berdampingan dengan dokumen HTML. Struktur aturan terdiri atas selector, blok deklarasi { property: value; }, pengelompokan selector berbasis koma (,), komentar blok /* ... */, serta mekanisme toleransi kesalahan (error recovery) pada parser browser.

## Compability
| Teknologi / Komponen | Tingkat  Kompatibilitas | Keterangan |
| ----- | ----- | ----- |
| Browser Desktop & Mobile (Chrome, Firefox, Safari, Edge) | tinggi | selector dasar, grouping comma, komentar blok, dan error recovery didukung luas |
| Preprocessor (Sass, Less) | tinggi | mendukung penulisan selector, grouping, dan komentar blok standar CSS |
| Bundler & Minifier (Vite, PostCSS, cssnano) | tinggi | mengompresi aturan dan menghapus komentar /* ... */ saat build produksi |
| Email Client HTML | sedang | sebagian klien email membatasi selector tertentu atau menghapus komentar di bagian <style> |


## Reference

[W3Schools. (n.d.). *CSS Selectors.*](https://www.w3schools.com/css/css_selectors.asp)

[W3Schools. (n.d.). *CSS Grouping Selectors.*](https://www.w3schools.com/css/css_selectors_grouping.asp)

[W3Schools. (n.d.). *CSS Comments.*](https://www.w3schools.com/css/css_comments.asp)

[W3Schools. (n.d.). *CSS Errors.*](https://www.w3schools.com/css/css_errors.asp)
