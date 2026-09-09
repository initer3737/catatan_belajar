---
aliases:
tags:
  - codding
  - sql
  - database
  - programming
author: aji
created: 19/08/26 23:08
---
---
## basis data
- basis dan data
- basis bisa diartikan tempat gudang atau tempat menyimpan
- data adalah representasi fakta dari dunia nyata
- disimpan di harddisk flashdisk tapi tidak semua yang disimpan di disk disebut basis data
- tujuan dari basis data adalah pengaturan pemilihan pengelompokan dan pengorganisasian data
- cakupannya sempit sesuai kebutuhan data /ruang lingkup
---
### operasi basis data

- di dalam basis data ada operasi crud
---
### tujuan basis data
- speed kecepatan dalam mengambil data
- space efisiensi dalam ruang penyimpanan
- accuracy, data yang akurat
- availability ketersediaan data
- completness, kelengkapan data
- security , keamanan data
- shareability, kemudahan berbagi data
---
### system basis data
- pengelola basis data adalah software 
- gabungan aplikasi pengelola dan basis data disebut dengan nama sistem basis data(dbms)
- microsoft excel adalah contoh aplikasi pengelola basis data atau sistem basis data 
---
### komponen sistem basis data
- hardware komputer laptop server dll
- aplikasi basis data seperti mysql ,sql server dll
- user pengguna seperti programmer database admin ,end user dan lain lain
- aplikasi lain yang menggunakkan basis data seperti web desktop dan lain lain
- ---
### bahasa basis data
- sistem basis data merupakan perantara antara basis data dengan pengguna (orang atau aplikasi lain seperti web)
- biasanya menggunakkan bahasa basis data sesuai dengan sistem basis data yang digunakkan 
- secara garis besar dalam bahasa basis data terdapat 2 jenis perintah
- ddl (data definition language)
- dml (data manipulation language)
---
## data definition language (ddl)
- membuat table dan type datanya di column
---
### data manipulation language (dml)
- merupakan perintah setelah kita buat struktur datanya menggunakkan ddl
- misal mengubah menambah dan menghapus serta mencari data di tabel
---
### model data
- digunakkan untuk menggambarkan data hubungan data dan batasan data
- model data dibuat dengan tujuan agar kita bisa tahu makna dari data dan relasi antar datanya
- paling populer menggunakkan erd(entity relationship diagram)
---
### entity relationship model
- entity atribut dan relationship
---
### entity
- merupakkan individu yang mewakili data yang nyata dan bisa dibedakan dari sesuatu yang lain
- saat membuatnya kita perlu lihat ruang lingkup yang sedang kita kerjakan
- contoh orang mungkin bisa kita anggap sebagai 1 entity namun dalam lingkup rumah sakit bisa jadi tidak dalam dibuat dalam satu entity. karena orang tergantung jenisnya ,misal apakah entity merupakan pasien atau dokter
---
### atribut
- setiap entity memiliki atribut seperti nama pasien alamat ,dll
- ada atribut kunci sebagai representasi dari entity tersebut misal nomor pasien
---
## relationship
- hubungan antar entity
- contoh misal dalam ruang lingkup rumah sakit hubungan antara dokter dan pasien adalah merawat misalnya
- pasien(entity1) membeli(relasi) obat(entity2)  
---
![](./img/diagram1.png)

---
### study kasus toko online
- tentukan entity yang terlibat
- misal 3 entity pembeli penjual dan barang
- toko online yang nyata sangat banyak entity yang terlibat
- menentukan atribut key dan berkaitan dengan ruang lingkup yang dibuat
### langkah 1 
![](img/atribut_key.png)

### langkah 2
- tentukan tiap atribut sesuai ruang lingkupnya
![](img/diagram2.png)

### representasi ke dalam table
- tiap entity akan jadi tabel
- tiap atribut akan jadi kolom

![](img/diagram3.png)

### tipe data
- text kolom berisi data karakter seperti nama alamat dan sejenisnya
- number
- date time timestamps
- boolean 
---
### relationship
- menunjukkan hubungan antar entity
- misal hubungan antara entity penjual dengan entity barang relationshipnya mengandung arti bahwa penjual sedang berjualan/menjual barang
### kardinalitas
- menunjukkan tentang jumlah entity yang dapat berelasi dengan entity lainnya
- contoh misal pada kasus toko online, entity penjual bisa berelasi dengan 1 entity barang atau lebih bahkan tidak ada
	-  one to one entity a hanya bisa berelasi ke entity b
	- one to many entity a bisa punya banyak entity b tapi entity b milik entity a
	
