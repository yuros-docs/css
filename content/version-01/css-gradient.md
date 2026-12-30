---
date: 2026-12-28T09:00:00+07:00
title: "CSS Gradients"
group: "CSS"
sorts: 61
terms: "markup language"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh gradient pada CSS"
---

## General

### Linear Gradient
- Adalah perpindahan warna yang mengikuti garis lurus ke bawah, ke atas, kiri, kanan, atau diagonal. Minimal dua warna 

### Radial Gradient
- Yaitu perpindahan warna menyebar dari titik pusat. Sama seperti Linear Gradient, minimal dua warna dengan bentuk elips

### Conic Gradient
- Perpindahan warna yang berputar mengelilingi titik pusat, minimal warnanya seperti Linear Gradient dan Conic Gradient, yaitu 2 warna

## Attribute
`linear-gradient()`: Gradasi lurus
`radial-gradient()`: Gradasi dari pusat
`conic-gradient()`: Gradasi berputar

## Example 

### Gradient Linear
#### Code Snipet 1: dari atas ke bawah
```
<div style="height:150px; background-image: linear-gradient(red, yellow)"></div>
```
#### Code Snipet 2: dari kiri ke kanan
```
<div style="height:150px; background-image: linear-gradient(to right, red, yellow)"></div>
```
#### Code Snipet 3: diagonal
```
<div style="height:150px; background-image: linear-gradient(to bottom right, red, yellow)"></div>
```
#### Code Snipet 4: memakai sudut
```
<div style="height:150px; background-image: linear-gradient(45deg, blue, white)"></div>
```
#### Code Snipet 5: gradasi yang berulang
```
<div style="height:150px; background-image: repeating-linear-gradient(red, yellow 10%, green 20%)"></div>
```
### Gradient Radial
#### Code Snipet 1: radial sederhana
```
<div style="height:150px; background-image: radial-gradient(red, yellow, green)"></div>
```
#### Code Snipet 2: bentuk lingkaran
```
<div style="height:150px; background-image: radial-gradient(circle, red, yellow, green)"></div>
```
#### Code Snipet 3: posisi warna berbeda
```
<div style="height:150px; background-image: radial-gradient(red 5%, yellow 15%, green 60%)"></div>
```
#### Code Snipet 4: mengatur titik pusat
```
<div style="height:150px; background-image: radial-gradient(circle at 20% 30%, white, blue)"></div>
```
#### Code Snipet 5: gradasi berulang
```
<div style="height:150px; background-image: repeating-radial-gradient(red, yellow 10%, green 15%)"></div>
```
### Conic Gradient
#### Code Snipet 1: Tiga warna
```
<div style="height:150px; background-image: conic-gradient(red, yellow, green)"></div>
```
#### Code Snipet 2: Lima warna
```
<div style="height:150px; background-image: conic-gradient(red, yellow, green, blue, black)"></div>
```
#### Code Snipet 3: Dengan derajat
```
<div style="height:150px; background-image: conic-gradient(red 45deg, yellow 90deg, green 210deg)"></div>
```
#### Code Snipet 4: Sudut awal
```
<div style="height:150px; background-image: conic-gradient(from 90deg, red, yellow, green)"></div>
```
#### Code Snipet 5: Diagram lingkaran
```
<div style="width:150px; height:150px; border-radius:50%; background-image: conic-gradient(red 0deg 120deg, yellow 120deg 240deg, green 240deg 360deg)"></div>
```

## Security and Privacy
- Tidak ada dampak keamanan yang cukup signifikan dari contoh di atas. Untuk mempermudah membaca, pastikan kontras teks cukup.

## Technical Summary
- Gradient dianggap gambar, jadi tidak bisa dipakai di background-color.

## Spesifications
- Bahasa: CSS


## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Browser | Mendukung| 
| Internet Explorer | Tidak mendukung Conic Gradient | 


## Reference
- W3Schools. (n.d.). CSS gradients. https://www.w3schools.com/css/css3_gradients.asp
- W3Schools. (n.d.). CSS radial-gradient() function. https://www.w3schools.com/cssref/func_radial-gradient.php
- W3Schools. (n.d.). CSS conic gradients. https://www.w3schools.com/css/css3_gradients_conic.asp



