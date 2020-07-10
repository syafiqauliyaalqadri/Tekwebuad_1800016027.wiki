Assalamu'alaikum Warahmatullahi Wabarakatuh 
# Membuat Form Login & Register dengan Framework CodeIgniter Langkah – Langkah 
###  1. Buka web CodeIgniter dan download file CodeIgniter, kemudian buka file nya dan Extract Here kemudian pindahkan ke xampp  htdocs kemudian rename folder dengan system-login seperti gambar dibawah.

![1](https://user-images.githubusercontent.com/62331636/87146269-489c8680-c2dd-11ea-9a3b-3cbcbed6d67e.png)
![2](https://user-images.githubusercontent.com/62331636/87146287-4df9d100-c2dd-11ea-80fb-3756ef4c08cc.png)

### 2. Kemudian buka kode editor, disini saya menggunakan sublime text 3, kemudian kita buka folder system-login di sublime text seperti tampilan di bawah ini.
![3](https://user-images.githubusercontent.com/62331636/87146332-61a53780-c2dd-11ea-816c-fd70846846a1.png)

### 3.Kemudian kita coba run di localhost dengan kita ketikan localhost/system-login, sebelum di run pastikan sudah mengidupkan Apache & Mysql.
![4](https://user-images.githubusercontent.com/62331636/87146343-64a02800-c2dd-11ea-8314-33df53a496c1.png)

### 4.Selanjutnya kita buat database pada phpMyAdmin, seperti gambar di bawah.
![5](https://user-images.githubusercontent.com/62331636/87146348-67028200-c2dd-11ea-8f0a-afb63f89499f.png)

### 5. Kemudian kita Kembali ke sublime/editor, lalu lakukan konfigurasi klik App  config  App.php
![6](https://user-images.githubusercontent.com/62331636/87146355-69fd7280-c2dd-11ea-9c3b-0c64d69d5f61.png)

### 6. Kemudian pada file App.php copy url pada database dan paste di App.php pada index.php nya kemudian save di kosongkan seperti gambar berikut.
![7](https://user-images.githubusercontent.com/62331636/87146372-708bea00-c2dd-11ea-959b-c2d98e1feff8.png)

### 7. Kemudian konfigurasi database, buka database.php, scroll ke bawah isi username dengan “root” dan database dengan nama “tekweb” seperti gambar dibawah. 
![8](https://user-images.githubusercontent.com/62331636/87146391-75509e00-c2dd-11ea-948a-59bfc19da675.png)

### 8. Pada file env di rename menjadi .env di dalam script dalam nya pada bagian CI_ENVIRONMENT = production di ganti dengan CI_ENVIRONMENT = development, seperti gambar berikut ini. 
![9](https://user-images.githubusercontent.com/62331636/87146408-7a155200-c2dd-11ea-8855-3735cf0cf419.png)

### 9. Buka terlebih dahulu stisla-master yang telah di download kemudian buka copy folder yang ada dalam stisla-master yaitu .github, assets, dev, pages, dan sorces.dan paste ke dalam xampp  htdocs  system-login public  buat folder baru ngan nama tamplate  kemudian paste di dalam folder tersebut.
![10](https://user-images.githubusercontent.com/62331636/87146560-b779df80-c2dd-11ea-8ee0-2a5c18e88a2a.png)

### 10.Kemudian di views buat folder baru dengan nama templates dan buat file baru dengan content.php, header.php, footer.php, wrapper.php, login.php, register.php

### 11.Kemudian buka system-login  public  template  pages  buka file auth-login kemudian copy scriptnya dan kita paste di file login.php yang kita telah kita buat. Kemudian bagi script nya menjadi 3 bagian.yang pertama untuk header, kedua login.php, dan yang terakhir untuk footer kemudian save, dan script nya seperti gambar dibawah ini.
![11](https://user-images.githubusercontent.com/62331636/87146419-813c6000-c2dd-11ea-903f-2ecdf95efa58.png)
![12](https://user-images.githubusercontent.com/62331636/87146481-94e7c680-c2dd-11ea-8c87-7eda055e8aa4.png)
![13](https://user-images.githubusercontent.com/62331636/87146488-9913e400-c2dd-11ea-923d-6d02fed7033f.png)

### 12. Kemudian buka controller kemudian buat file baru dengan nama user.php kemudian buka views  templates  dan buka content.php Ketikan script seperti dibawah
![14](https://user-images.githubusercontent.com/62331636/87146496-9b763e00-c2dd-11ea-983c-f644407acca0.png)

### 13. kemudian buka views  templates  dan buka wrapper.php Ketikan script seperti dibawah.
![15](https://user-images.githubusercontent.com/62331636/87146501-9c0ed480-c2dd-11ea-897f-96951d9bf804.png)

### 14. Kemudian buka controllers kemudian buka file user.php dan ketikan script seperti di bawah ini.
![16](https://user-images.githubusercontent.com/62331636/87146586-c3fe3800-c2dd-11ea-9b07-e3bf257c62cc.png)

### 15. Setelah itu configurasi di bagian routes.php yaitu pada script $routes->setDefaultController('Home'); di ubah menjadi $routes->setDefaultController('User'); dan $routes->get('/', 'Home::index'); di ubah menjadi $routes->get('/', 'User::index'); kemudian save.
![17](https://user-images.githubusercontent.com/62331636/87146593-c6f92880-c2dd-11ea-848d-e6bd9086e96e.png)

### 16. Kemudian lihat di localhost/system-login tampilan login, maka tampilan nya akan seperti ini.
![18](https://user-images.githubusercontent.com/62331636/87146596-c82a5580-c2dd-11ea-8f3f-147d87d48760.png)

### 17. Kemudian untuk pembuatan register, kita buka system-login  public  template  pages  buka file auth-register.html kemudian copy scriptnya dan kita paste di file register.php yang kita telah kita buat, untuk script header nya di hapus karna didalam file header.php sudah ada script nya. Langkah Langkah nya hampir sama pada pembuatan login.

### 18. Kemudian buka controllers kemudian buka file user.php dan ketikan script untuk pembuatan register seperti di bawah ini
![19](https://user-images.githubusercontent.com/62331636/87146681-e728e780-c2dd-11ea-89ef-6de5f19a5e3c.png)

### 19. Kemudian lihat di localhost/system-login tampilan login, klik buat akun maka tampilan nya akan seperti ini isi biodata klik daftar, maka akan Kembali ke tampilan login
![20](https://user-images.githubusercontent.com/62331636/87146689-eb550500-c2dd-11ea-9bd9-e2c234f0a928.png)

### 20. Setelah itu masukan email dan password yang telah di buat. Maka tampilan nya akan seperti ini, jika email dan password yang dimasukan benar.
![21](https://user-images.githubusercontent.com/62331636/87146692-ebed9b80-c2dd-11ea-9857-81c4345f0346.png)

### 21. Apabila email dan password yang dimasukan salah maka tampilan nya akan seperti ini.
![22](https://user-images.githubusercontent.com/62331636/87146700-eee88c00-c2dd-11ea-9f56-e088f6b60b8e.png)
Demikian yang dapat saya paparkan mengenai tugas Membuat Form Login & Register dengan framework CodeIgniter, Terima Kasih