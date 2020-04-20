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
![8](https://user-images.githubusercontent.com/62317015/79470390-8619ac80-802b-11ea-84d3-82b2fd7021fe.PNG)

### 6. Membuat Dialog Penambahanan Alamat
Aplikasi yang kita buat menggunakan MatDialog unutuk menambahkan data baru. Tampilan yang akan dibuat adalah seperti gambar berikut:

![9](https://user-images.githubusercontent.com/62317015/79477254-355a8180-8034-11ea-81d3-5d80e9e91f7f.PNG)

Untuk menambahkan dan membuat dialog pada aplikasi, maka import terlebih dahulu modul `MatDialog`, `MatFormField`, `MatInput` ke dalam **app.module.ts**

```
import {MatDialogModule} from '@angular/material/dialog';
import {MatFormFieldModule} from '@angular/material/form-field';
import {MatInputModule} from '@angular/material/input';
...
 @NgModule({
  ...
  imports: [
    ...
    MatDialogModule,
    MatFormFieldModule,
    MatInputModule,
    ...
  ],
 ...
 })
```

Lalu membuat komponen baru untuk membuat desain dialog, 
masukkan perintah berikut pada terminal

```
ng generate component tambah-alamat
```
![10](https://user-images.githubusercontent.com/62317015/79478709-ef9eb880-8035-11ea-85c4-19f5cce09fc1.png)

Setelah proses pembuatan komponen telah selesai, maka akan terbuata secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.**. Kode baru tersebut adalah
```
...
 import { TambahAlamatComponent } from './tambah-alamat/tambah-alamat.component';
 @NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent
  ],
  ...
 })
```

Setelah itu kita juga harus menambahkan komponen `EntryComponent` pada **app.module.ts**.
```
 @NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })
```

Selanjutnya yaitu membuat desain untuk menambahkan alamat baru pada `tamabah-alamat/tambah-alamat.component.html. Kode tersebut adalah

```
 <h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kode Pos</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput >
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput >
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" [mat-dialog-close]="true">Simpan</button>
  </mat-dialog-actions>
```

Langkah selanjutnya adalah menambahkan perintah untuk menampilkan popup dialog dengan cara menambahkan kode pada **app.component.ts** sebagai berikut:

```
import { Component } from '@angular/core';
//import modul dialog
import {MatDialog, MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
//import halaman dialog yang sudah dibuat pada tahap sebelumnya
import {TambahAlamatComponent} from './tambah-alamat/tambah-alamat.component';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'buku-alamat';
  constructor(
    public dialog:MatDialog //menambahkan variabel dialog
    ){}
    //fungsi untuk menampilkan dialog penambahan alamat baru
    buatAlamat()
    {
      const dialogRef = this.dialog.open(TambahAlamatComponent, {
        width: '450px',      
      });
      dialogRef.afterClosed().subscribe(result => {
        console.log('Dialog ditutup');     
      });
      }
}
```

Kode diatas merupakan perintah untuk memanggil `tambahAlamatComponent` yang akan ditampilkan ke dalam dialog.

Selanjutnya kita akan menambahkan trigger pada button **tambah alamat** yang menggunakan fungsi `buatAlamat()` yang telah dibuat sebelumnya. 
Kode trigger tersebut adalah seperti dibawah ini.

```
<mat-toolbar color="primary">
  <span>
    Aplikasi Buku Alamat
  </span>
  <span class="spacer"></span>
  <button mat-button (click)="buatAlamat()">Tambah Alamat</button>
</mat-toolbar>
```

### 6. Membuat Dialog Detail Alamat
Tujuan Dialog detail alamat adalah untuk menampilkan data alamat secara detail. Pada dasarnya prosesnya sama seperti membuat komponen tambah alamat.
Langkah pertama ada membuat komponent detail alamat dengan mengetikkan perintah berikut:
```
ng generate component detail-alamat
```

![11](https://user-images.githubusercontent.com/62317015/79512398-8f2a6e00-806b-11ea-803a-115e491c627b.png)

Kemudian tambahkan kode html berikut ini pada `detail-alamat.component.html`.

```
<h3 mat-dialog-title>Haryanto Effendi</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>087730300127</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>email@domain.com</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>Jl. Gaza no 34</h3>
        <p mat-line>Kota Yogyakarta</p>
        <p mat-line>Daerah Istimewa Yogyakarta</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>
```

Setelah itu tambahkan komponen `DetailAlamatComponent`
ke dalam **app.module.ts** pada bagian `entryComponents`.

```
.
.
entryComponents:[
    TambahAlamatComponent,
    DetailAlamatComponent
  ],
.
.
```

Langkah selanjutnya adalah masukkan komponen `detailAlamatComponent` ke dalam **app.component.ts** dan buatlah fungsi untuk menampilan dialog dengan kode sebagai berikut:

```
...
import {DetailAlamatComponent} from './detail-alamat/detail-alamat.component';
...
export class AppComponent {
  constructor(public dialog:MatDialog){}
  ...
  //membuka dialog detail alamat
	  detailAlamat()
	  {
	    const dialogRef = this.dialog.open(DetailAlamatComponent, {
	      width: '450px',      
	    });	
	    dialogRef.afterClosed().subscribe(result => {
	      console.log('The dialog was closed');     
	    });
	  }
}
```

Setelah itu panggil fungsi `detailAlamat()` di dalam tag button **Detail** pada **app.component.html**/

```
...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
 </mat-menu>
 ...
```

Berikut adalah tampilan dari menu Edit.

![12](https://user-images.githubusercontent.com/62317015/79514678-f72f8300-8070-11ea-9de7-17838d543101.PNG)

#### Membuat Dialog KOnfirmasi Hapus Data
Dialog konfirmasi hapus data bertujuan untuk memastikan bahwa pengguna akan mengahpus sebuah data.
Untuk langkah pertama yaitu membuat komponen dialog-konfirmasi dengan mengetikkan perintah sebagai berikut:

```
ng generate component dialog-konfirmasi
```

![13](https://user-images.githubusercontent.com/62317015/79517927-d586c980-8079-11ea-820a-edfea790206d.png)


Setelah itu, tambahkan komponen `dialogKonfirmasiComponent` pada atribut `entryComponent` yang berada di **app.module.ts**.
Kemudian import `dialogKonfirmasiComponent` pada **app.component.ts** dan buatlah fungsi untuk menampilkan dialog konfirmasi sebagai berikut:

```
...
 import {DialogKonfirmasiComponent} from './dialog-konfirmasi/dialog-konfirmasi.component';
 .
 .
 ...
 konfirmasiHapus()
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
			}
		});
 }
 ...
