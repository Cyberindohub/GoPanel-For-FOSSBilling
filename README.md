# GoPanel — FOSSBilling Server Manager untuk GoPanel STB

Kompatibilitas kode: kontrak FOSSBilling **0.8.9** (rilis 0.x lain perlu diuji). PHP 8.1+ dan ekstensi cURL diperlukan. Paket ini **tidak** mengubah GoPanel atau memasang FOSSBilling; API GoPanel `/api/v1` harus sudah tersedia.

## Pemasangan

1. Unggah **hanya** `library/Server/Manager/GoHost.php` ke folder instalasi FOSSBilling pada path yang sama: `<FOSSBilling>/library/Server/Manager/GoHost.php` (beberapa instalasi memakai `<FOSSBilling>/src/library/Server/Manager/GoHost.php`). Jangan taruh file di document root publik. Atur kepemilikan/izin mengikuti file manager bawaan lainnya.
2. Di GoPanel, buat API Token melalui **Admin → API Tokens**. Simpan token dengan aman; token itu memberi hak membuat dan **menghapus akun beserta berkasnya**.
3. FOSSBilling → **System → Hosting plans and servers → New server**: pilih manager **GoHost**; hostname `panel.lokalserver.cloud` (tanpa `https://`), SSL/Secure aktif, port `443` atau kosong jika default 443. Isi token pada **Access Hash** (atau Password). Uji koneksi. Gunakan sertifikat HTTPS valid; verifikasi TLS tidak dinonaktifkan.
4. Buat package aktif di GoPanel dan **Hosting Plan** di FOSSBilling dengan **nama yang sama persis** (huruf besar/kecil diperhatikan). Produk bertipe **Hosting** harus memilih server GoHost dan plan tersebut. Domain serta password harus diisi saat order; akun reseller tidak didukung.

GoHost membuat akun dan domain static/PHP dengan `tunnel=0` (DNS dan publikasi Cloudflare Tunnel perlu dikonfigurasi terpisah). Saat ini token Cloudflare pada GoPanel terdeteksi gagal autentikasi untuk akses DNS; jangan menjanjikan domain otomatis publik sampai token Cloudflare diperbaiki. Login dari FOSSBilling membuka halaman login GoPanel, **bukan SSO**.

Operasi: uji koneksi, buat akun/domain, sinkronisasi status, suspend, unsuspend, ganti password/package, dan pembatalan (hapus akun **termasuk file**). Ganti username/domain/IP tidak didukung. Jika pembuatan akun berhasil tetapi domain gagal, GoHost menandai operasi gagal dan **membiarkan akun yang sudah dibuat** agar tidak menghapus data tak sengaja. Perbaiki domain di GoPanel dan rekonsiliasi order secara manual; jangan ulangi create akun. Timeout koneksi ketika create juga perlu dicek di GoPanel sebelum mencoba lagi.

Pengujian lokal adaptor menggunakan respons tiruan (tanpa membuat atau menghapus akun riil). Sebelum produksi, uji order pada akun/domain percobaan dengan persetujuan administrator FOSSBilling. Upgrade FOSSBilling 0.x dapat mengubah kontrak server manager: periksa ulang setelah pembaruan.
