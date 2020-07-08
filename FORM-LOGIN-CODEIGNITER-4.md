## Membuat Form Login Menggunakan Codeigniter 4.

### Pertama mendownload codeigniter 4 menggunakan  composer versi 1.10.8 dan untuk menjalankan menggunakan php versi 7.4.7
Membuka git bush here di dalam folder c: xampp/htdocs, dan menuliskan kode (composer create-project codeigniter4/appstarter login --no-dev).
Jika berhasil akan muncul seperti gambar dibawah ini.

![image](https://user-images.githubusercontent.com/62322596/86955499-e2e7b780-c181-11ea-8ebe-b758c363da81.png)

### Kedua membuat database users di http://localhost/phpmyadmin.
![image](https://user-images.githubusercontent.com/62322596/86956942-2511f880-c184-11ea-85ba-17bbdcaf990d.png)

### Ketiga Membuat Form Register dan Login.
Menyiapkan form untuk melakukan Register dan Login dan membuat controller dengan nama Auth.php untuk memanggil view register dan view login.

### Form Register
![image](https://user-images.githubusercontent.com/62322596/86957877-8c7c7800-c185-11ea-8375-364ede73ea17.png)

### Form Login
![image](https://user-images.githubusercontent.com/62322596/86957977-afa72780-c185-11ea-99e8-528d4516eaef.png)

### Menambahkan file Auth.php di folder controller agar fungsi register dan login dapat berjalan.
![image](https://user-images.githubusercontent.com/62322596/86958459-6905fd00-c186-11ea-9549-a0ede33ce329.png)

### Menambahkan kode berikut di dalam class Validation.
(Validasi berfungsi untuk menambahkan error message sehingga kesalahan dapat dipahami oleh user).
![image](https://user-images.githubusercontent.com/62322596/86958713-cac66700-c186-11ea-90ac-3bb0cf48a746.png)

### Keempat membuat model dan entity(user).
(class model dan entity berfungsi untuk melakukan penyimpanan ke database).
### Model UserModel.php pada folder app\Models.
![image](https://user-images.githubusercontent.com/62322596/86959090-68ba3180-c187-11ea-9f6f-4803f04a139a.png)
### User.php pada folder app\Entities.
![image](https://user-images.githubusercontent.com/62322596/86959465-10376400-c188-11ea-8854-30bcb011f504.png)

### Gambar Form Login setelah di buat menggunakan Codeigniter 4.
![image](https://user-images.githubusercontent.com/62322596/86959950-ffd3b900-c188-11ea-89fb-6859ec039b68.png)

### Jika uername dan password benar maka akan diarahkan ke halaman home.
![image](https://user-images.githubusercontent.com/62322596/86960163-53460700-c189-11ea-81e2-8a4db79c1bb7.png)
![image](https://user-images.githubusercontent.com/62322596/86960201-60fb8c80-c189-11ea-8dcb-9185676baa47.png)

### Jika username atau password salah maka akan tetap berada di halaman login dan akan muncul peringatan(warning).
![image](https://user-images.githubusercontent.com/62322596/86960376-a28c3780-c189-11ea-8b48-b0bedb857d72.png)
![image](https://user-images.githubusercontent.com/62322596/86960463-be8fd900-c189-11ea-84e2-5f5e487721ab.png)




 



