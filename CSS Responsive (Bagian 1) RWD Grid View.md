---
date: 2026-12-28T08:21:00+07:00
title: "CSS Responsive (Bagian 1) RWD Grid View"
group: CSS
sorts: 99
terms: "programing"
owner: Aulia Destyanazta Khairunnisa
description: "RWD Grid View sebuah pembagian halaman menjadi kolom flsibel agar konten rapi"
---

# RWD Grid View

## General

Grid view artinya halaman dibagi menjadi baris dan kolom, supaya isinya mudah diatur. Grid yang responsif biasanya punya 6 atau 12 kolom, yang melebar dan menyempit mengikuti ukuran browser.

## Attribute

| Nama | Pengertian |
|---|---|
| `box-sizing: border-box` | Padding dan border ikut dihitung dalam lebar elemen |
| `display: grid` | Menjadikan elemen sebagai grid |
| `grid-template-columns` | Mengatur jumlah dan lebar kolom |
| `grid-template-areas` | Memberi nama susunan area |
| `grid-area` | Menentukan elemen menempati area mana |
| `gap` | Jarak antar kotak |

## Example

### Code Snippet 1: Mengatur box-sizing

```css
* {
  box-sizing: border-box;
}
```

**Penjelasan**

Berlaku untuk semua elemen, supaya hitungan lebarnya tidak meleset.

### Code Snippet 2: Grid 3 kolom

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}
```

**Penjelasan**

`1fr` artinya satu bagian ruang. Jadi ketiga kolom sama lebar.

### Code Snippet 3: Grid 12 kolom

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
}
.menu { grid-column: span 3; }
.isi  { grid-column: span 9; }
```

**Penjelasan**

Menu memakai 3 dari 12 kolom, isi memakai 9 kolom.

### Code Snippet 4: Jarak antar kotak

```css
.grid {
  display: grid;
  gap: 10px;
}
```

**Penjelasan**

Memberi jarak 10px antar kotak.

### Code Snippet 5: Susunan memakai nama area

```css
.grid {
  display: grid;
  grid-template-areas:
    'header header'
    'menu   main';
}
.header { grid-area: header; }
.menu   { grid-area: menu; }
.main   { grid-area: main; }
```

**Penjelasan**

Header memenuhi baris atas, sedangkan menu dan isi berdampingan di bawahnya.

## Security and Privacy

- Menyusun ulang tampilan dengan grid tidak menghapus data. Data rahasia jangan ditaruh di halaman.

## Technical Summary

- Urutan tampilan bisa diubah lewat CSS tanpa mengubah HTML.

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

- W3Schools. (n.d.). *RWD Grid View*. https://www.w3schools.com/css/css_rwd_grid.asp

---
