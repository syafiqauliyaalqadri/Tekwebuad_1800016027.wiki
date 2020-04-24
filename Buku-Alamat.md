sebelumnya catatan ini bersumber atau bereferensi dari dosen saya dengan link http://labs.ruang-ekspresi.id/materi/codestory-buku-alamat-angular-codeigniter/#18

# 1. Pengantar
![01](https://user-images.githubusercontent.com/62331636/80203055-2473c680-8659-11ea-9d88-04f7158dff49.PNG)

Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.
Skema Aplikasi Skema aplikasi yang akan kita buat adalah seperti ditunjukkan pada gambar berikut ini:
![1](https://user-images.githubusercontent.com/62331636/80201373-9eef1700-8656-11ea-9867-28301f7b0dd2.PNG)

Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP.

# 2. Kebutuhan Sistem
Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.

# 3. Instalasi Angular
Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

# 4. Memulai Angular
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux. Tulislah perintah berikut:

ng new buku-alamat

Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:

![2](https://user-images.githubusercontent.com/62331636/80201379-a1517100-8656-11ea-8a60-21573f36be6e.png)

Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:

![3](https://user-images.githubusercontent.com/62331636/80201383-a31b3480-8656-11ea-8846-cea4b40e691c.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.

![4](https://user-images.githubusercontent.com/62331636/80201392-a57d8e80-8656-11ea-99ae-181933c2f6da.png)

# 5. Memasang Template
Secara default Angular tidak menyedikan template yang memungkinkan bagi pengembang untuk membuat desain user interface dengan mudah. Angular hanya menyediakan arsitektur utama. Namun pengembang dapat menggabungkan sistem Angular dengan beberapa framework user interface seperti Material Desain, Bootstrap, Uikit, maupun Onsen.

Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.

Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

![5](https://user-images.githubusercontent.com/62331636/80201398-a6aebb80-8656-11ea-9c89-6a583e85393d.png)

# Menerapkan Template dalam Aplikasi
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

1.Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:

![6](https://user-images.githubusercontent.com/62331636/80201399-a7dfe880-8656-11ea-9dc4-c54efbd0de68.png)

2.Memasukkan komponen desain pada app.component.html Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![7](https://user-images.githubusercontent.com/62331636/80201404-a9111580-8656-11ea-804a-4e09e3d37168.png)

# 6. Membuat Desain UI
Pembuatan desain UI seperti tampilan diatas adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.

Alur aktivitas yang akan kita buat adalah sebagai berikut:

Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.
# 7. Membuat Toolbar
Modul komponen toolbar sudah dimasukkan pada tahap sebelum ini. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut:

1. Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![9](https://user-images.githubusercontent.com/62331636/80201614-fbeacd00-8656-11ea-9af6-0da71cf078a7.png)

2. Tambahkan modul komponen Button pada app.module.ts

![10](https://user-images.githubusercontent.com/62331636/80201619-fd1bfa00-8656-11ea-8b63-4240688e7f77.png)

3. Tambahkan button pada app.component.html didalam Toolbar

![11](https://user-images.githubusercontent.com/62331636/80201626-ff7e5400-8656-11ea-8a8d-ccc394eab613.png)

# 8. Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![12](https://user-images.githubusercontent.com/62331636/80201628-01481780-8657-11ea-9c15-c6a6c8c30671.png)

2. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![13](https://user-images.githubusercontent.com/62331636/80201633-01e0ae00-8657-11ea-947b-5fac8d041a5d.png)

3. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![14](https://user-images.githubusercontent.com/62331636/80201637-03aa7180-8657-11ea-8818-42944d3d0a38.png)

Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:

Pada app.module.ts
![16](https://user-images.githubusercontent.com/62331636/80201647-06a56200-8657-11ea-8943-0f0f614833dc.png)

# 9. Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:


![17](https://user-images.githubusercontent.com/62331636/80201650-07d68f00-8657-11ea-9828-59b383a1a461.png)

Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts

![18](https://user-images.githubusercontent.com/62331636/80201656-0907bc00-8657-11ea-85cb-0227a6c9c3aa.png)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

![19](https://user-images.githubusercontent.com/62331636/80201707-1c1a8c00-8657-11ea-8b0b-79da4ffac98b.png)

Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:

![20](https://user-images.githubusercontent.com/62331636/80201713-1e7ce600-8657-11ea-8050-caaca8c8eaad.png)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:

![21](https://user-images.githubusercontent.com/62331636/80201717-1fae1300-8657-11ea-944a-b952ca8a8e7d.png)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.

![22](https://user-images.githubusercontent.com/62331636/80201719-20df4000-8657-11ea-977a-389f32ea0f88.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:

![23](https://user-images.githubusercontent.com/62331636/80201727-22a90380-8657-11ea-963d-0a5f5a4f8372.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.

![24](https://user-images.githubusercontent.com/62331636/80201728-23419a00-8657-11ea-9a25-dfb43d496a13.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![25](https://user-images.githubusercontent.com/62331636/80201729-2472c700-8657-11ea-8bef-eef67c67b7f2.png)

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

# 10. Dialog Detail Alamat

![26](https://user-images.githubusercontent.com/62331636/80201730-25a3f400-8657-11ea-9ab6-aba2c4eaaf9f.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

![27](https://user-images.githubusercontent.com/62331636/80201734-26d52100-8657-11ea-9538-844f76c0297c.png)

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:

![28](https://user-images.githubusercontent.com/62331636/80201736-276db780-8657-11ea-9f30-11416cfa14cd.png)

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![29](https://user-images.githubusercontent.com/62331636/80201740-289ee480-8657-11ea-90f0-95fd3ef835a5.png)
![30](https://user-images.githubusercontent.com/62331636/80201744-29d01180-8657-11ea-8764-721be095cfca.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![31](https://user-images.githubusercontent.com/62331636/80201752-2a68a800-8657-11ea-9a17-b4ba934a9b9f.png)

# Membuat Dialog Konfirmasi Hapus Data

![32](https://user-images.githubusercontent.com/62331636/80201754-2b99d500-8657-11ea-9974-402d64fa3efd.PNG)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

![33](https://user-images.githubusercontent.com/62331636/80202076-a8c54a00-8657-11ea-9d5a-c54e56342d72.png)

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.

![34](https://user-images.githubusercontent.com/62331636/80201947-7fa4b980-8657-11ea-8c40-79a27a6059ab.png)
![35](https://user-images.githubusercontent.com/62331636/80201955-80d5e680-8657-11ea-8e15-b2ac84ce836e.png)

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.

![36](https://user-images.githubusercontent.com/62331636/80201960-82071380-8657-11ea-8838-2d485be821e8.png)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![37](https://user-images.githubusercontent.com/62331636/80201961-83384080-8657-11ea-91fd-a9a26b288658.png)

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.

# 11. Membuat API menggunakan Codeigniter
Pada tahap ini saya asumsikan Anda sudah memiliki Apache web service. Jika aplikasi tersebut belum terpasang pada perangkat Anda maka Anda dapat menggunakan aplikasi XAMPP yang dapat membantu Anda membuat web service dengan mudah. Bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/ jika membutuhkan.

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal)

# Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter.

Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

# Mengatur Koneksi HTTP Angular
Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:

![38](https://user-images.githubusercontent.com/62331636/80201965-85020400-8657-11ea-9dcf-b3cba3d83566.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![39](https://user-images.githubusercontent.com/62331636/80201970-859a9a80-8657-11ea-81b1-866314bd1854.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.

![40](https://user-images.githubusercontent.com/62331636/80201975-87645e00-8657-11ea-99d9-b03ed2dd38f2.png)

Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:

![41](https://user-images.githubusercontent.com/62331636/80202145-c8f50900-8657-11ea-989d-7c648f53d1a0.png)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.

![42](https://user-images.githubusercontent.com/62331636/80202156-cb576300-8657-11ea-9891-8ea3c391dbef.png)

Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:



Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

# 12. Menampilkan Data Server
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.

Menyediakan Data pada API
Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.

Buatlah data sample dengan mengeksekusi kode sql berikut ini:

![43](https://user-images.githubusercontent.com/62331636/80202161-cc889000-8657-11ea-8ba9-8ab938315cb3.png)

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![44](https://user-images.githubusercontent.com/62331636/80202163-cdb9bd00-8657-11ea-9ead-71e6c29e8446.png)

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![45](https://user-images.githubusercontent.com/62331636/80202171-d01c1700-8657-11ea-8afd-6b5b84edcaa9.png)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

# Menampilkan Data pada Aplikasi Angular
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

![46](https://user-images.githubusercontent.com/62331636/80202174-d0b4ad80-8657-11ea-97ff-2d841a8427ac.png)

kedua, Update file app.component.ts.

![47](https://user-images.githubusercontent.com/62331636/80202181-d27e7100-8657-11ea-8db2-d48b37d37c32.png)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![48](https://user-images.githubusercontent.com/62331636/80202189-d3af9e00-8657-11ea-827c-878fab7072bf.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:

![49](https://user-images.githubusercontent.com/62331636/80202191-d4e0cb00-8657-11ea-8557-3187107839b3.png)

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

![50](https://user-images.githubusercontent.com/62331636/80202194-d6aa8e80-8657-11ea-8002-b7bb8f001806.png)

Gambar di atas merupakan contoh tampilan data yang berhasil diambil dari server.

# 13. Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:

![51](https://user-images.githubusercontent.com/62331636/80202204-d7dbbb80-8657-11ea-8b14-ac8386ed160c.png)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:

![52](https://user-images.githubusercontent.com/62331636/80202206-d8745200-8657-11ea-8c4e-0f91e551c71b.png)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:

![53](https://user-images.githubusercontent.com/62331636/80202210-da3e1580-8657-11ea-8fc6-7e81888b3b38.png)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:

![54](https://user-images.githubusercontent.com/62331636/80202213-db6f4280-8657-11ea-9749-bda8af6c9d9d.png)

# Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

![55](https://user-images.githubusercontent.com/62331636/80202214-dca06f80-8657-11ea-94c5-cc03dc8eb144.png)

# 14. Menampilkan Data
Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.

![56](https://user-images.githubusercontent.com/62331636/80202215-ddd19c80-8657-11ea-82f6-745797a318e6.png)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).

Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut:

![57](https://user-images.githubusercontent.com/62331636/80202218-df9b6000-8657-11ea-8ade-c11321f30834.png)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.

Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:

![58](https://user-images.githubusercontent.com/62331636/80202223-e0cc8d00-8657-11ea-82bb-c0784af24abc.png)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

Keempat, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:

![59](https://user-images.githubusercontent.com/62331636/80202229-e2965080-8657-11ea-898d-9307b4de4e28.png)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

# 15. Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![60](https://user-images.githubusercontent.com/62331636/80202233-e4601400-8657-11ea-8567-e8bd9f55527b.png)

Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:

![61](https://user-images.githubusercontent.com/62331636/80202236-e5914100-8657-11ea-9009-9512fa6f5670.png)

Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.

Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:

![62](https://user-images.githubusercontent.com/62331636/80202243-e7f39b00-8657-11ea-9317-291465e8c2ce.png)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:

![63](https://user-images.githubusercontent.com/62331636/80202248-e924c800-8657-11ea-9236-1a635c1298a7.png)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.

# 16. Menghapus Data
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:



![64](https://user-images.githubusercontent.com/62331636/80202252-eaee8b80-8657-11ea-8fa8-219f2474e56b.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.

![65](https://user-images.githubusercontent.com/62331636/80202260-efb33f80-8657-11ea-8f33-c10e6b99b470.png)

# 17. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

![66](https://user-images.githubusercontent.com/62331636/80202272-f17d0300-8657-11ea-87a5-2592985699b0.png)

Perintah tersebut akan menciptakan folder dist pada proyek Angular.

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web

File yang berada dalam folder dist tersebut dapat juga Anda taruh pada hosting web sehingga dapat diakses melalui internet.