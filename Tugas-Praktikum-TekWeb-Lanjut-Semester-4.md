Langkah-langkah dalam mengerjakan Navigasi pada Angular yaitu:

1. Pertama, setting ulang untuk file tampilan awal.html seperti berikut tambahkan urlnya seperti pada gambar sampai praktikum 10!
![WhatsApp Image 2020-04-01 at 23 49 41](https://user-images.githubusercontent.com/62322069/78166668-5b4e2680-7477-11ea-81e2-c5a778a8e83f.jpeg)

2. maka hasilnya akan seperti ini: 
![WhatsApp Image 2020-04-01 at 23 50 09](https://user-images.githubusercontent.com/62322069/78166740-73be4100-7477-11ea-80fd-1ecf8b8405b8.jpeg)

3. setelah itu pada folder lokal tekweb1800016159 klik kanan dan buka git bash
![WhatsApp Image 2020-04-02 at 00 32 52](https://user-images.githubusercontent.com/62322069/78169023-feed0600-747a-11ea-8901-0e4095279ce7.jpeg)

4. dan ketik pada terminal "ng generate componen pages/home"juga untuk membuat folder lokal student dan teacher
![WhatsApp Image 2020-04-02 at 00 11 19](https://user-images.githubusercontent.com/62322069/78169194-38be0c80-747b-11ea-9d7e-51150f1e8562.jpeg)

5.  setelah itu kita cek pada file app.module.ts makan akan muncul seperti berikut
![WhatsApp Image 2020-04-02 at 00 13 28](https://user-images.githubusercontent.com/62322069/78169336-699e4180-747b-11ea-8c03-05b6baee
33e2.jpeg)

6. selanjutnya kita menatur routingnya dengan membuka file app.routing.modules.ts dan menambahkan objek baru pada routes dan component seperti pada gambar berikut
![WhatsApp Image 2020-04-02 at 00 05 38](https://user-images.githubusercontent.com/62322069/78169450-98b4b300-747b-11ea-80dc-8f8add7687fb.jpeg)

7. adapun hasilnya sebagai berikut
![WhatsApp Image 2020-04-02 at 00 01 09](https://user-images.githubusercontent.com/62322069/78169576-cf8ac900-747b-11ea-8743-62e7e1242b09.jpeg)

8. setelah itu kita membuat router untuk mengarahkan tiap-tiap opsi kepada halamannya masing masing degan menambahkan kode _routerLink="/home"_seperti pada gambar berikut. begitupun pada opsi - opsi selanjutnya. 
![WhatsApp Image 2020-04-02 at 00 08 55](https://user-images.githubusercontent.com/62322069/78169735-14166480-747c-11ea-86ad-3e7621068df8.jpeg)

9. maka hasilnya sebagai berikut
![WhatsApp Image 2020-04-02 at 00 10 06](https://user-images.githubusercontent.com/62322069/78169802-2d1f1580-747c-11ea-8613-b99be83aa1be.jpeg)