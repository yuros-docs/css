| Properti | Nilai |
| :--- | :--- |
| date | 2026-12-24T09:00:00+07:00 |
| title |CSS multiple backgrounds, size, origin, clip |
| group | 3C |
| sorts | 6 |
| terms |  programming |
| owner | Sabrina Aulia Hafazah |
| description | Penjelasan CSS |


## General

CSS Background Properties merupakan sekumpulan properti dalam Cascading Style Sheets (CSS) yang digunakan untuk mengatur tampilan latar belakang suatu elemen pada halaman web.

Properti ini memungkinkan kita untuk menambahkan beberapa gambar latar belakang sekaligus, mengatur ukuran gambar, menentukan area penempatan gambar, serta mengontrol batas tampilan latar belakang.

Terdapat empat pembahasan utama dalam dokumentasi ini:

-Multiple Backgrounds: Fitur yang memungkinkan penggunaan lebih dari satu gambar latar belakang pada satu elemen.

-Background Size: Properti untuk mengatur ukuran gambar latar belakang.

-Background Origin: Properti untuk menentukan area acuan penempatan gambar latar belakang.

-Background Clip: Properti untuk menentukan sejauh mana latar belakang ditampilkan dalam suatu elemen.

## Attribute

**1. Multiple Backgrounds**, Multiple Backgrounds merupakan fitur CSS yang memungkinkan suatu elemen memiliki lebih dari satu gambar latar belakang secara bersamaan.

Atribut utama:

-background-image: Menentukan satu atau beberapa gambar latar belakang.

-background-position: Mengatur posisi setiap gambar latar belakang.

-background-repeat: Mengatur apakah gambar latar belakang akan diulang atau tidak.

-background: Properti singkat (shorthand) untuk mengatur beberapa properti latar belakang sekaligus.

**2. Background Size**, background-size merupakan properti CSS yang digunakan untuk menentukan ukuran gambar latar belakang suatu elemen.

Nilai yang dapat digunakan:

-auto: Menampilkan gambar sesuai ukuran aslinya.

-cover: Mengubah ukuran gambar agar seluruh area elemen tertutupi.

-contain: Mengubah ukuran gambar agar seluruh gambar dapat terlihat di dalam area elemen.

-length: Menentukan ukuran gambar menggunakan satuan tertentu, seperti piksel (px).

-percentage: Menentukan ukuran gambar berdasarkan persentase dari area elemen.

**3. Background Origin**, background-origin merupakan properti CSS yang digunakan untuk menentukan area acuan penempatan gambar latar belakang.

Nilai yang dapat digunakan:

-border-box: Gambar diposisikan dengan mengacu pada area batas luar elemen (border).

-padding-box: Gambar diposisikan dengan mengacu pada area padding. Nilai ini merupakan pengaturan bawaan (default).

-content-box: Gambar diposisikan dengan mengacu pada area konten elemen.

**4. Background Clip**, background-clip merupakan properti CSS yang digunakan untuk menentukan batas area tempat latar belakang ditampilkan.

Nilai yang dapat digunakan:

-border-box: Latar belakang ditampilkan hingga ke area border. Nilai ini merupakan pengaturan bawaan (default).

-padding-box: Latar belakang ditampilkan hingga ke bagian dalam border.

-content-box: Latar belakang hanya ditampilkan pada area konten.

## Example

Conain of example of code

###  code snipet 1 -- multiple backgrounds image 

      #example1 {
        
        background-image: url(img_flwr.gif), url(paper.gif);
        
        background-position: right bottom, left top;
        
        background-repeat: no-repeat, repeat;
      
      }

###  code snipet 2 -- backgroud size dengan piksel 

    #div1 {
      
      background-image: url(img_flower.jpg);
  
      background-position: right top;
  
      background-repeat: no-repeat;
  
      background-size: 100px 80px;

    }


###  code snipet 3 -- background origin 

    #div1 {
  
      border: 2px solid black;
      
      padding: 35px;
 
      background-image: url(img_flwr.gif);
  
      background-repeat: no-repeat;
  
      background-origin: padding-box;

    }

###  code snipet 4 -- background clip 

    #div1 {
  
      border: 5px dotted black;
  
      padding: 35px;
  
      background-image: url(paper.gif);
  
      background-clip: border-box;

###  code snipet 5 -- background clip dengan backround warna (kombinasi) 

    #div1 {
      
      border: 5px dotted black;
  
      padding: 35px;
 
      background-color: lightblue;
  
      background-clip: border-box;

    }

  #div2 {
  
    border: 5px dotted black;
  
    padding: 35px;
  
    background-color: lightblue;
  
    background-clip: padding-box;

  }

  #div3 {
  
    border: 5px dotted black;
  
    padding: 35px;
  
    background-color: lightblue;
  
    background-clip: content-box;

  }

## Security and Privacy

-Sumber Gambar Eksternal: gambar latar belakang yang diambil dari URL eksternal dapat mengirimkan informasi permintaan, termasuk alamat IP pengguna, kepada server penyedia gambar.

-Sumber Daya Terpercaya: gunakan gambar dari sumber yang terpercaya untuk mengurangi risiko pemuatan sumber daya yang tidak diinginkan.

-Privasi: Hindari memasukkan informasi rahasia atau data pribadi ke dalam gambar latar belakang.

-Performa dan Keandalan: gunakan gambar yang telah dioptimalkan dan layanan penyimpanan yang terpercaya agar tidak membebani proses pemuatan halaman web.

## Technical Summary

-background image - menambahkan satu atau beberapa gambar latar belakang 

-background position - mengatur posisi gambar latar belakang 

-background repeat -mengatur pengulangan gambar latar belakang

-background size - menentukan area acuan penempatan ggambar

-background clip - menentukan batas area tampilan latar belakang

-background - menggabungkan beberapa pengaturan background dalam satu deklarasi 

## Spesifications

-Teknologi: cascading Style Sheets (CSS).

-Jenis Bahasa: bahasa stylesheet.

-Properti Utama: background-image, background-size, background-origin, dan background-clip.

-Format Gambar: mendukung format gambar web seperti JPEG, PNG, GIF, SVG, dan WebP.

-Satuan Pengukuran: piksel (px), persentase (%), dan satuan panjang CSS lainnya.

-Implementasi: dapat ditulis di dalam file stylesheet CSS maupun elemen style pada HTML.

-Fungsi Utama: mengatur lapisan, posisi, ukuran, dan batas tampilan gambar atau warna latar belakang.

## Compability

| Properti | Chrome | Firefox | Safari | Edge |
| :--- | :--- | :--- | :--- | :--- |
| Multiple Backgrounds | Didukung | Didukung | Didukung | Didukung |
| Background Size | Didukung | Didukung | Didukung | Didukung |
| Background Origin | Didukung | Didukung | Didukung | Didukung |
| Background Clip | Didukung | Didukung | Didukung | Didukung |

## Reference

- W3Schools. (n.d.). CSS multiple backgrounds. https://www.w3schools.com/css/css3_backgrounds.asp

- W3Schools. (n.d.). CSS background size. https://www.w3schools.com/css/css3_background_size.asp

- W3Schools. (n.d.). CSS background origin. https://www.w3schools.com/css/css3_background_origin.asp

- W3Schools. (n.d.). CSS background clip. https://www.w3schools.com/css/css3_background_clip.asp
