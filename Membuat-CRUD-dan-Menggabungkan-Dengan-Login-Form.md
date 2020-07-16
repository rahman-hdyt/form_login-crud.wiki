### Langkah Membuat CRUD :
1. Buat database dengan nama pos_db dan tabel tuser, struktur tabelnya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/87638120-71090280-c76d-11ea-8c3b-686ac2121359.png)

2. Extract framework ci kemudian ubah namanya menjadi crud. Letakkan di dalam xampp/htdocs.
3. Buka framework didalam code editor. Kemudian lakukan configurasi antara framework ke database pada “app/Config/Database.php"

![image](https://user-images.githubusercontent.com/62318109/87638627-4b302d80-c76e-11ea-94c1-c85e6ee39074.png)

4. Ubah file env pada framework menjadi .env, lalu ubah code "# CI_ENVIRONMENT = production" menjadi "CI_ENVIRONMENT = development".

![image](https://user-images.githubusercontent.com/62318109/87638753-84689d80-c76e-11ea-997d-e543d02346c0.png)

5. Buat model pada framework dengan nama User_model.php.

![image](https://user-images.githubusercontent.com/62318109/87638896-b843c300-c76e-11ea-8b97-e5e1a769b628.png)

Didalamnya terdapat method get, save, update, dan delete yang nantinya akan dieksekusi di controller dan terekam pada database.

6. Buat controller dengan nama User_login.php.

![image](https://user-images.githubusercontent.com/62318109/87639211-1cff1d80-c76f-11ea-868b-b83e129f1a8a.png)
![image](https://user-images.githubusercontent.com/62318109/87639235-26888580-c76f-11ea-9313-6a4e8152f13f.png)

Pada controller berisi function yang mengeksekusi method pada model. Function tersebut akan melakukan pemanggilan, save, update, dan edit pada tabel di database.

7. Buat view yang akan tampil pada browser. Viewnya sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/87639498-8c750d00-c76f-11ea-8ffb-d507d8dea95a.png)
![image](https://user-images.githubusercontent.com/62318109/87639547-9b5bbf80-c76f-11ea-822e-cab932b150c3.png)
![image](https://user-images.githubusercontent.com/62318109/87639609-b1698000-c76f-11ea-9690-86e09b0e6774.png)
![image](https://user-images.githubusercontent.com/62318109/87639655-c5ad7d00-c76f-11ea-8a9a-d99a0dc1c9b9.png)
![image](https://user-images.githubusercontent.com/62318109/87639700-d78f2000-c76f-11ea-92bf-8558d3d9297d.png)
![image](https://user-images.githubusercontent.com/62318109/87639736-e2e24b80-c76f-11ea-9ba9-15a764348823.png)

Pada bagian header, menggunakan boostrap 4 dengan pemanggilan secara online, sehingga harus tetap terkoneksi dengan internet agar boostrap tetap terhubung. Script tersebut diambil dari project sebelumnya (form login).

8. Project ketika berjalan dibrowser sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/87640068-5be1a300-c770-11ea-8877-696a6d5e7834.png)

Ketika Add User : 

![image](https://user-images.githubusercontent.com/62318109/87640119-7025a000-c770-11ea-9439-2c71fcbd2295.png)
![image](https://user-images.githubusercontent.com/62318109/87640161-816eac80-c770-11ea-82ab-86bf57d0f506.png)
![image](https://user-images.githubusercontent.com/62318109/87640193-90555f00-c770-11ea-8fb7-3cccf4bc5427.png)

Ketika Update/Edit User : 

![image](https://user-images.githubusercontent.com/62318109/87640278-afec8780-c770-11ea-90d0-06534f9fe9c6.png)
![image](https://user-images.githubusercontent.com/62318109/87640334-c09cfd80-c770-11ea-84e1-ab87f24afde9.png)
![image](https://user-images.githubusercontent.com/62318109/87640363-cbf02900-c770-11ea-86db-905d6b5ce067.png)

Ketika Delete/Hapus User : 

![image](https://user-images.githubusercontent.com/62318109/87640419-e4f8da00-c770-11ea-9069-0a377e805fca.png)
![image](https://user-images.githubusercontent.com/62318109/87640434-eb875180-c770-11ea-946b-f3d237b5d347.png)
![image](https://user-images.githubusercontent.com/62318109/87640461-f346f600-c770-11ea-8423-f74903f3aaac.png)


### Langkah Mengehubungkan Login_Form dengan CRUD :
1. Tambahkan/Masukkan Model dan Controller login form ke dalam project crud, seperti berikut : 
* Model

![image](https://user-images.githubusercontent.com/62318109/87640849-8849ef00-c771-11ea-9ca8-6f2335c7f937.png)

*Controller 

![image](https://user-images.githubusercontent.com/62318109/87640959-aa437180-c771-11ea-97fd-368f056916e0.png)
![image](https://user-images.githubusercontent.com/62318109/87641005-b7f8f700-c771-11ea-9772-e7c54d97b1d0.png)
![image](https://user-images.githubusercontent.com/62318109/87641055-c9da9a00-c771-11ea-96f4-4099bb9e3a5c.png)
![image](https://user-images.githubusercontent.com/62318109/87641087-d4952f00-c771-11ea-96b0-40a73b260d12.png)

jangan lupa disesuaikan antara controller, model, dan view jika penamaan file baru, syntaks baru, dan nama tabel baru sehingga konsisten. 

2. Tambahkan view login form ke dalam project crud : 

*Login.php atau bagian body 

![image](https://user-images.githubusercontent.com/62318109/87641601-8a607d80-c772-11ea-9386-0d4353f0354a.png)

*Buat folder baru bernama templates yang file folder header, footer, wrapper, dan content.

![image](https://user-images.githubusercontent.com/62318109/87641750-bf6cd000-c772-11ea-9587-e07eacc10919.png)

*Buat form register dengan nama register.php

![image](https://user-images.githubusercontent.com/62318109/87641862-ea572400-c772-11ea-8617-68f3f3512510.png)

3. Buat tabel baru pada database pos_db dengan nama user. Kemudian buat tabel sama persis dengan tabel pada database form_login_db. Sebagai berikut : 

![image](https://user-images.githubusercontent.com/62318109/87642153-576ab980-c773-11ea-9023-6fb7a964e7d7.png)

4. Buka routes.php lalu ubah nama controller yang awalnya controller crud menjadi controller form login. 

![image](https://user-images.githubusercontent.com/62318109/87642335-939e1a00-c773-11ea-9142-c178e168d4ba.png)

Ini karena ketika project dirun, yang akan pertama kali tampil adalah views form login yang kemudian akan direct ke halaman crud jika username/email dan password benar.

5. jangan lupa atur juga base_url pada bagian "app/Config/App.php" sehingga ter-link dengan halaman awal project.

![image](https://user-images.githubusercontent.com/62318109/87642559-e7106800-c773-11ea-83a9-2d0335eff48b.png)

6. Jika semua sudah benar maka tampilannya seerti berikut : 

* Ketika project dirun 

![image](https://user-images.githubusercontent.com/62318109/87642758-217a0500-c774-11ea-900b-a2621f8f9e82.png)

*Masukkan Email dan Password lalu lakukan login. 

![image](https://user-images.githubusercontent.com/62318109/87642797-35256b80-c774-11ea-8659-f1484113afec.png)
![image](https://user-images.githubusercontent.com/62318109/87644219-0a3c1700-c776-11ea-8233-0d2ba6c1dab9.png)

 









