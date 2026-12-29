---
date: 2026-12-28 01:49:00 +0700
title: CSS Transition Timing
group: CSS
sorts: 32
terms: Programming
owner: Tazkiya Laila Ramadhani
description: Penjelasan Transition Timing
---

## General
Timing function mengatur pola kecepatan transition.

## Attribute
- transition-timing-function
- transition-delay

## Example
### Code Snippet 1
```css
.a { transition: width 2s; transition-timing-function: ease; }
```

### Code Snippet 2
```css
.b { transition: width 2s; transition-timing-function: linear; }
```

### Code Snippet 3
```css
.c { transition: width 2s; transition-timing-function: ease-in; }
```

### Code Snippet 4
```css
.d { transition: width 2s; transition-timing-function: ease-out; }
```

### Code Snippet 5
```css
.e { transition: width 2s; transition-timing-function: ease-in-out; }
```

## Security and Privacy
Tidak ada dampak data pribadi. Hindari kedipan cepat dan hormati prefers-reduced-motion.

## Technical Summary
Timing function mengatur pola kecepatan.

## Specifications
Tidak ada spesifikasi khusus.

## Compatibility
| Teknologi | Status |
| --- | --- |
| Chrome, Edge, Firefox, Safari modern | Didukung |
| JavaScript | Bisa membaca event transition/animation |

## Reference
https://www.w3schools.com/css/css3_transitions_timing.asp
