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







