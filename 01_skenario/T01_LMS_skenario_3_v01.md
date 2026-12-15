# Deskripsi Skenario
Pelanggan reguler dan pelanggan anggota (member) sama-sama merupakan Pelanggan yang dapat melihat daftar layanan dan mengajukan pesanan penatu, di mana sistem memberikan potongan harga khusus apabila pemesan berstatus pelanggan anggota. Kasir mengelola data master layanan dalam tiga bentuk operasi khusus, yaitu menambah layanan baru, mengubah tarif atau rincian layanan, dan menghapus data layanan yang sudah tidak aktif. Selain itu, kasir mengelola transaksi pesanan, memperbarui status pengerjaan cucian, serta mencatat pengambilan cucian untuk pesanan yang telah berstatus Selesai. Pada saat pencatatan pengambilan cucian, sistem secara wajib memeriksa dan memvalidasi status pelunasan pembayaran sebelum cucian diserahkan kepada pelanggan. Pemilik usaha melihat laporan pendapatan operasional. Dua use case utama, yaitu Ajukan Pesanan Penatu dan Catat Pengambilan Cucian, ditunjukkan realisasinya melalui diagram collaboration yang bersesuaian.

# Tabel Kebutuhan
| ID          | Kebutuhan                                                                                                              |
| :-------    | :--------------------------------------------------------------------------------------------------------------------- |
| LND-R01 s.d.| Kebutuhan pada Skenario 2 tetap berlaku dan tidak berubah arti                                                         |
| LND-R06     |                                                                                                                        |
| LND-R07     | Pelanggan reguler dan pelanggan anggota, sebagai Pelanggan, dapat melihat daftar layanan dan mengajukan pesanan penatu |
| LND-R08     | Kasir mengelola data master layanan dalam tiga bentuk khusus: tambah, ubah, dan hapus data layanan                     |
| LND-R09     | Kasir dapat mencatat pengambilan cucian untuk pesanan yang berstatus Selesai                                           |
| LND-R10     | Sistem memeriksa dan memastikan status pembayaran telah Lunas sebagai bagian wajib dari pencatatan pengambilan cucian  |
| LND-R11     | Model menunjukkan collaboration yang merealisasikan Ajukan Pesanan Penatu dan Catat Pengambilan Cucian                 |
 
# Batasan Sistem dan Aturan
- Kode kebutuhan lanjutan dimulai dari LND-R07 agar identitas kebutuhan pada Skenario 1 dan Skenario 2 tetap konsisten dan dapat dilacak (traceable).
- Pengguna telah terautentikasi dan memiliki hak akses sesuai peran.
- Penghapusan data master layanan hanya dapat dilakukan apabila layanan tersebut tidak sedang terikat pada transaksi pesanan yang masih berjalan (Sedang Diproses).
- Pencatatan pengambilan cucian hanya diizinkan untuk pesanan yang berstatus Selesai dan memiliki status pembayaran Lunas.
- Perancangan basis data fisik (ERD) dan integrasi gerbang pembayaran otomatis (payment gateway) berada di luar cakupan pemodelan ini.

# Tabel Identifikasi Aktor
| Aktor             | Tujuan Terhadap Sistem                                                                                           |
| :---------------- | :--------------------------------------------------------------------------------------------------------------- |
| Pelanggan         | Melihat daftar layanan, mengajukan pesanan penatu, dan mencetak bukti pemesanan                                  |
| Pelanggan Reguler | Melakukan fungsi Pelanggan dengan perhitungan tarif standar                                                      |
| Pelanggan Member  | Melakukan fungsi Pelanggan dengan potongan harga otomatis saat estimasi biaya dihitung                           |
| Kasir             | Mengelola data master layanan (tambah, ubah, hapus), mengelola transaksi, memperbarui status cucian, dan         |
|                   | mencatat  pengambilan cucian                                                                                     |
| Pemilik Usaha     | Melihat laporan pendapatan dan rekapitulasi transaksi penatu                                                     |

# Tabel Katalog Use Case
| ID        | Nama Use Case                  | Peran dalam Model                                          |
| :-------- | :----------------------------- | :--------------------------------------------------------- |
| LND-UC01  | Lihat daftar layanan dan tarif | Fungsi utama pelanggan                                     |
| LND-UC02  | Kelola transaksi pesanan       | Fungsi utama kasir                                         |
| LND-UC03  | Ajukan pesanan penatu          | Fungsi utama pelanggan (direalisasikan oleh collaboration) |
| LND-UC04  | Hitung estimasi biaya          | Perilaku wajib yang disertakan oleh LND-UC03               |
| LND-UC05  | Cetak bukti pemesanan          | Tambahan bersyarat pada LND-UC03                           |
| LND-UC06  | Perbarui status cucian         | Fungsi utama kasir                                         |
| LND-UC07  | Lihat laporan pendapatan       | Fungsi utama pemilik usaha                                 |
| LND-UC08  | Kelola data master layanan     | Fungsi induk pengelolaan layanan oleh kasir                |
| LND-UC08a | Tambah data layanan            | Spesialisasi (generalization) dari LND-UC08                |
| LND-UC08b | Ubah data layanan              | Spesialisasi (generalization) dari LND-UC08                |
| LND-UC08c | Hapus data layanan             | Spesialisasi (generalization) dari LND-UC08                |
| LND-UC09  | Catat pengambilan cucian       | Fungsi utama kasir (direalisasikan oleh collaboration)     |
| LND-UC10  | Periksa status pembayaran      | Perilaku wajib yang disertakan oleh LND-UC09               |

# Relasi Include
Relasi 1: LND-UC03 «include» LND-UC04
Alasan: Perhitungan estimasi biaya menjadi bagian wajib dari validasi pengajuan pesanan.

Relasi 2: LND-UC09 «include» LND-UC10
Alasan: Pemeriksaan status pelunasan pembayaran menjadi syarat wajib yang tidak dapat dipisahkan saat mencatat pengambilan cucian.

# Relasi Extend
Relasi: LND-UC05 «extend» LND-UC03

Extension point: Bukti pemesanan tersedia pada tampilan konfirmasi.
Kondisi: [pelanggan memilih cetak bukti].
Alasan: Pengajuan pesanan tetap berhasil dan tersimpan di sistem tanpa harus mencetak bukti pemesanan.

# Relasi Generalization
Generalization Aktor:
- Pelanggan Reguler —|> Pelanggan
- Pelanggan Member —|> Pelanggan
Alasan: Keduanya mewarisi seluruh hak akses dan fungsi utama milik Pelanggan, dengan perbedaan perilaku pada perhitungan diskon.

Generalization Use Case:
- LND-UC08a (Tambah data layanan) —|> LND-UC08 (Kelola data master layanan)
- LND-UC08b (Ubah data layanan) —|> LND-UC08 (Kelola data master layanan)
- LND-UC08c (Hapus data layanan) —|> LND-UC08 (Kelola data master layanan)
Alasan: Memecah fungsi pengelolaan data master layanan menjadi tiga operasi spesifik yang memiliki aturan validasi berbeda.