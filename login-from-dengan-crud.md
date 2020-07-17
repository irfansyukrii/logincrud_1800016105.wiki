oke pada pertemuan kali ini kita akan melanjutkan dari pertemuan sebelumnya login form dengan codeigniter 4, sekarang kita akan menggunakan CRUd
<br>
tentu kita akan menggunakan database yang kemaren dan aplikasi kemaren juga
<br> oke langsung saja, cekidot

1.  Pada file models/M_user Tambahkan fungsi getUser untuk mengambil data tabel dari database,
<br> saveUser untuk menyimpan data dari Model tambah data, 
<br> updateUser untuk menyimpan perubahan data dari halaman user_edit.php, 
<br> deleteUser untuk menghapus data 
![](https://user-images.githubusercontent.com/62322848/87809688-faabf380-c885-11ea-80e7-9c66a590e6d2.png)

2. Pada file Controllers/login buat controller login dan sesuaikan codingan seperti dibawah 

![](https://user-images.githubusercontent.com/62322848/87809690-fb448a00-c885-11ea-9b9e-248c47093e51.png)

3. Pada controller/user kita tambahkan fungsi add_new, save, edit, updateData, delete dan sesuaikan codinganya 

![](https://user-images.githubusercontent.com/62322848/87809692-fbdd2080-c885-11ea-90f7-712ca1c9142a.png)

4. Pada views/user_form isikan code seperti dibawah ini 

![](https://user-images.githubusercontent.com/62322848/87809694-fbdd2080-c885-11ea-871d-5c7c58d01bf5.png)

5. Pada views/user_view

![](https://user-images.githubusercontent.com/62322848/87809697-fc75b700-c885-11ea-9573-36d7574d29ce.png)

![](https://user-images.githubusercontent.com/62322848/87809660-f2ec4f00-c885-11ea-82fc-08002bff37d3.png)

6. Pada folder views kita buat file user_view_edit.php, dan kita buat codingan seperti berikut

![](https://user-images.githubusercontent.com/62322848/87809665-f4b61280-c885-11ea-9799-6703e164cab5.png)

7. Pada folder views kita buat file user_tambah_data.php, dan kita buat codingan seperti berikut 

![](https://user-images.githubusercontent.com/62322848/87809667-f54ea900-c885-11ea-88ef-40cd749a7a0c.png)

Hasil codingan diatas :


Halaman Berhasil Login 
![](https://user-images.githubusercontent.com/62322848/87809671-f5e73f80-c885-11ea-9104-e9daa003cd51.png)
Halaman Tambah data 
![](https://user-images.githubusercontent.com/62322848/87809675-f67fd600-c885-11ea-8429-6b747db42be1.png)
Halaman Utama setelah kita menambahkan data 
![](https://user-images.githubusercontent.com/62322848/87809678-f7186c80-c885-11ea-99b7-535c97badf88.png)
Halaman Edit data 
![](https://user-images.githubusercontent.com/62322848/87809681-f8499980-c885-11ea-8fc0-efcc5f447d63.png)
Halaman utama setelah kita mengedit sebuah data 
![](https://user-images.githubusercontent.com/62322848/87809682-f8e23000-c885-11ea-93a2-1d95d0e94fc6.png)
Alert delete data 
![](https://user-images.githubusercontent.com/62322848/87809684-f97ac680-c885-11ea-835f-37bb0a1cb4fd.png)
Halaman utama setelah kita hapus salah satu data 
![](https://user-images.githubusercontent.com/62322848/87809687-fa135d00-c885-11ea-9d42-294296801f08.png)