![](img/one_to_one.png)


![](img/one_to_many.png)

![](img/relationship.png)

### foreign key
- atribut key adalah primary key
- digunakkan untuk look up ke entity pemilik relasi tersebut
- 1 primary key dari entity pertama dan kedua bisa saling dilihat dan di look up 

![](img/foreign_key.png)

### menentukan derajat relasi untuk relasi yang dibuat
- penentuan relasi tergantung ruang lingkup
- 1 penjual bisa menjual lebih dari 1 barang , 1 barang hanya bisa dijual oleh 1 penjual/milik penjual
- pembeli relasinya many to many karena 1 pembeli bisa beli lebih dari 1 barang dan 1 barang dibeli banyak pembeli
### derajat relasi

![](img/derajat_relasi.png)

### melengkapi atribut tambahan
- bisa didalam relasinya ada atribut tambahan


![](img/tambahan_data_di_relasi.png)

### relasi one to one
- tiap entity dipastikan menggunakkan atribut key dengan nilai sama, maka kita bisa gunakkan atribut key ditiap entity sebagai acuan untuk saling berelasi
- jika atribut key berbeda maka gunakkan atribut foreign key di salah satu entity yang lebih lemah dimana atribut foreign key harus unique dan tidak boleh sama
- dompet lebih lemah dibanding pembeli karena dompet tidak bisa tiba tiba ada tanpa pembeli

![](img/tambahan_data_di_relasi_one_to_one.png)

### implementasi one to many
- implementasi tergantung relasinya
- 1 penjual dengan email aji bisa menjual banyak barang banyak barang dimiliki oleh penjual yakni aji


![](tambahan_data_di_relasi_one_to_many.png)

### many to many
- dalam bentuk table relasi
- dimana table relasi terdapat semua atribut foreign key dari semua entity yang berelasi

![](img/tambahan_data_di_relasi_many_to_many.png)


---
## weak entity

![](img/weak_entity.png)


## sub entity
- isa mean is a something
- mirip inheritance di bahasa pemrograman
![](img/sub_entity.png)


### unary relationship
- berelasi ke diri sendiri
- 1 table berelasi ke dirinya sendiri
![](img/unari_relationship.png)


### multi entity relationship

![](img/multi_entity_relationship.PNG)

### redundant relation
- misal pembeli menyukai barang akan ada data yang sama
- seperti pembeli menyukai barang (wishlist)
- pembeli membeli barang
![](img/redundant_entity.PNG)
---
### implementasi ke table data lainnya

### weak entity
- **Tergantung Keberadaannya:** Sebuah saldo/dompet digital di aplikasi tidak bisa ada atau berdiri sendiri tanpa adanya akun `Pembeli`. Jika data `Pembeli` dihapus, maka data `Dompet` milik pembeli tersebut tidak lagi relevan dan harus ikut terhapus (_cascade delete_).
- **Identifier:** Identitas dompet tersebut umumnya menginduk ke ID milik pembeli (misalnya id_pembeli digunakan sebagai kuncinya).
- bergantung ke strong entity 
- sebuah wallet ada karena adanya pembeli dan alamat ada karena adanya pembeli 
- sebuah table pelengkap informasi
![](img/weak_entity_implement.PNG)

### sub entity
- **Menghindari Kolom Kosong (NULL Value):** Tanpa sub-entity, Anda harus menumpuk semua atribut spesifik ke dalam satu tabel besar. Akibatnya, banyak kolom yang nilainya `NULL` karena tidak relevan untuk semua tipe data.
- **Menerapkan Konsep Pewarisan (Inheritance):** Sub-entity secara otomatis mewarisi (_inherit_) atribut umum milik entitas induknya (_Super-entity_).
- **Membuat Struktur Data Lebih Spesifik:** Memasukkan aturan bisnis atau relasi khusus yang hanya berlaku untuk jenis tertentu.
![](img/sub_entity_implement.PNG)

## unary relationship
- 1 table berelasi ke dirinya sendiri

![](img/unari_relationship_implement.PNG)

### multi entity relationship
![](img/multi_entity_relationship_implement.PNG)

### redundant entity relationship

![](img/redundant_entity_implement.PNG)

