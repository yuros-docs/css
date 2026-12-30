---
date: 2026-12-27 08:56:00 +0700
title: CSS Animation Properties
group: CSS
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan CSS Animation Properties
---

## General
Properti animasi mengatur pengulangan, arah, dan kondisi animasi. Contoh, memakai @keyframes warna.

## Attribute
- animation-iteration-count
- animation-direction
- animation-fill-mode
- animation-play-state

## Example
### Code Snippet 1
```css
.a { animation: warna 2s; animation-iteration-count: 3; }
```

### Code Snippet 2
```css
.b { animation: warna 2s infinite; }
```

### Code Snippet 3
```css
.c { animation: warna 2s; animation-direction: reverse; }
```

### Code Snippet 4
```css
.d { animation: warna 2s; animation-fill-mode: forwards; }
```

### Code Snippet 5
```css
.e:hover { animation-play-state: paused; }
```

## Security and Privacy
Tidak ada dampak data pribadi. Hindari kedipan cepat dan hormati prefers-reduced-motion.

## Technical Summary
Properti animasi mengatur pengulangan, arah, dan kondisi animasi. Contoh, memakai @keyframes warna.

## Specifications
Tidak ada spesifikasi khusus.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Chrome, Edge, Firefox, Safari modern | Didukung |
| JavaScript | Bisa membaca event transition/animation |

## Reference
https://www.w3schools.com/css/css3_animations_properties.asp
