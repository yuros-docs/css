---
date: 2026-12-27 08:20:00 +0700
title: CSS Animations
group: CSS
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan CSS Animations
---

## General
Animation memakai @keyframes untuk membuat gerakan bertahap.

## Attribute
- @keyframes
- animation-name
- animation-duration

## Example
### Code Snippet 1
```css
@keyframes warna { from { color: red; } to { color: blue; } }
```

### Code Snippet 2
```css}
.a { animatin-name: warna; animation-duration: 3s; } }
```

### Code Snippet 3
```css
@keyframes geser { from { left: 0; } to { left: 200px; } }
```

### Code Snippet 4
```css
.b { position: relative; animation: geser 2s; }
```

### Code Snippet 5
```css
@keyframes pudar { 0% { opacity: 0; } 100% { opacity: 1; } }  .c { animation: pudar 1s; }
```

## Security and Privacy
Tidak ada dampak data pribadi. Hindari kedipan cepat dan hormati prefers-reduced-motion.

## Technical Summary
Animation memakai @keyframes untuk membuat gerakan bertahap.

## Specifications
Tidak ada spesifikasi khusus.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Chrome, Edge, Firefox, Safari modern | Didukung |
| JavaScript | Bisa membaca event transition/animation |

## Reference
https://www.w3schools.com/css/css3_animations.asp
