---
tanggal: 26 Desember 2026
judul: CSS Math Functions
kelompok: ""
jenis: 5
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan CSS Math Functions beserta contoh kode
---

#### General ####

CSS Math Functions adalah fungsi bawaan CSS yang memungkinkan kita menggunakan perhitungan matematika sebagai nilai properti CSS. Browser akan menghitung ukuran secara otomatis sehingga kita tidak perlu menghitungnya secara manual. Fitur ini sangat penting untuk membuat tata letak web yang responsif agar dapat menyesuaikan diri dengan berbagai ukuran layar.

Fungsi utama yang tersedia meliputi:

* `calc()` untuk menghitung nilai dengan operasi aritmatika.
* `max()` untuk memilih nilai terbesar (menjamin batas bawah).
* `min()` untuk memilih nilai terkecil (menjamin batas atas).
* `clamp()` untuk menjaga nilai tetap berada di antara batas minimum dan maksimum.

#### Attribute ####

* `calc(ekspresi)`: Melakukan operasi tambah (`+`), kurang (`-`), kali (`*`), dan bagi (`/`). Mendukung penggabungan satuan yang berbeda seperti `%` dengan `px` atau `vh`.
* `max(nilai1, nilai2, ...)`: Memilih nilai terbesar dari daftar nilai yang dipisahkan koma.
* `min(nilai1, nilai2, ...)`: Memilih nilai terkecil dari daftar nilai yang dipisahkan koma.
* `clamp(minimum, ideal, maksimum)`: Menggunakan nilai ideal selama berada di dalam rentang, beralih ke nilai minimum jika terlalu kecil, atau nilai maksimum jika terlalu besar.

#### Example ####

##### code snipet 1 #####
Penggunaan `calc()` untuk menghitung lebar konten secara dinamis:
```
<style>
  .konten {
    width: calc(100% - 200px);
    background-color: lightblue;
  }
</style>

<div class="konten">Ini area konten</div>

Lebar konten dihitung otomatis selebar elemen induk dikurangi `200px`.
```

##### code snipet 2 #####
Penggunaan `max()` untuk menetapkan lebar minimal tombol:
```
<style>
  .tombol {
    width: max(20%, 150px);
    padding: 10px;
  }
</style>

<button class="tombol">Daftar</button>

Lebar tombol adalah `20%` dari induk, tetapi tidak akan pernah kurang dari `150px`.
```

##### code snipet 3 #####
Penggunaan `min()` untuk gambar responsif:
```
<style>
  .foto {
    width: min(100%, 500px);
  }
</style>

<img class="foto" src="foto.jpg" alt="Foto kegiatan kampus">

Lebar gambar mengikuti induk, tetapi maksimal tetap `500px`.
```
##### code snipet 4 #####
Penggunaan `clamp()` untuk ukuran judul responsif:
```
<style>
  h1 {
    font-size: clamp(1.5rem, 4vw, 2.5rem);
  }
</style>

<h1>Selamat Datang</h1>

Ukuran huruf mengikuti lebar layar (`4vw`) dengan batas minimum `1.5rem` dan maksimum `2.5rem`.
```

##### code snipet 5 #####
Gabungan `min()` dan `calc()` untuk komponen kartu:
```
<style>
  .kartu {
    width: min(90%, 400px);
    padding: calc(10px + 1vw);
    margin: auto;
    border: 1px solid gray;
  }
</style>

<div class="kartu">Profil Mahasiswa</div>
```
Lebar kartu maksimal `400px`, sedangkan jarak dalamnya membesar mengikuti lebar layar.

#### Security and Privacy ####

* Hindari memasukkan *input* pengguna secara langsung ke dalam ekspresi `calc()`, `min()`, `max()`, atau `clamp()` tanpa sanitasi, karena manipulasi nilai dapat merusak tata letak antarmuka (*UI redressing*).
* CSS Math Functions dieksekusi sepenuhnya di sisi *client* oleh browser tanpa mengumpulkan atau mengirimkan data pribadi pengguna ke server.

#### Technical Summary ####

* Browser mengevaluasi ekspresi matematika pada tahap *computed value* dan *layout* setiap kali ukuran *viewport* atau elemen induk berubah.
* Pada operasi `+` dan `-` di dalam `calc()`, spasi wajib ditambahkan di sekitar operator agar tidak keliru dibaca sebagai tanda bilangan negatif atau bagian dari satuan.
* Penggabungan satuan relatif (`%`, `vw`, `vh`, `rem`) dengan satuan absolut (`px`) meminimalkan kebutuhan akan banyak *media query*.

#### Spesifications ####

* **CSS Values and Units Module Level 3 (W3C)**: Mendefinisikan sintaks dan perilaku dasar fungsi `calc()`.
* **CSS Values and Units Module Level 4 (W3C)**: Menambahkan fungsi perbandingan `min()`, `max()`, dan `clamp()`.

#### Compability ####

| Fungsi | Dukungan Browser Modern | Dukungan Satuan Campuran |
| ----- | ----- | ----- |
| `calc()` | Didukung penuh (Chrome, Firefox, Safari, Edge) | Ya (`%`, `px`, `vw`, `vh`, `rem`, dll.) |
| `min()`, `max()`, `clamp()` | Didukung penuh (Chrome, Firefox, Safari, Edge) | Ya (`%`, `px`, `vw`, `vh`, `rem`, dll.) |

#### Reference ####
W3Schools. (t.t.). CSS math functions. Diakses 26 Desember 2026, dari https://www.w3schools.com/css/css_math_functions.asp