---
## mudah menggunakkan uml ketika membuat database design
---
## normalisasi database
- normalisasi data biasanya mengacu pada hasil akhir dari sebuah ruang lingkup berbeda dengan yang awal kita lakukan sebelumnya
- normalisasi data biasanya datang dari kebutuhan akhir yang sudah selesai ,lalu kita perlu membuat model data dari kebutuhan akhir tersebut
- misal kita akan coba sebuah model dari kebutuhan laporan order dari sebuah toko
- normalisasi data adalah dari hasil akhir lalu dibentuk model basis data
- https://docs.google.com/spreadsheets/d/1epqlWZiTkCmAWJRy_h2K35PjO9f60vVR6uDbKSRjK9k/edit?gid=175579626#gid=175579626
![](img/contoh_basis_data.PNG)

### bentuk normal basis data ke 1/nf1
- tiap kolom tidak boleh menyimpan data lebih dari satu
- tidak ada kolom yang duplikat/ganda
- tidak ada baris yang duplikat/ganda
- tidak ada atribut turunan

## bentuk normal basis data ke 2/nf2
- harus dalam bentuk nf1 normal form 1
- buat table terpisah untuk nilai nilai yang keluar berulang kali pada beberapa baris
- tambahkan primary key pada tiap table
- hubungkan menggunakkan foreign key
- kolom produk terdapat yang berulang
- kolom order penjual dan pembeli terdapat yang berulang

### bentuk normal basis data ke 3 /3nf
- pertama harus tahu ketergantungan fungsionalitas
- dalam tabel jika terdapat atribute b memiliki ketergantungan fungsionalitas dengan a maka bisa dibilang a-->b
- biasanya a adalah atribut key dan b bukan atribut key
- dalam bentuk normal ke 3 kita harus teliti tabel yang sudah dalam bentuk normal ke 2 apakah atribut-atribut yang bukan key tersebut tergantung dengan atribut keynya?
- pindahkan kolom-kolom yang tidak tergantung ke key menjadi tabel lain
- hal ini dikarenakan jika terjadi perubahan pada kolom tersebut ditakutkan perlu melakukan perubahan di banyak baris
### denormalisasi data 
- normalisasi data digunakkan untuk membuat model basis data yang baik
- normalisasi data sebenarnya hanyalah petunjuk saja dalam keadaan tertentu kadang kita bisa melanggar aturan dari normalisasi data
- pelanggaran normalisasi data tersebut kita sebut denormalisasi data
- alasannya untuk mendapatkan performa uang lebih baik
- ada banyak cara denormalisasi data namun intinya(inti dari denormalisasi) untuk meningkatkan performa kecepatan mendapatkan data
### derived atribute
- sebelum pada saat menormalisasi data kita menghapus atribut turunan 
- jika ternyata hal ini memperlambat proses mencari data yang artinya kita harus mengolah total belanja ,total berat dan total harga,maka kita bisa melakukan denormalisasi data dengan menambahkan derived atribut
### atribut tambahan
- Seperti yang dibahas di normalisasi data, atribut yang tidak memiliki ketergantungan fungsionalitas, seharusnya dipisahkan dalam tabel sendiri
- namun terkadang menambahkan atribut tambahan bisa mempercepat proses pencarian 
- contoh jika kita ingin mencari semua order untuk pembeli joko maka kita harus mencari dulu ke tabel alamat baru disana kita bisa melihat kode alamat yang terdapat diorder
- begitu juga ketika kita ingin mencari semua order ke penjual galeri olah raga maka kita harus mencari dulu ke tabel produk, lalu harus mencari relasi ke tabel detail order dan baru mencari lagi relasi ke tabel order
- penambahan kode pembeli dan kode penjual di tabel order bisa mempercepat proses pencarian
- https://docs.google.com/spreadsheets/d/1epqlWZiTkCmAWJRy_h2K35PjO9f60vVR6uDbKSRjK9k/edit#gid=1008033348
### summary table
 - summary table (tabel rekapitulasi) adalah tabel yang biasanya dibuat hasil dari pengolahan data dari tabel mastel/detail/asli
 - pada kasus sebelumnya kita tidak membuat tabel rekapitulasi namun misal saja kita akan menambahkan fitur dimana penjual bisa melihat laporan penjualan bulanan
 - dengan normalisasi data hal itu bisa kita dapatkan laporannya dengan cara mengolah data seluruh order dan detail order dalam per bulan
 - hal ini akan memberatkan jika kita sering kali membutuhkan laporan bulanan maka ada baiknya kita membuat tabel summary untuk laporan penjualan per bulan
