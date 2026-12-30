---
date: 2026-12-28 01:56:00 +0700
title: CSS Transition
group: CSS
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan CSS Transition
---

## General
Transition membuat perubahan nilai CSS terjadi secara halus.

## Attribute
- transition-property
- transition-duration
- transition-delay

## Example
### Code Snippet 1
```css
.a { transition: width 1s; } .a:hover { width: 200px; }
```

### Code Snippet 2
```css
.a { transition: width 1s; } .a:hover { width: 200px; }
```

### Code Snippet 3
```css
.c { transition: opacity 0.5s; } .c:hover { opacity: 0.5; }
```

### Code Snippet 4
```css
.d { transition: width 1s, height 1s; }
```

### Code Snippet 5
```css
.d { transition: width 1s, height 1s; }
```

## Security and Privacy
Tidak ada dampak data pribadi. Hindari kedipan cepat dan hormati prefers-reduced-motion.

## Technical Summary
Transition membuat perubahan nilai CSS terjadi secara halus.

## Specifications
Tidak ada spesifikasi khusus.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Chrome, Edge, Firefox, Safari modern | Didukung |
| JavaScript | Bisa membaca event transition/animation |

## Reference
https://www.w3schools.com/css/css3_transitions.asp