```

Langkah selanjutnya adalah menambahkan kode html seperti berikut pada `dialog-konfirmasi.dialog-konfirmasi.html`.

```
<div mat-dialog-content>   
<p>Apakah Anda yakin akan menghapus data?</p>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="warn" (click)="konfirmasi()">Ya, hapus!</button>
</mat-dialog-actions>
``` 
 
Lalu tambahkan fungsi `konfirmasi()` pada `dialog-konfirmasi/dialog-konfirmasi.component.ts`

```
 ...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 constructor(
    public dialogRef:MatDialogRef<DialogKonfirmasiComponent>
  ) { }
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
```

Kode fungsi diatas berfungsi untuk memberikan nilai true pada saat pengguna mengklik tombol hapus.
Langkah terakhir yaitu menambahkan trigger `konfirmasiHapus` ke dalam list menu delete pada **app.component.html**

```
...
  <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
 </mat-menu>
 ...
```

Berikut adalah tampilan dari dialog-konfirmasi:

![14](https://user-images.githubusercontent.com/62317015/79518474-61e5bc00-807b-11ea-8498-d6f86698ed7f.PNG)

### 8. Membuat API Menggunakan CodeIgniter
API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

#### Instalasi CodeIgniter
Langkah pertama pada saat installasi CodeIgniter adalah mengunduh CodeIgniter yang sudah dikonfigurasi di repositori github `https://github.com/faridsurya/restapi_codeigniter3` , lalu ekstrak file nya ke direktori `xampp/htdocs` dan beri ubah namanya menjadi `rest-api`.
Setelah itu, kita harus memasang modul `http` pada **app.module.ts** seperti berikut:

