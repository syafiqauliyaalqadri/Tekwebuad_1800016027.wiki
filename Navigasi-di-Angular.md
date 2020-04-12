# Navigasi Pada Angular
Baiklah Pada pertemuan kali ini kita akan membahas Navigasi Pada Angular pertama tentu kita udah harus menginstall angular

pada pertemua kedua dan ketiga kita telah sampai pada peluncuran app dari angular dan sekarang kita akan memberi navigasi pada angular tersebut

pertama tampilan sekarang adalah seperti berikut dan kita akan memberi navigasi pada 3 praktikum saja sebagai contoh

![Capture](https://user-images.githubusercontent.com/62331636/79063779-4f176400-7cd6-11ea-8d77-9e4eb84be209.PNG)
kemudian kita akan membuka gitbash pada folder repository kita seperti berikut


![Untitled1](https://user-images.githubusercontent.com/62331636/79063905-4a9f7b00-7cd7-11ea-877f-a71885733968.png)

kemudian ketikan *ng generate componen pages/pratikum1 ng generate componen pages/pratikum2 ng generate component pages/pratikum3* karna kita akan melakukan navigasi pada 3 path seperti berikut

![1](https://user-images.githubusercontent.com/62331636/79063568-14f99280-7cd5-11ea-8287-2abeea5e8dfb.PNG)

kemudian kita buka file app.component.ts pada penyimpanan C:\Users\ASUS\tekweb1800016105\src\app tergantung penyimpanan kita masing-masing dan kita copy > import { Pratikum1Component } from './pages/pratikum1/pratikum1.component'; import { Pratikum2Component } from './pages/pratikum2/pratikum2.component'; import { Pratikum3Component } from './pages/pratikum3/pratikum3.component'; dan kita pindahkan ke app.routing.module.ts seperti berikut

![2](https://user-images.githubusercontent.com/62331636/79063583-280c6280-7cd5-11ea-8736-110f9bca796d.PNG)

kemudian kita buat path baru praktikum1 , praktikum2 , praktikum3 seperti berikut

![3](https://user-images.githubusercontent.com/62331636/79063608-4d00d580-7cd5-11ea-857b-44b2b939fa80.PNG)

kemudian pada file html kita tadi kita tambahkan link
agar bisa dipanggil, dan jangan lupa pada bagian bawah kita ketik (router-outlet)(/router-outlet) agar semua navigasi bisa tersinkron seperti gambar berikut

![4](https://user-images.githubusercontent.com/62331636/79063611-5427e380-7cd5-11ea-9373-7783cb1abc0f.PNG)

dan kita akan menambahkan tombol atau perintah untuk kembali, cara adalah dengan mengetikkan seperti pada gambar berikut

![5](https://user-images.githubusercontent.com/62331636/79063625-5be78800-7cd5-11ea-92ca-7a16740cfe9e.PNG)

maka hasilnya pada localhost4200 akan seperti berikut

![7](https://user-images.githubusercontent.com/62331636/79063632-6013a580-7cd5-11ea-9901-64fa11e98d43.PNG)

apabila kita klik praktikum 1 tampilannya

![8](https://user-images.githubusercontent.com/62331636/79063646-702b8500-7cd5-11ea-8117-0c1eb011877d.PNG)

apabila kita klik praktikum 2 tampilannya

![9](https://user-images.githubusercontent.com/62331636/79063658-7d487400-7cd5-11ea-984f-040a5f59721e.PNG)

apabila kita klik praktikum 3 tampilannya

![11](https://user-images.githubusercontent.com/62331636/79063668-88030900-7cd5-11ea-8fbe-e8b0aa7f4417.PNG)

apabila kita klik back maka akan kembali ke awal

