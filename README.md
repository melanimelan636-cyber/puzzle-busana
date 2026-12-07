# README — Puzzel Busana (Point 2)

## Deskripsi
**Puzzel Busana (Point 2)** adalah mini game sederhana untuk *Roll, Step & Fashion*. Pemain menyusun 9 potongan gambar busana menjadi gambar utuh dalam batas waktu 30 detik.

## Fitur
- Puzzle berukuran 3 × 3 (9 potongan).
- Batas waktu 30 detik.
- Pemain dapat menukar posisi potongan dengan mengetuk dua potongan.
- Pemain juga dapat menyeret (*drag and drop*) satu potongan ke potongan lainnya.
- Pesan muncul ketika puzzle berhasil diselesaikan atau waktu habis.
- Tombol **Main lagi/Coba lagi** untuk memulai permainan baru.
- Tampilan dengan latar belakang gradasi warna violet.
- Gambar busana sudah tertanam di dalam file HTML, sehingga tidak memerlukan file gambar terpisah.

## File
- `puzzel_busana_point_2.html` — file utama mini game.
- `README.md` — petunjuk penggunaan.

## Cara Menjalankan di Komputer
1. Simpan file `puzzel_busana_point_2.html` di komputer.
2. Buka file tersebut menggunakan browser, misalnya Google Chrome atau Microsoft Edge.
3. Klik **Mulai permainan**.
4. Susun semua potongan gambar sebelum hitungan 30 detik berakhir.

## Cara Memasang di Genially
Genially umumnya membutuhkan alamat web untuk menampilkan konten HTML yang di-hosting.

1. Unggah `puzzel_busana_point_2.html` ke layanan hosting web statis yang mendukung file HTML.
2. Jika layanan hosting meminta nama file utama, ubah nama file menjadi `index.html`.
3. Selesaikan proses publikasi/deploy dan salin alamat web hasil publikasi.
4. Buka proyek di Genially.
5. Pilih **Insert / Sisipkan → Others / Embed** (nama menu dapat berbeda sesuai tampilan Genially).
6. Tempelkan alamat web hasil hosting, lalu atur ukuran tampilan.
7. Buka **Preview** untuk memastikan game dapat dimainkan.

> Catatan: Mengunggah file HTML ke Genially sebagai lampiran belum tentu membuatnya berjalan sebagai mini game. File perlu dipublikasikan melalui hosting yang dapat menyajikan halaman web. Ketersediaan fitur embed dapat bergantung pada paket dan pengaturan Genially.

## Cara Bermain
1. Klik tombol **Mulai permainan**.
2. Waktu akan mulai menghitung mundur dari 30 detik.
3. Ketuk satu potongan, lalu ketuk potongan lain untuk menukar posisinya. Atau seret satu potongan ke potongan lain.
4. Susun semua potongan hingga gambar busana kembali utuh.
5. Jika berhasil sebelum waktu habis, pesan keberhasilan akan muncul.
6. Jika waktu habis, pemain dapat mencoba kembali.

## Catatan Teknis
- Dibuat menggunakan HTML, CSS, dan JavaScript murni.
- Tidak membutuhkan instalasi aplikasi atau pustaka tambahan.
- Gambar puzzle disimpan langsung di dalam HTML sebagai data gambar (Base64), sehingga file dapat digunakan secara mandiri.
- Tampilan menyesuaikan ukuran layar, tetapi pengalaman bermain paling nyaman pada layar yang cukup besar.

## Mengubah Gambar Puzzle
Untuk mengganti gambar, bagian data gambar yang tertanam di CSS perlu diganti dengan data gambar baru. Pastikan gambar baru memiliki orientasi tegak atau sesuaikan ukuran papan puzzle agar proporsi gambar tetap terlihat baik.