```
...
import { HttpClientModule } from '@angular/common/http';
.
.
.
@NgModule({
  declarations: [
    AppComponent,
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    HttpClientModule, //tambahan modul baru
    ...
  ],
  providers: [],
  bootstrap: [AppComponent],
  entryComponents:[
    TambahAlamatComponent,
    DetailAlamatComponent,
    DialogKonfirmasiComponent
  ]
})
export class AppModule { }
```

Langkah selanjutnya adalah membuat `api.service.ts` dengan memasukkan perintah seperti berikut:

```
ng g api.service
```

![15](https://user-images.githubusercontent.com/62317015/79529002-b6963080-8095-11ea-9892-e73390d537a4.png)

Jika sudah, maka otomatis akan terbuat file **api.service.ts**. Lalu tambahkan kode seperti berikut di **api.service.ts**.

```
import { Injectable } `from` '@angular/core';
import { HttpClient } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {

  constructor(private http: HttpClient) { }
}
```

Selanjutnya adalah membuat fungsi pada **api.service.ts** seperti kode berikut:

```
 ...
  export class ApiService {
  constructor(private http: HttpClient) { }
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  }
```

Setelah itu, memanggil data pada server dengan menambahkan kode seperti berikut di komponen `app.component.ts`. 

```
...
 import {ApiService} from './api.service'; //kode tambahan
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    public dialog:MatDialog,
    public api:ApiService
    )
  {
    this.getData(); //kode tambahan
  } 
    //mengambil data pada server (kode tambahan)
	getData()
	{
		this.api.status().subscribe(res=>{
			console.log(res);
		})
	}
  .
  .
  .
 }
```

Kode `this.getData()` akan mengeksekusi fungsi `getData()`. Fungsi tersebut memanggil `this.api` yang sudah dibuat. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status .

Selanjutnya, jalankan aplikasi Angular dan juga xampp. Periksa pada console bagian network, jika tampilan status `OK` maka menunjukkan bahwa permintaan data pada Angular sudah berjalan dengan memperoleh response dari server.

![16](https://user-images.githubusercontent.com/62317015/79623345-f288ce80-8145-11ea-96d1-7d58a8c7fcb9.png)


### 8. Menampilkan Data Server
Langkah pertama adalah membuat database melalui `localhost/phpmyadmin` atau bisa juga menggunakan `SQLyog` dengan nama database `buku_alamat` dan nama table `alamat`. Berikut adalah atribut pada table `alamat`

![17](https://user-images.githubusercontent.com/62317015/79624824-ab530b80-814e-11ea-96f4-68d2d8283fd1.PNG)

Isikan value terserah seperti berikut

![18](https://user-images.githubusercontent.com/62317015/79624933-7d21fb80-814f-11ea-911d-2a81531377dd.PNG)

Langkah selanjutnya adalah kita perlu menyiapkan data API CodeIgniter agar API yang kita buat dapat membaca data yang tersimpan dalam database Mysql. Maka dari itu kita harus melakukan konfigurasi pada `rest-api/application/config/database.php`. Pada kode database, isikan dengan nama database yang telah kita buat.

```
$db['default'] = array(
	'dsn'	=> '',
	'hostname' => 'localhost',
	'username' => 'root',
	'password' => '',
	'database' => 'buku_alamat',
	'dbdriver' => 'mysqli',
	'dbprefix' => '',
	'pconnect' => FALSE,
	'db_debug' => (ENVIRONMENT !== 'production'),
	'cache_on' => FALSE,
	'cachedir' => '',
	'char_set' => 'utf8',
	'dbcollat' => 'utf8_general_ci',
	'swap_pre' => '',
	'encrypt' => FALSE,
	'compress' => FALSE,
	'stricton' => FALSE,
	'failover' => array(),
	'save_queries' => TRUE
);
```

#### Menampilkan Data pada Aplikasi Angular.
Sekarang kita akan menampilkan data yang tersedia di API pada daftar alamat. 
Langkah pertama adalah tambahkan fungsi berikut ini pada 
**api.service.ts** sehingga kode nya seperti ini.

```
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  constructor(private http: HttpClient) { }
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  baca()
  {
    return this.http.get(this.apiUrl+'data');
  }  
}
```

Langkah kedua yaitu update **app.component.ts** menjadi seperti berikut:

```
//Sebelum
  getData()
  {
    this.api.status().subscribe(res=>{
      console.log(res);
    })
  }
 //ganti menjadi
  dataAlamat:any=[];
  getData()
  {
    this.api.baca().subscribe(res=>{
      this.dataAlamat=res;
    })
  }
```

Setelah itu jalankan aplikasi Angularnya lalu perhatikan pada console network pada bagian **data** maka akan muncul data yang telah kita buat pada database.

![19](https://user-images.githubusercontent.com/62317015/79625277-18b46b80-8152-11ea-8125-84a9612e47c9.PNG)

Gambar diatas merupakan respon data yang dihasilkan oleh fungsi `getData()`.
Selanjutnya kita akan menampilkan data tersebut ke dalam UI aplikasi dengan cara sesuaikan kodenya sehingga seperti berikut pada **app.component.html**

```
 .
 .
 ...
  <mat-list>
        <mat-list-item *ngFor="let item of dataAlamat">
          <img matListAvatar src="assets/avatar.png" alt="...">
          <h3 matLine> {{item.nama}} </h3>
          <p matLine>
          {{item.kota}}           
          </p>
          <p matLine>
            {{item.email}}
          </p>
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
          </mat-menu>
        </mat-list-item>
      </mat-list>
 ...
```

Berikut adalah tampilan pada aplikasi Angular

![20](https://user-images.githubusercontent.com/62317015/79625427-5d8cd200-8153-11ea-8879-43c712085c22.PNG)

### 9. Menambahkan Data Baru 
Pada kali ini kita akan memanfaatkan dialog tambah alamat untuk menambahkan data baru pada database.
Langkah pertama adalah tambahkan fungsi `simpan(data)` pada file **api.service.ts**

```
simpan(data)
  {
    return this.http.post(this.apiUrl+'data',data);
  }  
```

Jadi, fungsi `simpan(data)` ini berfungsi untuk mengirimkan data ke server dengan metode `POST`. Data tersebut akan diterima oleh aplikasi API CodeIgnter melalui fungsi `data_post()` pada class **Api.php**

Selanjutnya, sesuaikan kode seperti berikut pada **tambah-alamat.component.ts**

```
import { Component, OnInit } from '@angular/core';
import { MatDialogRef} from '@angular/material/dialog';
import {ApiService} from '../api.service';

@Component({
  selector: 'app-tambah-alamat',
  templateUrl: './tambah-alamat.component.html',
  styleUrls: ['./tambah-alamat.component.css']
})
export class TambahAlamatComponent implements OnInit {

  constructor(public api:ApiService, public dialogRef:MatDialogRef<TambahAlamatComponent>) { }
  data:any={};

  ngOnInit() {
  }
  simpan(data)
  {
    this.api.simpan(data).subscribe(res=>{
      this.dialogRef.close(true);
    })
  }
```

Kemudian, sesuaikan kode pada **tambah-alamat.component.html** sehingga seperti berikut ini.

```
<h3 mat-dialog-title>Tambah Alamat Baru</h3>
<div mat-dialog-content>
    <mat-form-field style="width: 100%;">
        <mat-label>Nama</mat-label>
        <input matInput [(ngModel)]="data.nama">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Alamat</mat-label>
        <input matInput [(ngModel)]="data.alamat">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Kota</mat-label>
        <input matInput [(ngModel)]="data.kota">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Propinsi</mat-label>
        <input matInput [(ngModel)]="data.propinsi">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Nomer HP</mat-label>
        <input matInput [(ngModel)]="data.hp">
    </mat-form-field>

    <mat-form-field style="width: 100%;">
        <mat-label>Email</mat-label>
        <input matInput [(ngModel)]="data.email">
    </mat-form-field>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Batal</button>    
    <button mat-raised-button color="primary" (click)="simpan(data)">Simpan</button>
  </mat-dialog-actions>
```

Oh iya, jangan lupa tambahkan fungsi trigger `(click)="simpan(data)"` pada button **simpan**.
Tambahkan modul Form pada **app.module.ts**

```
 ...
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
...
.
.
.
@NgModule({
  ...
  imports: [
    ...
    FormsModule,
    ...
  ],
  ...
})
export class AppModule { }
```

#### Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah `this.dialogRef.close(true)`. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:

```
...
 buatAlamat()
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',      
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData(); // data diambil lagi dari server saat dialog tertutup
    });
  }
 ...
```

### 9. Menampilkan Data
Pada tahap ini kita akan menampilkan data detail yang tersimpan di database.
Langkah pertama adalah mengedit trigger dengan menambahkan parameter
`item`

```
...
 <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>
            <button mat-menu-item (click)="editAlamat(item)">Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus(item)">Delete</button>
 </mat-menu>
 ...
```

Kemudian  sesuaikan kode pada **app.component.ts** sehingga kodenya seperti berikut.

```
detailAlamat(item)
  {
    const dialogRef = this.dialog.open(DetailAlamatComponent, {
      width: '450px',
      data:item // tambahan kode
    });
    dialogRef.afterClosed().subscribe(result => {
      console.log('The dialog was closed');     
    });
  }
```

Selanjutnya sesuaikan kode pada **detail-alamat.component.ts** seperti berikut

```
import { Component, OnInit, Inject } from '@angular/core';
import {MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
@Component({
  selector: 'app-detail-alamat',
  templateUrl: './detail-alamat.component.html',
  styleUrls: ['./detail-alamat.component.css'],  
})
export class DetailAlamatComponent implements OnInit {
  constructor(
    public dialogRef:MatDialogRef<DetailAlamatComponent>,
    @Inject(MAT_DIALOG_DATA) public data :any
  ) {}
  ngOnInit() {
  }
}
```

object `data : any` merupakan varianle yang dapat dibaca pada komponent html.

Kemudian sesuaikan kode pada **detail-alamat.component.html sebagai berikut.

```
<h3 mat-dialog-title>{{data.nama}}</h3>
<div mat-dialog-content>
<mat-list>
    <h3 matSubheader>Detail Alamat</h3>
    <mat-list-item>
        <mat-icon matListIcon>call</mat-icon>
        <h3 mat-line>{{data.hp}}</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>email</mat-icon>
        <h3 mat-line>{{data.email}}</h3>
        <mat-divider></mat-divider>
    </mat-list-item>
    <mat-list-item>
        <mat-icon matListIcon>place</mat-icon>
        <h3 mat-line>{{data.alamat}}</h3>
        <p mat-line>{{data.kota}}</p>
        <p mat-line>{{data.propinsi}}</p>
        <mat-divider></mat-divider>
    </mat-list-item>
</mat-list>
</div>
<mat-dialog-actions>
    <span class="spacer"></span>
    <button mat-button mat-dialog-close>Tutup</button>
  </mat-dialog-actions>
```

`{{data.nama}}` akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

Berikut adalah tampilan dari yang telah apa kita buat.
![21](https://user-images.githubusercontent.com/62317015/79792847-cd7ca180-8379-11ea-8ca5-c86e5dd07464.PNG)

### 11. Memperbarui Data

Untuk memperbarui data kita akan menggunakan UI yang sama dengan tambah data. Kita akan modifikasi kode yang ada pada **tambah-alamat.component.ts**

Langkah pertama kita buka file **app.component.html** dan pastikan pada trigger sudah terdapat fungsi `editAlamat(item)` pada button EDIT.
Kemudian buka **app.component.ts** dan tambahkan fungsi  `editAlamat(data)  `seperti berikut.

```
editAlamat(data)
  {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',
      data:data
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData();    
    });
  }
```
Kemudian buka **app.tambah-alamat.component.ts*** dan sesuaikan kodenya seperti berikut ini.


```
import { Component, OnInit, Inject } from '@angular/core';
import { MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
import {ApiService} from '../api.service';

@Component({
  selector: 'app-tambah-alamat',
  templateUrl: './tambah-alamat.component.html',
  styleUrls: ['./tambah-alamat.component.css']
})
export class TambahAlamatComponent implements OnInit {

  constructor(public api:ApiService, public dialogRef:MatDialogRef<TambahAlamatComponent>, @Inject(MAT_DIALOG_DATA) public itemData:any) {
    if(itemData != null)
      {
        this.data=itemData;
      }
   }
  data:any={};

  ngOnInit() {
  }
  simpan(data)
  {
    if(data.id == undefined)
    {
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      });
    }else{
      this.api.ubah(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }
}
```

Selanjutnya pada **api.service.ts** tambahkan fungsi `ubah(data)`

```
ubah(data){
    return this.http.put(this.apiUrl+'data/' + data.id, data);
  }
```

Variabel `data` akan diisi oleh data detail alamat jika nilai variabel `itemData` bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file **app.component.ts** untuk fungsi `buatAlamat()` agar fungsi `simpan(data)` memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada.

Lalu sesuaikan kode pada fungsi `buatAlamat()` di **app.component.ts**

```
 {
    const dialogRef = this.dialog.open(TambahAlamatComponent, {
      width: '450px',
      data:null
    });
    dialogRef.afterClosed().subscribe(result => {
      this.getData();
    });
  }
```

### 12. Menghapus Data
Pada tahap ini kita akan menghapus data kita akan modifikasi fungsi `konfirmasiHapus(id)` yang ada pada **app.component.ts**, sesuaikan dengan kode berikut ini.

```
hapus(id){
    return this.http.delete(this.apiUrl+'data/' + id);
  }
```

Langkah selanjutnya adalah menambahkan parameter `item.id` pada fungsi `konfirmasiHapus` di button delete pada **app.component.html**

```
<mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat(item)">Detail</button>
            <button mat-menu-item (click)="editAlamat(item)">Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>
</mat-menu>
```

Berikut adalah tampilan dari aplikasi angular yang telah kita buat 

![22](https://user-images.githubusercontent.com/62317015/79796829-64e4f300-8380-11ea-89fc-2f3aceac1ca2.PNG)

### 13. Mendistribusikan Aplikasi ke Website
Apabila fungsi CRUD sudak berhasil berjalan dengan baik, maka bisa kita distribusikan ke website agar bisa dijlankan pada browser
Langkah pertama yaitu ketikkan perintah 
```
ng build --base-href ./
```

Jika proses sudah selesai, maka akan secara otomatis terbentuk direktori `dist` pada projek aplikasi Angular kita.
Untuk menjalankan nya, buka direktori dist lalu pindahkan direktori project kita ke di `xampp/htdocs`. 
Setelah itu, jalankan dengan cara membuka browser lalu mengetikkan `localhost/buku-alamat`. 
Berikut hasilnya.
![23](https://user-images.githubusercontent.com/62317015/79797640-cfe2f980-8381-11ea-95b3-d5f5e42b351a.PNG)


### Sekian dan terimaksih, semoga bermanfaat.**

