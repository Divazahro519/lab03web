# Praktikum 3: Membuat List, Tabel dan Form

## Tujuan
1. Mahasiswa mampu memahami struktur dasar pembuatan List. 
2. Mahasiswa mampu memahami struktur dasar pembuatan Tabel. 
3. Mahasiswa mampu memahami Tag-tag dasar pembuatan Form 
4. Mahasiswa mampu membuat dokumen HTML yang lebih komplek. 
5. Mahasiswa mampu mengimplementasikan penggunaan CSS pada List, Table dan Form

## Pertanyaan dan Tugas
1. Buatlah form yang menampilkan **dropdown** menu dna **listbox** dengan multiple selection
from ini merupakan form pemesanan tiket wisata 
### Struktur projek
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Form Pemesanan Tiket Wisata</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #fdf6ec;
      padding: 20px;
    }

    h1 {
      text-align: center;
      color: #f1ff76;
    }

    form {
      width: 400px;
      margin: auto;
      border: 1px solid #77ff77;
      padding: 15px;
      border-radius: 5px;
      background-color: #fff;
    }

    label {
      display: inline-block;
      width: 120px;
      margin-bottom: 6px;
    }

    input[type="text"],
    select,
    textarea {
      width: 200px;
      border: 1px solid #77ff77;
      padding: 4px;
    }

    input[type="submit"] {
      background-color: #94fffd;
      color: white;
      border: none;
      padding: 6px 12px;
      cursor: pointer;
    }

    input[type="submit"]:hover {
      background-color: #0051b3;
    }
  </style>
</head>
<body>
  <h1>Form Pemesanan Tiket Wisata</h1>

  <form action="proses.php" method="post">
    <p>
      <label for="nama">Nama</label>
      <input type="text" id="nama" name="nama">
    </p>

    <p>
      <label for="destinasi">Destinasi</label>
      <select id="destinasi" name="destinasi">
        <option value="">-- Pilih --</option>
        <option value="bali">Bali</option>
        <option value="bromo">Bromo</option>
        <option value="dieng">Dieng</option>
      </select>
    </p>

    <p>
      <label for="paket">Paket</label>
      <select id="paket" name="paket[]" multiple size="3">
        <option value="1hari">1 Hari</option>
        <option value="2hari1malam">2 Hari 1 Malam</option>
        <option value="3hari2malam">Keluarga</option>
      </select>
    </p>

    <p>
      <label for="alamat">Alamat</label>
      <textarea id="alamat" name="alamat" rows="3" cols="20"></textarea>
    </p>

    <p>
      <input type="submit" value="Pesan">
    </p>
  </form>

</body>
</html>
```

### Hasil projek
<img src="/tiket.png" width="300">

## Praktikum
### Membuat Ordered LIst
Membuat dokumen HTML seperti berikut
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Lanjutan</title>
</head>
<body>
    <header>
        <h1>Membuat List</h1>
    </header>
</body>    
</html>
```

Selanjtnya tambahkan kode untuk membuat Ordered List
```html
<selection id="order-list">
    <h2>Ordered List</h2>
    <ol>
        <li>Pemrograman Web</li>
        <li>Sistem Informasi</li>
        <li>Basis Dara 2</li>
    </ol>
</selection>
```
Buka browser untuk melihat hasilnya
<img src="/output1.png" width="400">

kemudian tambahkan kode untuk membuat Unordered List
```html
<selection id="unorder-list">
    <h2>Unordered List</h2>
    <ul type="square">
        <li>Jaringan Komuter</li>
        <li>Struktur Data</li>
        <li>Algoritma &amp; Pemrograman</li>
    </ul>
</selection>
```
Refresh browser untuk melihat hasilnya
<img src="/output2.png" width="300">

Setelah itu tambahkan kode untuk membuat description list setelah deklarasi unorder-list
```html
<section id="unorder-list">
    <h2>Deskription List</h2>
    <dl>
        <dt>Fakultas Teknik</dt>
        <dd>Teknik Industri</dd>
        <dd>Teknik Informatika</dd>
        <dd>Teknik lingkungan</dd>
        <dt>Fakultas Ekonomi dan Bisnis</dt>
        <dd>Akuntansi</dd>
        <dd>Manajemen</dd>
        <dd>Bisnis Digitas</dl>
    </dl>
</section>
```
Refresh kembali browser untuk melihat hasilnya
<img src="/output3.png" width="400">

