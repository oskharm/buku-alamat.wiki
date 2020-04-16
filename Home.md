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
Pada kali ini kita akan menggunakan material design yang telah disediakan oleh angular sebagai komponen UI dari aplikasi yang akan dibuat. Pada saat awal membuat project angular, angular tidak menyediakan template, untuk itu kita dapat menambahkan template secara manual dengan mengetikkan perintah berikut pada cmd dengan lokasi direktori pada project kita untuk menambahkan material design. Diasana akan terdapat banyak template, pilih salah satu template yang akan digunakan.
```
ng add @angular/material 
```
![6](https://user-images.githubusercontent.com/62317015/79418880-d9fea400-7fdf-11ea-83ce-8e0bc95c730e.png)

Setelah proses installasi material selesai, selanjutnya adalah menerapkan template tersebut ke dalam aplikasi project kita.

Langkah pertama yaitu import modul component material design kedalam **app.module.ts** seperti kode dibawah ini
```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
//MATERIAL DESIGN COMPONENT
import {MatToolbarModule} from '@angular/material/toolbar'; // tambahan baru
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MatToolbarModule // tambahan baru
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
Setelah itu, memasukkan komponen desain pada **app.component.html**, masukkan kode dibawah ini. Kode yang sebelumnya bisa dihapus saja. 
```
<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
```
Kode diatas merupakan code untuk sebuah toolbar.

### 4. Membuat Desain UI
Desain UI yang akan kita buat adalah seperti gambar berikut:
![7](https://user-images.githubusercontent.com/62317015/79420985-23e98900-7fe4-11ea-962c-fb4620cb71f6.PNG)

Modul komponen toolbar sudah dimasukkan. Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar.
Tambahkan kode css ini kedalam **app.component.css**
```
.spacer {
	flex-grow: 1;
}
```
Lalu tambahkan modul komponen button kedalam **app.module.ts**
```
...
import {MatButtonModule} from '@angular/material/button';
...
.
.
imports: [
BrowserModule,
AppRoutingModule,
BrowserAnimationsModule,
MatToolbarModule,   
MatButtonModule,
]
```
Lalu tambahkan button kedalam **app.component.html** pada bagian toolbar
```
<mat-toolbar color="primary">
<span>
Aplikasi Buku Alamat
</span>
<span class="spacer"></span>
<button mat-button>Tambah Alamat</button>
</mat-toolbar>
```
### 5. Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang digunakan adalah card, list, icon, dan button.
Langkah yang pertama adalah meng import modul card, list, dan icon ke dalam app.module.ts
```
...
import {MatCardModule} from '@angular/material/card';
import {MatListModule} from '@angular/material/list';
import {MatIconModule} from '@angular/material/icon';
...
.
.
imports: [
..
MatCardModule,
MatListModule,
MatIconModule,
]
```
Selanjutnya kita tambahkan kode untuk card alamat kedalam **app.component.html. Di dalam card alamat ada tag icon, untuk memasukkan gambar pada icon, maka gambar tersebut diletakkan di dalam direktori `src/assets`. Nama gambar harus sesuai dengan nama gambar pada kode icon html.
Kode nya adalah sebagai berikut:
```
<div class="container">
<mat-card>
<mat-card-header>
  <mat-card-title>Daftar Alamat</mat-card-title>
</mat-card-header>
<mat-card-content>
  <mat-list>
    <mat-list-item>
      <img matListAvatar src="assets/avatar.png" alt="...">
      <h3 matLine> Nama Lengkap </h3>
      <p matLine>
        <span> nama@domain.com </span>           
      </p>           
    </mat-list-item>
  </mat-list>
 </mat-card-content>
</mat-card>
</div>
```
Lalu tambahkan kode css berikut ke dalam **app.component.css**
```
.container{
padding: 50px 100px 50px 100px;
}
```
Kemudian membuat list menu pada card alamat. Pada list menu tersebut akan menampilkan daftar menu yang apabila tombol ditekan akan muncul popup yang berisi Detail, Edit, dan Delete. 
Untuk menampilkan menu di dalam list, kita harus import modul `matMenuModule` pada **app.module.ts**. 
Tambahkan kode berikut seperti dibawah ini
```
 ...
import {MatMenuModule} from '@angular/material/menu';
..
.
.

@NgModule({
  ...
  imports: [
    ...
    MatMenuModule
  ],
  ...
})
```
Selanjutnya tambahkan kode `mat-list` ke dalam **app.component.html**
```
<mat-list>
        <mat-list-item>
          ...
          .
          .
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item>Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
          </mat-menu>
        </mat-list-item>
</mat-list>
```
Untuk tampilan web nya, sekarang menjadi seperti ini. 
