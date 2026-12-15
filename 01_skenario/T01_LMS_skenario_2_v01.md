# Deskrifsi Sekenario
Pelanggan melihat daftar layanan beserta tarif dan estimasi waktu pengerjaan melalui sistem. Pelanggan mengajukan pesanan penatu dengan memilih jenis layanan, menentukan perkiraan berat atau jumlah pakaian, serta memilih opsi antar-jemput apabila diperlukan. Sistem memeriksa kelengkapan data dan menghitung perkiraan total biaya secara otomatis. Apabila data dinyatakan lengkap dan valid, sistem menyimpan pesanan tersebut dengan status menunggu konfirmasi. Pada tampilan ringkasan konfirmasi pesanan, pelanggan dapat memilih untuk mencetak bukti pemesanan sementara. Kasir mengelola data transaksi pesanan masuk serta memperbarui status pengerjaan cucian secara bertahap mulai dari proses pencucian, penyetrikaan, hingga selesai. Pemilik usaha (owner) melihat laporan pendapatan dan rekapitulasi transaksi penatu.

# Tabel Kebutuhan
|  ID   |                                                     Kebutuhan                                                     |
|-------|-------------------------------------------------------------------------------------------------------------------|
|LND-R01|                              Pelanggan dapat melihat daftar layanan dan tarif penatu                              |
|LND-R02|                                  Kasir dapat mengelola transaksi pesanan penatu                                   |
|LND-R03|Pelanggan dapat mengajukan pesanan penatu; sistem menghitung estimasi biaya dan memvalidasi data sebelum menyimpan |
|LND-R04|            Pelanggan dapat mencetak bukti pemesanan sementara pada tampilan konfirmasi jika memilihnya            |
|LND-R05|                                 Kasir dapat memperbarui status pengerjaan cucian                                  |
|LND-R06|                 Pemilik usaha dapat melihat laporan pendapatan dan rekapitulasi transaksi penatu                  |

# Batasan Sistem dan Aturan
Sistem mencatat transaksi dan melacak status pengerjaan; proses fisik penimbangan, pencucian, dan penyetrikaan tidak terjadi di dalam perangkat lunak.

Pengguna telah terautentikasi dan memiliki hak akses sesuai peran.

Pesanan yang diajukan pelanggan secara mandiri berstatus Menunggu Konfirmasi, bukan otomatis diproses.

Pesanan dengan data yang tidak lengkap tidak disimpan sebagai pengajuan yang berhasil.

Pencetakan bukti pemesanan sementara bersifat opsional dan tidak menjadi syarat keberhasilan pengajuan pesanan.

Pembedaan jenis keanggotaan pelanggan, pengelolaan data master layanan secara terpisah, dan pencatatan pengambilan cucian belum dianalisis pada potongan model ini.
# Tabel Identifikasi Aktor

|  Aktor  |                                   Tujuan Terhadap Sistem                                 |
|---------|------------------------------------------------------------------------------------------|
|Pelanggan|Melihat daftar layanan, mengajukan pesanan penatu, dan mencetak bukti pemesanan sementara |
|  Kasir  |        Mengelola transaksi pesanan masuk dan memperbarui status pengerjaan cucian        |
| Pemilik |               Usaha Melihat laporan pendapatan dan rekapitulasi transaksi                |

# Tabel Katalog Use Case

| ID       | Nama Use Case                  | Peran dalam Model                            |
| :------- | :----------------------------- | :------------------------------------------- |
| LND-UC01 | Lihat daftar layanan dan tarif | Fungsi utama pelanggan                       |
| LND-UC02 | Kelola transaksi pesanan       | Fungsi utama kasir                           |
| LND-UC03 | Ajukan pesanan penatu          | Fungsi utama pelanggan                       |
| LND-UC04 | Hitung estimasi biaya          | Perilaku wajib yang disertakan oleh LND-UC03 |
| LND-UC05 | Cetak bukti pemesanan          | Tambahan bersyarat pada LND-UC03             |
| LND-UC06 | Perbarui status cucian         | Fungsi utama kasir                           |
| LND-UC07 | Lihat laporan pendapatan       | Fungsi utama pemilik usaha                   |
# Relasi Include
Relasi: LND-UC03 «include» LND-UC04

Alasan: Perhitungan estimasi biaya berdasarkan layanan dan berat/jumlah item selalu menjadi bagian wajib dalam validasi pengajuan pesanan sebelum data disimpan.
# Relasi Extend
Relasi: LND-UC05 «extend» LND-UC03

Extension point: Bukti pemesanan tersedia pada tampilan konfirmasi.
Kondisi: [pelanggan memilih cetak bukti].
Alasan: Pengajuan pesanan tetap dinyatakan berhasil dan tersimpan di sistem meskipun pelanggan tidak melakukan pencetakan bukti.