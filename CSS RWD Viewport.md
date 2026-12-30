---
date: 2026-12-28T08:21:00+07:00
title: "CSS Responsive (Bagian 1)"
group: CSS
sorts: 98
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "RWD Viewport sebuah pengaturan agar skala halaman di HP tidak terlalu kecil "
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
