# **Bahasa Pemrograman PHP**

## Tentang Bahasa Pemrograman PHP

PHP merupakan salah satu bahasa Pemrograman dari sekian banyak bahasa pemograman, pada umumnya sama namun memiliki karakteristik yang berbeda-beda serta kelebihan dan kekurangan masing-masing bahasa pemograman komputer. > PHP adalah singkatan dari "PHP: Hypertext Prepocessor", yaitu bahasa pemrograman yang digunakan secara luas untuk penanganan pembuatan dan pengembangan sebuah situs web dan bisa digunakan bersamaan dengan HTML. PHP diciptakan oleh Rasmus Lerdorf pertama kali tahun 1994. Pada awalnya PHP adalah singkatan dari "Personal Home Page Tools". Selanjutnya diganti menjadi FI ("Forms Interpreter"). Sejak versi 3.0, nama bahasa ini diubah menjadi "PHP: Hypertext Prepocessor" dengan singkatannya "PHP". PHP versi terbaru adalah versi ke-5. 

### * Penulisan Program dengan Bahasa PHP
Penulisan program dengan bahasa PHP dapat dilakukan pada teks editor pada umumnya, tidak ada aplikasi teks editor yang secara khusus digunakan untuk menggunakan bahasa PHP. Sehingga dapat digunakan pada teks editor yang berfungsi untuk menulis code program. Disimpan dengan menggunakan ekstensi *.php . Program PHP dapat dijalan dengan menggunakan webserver atau dijalankan di localhost dengan menjalankan xampp terlebih dahulu, kemudian masuk ke local host web server dan masukkan nama file yang ingin dijalankan pada bar search. Berikut merupakan contoh kode php dasar :

`<?php //harus diawali dengan sintax tersebut
//menampilkan ke browser
echo "Assalamu'alaikum... " ; //echo untuk menampilkan hasil output 
?> //diakhiri dengan sintax tersebut`

### * Variabel Dalam PHP
PHP memiliki variabel yang diawali dengan tanda $. Variabel pada PHP tidak harus dideklarasikan seperti bahasa pemograman lainnya, PHP akan membaca jenis variabel dengan otomatis sesuai dengan isi yang telah dimasukkan.

`<?php
$txt = "Hello World!";
$number = 16;
echo “text : ” . $txt . “ Number: “ . $number . “<BR>”;
$d=date("l");
echo ”sekarang hari: ” . $d;
?>`

### * Lanjutan
Nahh untuk kelanjutan dari bahasa PHP pada dasarnya sama seperti bahasa pemograman lainnya. PHP memiliki dasar bahasa pemograman yang sama seperti bahasa pemograman lain, seperti : percabangan, perulangan, switch, array, dst yang membedakan hanya sintax. Anda dapat pelajari di berbagai sumber yang tersedia dengan mudah.

### * Latihan 1
Langsung ke Latihan untuk memantapkan pemahaman. Kali ini akan membuat Form Data Mahasiswa dengan menggunakan PHP dalam HTML dengan menggunakan Notepad++ dan xampp untuk menjalankan php pada webserver. Langsung saja ke tahapan pembuatan form:

1. Membuat folder dengan nama PHP pada **c:\xampp\htdocs** yang nantinya akan berisikan file-file berekstensi *.php
![Screenshot (43)](https://user-images.githubusercontent.com/62317330/84509338-21f72a00-acf6-11ea-82ae-79e4ce461046.png)

2. Menjalankan aplikasi xampp

![Screenshot (44)](https://user-images.githubusercontent.com/62317330/84509654-9cc04500-acf6-11ea-9905-380006819ded.png)

3. Memulai membuat scrip PHP pada Notepad++. Simpan file dengan nama _Form.php_ pada folder PHP yang telah dibuat. Script PHP sebagai berikut :

![Screenshot (49)](https://user-images.githubusercontent.com/62317330/84514728-11e34880-acfe-11ea-9791-11f19740a0ff.png)

![Screenshot (50)](https://user-images.githubusercontent.com/62317330/84514735-1576cf80-acfe-11ea-8693-dc37e78a64a5.png)

![Screenshot (53)](https://user-images.githubusercontent.com/62317330/84517278-a7cca280-ad01-11ea-95dd-2427398eac88.png)

![Screenshot (52)](https://user-images.githubusercontent.com/62317330/84514753-1d367400-acfe-11ea-9cd8-2eb4da380ce8.png)

Berikut merupakan gambar dari file _Form.php_ :
![Screenshot (46)](https://user-images.githubusercontent.com/62317330/84511312-e9a51b00-acf8-11ea-84a9-0abffed797f2.png)

Berikut merupakan gambar dari isi folder PHP :
![Screenshot (48)](https://user-images.githubusercontent.com/62317330/84512162-232a5600-acfa-11ea-8767-d846c3012fbf.png)

Berikut merupakan hasil running dari program php yang telah di buat : 
![Screenshot (47)](https://user-images.githubusercontent.com/62317330/84511683-7bad2380-acf9-11ea-9983-8cc3a1717536.png)

Jangan salah menuliskan link webserver yang terdiri dari nama file yang dituju. Sistem kerja dari program tersebut adalah menginputkan NIM, Nama yang tidak mengandung angka, memilih jenis kelamin, memilih program studi, kemudian submit data yang hasilnya berupa tabel dari semua data yang telah dimasukkan.

### * Latihan 2
Sama seperti latihan satu hanya saja pada latihan dua input data dan hasil output terpisah menjadi dua file yang berbeda. Langsung saja ke tahapan pembuatan program PHP : 

1. Membuat file berekstensi *.php dengan nama _formmhs.php_ yang disimpan di dalam folder PHP. File _formmhs.php_ berisi script code php khusus input data, sebagai berikut : 

![Screenshot (54)](https://user-images.githubusercontent.com/62317330/84517787-52dd5c00-ad02-11ea-9396-4ea9412c6fe4.png)

![Screenshot (55)](https://user-images.githubusercontent.com/62317330/84517794-553fb600-ad02-11ea-8ec7-54f9d95c45c1.png)

![Screenshot (56)](https://user-images.githubusercontent.com/62317330/84517805-58d33d00-ad02-11ea-843e-ca33db5621a5.png)

![Screenshot (57)](https://user-images.githubusercontent.com/62317330/84517816-5c66c400-ad02-11ea-93d3-acd0042f7738.png)

2. Kemudian, membuat file kedua dengan nama _Mhs.php_ yang disimpan di dalam folder PHP. File tersebut berisikan script code php khusus tabel output atau tampilan hasil input data, sebagai berikut : 

![Screenshot (58)](https://user-images.githubusercontent.com/62317330/84518316-1bbb7a80-ad03-11ea-9cee-3d5d592b9c75.png)

3. Jalankan program. Berikut merupakan tampilan dari hasil running dari program : 

**Hasil running file formmhs.php** yaitu file yang menampilkan form input data mahasiswa 

![Screenshot (59)](https://user-images.githubusercontent.com/62317330/84518657-9c7a7680-ad03-11ea-8306-52b574a6c43f.png)

**Hasil running file Mhs.php** yaitu file yang menampilkan hasil data setelah dilakukan submit data

![Screenshot (60)](https://user-images.githubusercontent.com/62317330/84518664-9e443a00-ad03-11ea-80c0-b2321ec05b10.png)

4. File _formmhs.php_ dapat terhubung dengan file _Mhs.php_ karena pada bagian action yang berada pada file _formmhs.php_ diisi dengan nama file _Mhs.php_ sehingga keduanya dapat terhubung. Saat menginputkan data pada webserver _formmsh.php_ kemudian mengklik _submit_ maka akan berpindah ke page _Mhs.php_ yang menampilkan hasil data dari penginputan sebelumnya.

![Screenshot (61)](https://user-images.githubusercontent.com/62317330/84520113-a0a79380-ad05-11ea-9ff8-c64225d5766a.png)

## Penutup
Kesimpulan dari ulasan ini adalah semua bahasa pemograman memiliki karakteristik tersendiri, namun pada dasarnya semua bahasa pemograman memiliki dasar yang sama. Bahasa Pemograman PHP dapat dipelajari lebih lanjut untuk memperkaya pengetahuan dan meningkatkan kemampuan. Semoga dengan ulasan ini dapat memberikan manfaat dan keberkahan bagi yang membaca. Terimakasi atas waktunya semoga kita tetap dalam lindungan Allah.SWT Ammin ...