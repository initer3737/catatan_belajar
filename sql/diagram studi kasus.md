 - tidak ada spasi komentar pakai tanda : 
   - || satu exactly 
   - |o satu atau nol
   - o{ nol atau banyak 
   - produk ||--o{ products
---
```mermaid

erDiagram

Order ||--|{ DetailOrder :"memuat"
DetailOrder ||--|{ Produk :"berisi"
Pembeli ||--o{ Alamat :"memiliki"
Alamat ||--o{ Order :"digunakkan pada"
Penjual ||--o{ Produk :"menjual"
MetodePembayaran ||--o{ Order :"digunakkan pada"
Kurir ||--o{ Order :"mengantar"

Produk{
	kode text PK
	nama text
	berat number
	harga number
}
Order{
	kode text PK
	kode_pembeli  text FK
	kode_alamat text FK
	kode_metode_pembayaran text FK
	kode_kurir text FK
	tanggal date
	total_ongkos  number
	biaya_jasa  number
}
DetailOrder {
 kode_produk  text PK, FK
 kode_order text PK, FK
 jumlah  number
}
Pembeli{
	kode text
	nama text
}
Penjual{
	kode text
	nama text
}

Alamat{
	kode text PK
	kode_pembeli  text FK
	nama  text
	alamat  text
	kode_post text
	kota text
	provinsi text
	negara text
}
MetodePembayaran{
	kode text
	nama text
}

Kurir{
	kode text
	nama text
}




```
https://gist.github.com/khannedy/6634184f27fd05fc5a8825ade5dd25fc






```mermaid
erDiagram 
PELANGGAN ||--o{ PESANAN : membuat 
PESANAN ||--|{ DETAIL_PESANAN : memiliki 
PRODUK ||--o{ DETAIL_PESANAN : dipesan 
PESANAN ||--|| PEMBAYARAN : dibayar_dengan 
PELANGGAN { int id_pelanggan PK string nama string email string no_telepon } 
PESANAN { int id_pesanan PK int id_pelanggan FK date tanggal_pesan string status } 
PRODUK { int id_produk PK string nama_produk float harga int stok } 
DETAIL_PESANAN { int id_pesanan FK int id_produk FK int jumlah float subtotal } 
PEMBAYARAN { int id_pembayaran PK int id_pesanan FK date tanggal_bayar float jumlah_bayar string metode_pembayaran }
```