### atribut untuk pencarian
- kadang kita butuh melakukan pencarian dengan berbagai jenis kriteria
- misal pada produk ,kadang kita ingin mencari data produk menggunakkan nama, namun tanpa peduli huruf besar kecilnya
- pada kasus seperti ini kita bisa menambah atribut tambahan untuk pencarian misal nama produk lower dimana isinya adalah nama produk dalam bentuk huruf kecil
- dengan begitu ketika melakukan pencarian dengan nama produk, kita bisa menggunakkan atribut untuk pencarian tersebut 
### immutable dan mutable tabel
- saat kita membuat tabel rata-rata adalah mutable tabel(tabel yang bisa diubah) contohnya adalah semua tabel yang sudah kita buat
- namun pada kasus tertentu kadang ada tael yang sifatnya immutable(tidak bisa diubah) artinya hanya boleh memasukkan data tidak boleh diubah lagi
- pada kasus order sebenarnya idealnya adalah datanya immutable table kenapa? karena penjualan yang sudah terjadi tidak boleh berubah lagi ketika dimasa depan terjadi perubahan data misal ketika harga produk berubah, nama produk berubah dan lain lain
- seandainya misal pada kasus kita, kita ingin menjadikan order adalah data immutable artinya semua data yang berasal dari tabel master/detail/aslinya maka harus kita duplikasi ke tabel immutablenya 
 
### sumber all nf form
-  https://docs.google.com/spreadsheets/d/1epqlWZiTkCmAWJRy_h2K35PjO9f60vVR6uDbKSRjK9k/edit?gid=175579626#gid=175579626
---
### attribute key
- nilai yang bisa digunakkan sebagai identitas baris pada tabel yang sifatnya unik
- biasanya atribute key dibilang juga dengan nama primary key
- atribute key milik entitas lain yang disimpan sebagai atribut di entitas lain disebut foreign key
---
### atribut super key
- merupakan satu atau lebih atribut yang dapat membedakkan setiap baris data secara unik
- misal pada table produk, yang bisa menjadi superkey adalah
- kode produk ,nama produk, berat produk,kode penjual
- nama produk kode penjual jika bisa menjamin penjual tidak menjual barang yang sama
- kode penjual ,kode produk
- kode produk
- kode produk cuma ada satu dan unik maka itu adalah superkey
- semua kombinasi yang unik itu termasuk superkey
### candidate key
- merupakkan kumpulan atribut minimal yang dapat membedakan setiap baris data dalam sebuah tabel secara unik
- contoh kandidate key pada tabel produk adalah
- kode produk
- nama produk jika bisa menjamin nama produk tidak boleh dibuat lebih dari sekali
### primary key
- setelah menemukan candidate key salah satu kombinasi candidate key akan ditentukan sebagai primary key, key utama sebagai representasi baris secara unik
-  primary key biasanya dipilih pada kandidate key yang paling cocok dan paling bisa dijamin keunikannya contohnya pada kasus tabel produk
- kode produk
---

### simple dan composite atribute
- simple atribut adalah atribut yang tidak bisa diuraikan lagi, sedangkan composite atribut adalah atribut yang masih bisa diuraikan
- pada kasus tabel kita,semua kolom sudah simple atribute karena tidak bisa diuraikan lagi
- seandainya misal kita ada kolom alamat berisikan kombinasi dari jalan kota provinsi negara dan kodepos ,maka bisa dibilang kolom alamat tersebut adalah composite atribute(atribut yang masih bisa diuraikan)
### single value as sv dan multi value atribute as mv
- sv adalah atribut yang memiliki satu nilai
- mv memiliki lebih dari 1 nilai atribut
- pada kasus tabel kita kita sudah membuat semua kolom menjadi single value atribut
- seandainya kita gabungkan semua produk di satu kolom maka bisa jadi itu adalah multi value atribut 
### mandatory atribut
- wajib diisi dan tidak boleh kosong
### derived atribut
- atribut turunan adalah atribut yang nilainya diperoleh dari hasil pengolahan atribut lain seperti penjumlahan dari product,total belanja dan total berat dll
- pada kasus kita contohnya banyak sekali derived atribut seperti product total ,total belanja total berat dll
---
### aplikasi sistem basis data
- dbms alias database management sistem tidak punya tampilan ui 
---
### sisa dimenit 2:26:26
[source](https://www.youtube.com/watch?v=NsTjOoEtLtA&list=PL-CtdCApEFH_P2_2zR6pvDublvpD3fF6W&index=6)
[[belajar sql dasar 1]]
---