### Membuat Tabel
membuat file dengan nama lab3_tabel.html seperti berikut
```html
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>HTML Lanjutan</title> 
</head> 
<body> 
    <header> 
        <h1>Membuat Table</h1> 
    </header> 
</body> 
</html>
```
```html
<table border="1" cellpadding="4" cellspacing="0"> 
    <thead> 
        <tr> 
            <th>No.</th> 
            <th>Fakultas</th> 
            <th>Program Studi</th> 
        </tr> 
    </thead> 
    <tbody> 
        <tr> 
            <td>1.</td> 
            <td>Teknik</td> 
            <td>Teknik Informatika</td> 
        </tr> 
        <tr> 
            <td>2.</td> 
            <td>Teknik</td>
            <td>Teknik Industri</td> 
        </tr> 
        <tr> 
            <td>3.</td> 
            <td>Teknik</td>
            <td>Teknik Lingkungan</td> 
        </tr> 
    </tbody> 
</table> 
```
Buka browser untuk melihat hasilnya
<img src="/tabel.png" width="300">

### Menggabungkan Sel Data
Menggabungkan sel data menggunakan atribut rowspan(secara vertikal) dan colspan(secara horizontal)
```html
<table border="1" cellpadding="6" cellspacing="0"> 
    <thead> 
        <tr> 
            <th>No.</th> 
            <th>Fakultas</th> 
            <th>Program Studi</th> 
        </tr> 
    </thead> 
    <tbody> 
        <tr> 
            <td>1.</td> 
            <td rowspan="3">Teknik</td> 
            <td>Teknik Informatika</td> 
        </tr> 
        <tr> 
            <td>2.</td> 
            <td>Teknik Industri</td> 
        </tr> 
        <tr> 
            <td>3.</td> 
            <td>Teknik Lingkungan</td> 
        </tr> 
    </tbody> 
</table> 
```
Refresh untuk melihat hasilnya
<img src="/tabel2.png" width="300">

### Membuat Form
Buatlah file baru dengan nama lab3_form.html seperti berikut
```html
<!DOCTYPE html> 
<html lang="en"> 
<head> 
    <meta charset="UTF-8"> 
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 
    <title>HTML Lanjutan</title> 
</head> 
<body> 
    <header> 
        <h1>Membuat Form</h1> 
    </header> 
</body> 
</html>
```
Kemudian tambahkan kode untuk membuat tabel sederhana seperti berikut
```html
<form action="proses.php" method="post"> 
    <fieldset> 
        <legend>Data Pelanggan</legend> 
        <p> 
            <label for="nama">Nama</label> 
            <input type="text" id="nama" name="nama"> 
        </p> 
        <p> 
            <label for="alamat">Alamat</label> 
            <textarea id="alamat" name="alamat" cols="20" rows="3"></textarea> 
        </p> 
        <p> 
            <label>Jenis Kelamin</label> 
            <input id="jk_l" type="radio" name="kelamin" value="L" /><label 
for="jk_l">Laki-laki</label>  
            <input id="jk_p" type="radio" name="kelamin" value="P" /><label 
for="jk_p">Perempuan</label> 
</p> 
<p><input type="submit" value="Login"></p> 
</fieldset> 
</form> 
```
Buka browser untuk melihat hasilnya
<img src="/form1.png" width="300">

### Menambahkan Style pada Form
```css
 form p > label { 
        display: inline-block; 
        width: 100px; 
    } 
    form input[type="text"], form textarea { 
        border: 1px solid #197a43; 
    } 
    form input[type="submit"] { 
        border: 1px solid #197a43; 
        background-color: #197a43; 
        color: #ffffff; 
        font-weight: bold; 
        padding: 5px 15px; 
    } 
```
Refresh browser untuk melihat hasilnya
<img src="/form2.png" width="300">
