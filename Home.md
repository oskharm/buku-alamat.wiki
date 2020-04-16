## Membuat Aplikasi Buku Alamat Menggunakan Angular & CodeIgniter

### 1. Installasi Angular
Hal yang pertamakali dilakukan ketika installasi Angular adalah installasi NodeJs lalu installasi Angular.

### 2. Membuat Project
Setelah melakukan installasi tersebut, selanjutnya adalah membuat project dengan cmd menggunakan perintah 
```
ng new buku-alamat
```        
Kemudian kita pilih CSS sebagai komponen untuk mengatur tampilannya
![1](https://user-images.githubusercontent.com/62317015/79347714-315c3000-7f5e-11ea-9d52-12400edd6dc5.png)

Tunggu proses pembuatan project hingga selesai, jika sudah selesai maka jalankan servis angular dengan memasukkan perintah 
```
ng serve
```
![2](https://user-images.githubusercontent.com/62317015/79399888-be2eda00-7fae-11ea-9b1c-60184d9e8a4b.png)
![ng serve](https://user-images.githubusercontent.com/62317015/79399894-c25af780-7fae-11ea-95fe-e265614fac18.PNG)

Setelah proses compile selesai, kita bisa melihat tampilannya dengan membuka `localhost:4200` pada web browser.
![3](https://user-images.githubusercontent.com/62317015/79400632-f9320d00-7fb0-11ea-8d17-ade5067abc6c.PNG)

### 3. Installasi Template
Pada kali ini kita akan menggunakan material design yang telah disediakan oleh angular sebagai komponen UI dari aplikasi yang akan dibuat. Pada saat awal membuat project angular, angular tidak menyediakan template, untuk itu kita dapat menambahkan template secara manual dengan mengetikkan perintah berikut untuk menambahkan material design 
```
ng add @angular/material 

