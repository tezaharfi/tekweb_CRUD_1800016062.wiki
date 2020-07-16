Membuat Operasi CRUD Dengan CodeIgniter 4
Setelah kemarin membuat login form, sekarang kita akan lanjutkan untuk membuat halaman user yang di dalamnya memuat CRUD(Create, Read, Update, Delete).
langkah langkah untuk membuat operasi CRUD dengan Codeigniter 4 
1. Pertama membuat fungsi untuk menampilkan data yang berada di dalam file model, masuk ke file M_user dan tambahkan kode seperti dibawah ini
![1](https://user-images.githubusercontent.com/62320683/87676357-b7c51f80-c7a2-11ea-84ff-7d58a8aebfaf.PNG)
2. Lalu membuat controler user untuk menampilkan viewnya nanti, tambahka kodenya seperti dibawah ini 
![2](https://user-images.githubusercontent.com/62320683/87676646-0ecaf480-c7a3-11ea-9750-37a4bc0b95b5.PNG)
3. kemudian membuat halaman user view di dalam folder view untuk menampilkan datanya , masukkan kode nya seperti dibawah ini 
![3 1](https://user-images.githubusercontent.com/62320683/87676925-5fdae880-c7a3-11ea-865a-f95d83a9230d.PNG)
![3 2](https://user-images.githubusercontent.com/62320683/87676935-623d4280-c7a3-11ea-87f7-9573d5b3d27f.PNG)
4. Setelah membuat halaman user, kita lanjut membuat halaman tambah data didalam folder view 
![4](https://user-images.githubusercontent.com/62320683/87677079-8ac53c80-c7a3-11ea-9181-452523a47dd7.PNG)
5. Lalu membuat halaman edit data, sama seperti kita membuat halaman tambah data yang ada di folder view. Yang nantinya untuk menampilkan halaman untuk edit data Masukkan kodenya sperti dibawah ini
![5](https://user-images.githubusercontent.com/62320683/87677296-cbbd5100-c7a3-11ea-8c45-4729603e4308.PNG)
6. kembali ke model dan buka M_user untuk membuat fungsi CRUD nya nanti. kita tambahakna untuk fungsi menambah datanya pada model. Masukkan kodenya seperti dibawah ini
![6](https://user-images.githubusercontent.com/62320683/87677907-7d5c8200-c7a4-11ea-946e-0b269d74df59.PNG)
7. Lalu membuat fungsi menghapus data pada model, masih dalam file M_user. Tambahkan filenya seperti dibawah ini 
![7](https://user-images.githubusercontent.com/62320683/87678409-17bcc580-c7a5-11ea-962c-976b5e99be48.PNG)
8. kemudian membuat fungsi untuk update data pada model, tambahkan kodenya seperti dibawah ini
![8](https://user-images.githubusercontent.com/62320683/87678710-75e9a880-c7a5-11ea-8d39-1a030e599c64.PNG)
9. Setelah itu masuk kedalam Controller dan tambahkan fungsi tambah data didalam user. tambahkan kodenya seperti dibawah ini
![9](https://user-images.githubusercontent.com/62320683/87678895-b2b59f80-c7a5-11ea-91c0-5053589bce0e.PNG)
10. tambahkan fungsi delete didalam controler user , yang berfungsi untuk menghapus data. Masukkan kodenya seperti dibawah ini
![10](https://user-images.githubusercontent.com/62320683/87679011-daa50300-c7a5-11ea-9d5b-1942efc453b4.PNG)
11. Kemudian tambahkan fungsi edit dan update didalam controller user, yang fungsinya untuk mengedit data dan updata data nya nanti. Masukkan kodenya seperti dibawah ini 
![11](https://user-images.githubusercontent.com/62320683/87679174-0fb15580-c7a6-11ea-8a2d-1c68cfd908a1.PNG)
12. lalu kita coba akses dengan localhost:8080/login, berikut tampilan hasil akhirnya
- login terlebih dahulu, masukkan email address dan password
![13](https://user-images.githubusercontent.com/62320683/87679504-7767a080-c7a6-11ea-808e-cb9c4a4a4a56.PNG)
-Setelah login Sukses tampilan halaman akan menampilkan data user 
![14](https://user-images.githubusercontent.com/62320683/87679612-98c88c80-c7a6-11ea-9006-62b44476c1a2.PNG)
-Lalu kita coba tambah data, klik tombol tambah data untuk menambahkan data user 
![15](https://user-images.githubusercontent.com/62320683/87679735-bb5aa580-c7a6-11ea-8435-e00657bb878c.PNG)
- lalu klik save , setelah itu akan kembalik ke halaman user dan menampilkan data yang sudah ditambahkan 
![16](https://user-images.githubusercontent.com/62320683/87679993-12f91100-c7a7-11ea-86e0-b9145c8efe36.PNG)
- kemudian kita coba delete data yang ingin kita hapus, klik tombol delete dan akan menampilkan alert data ingin didelete
![17](https://user-images.githubusercontent.com/62320683/87680221-581d4300-c7a7-11ea-9446-55eba0292a41.PNG)
- untuk edit data user, kita bisa langsung klik tombol edit. lalu akan masuk ke halaman edit data
![18](https://user-images.githubusercontent.com/62320683/87680376-8dc22c00-c7a7-11ea-80b6-7a1c6c1773f3.PNG)
- setelah itu kita akan kembali ke halaman data user dan data yang sudah kita edit sudah update dan tampilan seperti dibawah ini
![19](https://user-images.githubusercontent.com/62320683/87680473-adf1eb00-c7a7-11ea-866e-e55542432237.PNG)