# **Bahasa Pemograman PHP**

## Tentang Bahasa Pemograman PHP

PHP merupakan salah satu bahasa pemograman dari sekian banyak bahasa pemograman, pada umumnya sama namun memiliki karakteristik yang berbeda-beda serta kelebihan dan kekurangan masing-masing bahasa pemograman komputer. > PHP adalah singkatan dari "PHP: Hypertext Prepocessor", yaitu bahasa pemrograman yang digunakan secara luas untuk penanganan pembuatan dan pengembangan sebuah situs web dan bisa digunakan bersamaan dengan HTML. PHP diciptakan oleh Rasmus Lerdorf pertama kali tahun 1994. Pada awalnya PHP adalah singkatan dari "Personal Home Page Tools". Selanjutnya diganti menjadi FI ("Forms Interpreter"). Sejak versi 3.0, nama bahasa ini diubah menjadi "PHP: Hypertext Prepocessor" dengan singkatannya "PHP". PHP versi terbaru adalah versi ke-5. 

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

`<!DOCTYPE HTML>  
<html>
<head>
<style>
.error {color: #FF0000;}
</style>
</head>
<body> <table border ="1" cellspacing="0" cellpadding="4"   width="50%"> 

<?php
// define variables and set to empty values
$nameErr = $nimErr = $genderErr = $websiteErr = "";
$name = $nim = $gender = $prodi = $website = "";

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  
  if (empty($_POST["nim"])) {
    $nimErr = "nim is required"; 
  } else {
    $nim = test_input($_POST["nim"]);
//validate input, apabila mengandung huruf maka akan keluar kalimat tersebut atau terjadi error
    if (!filter_var($nim, FILTER_VALIDATE_INT)) {
      $nimErr = "Invalid nim format";
    }
  }
   
   if (empty($_POST["name"])) {
    $nameErr = "Name is required";
  } else {
    $name = test_input($_POST["name"]);
    //validate input, apabila mengandung angka maka akan keluar kalimat tersebut atau terjadi error
    if (!preg_match("/^[a-zA-Z ]*$/",$name)) {
      $nameErr = "Only letters and white space allowed";
    }
  }
   
  if (empty($_POST["gender"])) {
    $genderErr = "Gender is required";
  } else {
    $gender = test_input($_POST["gender"]);
  }
   

  if (isset($_POST["prodi"])) {
  $prodi = test_input($_POST["prodi"]);
}

}

function test_input($data) {
  $data = trim($data);
  $data = stripslashes($data);
  $data = htmlspecialchars($data);
  return $data;
}
?>

<h2>FORM DATA MAHASISWA</h2>
<p><span class="error">* required field</span></p>
<form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">  
  
  NIM : <input type="text" name="nim" value="<?php echo $nim;?>">
  <span class="error">* <?php echo $nimErr;?></span>
  <br><br>
  
  Nama : <input type="text" name="name" value="<?php echo $name;?>">
  <span class="error">* <?php echo $nameErr;?></span>
  <br><br>
  
  Jenis Kelamin :
  <input type="radio" name="gender" <?php if (isset($gender) && $gender=="Perempuan") echo "checked";?> value="Perempuan">Perempuan
  <input type="radio" name="gender" <?php if (isset($gender) && $gender=="Laki-Laki") echo "checked";?> value="Laki-Laki">Laki-Laki
  <span class="error">* <?php echo $genderErr;?></span>
  <br><br>

  
  Program Studi :
  <SELECT NAME="prodi" id= "prodi" >
  <OPTION VALUE="FISIKA"  > FISIKA </OPTION>
  <OPTION VALUE="BIOLOGI"  >BIOLOGI </OPTION>
  <OPTION VALUE="MATEMATIKA"  >MATEMATIKA </OPTION>
  <OPTION VALUE="SISTEM INFORMASI"   >SISTEM INFORMASI </OPTION>
  </SELECT>
  <br><br>
  
  <br><br>
  
  <input type="submit" name="submit" value="Submit">  
  
</form>
//pemanggilan hasil input

<?php echo "<h2>Your Input:</h2>" ?>

<tr>
<td>NIM</td>
<td><?php echo $nim ?> </td>
</tr>

<tr>
<td>NAMA</td>
<td><?php echo $name ?> </td>
</tr>

<tr>
<td>JENIS KELAMIN</td>
<td><?php echo $gender ?> </td>
</tr>

<tr>
<td>PROGRAM STUDI</td>
<td><?php echo $_POST["prodi"] ?> </td>
</tr>

</table>

</body>
</html>`

Berikut merupakan gambar dari file _Form.php_ :
![Screenshot (46)](https://user-images.githubusercontent.com/62317330/84511312-e9a51b00-acf8-11ea-84a9-0abffed797f2.png)

Berikut merupakan gambar dari isi folder PHP :
![Screenshot (48)](https://user-images.githubusercontent.com/62317330/84512162-232a5600-acfa-11ea-8767-d846c3012fbf.png)

Berikut merupakan hasil running dari program php yang telah di buat : 
![Screenshot (47)](https://user-images.githubusercontent.com/62317330/84511683-7bad2380-acf9-11ea-9983-8cc3a1717536.png)

Jangan salah menuliskan link webserver yang terdiri dari nama file yang dituju. Sistem kerja dari program tersebut adalah menginputkan NIM, Nama yang tidak mengandung angka, memilih jenis kelamin, memilih program studi, kemudian submit data yang hasilnya berupa tabel dari semua data yang telah dimasukkan.

### * Latihan 2
