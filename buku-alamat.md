1.	Praktikum  ini membuat aplikasi buku alamat dengan fungsional CRUD (Create, Read, Update, Delete). Pertama kia akan masuk ke direktori project kita kemudian ketikkan perintah ng new buku-alamat pilih Y dan CSS.
 
2.	Masuk ke folder buku-alamat dan ketik ng serve. 
3.	integrasikan material desain kedalam projek angular kita dengan perintah ng add @angular/material.

 
4.	Isi app.module.ts . 
 
5.	Isi app.component.seperti gambar di bawah ini.
 
6.	Isi app.component.html I bwah ini.
 
7.	Untuk melakukan component baru untuk mendesain dialog tambah alamat gunakan perintah ng generate component tambah-alamat.
 
8.	Isi app.component.ts dibawah ini.
 
9.	membuat komponen detail-alamat. 
 
10.	Kemudian pada detail-alamat.component.html seperti kode di bawah.
 
11.	Pada app.module.
 
12.	Import komponen detail alamat pada app.component.ts dan tambahkan fungsi detailAlamat() .
 
13.	app.component.html tambahkan kode untuk memanggil fungsi detailAlamat() .
 
14.	Buat komponen dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi (shortcut).
 
15.	Masukkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.
 
16.	Tambahkan fungsi konfirmasiHapus() pada app.component.ts dan jangan ketinggalan di gnti dengan import komponen DialogKonfirmasiComponent.
 
17.	Tambahkan kode pada file dialog-konfirmasi.component.sepertidi bawah ini.
 
18.	Terdapat error seperti ini pada DialogKonfirmasi.component.ts diperbaiki dengan cara sebagai berikut.
 
 
Membuat Dialog Edit Data
1.	Untuk membuat dialog edit data Membutuhkan tersedianya server untuk penyimpanan data. Untuk menghubungkan antara aplikasi angular dengan server kita akan menggunakan PHP. Sebagai media perantaranya kita menggunakan API. Jangan lupa untuk mengaktifkan xampp. Langkah pertama adalah install Codeigniter(framework php) setelah terdownload taruh folder pada htdocs xampp. 
2.	Setelah itu agar aplikasi angular dapat terhubung dengan API Codeigniter pasang modul HTTP pada app.module.ts
 
3.	Lalu pada cmd ketik perintah ng g service api untuk membuat api.service.ts
 
4.	Pada file api.service.ts ketik kode sepertidi bawah.
 
5.	Untuk memanggil data pada server tambahkan kode pada file app.component.ts
 
6.	Nyalakan apache dan mysql pada xampp. Buka localhost pada browser. Buka console pada network status. Seperti gambar dibawah maka permintaan data dari aplikasi angular sudah berjalan dengan lancer.

 
7.	Kemudian buat database dengan nama buku_alamat pada phpmyadmin dengan caraa ketik localhost/phpmyadmin pada browser.

 
8.	Buat tabel alamat secara manual dengan atribut sebagai berikut. 
 
9.	Lalu masukkan perintah insert into ke SQL seperti di bawah ini.

 
10.	selanjutnya pada folder rest-api/application/config/database.php isikan buku_alamat (nama database yang telah kita buat) pada atribut database 
 
11.	Pada api.service.ts tambahkan kode seperti dibwah ini.
 
12.	Ubah fungsi getData() pada file app.component.ts menjadi di bawah ini.
 
13.	Periksa apakah data alamat yang disediakan oleh API Codeigniter telah tersedia dengan membuat console network pada browser.
 
14.	Ubah app.component.html seperti dibawah.
 
15.	Tambahkan fungsi simpan(data) pada api.service.ts
 
16.	Import dan tambahkan kode pada file tambah-alamat.component.ts
 
17.	Modifikasi tambah-alamat.component.html menjadi seperti berikut.
 
18.	Import dan modifikasi file seperti dibawah.
 
19.	Pada app.component.ts ubah fungsi buatAlamat(). This.dialogRef.close(true); ubah menjadi this.getData();
 
20.	Modifikasi file app.component.html untuk manampilkan detail data yang tersimpan.
 
21.	Tambahkan kode data:item pada fungsi detailAlamat(item) di file app.component.ts
 
22.	Pada detail-alamat.component.ts  tambahkan kode seperti dibwah.
 
23.	Tambahkan kode pada detail-alamat.component.html seperti dibwah.
 
24.	Tambahkan fungsi editAlamat(data) pada app.component.ts seperti dibwah.
 















25.	Modifikasi tambah-alamat.component.ts seperti dibwah.
 
26.	Tambahkan kode pada fungsi buatAlamat() pada app.component.ts seperti dibwah.
 
27.	Tambahkan kode pada app.component.ts seperti berikut.
 
28.	Pastikan pada button delete telah ditambah parameter id
 
29.	Pada api.service.ts tambahkan fungsi seperti gambar dibwah.
 
30.	Langkah terakhir adalah mendistribusikan aplikasi ke website. Jalankan perintah ng build –base-href ./ pada cmd . kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp. Pastikan nama folder adalah buku-alamat. 
 
31.	Kemudian buka pada browser anda localhost/buku-alamat.
 

