# Membuat Operasi CRUD Dengan CodeIgniter 4
Setelah sebelumnya kita membuat form login dengan CI 4, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Kita akan menggunakan database yang sebelumnya sudah kita buat di tutorial form login. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

Oke, let’s get started…

## Membuat halaman user CRUD
### 1. Membuat fungsi untuk menampilkan data
Kita akan membuat fungsi untuk menampilkan data yang ada di database. Kita buka model **M_user** kemudian tambahkan fungsi **get_user** berikut.

![1](https://user-images.githubusercontent.com/62331636/87844334-d20c1400-c8ee-11ea-9f82-b27fe273c47b.jpg)

### 2. Membuat controller user
Selanjutnya kita buat controller untuk menampilkan viewnya, buat dengan nama **User**, kemudian tambahkan kode berikut ini.

![2](https://user-images.githubusercontent.com/62331636/87844335-d3d5d780-c8ee-11ea-9bd9-d740063a1347.jpg)

Kode diatas berfungsi untuk menampilkan data yang sudah kita buat di database ke dalam view **user_view** yang akan kita buat. Kita juga bisa membawa data ke dalam view tersebut dengan memasukkan parameter **$data**, kemudian **user** akan menjadi variabel baru atau data baru yang bisa kita tambahkan di dalam view tersebut.

### 3. Membuat halaman user view
Sekarang kita akan membuat halaman untuk menampilkan datanya, di folder **Views** buat file dengan nama **user_view** kemudian tambahkan kode berikut.

![3](https://user-images.githubusercontent.com/62331636/87844338-d59f9b00-c8ee-11ea-8300-c1ef504e18f7.jpg)
![4](https://user-images.githubusercontent.com/62331636/87844340-d7695e80-c8ee-11ea-9ee7-5977c2ea4de8.jpg)

Kita menggunakan html untuk membuat viewnya. Pada kode diatas menggunakan framework **bootstrap** untuk menyusun halaman tersebut supaya lebih rapi. Lalu kita juga sudah menambahkan tombol / button **tambah data**, **edit**, **delete**, dan juga **logout**. Kemudian kita juga menambahkan fungsi pada kode javascriptnya untuk memunculkan dialog konfirmasi apabila tombol hapus di klik.

Bila kita perhatikan pada button tambah data terdapat **href="/user/tambahdata"** yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi **tambahdata**. Fungsi **tambahdata** akan kita buat juga nantinya.

Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.

Kemudian pada kode ini

![5](https://user-images.githubusercontent.com/62331636/87844341-d801f500-c8ee-11ea-8ba0-7d596215ce5f.jpg)

Terdapat fungsi hapusData dengan parameter id yang akan dikirm ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi, jika OK di klik maka akan mengarah ke controller user method delete dan membawa parameter id sesuai data yang di pilih. Kemudian di atribut buttonnya di tambahkan onclick="hapusData(<?= $row['user_id']; ?>)" untuk memanggil fungsi yang ada pada javascript tersebut.

### 4. Membuat halaman tambah data
Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.

![6](https://user-images.githubusercontent.com/62331636/87844343-d9332200-c8ee-11ea-8901-f4f2a536f994.jpg)
![7](https://user-images.githubusercontent.com/62331636/87844344-da644f00-c8ee-11ea-82d9-86a70870ffc0.jpg)

Bila diperhatikan atribut formnya yaitu action="/user/save" method="POST" artinya ketika tombol save di klik maka akan diarahkan dengan controller user dan memanggil fungsi save yang akan kita buat nanti dan juga menggunakan method POST untuk mengirim data.

### 5. Membuat halaman edit data
Sama seperti sebelumnya kita buat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode berikut ini.

![8](https://user-images.githubusercontent.com/62331636/87844346-dc2e1280-c8ee-11ea-9342-2ff8dc364991.jpg)
![9](https://user-images.githubusercontent.com/62331636/87844352-e9e39800-c8ee-11ea-8a4c-90bf68d033b2.jpg)

Terdapat atribut action="/user/updateData" method="POST" pada formnya yang mengarah ke controller user dan fungsi updateData yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST.

### 6. Membuat fungsi untuk menambah data pada model
Sekarang kita buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.

![10](https://user-images.githubusercontent.com/62331636/87844353-ebad5b80-c8ee-11ea-9488-c6b053397fa9.jpg)

Artinya insert into table user dengan membawa parameter data yang akan di dapatkan dari controller nantinya.

### 7. Membuat fungsi untuk menghapus data pada model
Masih di dalam model M_user tambahkan fungsi untuk menghapus data berikut.

![11](https://user-images.githubusercontent.com/62331636/87844354-ecde8880-c8ee-11ea-8dff-ed2f6b020161.jpg)

Artinya kita akan menghapus data tersebut bedasarkan parameter id yang dibawa dari controller.

### 8. Membuat fungsi untuk update data pada model
Kemudian tambahkan satu fungsi lagi di M_user untuk melakukan update data.

![13](https://user-images.githubusercontent.com/62331636/87844356-ee0fb580-c8ee-11ea-8194-3be8f35ae6dd.jpg)

### 9. Membuat fungsi tambah data di controller **user**
Oke sekarang masuk ke dalam controller User kemudian tambahkan fungsi berikut.

![9](https://user-images.githubusercontent.com/62331636/87844760-2addab80-c8f3-11ea-96c0-214c0042b80c.jpg)

Pada fungsi diatas kita arahkan dulu ke halaman view tambah data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi **saveUser** untuk menyimpan datanya ke database lalu di redirect lagi ke halaman user untuk menampilkan data tersebut.

### 10. Membuat fungsi delete
Masih di dalam controller, kita buat fungsi **delete** untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan ke method delete ini.

![10](https://user-images.githubusercontent.com/62331636/87844761-2ca76f00-c8f3-11ea-8c7f-a293ec93d030.jpg)


### 11. Membuat fungsi edit dan update data
Kemudian kita buat fungsi lagi di dalam controller user untuk edit dan hapus data, tambahkan kode berikut.

![11](https://user-images.githubusercontent.com/62331636/87844762-2d400580-c8f3-11ea-8f90-c62b9856bdf3.jpg)

Ketika tombol edit di klik pada halaman user maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user untuk menampilkan data.

### 12. Redirect dari login ke user
Terakhir kita akan redirect ke halaman user apabila berhasil login. Pada artikel sebelumnya yang sudah kita buat yaitu tentang login form, kita hanya tinggal mengganti viewnya saja ketika login berhasil.

![12](https://user-images.githubusercontent.com/62331636/87844763-2dd89c00-c8f3-11ea-8498-27e6e61bc168.jpg)

Kita bisa menggunakan kode diatas untuk masuk ke halaman user apabila berhasil login.

### 13. Hasil
Berikut tampilan atau hasil akhir dari kodingan diatas.

Login terlebih dahulu:

![13](https://user-images.githubusercontent.com/62331636/87844914-7c3a6a80-c8f4-11ea-965d-894786058508.png)

Tampilan halaman user ketika berhasil login dan menampilkan data user:

![14](https://user-images.githubusercontent.com/62331636/87844915-7e042e00-c8f4-11ea-9521-8a2f078ee92f.png)

Ketika tombol tambah data di klik, akan mengarah ke halaman untuk menambah data user:

![15](https://user-images.githubusercontent.com/62331636/87844917-7f355b00-c8f4-11ea-8a82-5bb4e87b6fa6.png)

Kembali ke halaman user setelah tombol save di klik dan menampilkan data termasuk yang sudah ditambahkan:

![16](https://user-images.githubusercontent.com/62331636/87844919-7fcdf180-c8f4-11ea-92c1-244d31954910.png)

Menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data:

![17](https://user-images.githubusercontent.com/62331636/87844920-80668800-c8f4-11ea-89dc-52bb417bfbcd.png)

Menampilkan halaman edit data ketika tombol edit di klik dan melakukan edit data pada form:

![18](https://user-images.githubusercontent.com/62331636/87844921-8197b500-c8f4-11ea-9081-cab65828c122.png)

Tampilan ketika data sudah berhasil di edit:


![19](https://user-images.githubusercontent.com/62331636/87844922-82304b80-c8f4-11ea-92bc-a7065c6046b0.png)

## Penutup
Sekian Tugas Saya mengenai CRUD dengan CI 4, **Wassalamualaikum warohmatullahi wabarakatuh**



