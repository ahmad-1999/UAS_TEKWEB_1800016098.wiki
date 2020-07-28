Aplikasi yang akan kita buat adalah aplikasi Restoran yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Skema Aplikasi resto tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. Dengan menggunakan Angular dan NodeJS.

Langkah - langkah pembuatan antara lain sebagai berikut :

1. Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan memasukkan perintah **ng new resto**, kemudian akan muncul output dialog would you like to add Angular Routing ? (y/N). kemudian ketikkan Y untuk membuat Angular routing yang berfungsi untuk mengatur navigasi halaman. Membuat component tambah-data, login dan home **ng g c tambah-data**, **ng g c login** dan **ng g c todo** makan akan menghasilkan seperti di bawah ini: ![image](https://user-images.githubusercontent.com/62317026/88600155-b85d9000-d097-11ea-8d01-90eb09a63544.png)

2. Menginstall material desain dengan perintah ng add @angular/material Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini : ![image](https://user-images.githubusercontent.com/62317026/88600330-2b670680-d098-11ea-8e4b-40e821dd6106.png) ![image](https://user-images.githubusercontent.com/62317026/88600362-42a5f400-d098-11ea-92dd-fb9db969489c.png)

3. Pada material login.component.html tulis skrip seperti di bawah ini : ![image](https://user-images.githubusercontent.com/62317026/88600600-d7a8ed00-d098-11ea-8ef0-cf65e19018ae.png)
Pada bagian login.component.ts seperti ini : ![image](https://user-images.githubusercontent.com/62317026/88600674-13dc4d80-d099-11ea-8383-d88b09dc0aad.png)
Dengan navigasi mengarah ke home username : test dan password : test,
Pada bagian css nya : ![image](https://user-images.githubusercontent.com/62317026/88600819-5f8ef700-d099-11ea-940a-68187a6a00f5.png)

4. Pada app-routing.module.ts untuk mengatur path navigasi nya : ![image](https://user-images.githubusercontent.com/62317026/88600934-9b29c100-d099-11ea-9e5c-0065ff3a480d.png)
Pada app.component.html : ![image](https://user-images.githubusercontent.com/62317026/88601318-9285ba80-d09a-11ea-92c4-6a2ebe94e4de.png)
Pada app.component.css : ![image](https://user-images.githubusercontent.com/62317026/88601538-1dff4b80-d09b-11ea-9572-4c8bea0159ac.png)

5. Membuat database seperti dibawah ini : ![image](https://user-images.githubusercontent.com/62317026/88601668-6d457c00-d09b-11ea-9d72-adbc3b26e8e1.png)

6. Menghubungkan database dengan rest-api menggunakan CI pertama masuk menu database pada config pilih database.php  lakukan seperti dibawah ini dengan dan sesuaikan dengan databasenya : ![image](https://user-images.githubusercontent.com/62317026/88601883-ce6d4f80-d09b-11ea-8079-2576155f701c.png)
Kemudian cari controllers dan pilih Api.php dan konfigurasi seperti ini: ![image](https://user-images.githubusercontent.com/62317026/88602100-358b0400-d09c-11ea-80e1-e76ef6535e7e.png) ![image](https://user-images.githubusercontent.com/62317026/88602118-463b7a00-d09c-11ea-969d-f31d83ebf35d.png)
Selanjutnya buat api service pada angular dengan perintah ** ng g service api** Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini. ![image](https://user-images.githubusercontent.com/62317026/88602431-fad59b80-d09c-11ea-917c-9e6ea71f4b28.png) 
dalam kode tersebut terdapat fungsi baca, simpan, ubah dan hapus.

7. Pada home.component.html tambah kan kode seperti ini : ![image](https://user-images.githubusercontent.com/62317026/88602673-6c154e80-d09d-11ea-9ad4-771964d37f22.png) 
Serta untuk home.component.css : ![image](https://user-images.githubusercontent.com/62317026/88602785-a7b01880-d09d-11ea-95de-59f7dbabb945.png)
Kemudian home.component.ts untuk menambahkan fungsi tambah data, edit dan hapus : ![image](https://user-images.githubusercontent.com/62317026/88602891-ea71f080-d09d-11ea-90e4-d6b13cc34f91.png) ![image](https://user-images.githubusercontent.com/62317026/88602912-f958a300-d09d-11ea-92c3-a67b42d245f7.png)

8. Untuk bagian tambah-data.component.html masukan kode berikut : ![image](https://user-images.githubusercontent.com/62317026/88603017-2f962280-d09e-11ea-9deb-c3233cc65bcf.png)
Pada tambah-data.component.ts masukan fungsi simpan data : ![image](https://user-images.githubusercontent.com/62317026/88603170-78e67200-d09e-11ea-8e73-51f2df90c94e.png)

9. Jangan lupa untuk app.module.ts tambahkan data yang sudah di buat : ![image](https://user-images.githubusercontent.com/62317026/88603316-bd720d80-d09e-11ea-82da-8b86c2ed2877.png)

10. Selesai membuat maka lakukan percobaan dengan menggunakan cmd dan masuk ke dalam folder resto dan lakukan perintah **ng serve**.

hasil : 

login ![image](https://user-images.githubusercontent.com/62317026/88603537-69b3f400-d09f-11ea-884e-3305aa45932e.png)

Halaman home ![image](https://user-images.githubusercontent.com/62317026/88603586-8e0fd080-d09f-11ea-8f26-798f2de328ad.png)

Tambah data ![image](https://user-images.githubusercontent.com/62317026/88603657-bd264200-d09f-11ea-81dc-f98729726c71.png)

Ubah data ![image](https://user-images.githubusercontent.com/62317026/88603725-ed6de080-d09f-11ea-9264-4f9d609c14d4.png)

Hapus ![image](https://user-images.githubusercontent.com/62317026/88604097-e85d6100-d0a0-11ea-9c3f-f43e90670c08.png)

