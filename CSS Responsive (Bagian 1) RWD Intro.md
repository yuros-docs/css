---
date: 2026-12-28T08:21:00+07:00
title: "CSS Responsive (Bagian 1) : RWD Intro"
group: CSS
sorts: 97
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "RWD Intro(Responsive Web Design) sebuah tehnik agar tampilan web otomatis rapih di berbagai ukuran layar
---

# RWD Intro

## General

RWD (Responsive Web Design) adalah cara membuat halaman web supaya tetap bagus dan enak dipakai di komputer, tablet, maupun HP. Caranya cukup memakai HTML dan CSS, dengan mengubah ukuran, menyembunyikan, atau memindahkan isi halaman.

## Attribute

| Nama | Pengertian |
|---|---|
| `width` | Mengatur lebar elemen |
| `max-width` | Batas lebar paling besar |
| `height: auto` | Tinggi mengikuti lebar |
| `vw` | Satuan yang mengikuti lebar layar |
| `display: flex` | Menyusun elemen secara fleksibel |

## Example

### Code Snippet 1: Lebar memakai persen

```css
.kotak {
  width: 80%;
}
```

**Penjelasan**

Lebar kotak selalu 80% dari wadahnya, jadi ikut mengecil di layar kecil.

### Code Snippet 2: Gambar responsif

```css
img {
  max-width: 100%;
  height: auto;
}
```

**Penjelasan**

Gambar mengecil kalau layarnya sempit, tapi tidak melebar melebihi ukuran aslinya.

### Code Snippet 3: Ukuran teks mengikuti layar

```html
<h1 style="font-size: 8vw">Halo</h1>
```

**Penjelasan**

`8vw` artinya 8% dari lebar layar. Makin lebar layarnya, makin besar tulisannya.

### Code Snippet 4: Membatasi lebar halaman

```css
.wadah {
  max-width: 900px;
  margin: auto;
}
```

**Penjelasan**

Halaman paling lebar 900px dan berada di tengah.

### Code Snippet 5: Kotak yang bisa turun baris

```css
.baris {
  display: flex;
  flex-wrap: wrap;
}
.baris > div {
  flex: 1 1 200px;
}
```

**Penjelasan**

Kotak berjejer ke samping. Kalau tempatnya tidak cukup, kotak turun ke baris berikutnya.

## Security and Privacy

- Jangan menganggap isi yang disembunyikan dengan CSS itu aman. Isinya tetap bisa dilihat di kode halaman.

## Technical Summary

- RWD bukan program dan tidak wajib memakai JavaScript.
- Isi penting sebaiknya tetap ada di layar kecil.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Intro*. https://www.w3schools.com/css/css_rwd_intro.asp

---

# RWD Viewport

## General

Viewport adalah bagian halaman web yang terlihat di layar. Ukurannya berbeda-beda, di HP jauh lebih kecil daripada di komputer. Kita mengaturnya dengan tag `meta` di dalam `<head>`.

## Attribute

| Nama | Pengertian |
|---|---|
| `name="viewport"` | Menandai bahwa tag `meta` ini untuk viewport |
| `width=device-width` | Lebar halaman mengikuti lebar layar perangkat |
| `initial-scale=1.0` | Perbesaran awal saat halaman dibuka |

## Example

### Code Snippet 1: Tag viewport dasar

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Penjelasan**

Ini baris yang sebaiknya ada di setiap halaman web.

### Code Snippet 2: Meletakkan di dalam head

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
  <p>Halo</p>
</body>
</html>
```

**Penjelasan**

Tag viewport ditulis di bagian `<head>`, bukan di `<body>`.

### Code Snippet 3: Gambar tidak keluar layar

```html
<img src="foto.jpg" alt="Foto" style="max-width: 100%; height: auto;">
```

**Penjelasan**

Pengguna tidak perlu menggeser ke samping untuk melihat seluruh gambar. Siapkan file `foto.jpg` di folder yang sama.

### Code Snippet 4: Hindari lebar tetap

```css
/* kurang baik */
.kotak { width: 1000px; }

/* lebih baik */
.kotak { width: 100%; }
```

**Penjelasan**

Lebar 1000px tidak muat di layar HP, sedangkan 100% selalu muat.

### Code Snippet 5: Tinggi mengikuti layar

```css
.sampul {
  height: 100vh;
}
```

**Penjelasan**

`100vh` artinya setinggi viewport. Cocok untuk bagian sampul halaman.

## Security and Privacy

- Jangan mematikan fitur zoom, karena sebagian orang perlu memperbesar tulisan.

## Technical Summary

- Tanpa tag viewport, browser HP biasanya menampilkan halaman seperti di komputer, sehingga terlihat kecil.

## Specifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML dan CSS |
| Cara mencoba | Simpan sebagai file `.html`, lalu buka di browser |

## Compatibility

| Browser | Dukungan |
|---|---|
| Chrome, Edge, Firefox, Safari versi modern | Didukung |
| Internet Explorer lama | Sebagian atau tidak didukung |

## Reference

- W3Schools. (n.d.). *RWD Viewport*. https://www.w3schools.com/css/css_rwd_viewport.asp

---
