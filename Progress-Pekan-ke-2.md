Progress yang saya lakukan pada pekan ke 2 ini yaitu membuat project baru dengan framework Angular, lalu melanjutkan membuat component navigasi seperti Login, Register, forgot, Dashboard, admin. Setelah itu melalukan pemasangan template, Pada project kali ini, saya akan menggunakan Angular Material Desain sebagai framework UI. terakhir saya melakukan deploy progress yang sudah dilakukan ke repository ini dengan menggunakan git bash.

## Step by step: 

### Membuat Project baru
Membuat Project baru dengan menggunakan cmd/git bash, sebelumnya masuk ke direktori untuk menaruh project lalu buat project dengan memasukkan perintah berikut: 

<pre><code>ng new PersonalAngular</code></pre>

![1](https://user-images.githubusercontent.com/76683491/121344914-74414a00-c94e-11eb-920d-3dc64a029969.JPG)

### Membuat Navigasi(Login, Register, Forgot, Dashboard, Admin.)
Setelah membuat project kita menambahkan Navigasi ke dalam project dengan buka text editor yang anda miliki, saya disini menggunakan Visual Studio Code. Terlebih dahulu membuat bagian Login, Register, Forgot pada terminal masukkan perintah berikut:
1. Login
<pre><code>ng g c auth/login</code></pre> 

2. Register
<pre><code>ng g c auth/register</code></pre> 

3. Forgot
<pre><code>ng g c auth/forgot</code></pre> 

setelah selesai membuat component Login, Register, Forgot, lanjut membuat bagian admin dan dashboard. Buat dulu admin module dengan masukkan perintah berikut:
<pre><code>ng g module admin</code></pre>

selanjutnya kita membuat component Admin dan Dashboard dengan masukkan perintah berikut:
1. Admin
<pre><code>ng g c admin/admin</code></pre> 

2. Dashboard
<pre><code>ng g c admin/dashboard</code></pre> 

### Memasang Template
Untuk memasang template, kita masuk ke project lalu ke terminal dan memasukkan perintah berikut:
<pre><code>ng add @angular/material</code></pre> 
![2](https://user-images.githubusercontent.com/76683491/121372798-c1321a00-c968-11eb-8245-b39d3c8e484d.JPG)

setelah itu membuka file app.module.ts dan mengimport modul material design dengan kode berikut:
<pre><code>import { MaterialDesign } from './material/material.module';</code></pre> 

lalu membuka file admin.component.html dan memasukkan kode berikut:

`<mat-toolbar color="primary">
    Welcome To Simplify
 </mat-toolbar>`

![3](https://user-images.githubusercontent.com/76683491/121372808-c3947400-c968-11eb-9c97-c69f6c003ba3.JPG)

