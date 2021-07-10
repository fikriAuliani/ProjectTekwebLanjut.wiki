Progress pada pekan ke 6 ini yaitu menyempurnakan CRUD, Melakukan Authentifikasi, dan melakukan komunikasi data dengan server dengan menggunakan firebase, Firebase adalah suatu layanan dari Google untuk memberikan kemudahan bahkan mempermudah para developer aplikasi dalam mengembangkan aplikasinya. 

## Hasil Pekan 6
### Melakukan Authentication
Setting pada register.component.ts:

<pre><code>loading:boolean | undefined;
  register(user:any)
  {
    this.loading=true;
    this.auth.createUserWithEmailAndPassword(user.email, user.password).then(res=>{
      console.log(res);
      this.loading=false;
      alert('Registrasi Berhasil');
      this.router.navigate(['/login']);
    }).catch(err=>{
      this.loading=false;
      alert('Tidak dapat mendaftar');
    });
}</code></pre>

Setting pada login.component.ts:

<pre><code>
loading:boolean | undefined;
  login(user:any)
  {
    this.loading=true;
    this.auth.signInWithEmailAndPassword(user.email, user.password).then(res=>{
      console.log(res);
      this.loading=false;
      alert('Login Berhasil');
      //localStorage.setItem('appToken',JSON.stringify(res));
      this.router.navigate(['admin/dashboard']);
    }).catch(err=>{
      this.loading=false;
      alert('Tidak dapat login');
    });
}</code></pre>

Berhasil masuk ke firebase Authentication:
![image](https://user-images.githubusercontent.com/76683491/125171543-01422200-e1df-11eb-8c26-8fa7642c5634.png)


