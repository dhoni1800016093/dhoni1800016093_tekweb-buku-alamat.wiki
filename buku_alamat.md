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
 
foto dibawah sudah berurut:

![image](https://user-images.githubusercontent.com/62323549/80219142-4aef2d00-866c-11ea-8450-088e1f0f4bf7.png)

![image](https://user-images.githubusercontent.com/62323549/80219160-504c7780-866c-11ea-9b6b-992d375326f5.png)

![image](https://user-images.githubusercontent.com/62323549/80219178-54789500-866c-11ea-82e4-382ab3f6bfb3.png)

![image](https://user-images.githubusercontent.com/62323549/80219211-5d696680-866c-11ea-830e-c7d54ca4e725.png)

![image](https://user-images.githubusercontent.com/62323549/80219227-60fced80-866c-11ea-903a-c19e4256e63b.png)

![image](https://user-images.githubusercontent.com/62323549/80219241-65290b00-866c-11ea-9b7a-f4c24cc26cbb.png)

![image](https://user-images.githubusercontent.com/62323549/80219261-6a865580-866c-11ea-9e7a-ddc65074545e.png)

![image](https://user-images.githubusercontent.com/62323549/80217745-69542900-866a-11ea-81d8-d7d2323297f4.png)

![image](https://user-images.githubusercontent.com/62323549/80217753-6f4a0a00-866a-11ea-8464-48221bb14b15.png)

![image](https://user-images.githubusercontent.com/62323549/80217811-81c44380-866a-11ea-80cd-8a958540cbcf.png)

![image](https://user-images.githubusercontent.com/62323549/80217827-88eb5180-866a-11ea-9303-e701ae5c9dd2.png)

![image](https://user-images.githubusercontent.com/62323549/80217843-91438c80-866a-11ea-9ed0-a6a455eb343c.png)

![image](https://user-images.githubusercontent.com/62323549/80217866-97d20400-866a-11ea-86c2-a0b9f72a11c2.png)

![image](https://user-images.githubusercontent.com/62323549/80217897-9f91a880-866a-11ea-917d-39aedbc5d602.png)

![image](https://user-images.githubusercontent.com/62323549/80217913-a3bdc600-866a-11ea-976e-2cbc9393622a.png)

![image](https://user-images.githubusercontent.com/62323549/80217929-aae4d400-866a-11ea-8142-eeb1184ae3ba.png)

![image](https://user-images.githubusercontent.com/62323549/80217951-b1734b80-866a-11ea-9c7c-03bd8a8d3dbe.png)

![image](https://user-images.githubusercontent.com/62323549/80217984-c354ee80-866a-11ea-91b5-a75f591d871d.png)

![image](https://user-images.githubusercontent.com/62323549/80217996-ca7bfc80-866a-11ea-882a-e922cb44fe9e.png)

![image](https://user-images.githubusercontent.com/62323549/80218005-cfd94700-866a-11ea-9880-e1c51c5271d1.png)

![image](https://user-images.githubusercontent.com/62323549/80218029-d49dfb00-866a-11ea-86c4-7f3485194153.png)

![image](https://user-images.githubusercontent.com/62323549/80218048-da93dc00-866a-11ea-8742-a9721df71e96.png)

![image](https://user-images.githubusercontent.com/62323549/80218066-e2538080-866a-11ea-8522-f90aec35413f.png)

![image](https://user-images.githubusercontent.com/62323549/80218083-e8496180-866a-11ea-8bd0-1d309679c31d.png)

![image](https://user-images.githubusercontent.com/62323549/80218095-ed0e1580-866a-11ea-8e4c-ce77d4bc1b07.png)

![image](https://user-images.githubusercontent.com/62323549/80218106-f1d2c980-866a-11ea-8b10-4c20ee9ed9bd.png)

![image](https://user-images.githubusercontent.com/62323549/80218110-f5665080-866a-11ea-864d-d2a8480722ef.png)

![image](https://user-images.githubusercontent.com/62323549/80218122-fb5c3180-866a-11ea-8c74-eeaf2358242d.png)

![image](https://user-images.githubusercontent.com/62323549/80218143-031bd600-866b-11ea-9ec1-acb1bc63a8a1.png)

![image](https://user-images.githubusercontent.com/62323549/80218158-06af5d00-866b-11ea-8d1d-68c1a8a7bdbe.png)

![image](https://user-images.githubusercontent.com/62323549/80218184-0ca53e00-866b-11ea-9a02-6a7187ef4d38.png)

![image](https://user-images.githubusercontent.com/62323549/80218200-12028880-866b-11ea-9754-9b4a91c6c8fa.png)

![image](https://user-images.githubusercontent.com/62323549/80218215-14fd7900-866b-11ea-929d-e2b93d6355b0.png)

![image](https://user-images.githubusercontent.com/62323549/80218227-19299680-866b-11ea-8cc1-801e7684b150.png)

![image](https://user-images.githubusercontent.com/62323549/80218237-1cbd1d80-866b-11ea-8a6e-c730a0a2fc4c.png)

![image](https://user-images.githubusercontent.com/62323549/80218244-1fb80e00-866b-11ea-894f-01a656c319e8.png)

![image](https://user-images.githubusercontent.com/62323549/80218251-234b9500-866b-11ea-9b7f-dbe96f070ddc.png)

![image](https://user-images.githubusercontent.com/62323549/80218265-29da0c80-866b-11ea-8179-d15ca47bf9f0.png)

![image](https://user-images.githubusercontent.com/62323549/80218274-2c3c6680-866b-11ea-9462-eee242917fc3.png)

![image](https://user-images.githubusercontent.com/62323549/80218287-30688400-866b-11ea-9e35-ba1203fb72cb.png)

![image](https://user-images.githubusercontent.com/62323549/80218299-3494a180-866b-11ea-8ce0-38913363ae2f.png)

![image](https://user-images.githubusercontent.com/62323549/80218309-38c0bf00-866b-11ea-9b14-50a878fd4305.png)

![image](https://user-images.githubusercontent.com/62323549/80218315-3b231900-866b-11ea-9f9b-b81d2e5140e4.png)

![image](https://user-images.githubusercontent.com/62323549/80218326-3fe7cd00-866b-11ea-8c75-9f4f5309c0af.png)

![image](https://user-images.githubusercontent.com/62323549/80218339-437b5400-866b-11ea-9717-0c77fb938ff9.png)

![image](https://user-images.githubusercontent.com/62323549/80218349-46764480-866b-11ea-9f0e-55e8b91bd191.png)

![image](https://user-images.githubusercontent.com/62323549/80218365-4aa26200-866b-11ea-9f34-7bd8bf790edd.png)

![image](https://user-images.githubusercontent.com/62323549/80218374-4e35e900-866b-11ea-9b00-3142ae51c863.png)
