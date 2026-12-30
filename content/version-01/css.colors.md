---
date: 2026-12-28t09:00:00+07:00
title: "CSS Colors"
group: "CSS"
sorts: 59
terms: "markup language"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Colors (advanced)"
---

## General
### CSS Colors
- CSS Colors yaitu warna di CSS yang bisa ditulis dengan nama warna (HEX, RGB, HSL, RGBA atau HSLA)
  
### CSS Color Keywords
- Untuk membaca data file sebagai byte. `read()` yaitu untuk mengembalikan -1 jika data sudah habis


## Attribute
`color`: Warna teks
`background-color`: Warna latar
`background-image`: Tempat menaruh gradient

## Example

### CSS Colors 
#### Code Snipet 1: Nama warna
```
<p style="color: tomato">Tomato</p>
```
#### Code Snipet 2: HEX
```
<p style="color: #ff6347">HEX</p>
```
#### Code Snipet 3: RGB
```

```
#### Code Snipet 4: HSL
```
<p style="color: hsl(9, 100%, 64%)">HSL</p>
```
#### Code Snipet 5: RGBA (warna transparan)
```
<p style="background-color: rgba(255, 99, 71, 0.5)">Transparan 50%</p>
```
### CSS Color Keywords
#### Code Snipet 1: `transparent`
```
<div style="background-color: transparent; border: 2px solid black">Latar transparan</div>
```
#### Code Snipet 2: `current color` di border
```
<div style="color: blue; border: 5px solid currentcolor">Biru</div>
```
#### Code Snipet 3: `current color` di bayangan
```
<div style="color: green; box-shadow: 0 0 15px currentcolor">Hijau</div>
```
#### Code Snipet 4: `inherit` di warna
```
<div style="color: purple"><a href="#" style="color: inherit">Tautan ungu</a></div>
```
#### Code Snipet 5: `inherit` di border
```
<div style="border: 2px solid red"><span style="border: inherit">Ikut induk</span></div>
```
## Security and Privacy
- Tidak ada dampak keamanan yang cukup signifikan dari contoh di atas. Untuk mempermudah membaca, pastikan kontras teks cukup.

## Technical Summary

## Spesifications
- Bahasa: CSS


## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Browser | Mendukung| 
| Internet Explorer | Tidak mendukung Conic Gradient | 


## Reference
- W3Schools. (n.d.). CSS colors. https://www.w3schools.com/css/css_colors.asp
- W3Schools. (n.d.). CSS color keywords. https://www.w3schools.com/css/css_colors_keywords.asp



