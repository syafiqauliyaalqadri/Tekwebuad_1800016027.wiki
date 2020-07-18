# Membuat Operasi CRUD Dengan CodeIgniter 4
Setelah sebelumnya kita membuat form login dengan CI 4, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete). Kita akan menggunakan database yang sebelumnya sudah kita buat di tutorial form login. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

Oke, let’s get started…

## Membuat halaman user CRUD
### 1. Membuat fungsi untuk menampilkan data
Kita akan membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut.