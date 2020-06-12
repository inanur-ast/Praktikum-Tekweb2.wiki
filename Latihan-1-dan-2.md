> > 
***
## LATIHAN 1
1. Menulis kode html untuk form, dengan menggunakan editor (saya menggunakan vscode) dan simpan kedalam file berekstensi 
   .html.
   **inputform.html**
   Untuk pembuatan Form dengan menggunakan Tag `Form` yang didalamnya terdiri dari Nim, Nama, Jenis Kelamin, 
   dan Program Studi. Pada bagian **atribute action** diisi dengan biodata.php yaitu  tempat untuk mengirim formulir-data 
   saat formulir dikirimkan. Kemudian **atribute method** menggunakan POST yaitu mengirimkan variabel ke server dalam 
   bentuk environment variabel yang dikirim ke server (tidak muncul di url).

   **NIM** dan **Nama** dengan menggunakan Tag `Input` dan **type Text**. **Atribut name** diperlukan untuk 
   mereferensikan data formulir setelah formulir dikirimkan (jika menghilangkan atribut nama, tidak ada data yang akan 
   dikirimkan).
   ![a](https://user-images.githubusercontent.com/62318055/84508259-39311a00-acec-11ea-99c1-1afcc8647fc3.png)

   **Jenis Kelamin** dengan menggunakan tag `input` dan **type Radio**. **Atribut name** diperlukan untuk 
   mereferensikan data formulir setelah formulir dikirimkan (jika menghilangkan atribut nama, tidak ada data yang akan 
   dikirimkan).
   ![b](https://user-images.githubusercontent.com/62318055/84510400-44d21000-acef-11ea-99d4-922a89ca9ad4.png)

   **Program Studi** dengan membuat daftar Drop-down menggunakan tag `select` digunakan untuk membuat daftar drop- 
   down. 
   **Atribut name** diperlukan untuk mereferensikan data formulir setelah formulir dikirimkan (jika menghilangkan atribut 
   nama, tidak ada data dari daftar drop-down yang akan dikirimkan). kemudian menggunakan Tag `option` di dalam elemen 
   `select` menentukan opsi (hanya bisa memilih satu pilihan) yang tersedia di daftar. Untuk Value digunakan untuk 
   memberikan nilai pada label.
   ![c](https://user-images.githubusercontent.com/62318055/84508298-45b57280-acec-11ea-8de3-6651440a0f86.png)

   **KIRIM** dengan menggunakan tag `input` dan **type submit**. Saat diklik kirim maka halaman akan merujuk ke file 
   biodata.php 
   ![d](https://user-images.githubusercontent.com/62318055/84508307-4a7a2680-acec-11ea-84e8-3459c2cc7f15.png)

2. kemudian menulis kode php yang digunakan untuk menampilkan hasil data yang kita tuliskan pada form html tersebut 
   setelah diklik tombol submit. Sehingga penulisannya pun harus diperhatikan antara penulisan pada html dan php karena 
   jika salah sedikit saja akan terjadi error.  
   **biodata.php**
   Echo digunakan untuk menampilkan teks. **$ _POST** adalah array variabel yang diteruskan ke skrip saat ini melalui 
   metode HTTP POST.  Maka jika dituliskan **$_POST[“nim”]** maka akan menampilkan value NIM sesuai dengan atribut name 
   yang dituju pada file Html.
   Apabila hasil data dari html tersebut akan ditampilan dengan tabel maka memakai Tag `table`. Tag `tr` 
   **mendefinisikan baris tabel dan Tag `td` mendefinisikan sel tabel. Tag `b` atau Bold digunakan untuk 
   mempertebal tulisan. 
   
   ![bio](https://user-images.githubusercontent.com/62318055/84508295-451cdc00-acec-11ea-94cb-7a00e86a54a8.PNG)

3. Untuk menjalankan program php letakkan file html dan php tersebut pada **Xampp/htdocs** yang merupakan lokasi default 
   untuk meletakkan halaman web dan aplikasi web di XAMPP. Lalu, membuat folder baru dengan nama **“test”**.
   
   ![lokasi](https://user-images.githubusercontent.com/62318055/84508243-3504fc80-acec-11ea-95d8-e1c1040cf374.PNG)

4. Untuk mencobanya terlebih dahulu hidupkan xampp (apache, mysql), kemudian jalankan web browser. Tuliskan alamat 
   **http://localhost/test/inputform.html** 
   
   ![hasil1](https://user-images.githubusercontent.com/62318055/84508317-4d751700-acec-11ea-89bf-3742d212946d.PNG)

   Lalu, isikan data-datanya klik kirim. 
   
   ![hasil11](https://user-images.githubusercontent.com/62318055/84509402-d80a4600-aced-11ea-8eb7-0871ddd61dda.png) 

   Maka akan muncul tampilan data yang telah diisi pada form html. 
   
   ![hasil111](https://user-images.githubusercontent.com/62318055/84508237-333b3900-acec-11ea-84ea-f70528f49fec.png)

## LATIHAN 2
***


1. Menulis kode html yang sudah tertera di **latihan 2** dapat menggunakan editor (saya menggunakan vscode) dan simpan 
   kedalam file berekstensi .html.
   **formhs.html**
   Untuk pembuatan Form dengan menggunakan tag `form `yang didalamnya terdiri dari Nim, Nama, Jenis Kelamin, 
   Alamat, Program Studi, dan Bahasa Pemograman yang disukai . 
   Pada bagian **atribute action** diisi dengan biodata.php yaitu tempat untuk mengirim formulir-data saat formulir 
   dikirimkan. Kemudian atribute method menggunakan POST yaitu mengirimkan variabel ke server dalam bentuk environment 
   variabel yang dikirim ke server (tidak muncul di url).

   **NIM** dan **Nama** dengan menggunakan tag `input` dan **type Text**. **Atribut name** diperlukan untuk 
   mereferensikan data formulir setelah formulir dikirimkan (jika menghilangkan atribut nama, tidak ada data yang akan 
   dikirimkan).
   ![e](https://user-images.githubusercontent.com/62318055/84509629-32a3a200-acee-11ea-9c4d-279d1e6f6dba.png)

   **Jenis Kelamin** dengan menggunakan tag `input` dan **type Radio**. Atribut name diperlukan untuk mereferensikan 
   data formulir setelah formulir dikirimkan (jika menghilangkan atribut nama, tidak ada data yang akan dikirimkan).
    ![f](https://user-images.githubusercontent.com/62318055/84509669-40f1be00-acee-11ea-94c2-06355ba944a1.png)

   **Alamat** dengan menggunakan Tag `TextArea` untuk membuat seperti kolom komentar yang berisi karakter yang tidak 
   terbatas, dan teks ditampilkan dalam font dengan lebar tetap (biasanya Kurir). Ukuran area teks ditentukan oleh atribut 
  ` cols` dan `rows`. **Atribut name** diperlukan untuk mereferensikan data formulir setelah formulir dikirimkan 
   (jika menghilangkan atribut nama, tidak ada data yang akan dikirimkan).
    ![g](https://user-images.githubusercontent.com/62318055/84509689-46e79f00-acee-11ea-8181-d1d3286f7b46.png)

   **Program Studi** dengan membuat daftar Drop-down menggunakan tag `select ` digunakan untuk membuat daftar drop- 
   down. 
   **Atribut name** diperlukan untuk mereferensikan data formulir setelah formulir dikirimkan (jika menghilangkan atribut 
   nama, tidak ada data dari daftar drop-down yang akan dikirimkan). kemudian menggunakan Tag `option` di dalam elemen 
   `select` menentukan opsi yang tersedia di daftar turun bawah. Untuk Value digunakan untuk memberikan nilai pada label.
   ![h](https://user-images.githubusercontent.com/62318055/84509703-4b13bc80-acee-11ea-9ac2-daf88ab40171.png)

   **Bahasa Pemograman yang disukai** dengan menggunakan tag `input` dan **type checkbox** yaitu dapat memilih pilihan 
   lebih dari 1. **Atribut name** diperlukan untuk mereferensikan data formulir setelah formulir dikirimkan (jika 
   menghilangkan atribut nama, tidak ada data yang akan dikirimkan).
   ![i](https://user-images.githubusercontent.com/62318055/84509585-1f90d200-acee-11ea-9821-546d0b4c94b5.png)

   **KIRIM** dengan menggunakan **tag `input` dan **type submit**. Saat diklik kirim maka halaman akan merujuk ke file 
   mhs.php 
   ![j](https://user-images.githubusercontent.com/62318055/84509605-27507680-acee-11ea-9fe0-3c9007a934b9.png)

2. kemudian membuat program form phpnya yang digunakan untuk memunculkan hasil input html.
   **mhs.php**
   **Echo** digunakan untuk menampilkan teks. **$ _POST** adalah array variabel yang diteruskan ke skrip saat ini melalui 
   metode HTTP POST. Maka jika dituliskan **$_POST[“nama”]** maka akan menampilkan value nama sesuai dengan atribut name 
   yang dituju pada file Html.
   Apabila hasil data dari html tersebut akan ditampilan dengan tabel maka memakai Tag `table`. Tag `tr` 
   mendefinisikan baris tabel dan Tag `td` mendefinisikan sel tabel. Tag `b` atau Bold digunakan untuk mempertebal 
   tulisan.
   Pada bagian menampilkan Bahasa Pemograman yang disukai menggunakan Conditional Statements IF karena terdapat beberapa 
   pilihan (dapat memilih lebih dari 1), **IF(isset($_POST[“ ”])** digunakan untuk memberikan pilihan kondisi pada masing- 
   masing checkbox lalu menampilkan value dari input checkbox jika terdapat beberapa pilihan  
   
   ![mhs](https://user-images.githubusercontent.com/62318055/84509626-2fa8b180-acee-11ea-98c1-6d715e0ce971.PNG)

3. letakkan file html dan php tersebut pada **Xampp/htdocs/test** untuk dapat dijalankan pada web browser.
   
   ![LOK](https://user-images.githubusercontent.com/62318055/84509624-2e778480-acee-11ea-8866-6ba3e0ac3d5f.PNG)

4. ketikan **http://localhost/test/inputform.html.**
   
   ![hasil2](https://user-images.githubusercontent.com/62318055/84509732-549d2480-acee-11ea-9b5e-a2c479329af8.PNG)

   Lalu, isikan data-datanya klik kirim.
   
   ![hasil22](https://user-images.githubusercontent.com/62318055/84509733-55ce5180-acee-11ea-8de0-0eb7ae15b69b.png)

   maka akan muncul tampilan data yang telah diisi pada form html.
   ![hasil222](https://user-images.githubusercontent.com/62318055/84509583-1dc70e80-acee-11ea-9a36-c95964852ad5.PNG)

***









