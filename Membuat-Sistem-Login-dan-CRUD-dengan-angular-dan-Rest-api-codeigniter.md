
### Untuk membuat aplikasinya, apa saja yang di butuhkan?

1.  Instalasi Angular

2.  Memasang Template login dan crud

3. Instalasi Codeigniter

4. Membuat Data Server/rest api



### bagaimana langkah instalasinya ? berikut langkah pembuatan Aplikasi Buku Alamat

1. langkah pertama Instalasi Angular terlebih dahulu caranya ketik ng new buku-alamat pada command line (cmd)
 NodeJs jika menggunakan Windows seperti berikut lalu ketik Y

![image](https://user-images.githubusercontent.com/62318627/88554004-267e6480-d050-11ea-8b4d-cd07eccf862c.png)


2. nanti akan muncul pertanyaan Which stylesheet format would you like to use? Pilihlah CSS agar style desainnya menggunakan CSS.

![image](https://user-images.githubusercontent.com/62318627/88554125-50d02200-d050-11ea-9a1c-fb526ad0f11a.png)


3. setelah selesai maka aka nada folder baru bernama buku-tamu. Masuk kedalam folder dengan cmd

Caranya cd buku-tamu setelah itu masuk ke server dengan cara ng serve seperti gambar berikut

![image](https://user-images.githubusercontent.com/62318627/88554170-634a5b80-d050-11ea-8e67-279be2eea607.png)


4. Selanjutnya memasang untuk UI yaitu, component buku-tamu, detail-alamat, dialog-konfirmasi, login, dan tambah-alamat
Caranya seperti gambar berikut :

![image](https://user-images.githubusercontent.com/62318627/88554285-896ffb80-d050-11ea-9833-b91a6494e36f.png)

![image](https://user-images.githubusercontent.com/62318627/88554298-8c6aec00-d050-11ea-8a79-d2f7f6a2223b.png)

![image](https://user-images.githubusercontent.com/62318627/88554308-8ecd4600-d050-11ea-8e2c-5f0689bf5cdd.png)

![image](https://user-images.githubusercontent.com/62318627/88554318-91c83680-d050-11ea-8422-cb41808c076d.png)

![image](https://user-images.githubusercontent.com/62318627/88554325-9391fa00-d050-11ea-911b-4c628e102019.png)

![image](https://user-images.githubusercontent.com/62318627/88554333-968cea80-d050-11ea-93d6-a17e8196a28a.png)

![image](https://user-images.githubusercontent.com/62318627/88554337-98ef4480-d050-11ea-8ef9-4e686c6d6b7e.png)

![image](https://user-images.githubusercontent.com/62318627/88554343-9ab90800-d050-11ea-8b42-2aa4a7d8bfb8.png)



5. Setelah itu lalu lakukan ng serve, dan pastikan folder kalian akan menjadi seperti gambar berikut 

![image](https://user-images.githubusercontent.com/62318627/88554379-a9072400-d050-11ea-849d-68aae14278d5.png)


6. Selanjutnya kita buat folder material, dan didalamnya terdapat file material.ts seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88554453-bc19f400-d050-11ea-84e0-f950e520454e.png)


7. Selanjutnya kita buka file app.module.ts dan import material desain seperti pada program di bawah ini.

![image](https://user-images.githubusercontent.com/62318627/88554556-d9e75900-d050-11ea-9085-05a3f617e7a7.png)

![image](https://user-images.githubusercontent.com/62318627/88554565-dce24980-d050-11ea-9337-789a0fcbe73f.png)


8. Lalu pada bagian material.ts kita importkan material seperti berikut 

![image](https://user-images.githubusercontent.com/62318627/88554673-fe433580-d050-11ea-8e1f-ae4988956269.png)

![image](https://user-images.githubusercontent.com/62318627/88554717-0d29e800-d051-11ea-8095-a06a9ddb6b17.png)


9. Selanjutnya kita mulai setting bagian buku-tamu, dimulai dari buku-tamu.componen.css, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88554801-22067b80-d051-11ea-857b-457612809b18.png)


10. Selanjutnya kita setting bagian buku-tamu.componen.html, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88554840-30549780-d051-11ea-970a-0f2b89d2f7b9.png)

![image](https://user-images.githubusercontent.com/62318627/88554871-3cd8f000-d051-11ea-9e78-d9f3d074fbdb.png)


11. Selanjutnya kita setting bagian buku-tamu.componen.ts, disinimkita sekalian buat fungsi untuk pemanggilan componenya agar bisa melakukan perintah CRUD
 buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88554922-4d896600-d051-11ea-9bc8-144b1ecce683.png)

![image](https://user-images.githubusercontent.com/62318627/88554929-4febc000-d051-11ea-85ad-9f44ce9d4f1e.png)

![image](https://user-images.githubusercontent.com/62318627/88554911-4a8e7580-d051-11ea-8b24-4278dc91c922.png)


12. Selanjutnya kita mulai setting bagian detail-alamat, langsung saja bagian detail-alamat.componen.html, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555022-6eea5200-d051-11ea-878c-5d0c9368a6be.png)


13. Selanjutnya kita mulai setting bagian dialog-konfirmasi, langsung saja bagian dialog-konfirmasi.componen.html, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555064-7dd10480-d051-11ea-89bf-607661d32494.png)


14. Selanjutnya kita mulai setting bagian dialog-konfirmasi.componen.ts seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555097-89bcc680-d051-11ea-8dd4-c6a529729c45.png)



15. Selanjutnya kita mulai setting bagian login, dimulai dari login.componen.css, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555134-95a88880-d051-11ea-92d3-44b6b9d466b5.png)


16. Selanjutnya kita mulai setting bagian login.componen.html, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555167-a48f3b00-d051-11ea-97b2-6bb8c0393f63.png)


17. Selanjutnya kita mulai setting bagian login.componen.html, disini kita juga membuat falidasi dan alert untuk masuk  buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555225-b5d84780-d051-11ea-863c-dcddd891ff89.png)

![image](https://user-images.githubusercontent.com/62318627/88555229-b7a20b00-d051-11ea-9ee5-a91a279afcd2.png)



18. Selanjutnya kita mulai setting bagian tambah-alamat, dimulai dari tambah-alamatcomponen.html, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555272-c7215400-d051-11ea-9496-d7c1fa295cb6.png)

![image](https://user-images.githubusercontent.com/62318627/88555269-c5579080-d051-11ea-9302-6bf676a016b0.png)


19. Selanjutnya kita mulai setting bagian tambah-alamat.componen.ts,disini kita juga buat fungsi untuk menyimpan data, buat seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88555331-dd2f1480-d051-11ea-9620-45c3c5bbff55.png)

![image](https://user-images.githubusercontent.com/62318627/88555335-def8d800-d051-11ea-9b99-bed704814725.png)


20. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut

![image](https://user-images.githubusercontent.com/62318627/88555372-efa94e00-d051-11ea-9f24-b92450af4a1a.png)


21. Tuliskan kode berikut ini pada file api.service.ts.

![image](https://user-images.githubusercontent.com/62318627/88555422-02238780-d052-11ea-9923-8b1963e463b9.png)


22. Senlanjutnya kita setting bagian app-routing.module.ts untuk melakukan link, agar bisa berpindah halaman, kodenya sebagai berikut

![image](https://user-images.githubusercontent.com/62318627/88555839-7fe79300-d052-11ea-84a1-aa59c8cbcfb9.png)

![image](https://user-images.githubusercontent.com/62318627/88555843-81b15680-d052-11ea-8da2-de52dfc6addf.png)


23. Apabila kita run dengan cara ng serve, lalu tuliskan localhost:4200 pada browser maka hasilnya sebagai berikut 

![image](https://user-images.githubusercontent.com/62318627/88555874-8c6beb80-d052-11ea-8912-37027418f036.png)


24. Apabila kita tuliskan email yang tidak terdaftar maka akan muncul alert seperti ini

![image](https://user-images.githubusercontent.com/62318627/88555911-9857ad80-d052-11ea-889f-cbb7080e35d5.png)


25. Apabila email dan password tidak di isi maka akan muncul tampilan alert sebagai berikut

![image](https://user-images.githubusercontent.com/62318627/88555947-a3124280-d052-11ea-971c-f050a1a5a827.png)

![image](https://user-images.githubusercontent.com/62318627/88555994-b1605e80-d052-11ea-9a2c-d5a455ffa80c.png)


26. Apabila login dengan email dan password yang terdaftar maka akan masuk ke halam crud seperti berikut 

tampilannya, tapi karena kita belom buat database dan rest api codeigniter maka tampilannya hanya seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88556048-c0471100-d052-11ea-8c6a-c0f883a87f32.png)


27. ### Selanjutnya kita akan membuat Rest-Api dengan ci 3 lalu apa aja yang di butuhkan 

-	### Codeigniter

-	### Database

28. Langkah pertama kita buka localhost/phpmyadmin/ untuk membuat database, pastikan kalian menyalakan xampp

![image](https://user-images.githubusercontent.com/62318627/88556147-e076d000-d052-11ea-9739-61187d054697.png)


29. Setelah buat database, lalu buat table dengan nama user, isinya sebagai berikut, lalu simpan

![image](https://user-images.githubusercontent.com/62318627/88556188-ec629200-d052-11ea-9648-679b2dea95a5.png)


30. Selanjutnya kita akan bikin rest api, di sini kita akan memakai ci versi 3, 

kalian bisa download di web resminya https://codeigniter.com/download

![image](https://user-images.githubusercontent.com/62318627/88556284-0bf9ba80-d053-11ea-8293-78c78d78ceaf.png)


31. Setelah itu, kalian pindah ke folder htdoc lalu rename menjadi rest-api

![image](https://user-images.githubusercontent.com/62318627/88556322-187e1300-d053-11ea-805d-333a8d21967d.png)


32. Setelah itu, buka dengan vs code, cari database,php lalu ubah sebagai berikut 

![image](https://user-images.githubusercontent.com/62318627/88556359-22a01180-d053-11ea-9332-91e0afdd5fc4.png)


33. Lalu cari autoload.php lalu ubah bagian model seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88556397-2cc21000-d053-11ea-98c6-b46b91f2dc84.png)


34. Selanjutnya buat file api.php di controller, isinya sepbagai berikut 

![image](https://user-images.githubusercontent.com/62318627/88556426-35b2e180-d053-11ea-9cde-f804c124283b.png)


35. Lalu isikan kodingan berikut di api.php, disini kita buat api untuk menghubungkan angular buku-tamu kita ke database, 
agar bisa melakukan perintah CRUD

![image](https://user-images.githubusercontent.com/62318627/88556472-42373a00-d053-11ea-9c5c-00a4aa586346.png)

![image](https://user-images.githubusercontent.com/62318627/88556504-4bc0a200-d053-11ea-8fd7-7675422e9eb0.png)


36. setelah rest-api selesai di buat maka jalankan xampp, lalu ng serve lagi, selanjutnya coba refres localhost:buku-tamu 
lalu coba login dan klik tambahkan data, selanjutnya isikan data

![image](https://user-images.githubusercontent.com/62318627/88556704-84f91200-d053-11ea-9cef-ae2745cd2437.png)


37. maka hasilnya akan seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88556836-ab1eb200-d053-11ea-96b4-7f77589b065a.png)


38. selanjutnya coba klik bagian edit data, maka tampilannya akan seperti berikut, dan juga cobalah untuk mengedit

![image](https://user-images.githubusercontent.com/62318627/88556943-cbe70780-d053-11ea-9588-e69ea1a7324b.png)


39. selanjutnya coba fungsi detail alamat, bila berfungsi, maka tampilannya sebagai berikut

![image](https://user-images.githubusercontent.com/62318627/88557020-e3be8b80-d053-11ea-9e21-a5280175b7db.png)


40. terahir coba fungsi hapus, bila berfungsi maka akan menghasilkan lert seperti berikut

![image](https://user-images.githubusercontent.com/62318627/88557314-431c9b80-d054-11ea-8d1d-ba4e5cdf9df5.png)




### selamat mencoba


















