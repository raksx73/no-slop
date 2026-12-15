# UX: alur, state, dan interaksi

UI yang cantik dengan UX buruk tetap terasa palsu. Bagian ini memastikan layar benar-benar bisa dipakai untuk menyelesaikan pekerjaan, bukan cuma terlihat bagus di screenshot.

## 1. Kanvas UX — tulis sebelum membangun

Lima baris singkat, turunkan dari kebutuhan user:

- **Pengguna** — siapa yang paling sering memakai, dalam konteks apa (sibuk, satu tangan, di kantor, di lapangan).
- **Pekerjaan utama** — satu kalimat tentang apa yang harus selesai, bukan fitur ("mencatat setoran harian tanpa hitung ulang", bukan "halaman transaksi").
- **Aksi** — primary (satu), secondary, destructive. Kalau ada dua hal yang sama-sama penting, pilih satu yang menang di layar.
- **Kriteria selesai** — bagaimana user tahu pekerjaannya sudah beres (data tersimpan, status berubah, struk bisa diunduh).
- **Non-goal** — apa yang sengaja tidak dikerjakan versi ini, agar tidak melebar menjadi fitur karangan.

Contoh:

```
Pengguna: staf gudang di ponsel, sering di area minim sinyal
Pekerjaan: mencatat barang masuk agar stok sore akurat
Aksi: primary "Catat barang", secondary "Lihat riwayat", destructive "Hapus catatan"
Selesai: barang muncul di daftar stok dan status baris berubah "Tersimpan"
Non-goal: laporan bulanan, manajemen pemasok
```

## 2. Primary flow

Tulis jalur terpendek dari masuk sampai tujuan selesai. Contoh untuk pencatatan barang:

| # | Aksi user | Yang dilihat user | State yang mungkin |
| --- | --- | --- | --- |
| 1 | Buka aplikasi | Daftar stok + tombol `Catat barang` | loading, empty (pertama kali), error muat |
| 2 | Tekan `Catat barang` | Form pendek: barang, jumlah, gudang | validasi, keyboard terbuka di mobile |
| 3 | Tekan `Simpan` | Tombol `Menyimpan…`, disabled | loading, error jaringan, sukses |
| 4 | Selesai | Kembali ke daftar, baris baru tersorot, total berubah | sukses, data tetap ada setelah refresh |

Aturan:

- Satu layar satu aksi utama. Aksi sekunder boleh ada, tapi tidak bersaing secara visual.
- Hapus langkah yang tidak perlu. Jangan minta data yang belum dipakai di layar mana pun.
- Setiap langkah bisa dibatalkan atau dikembalikan tanpa kehilangan data yang sudah diketik.
- Kalau langkah wajib lebih dari 3-4 di mobile, pertimbangkan wizard atau default cerdas.

## 3. Arsitektur informasi dan navigasi

- Kelompokkan menu berdasarkan tugas user (`Penjualan`, `Stok`, `Pelanggan`), bukan tabel database (`tbl_items`, `master_data`).
- Item utama navigasi maksimal 5-7. Nama memakai kata yang dicari user, bukan jargon internal.
- Posisi aktif selalu terlihat (surface step + teks lebih kuat, bukan glow atau gradient).
- Detail item punya jalan kembali yang jelas; breadcrumb hanya kalau kedalaman lebih dari dua.
- **URL, route, dan state itu nyata.** Filter, tab, pencarian, halaman detail, dan layar aktif harus tercermin di URL/route atau state yang bisa di-restore. Refresh, tombol back, share/deep link, atau membuka ulang app tidak boleh melempar user ke awal atau menampilkan data yang salah.
- Tab tidak boleh hanya mengganti highlight; kontennya harus benar-benar berpindah dan bisa di-bookmark bila penting.
- Navigasi mobile memakai pola yang dikenali (tab bawah untuk 3-5 tujuan utama, drawer untuk sisanya), bukan menu yang disembunyikan tanpa petunjuk.

## 4. Hierarki dan progressive disclosure

- Satu layar punya satu fokus: judul, angka kunci, atau aksi utama. Mata user harus tahu ke mana harus melihat pertama.
- Informasi dikelompokkan: yang sering dipakai di depan, detail langka di balik expand, drawer, atau halaman detail.
- Form panjang dipecah menjadi beberapa bagian bernama atau langkah; jangan menumpuk 20 field dalam satu kolom tanpa pengelompokan.
- Pengaturan lanjutan tidak boleh mengganggu alur utama. Default harus masuk akal untuk mayoritas kasus.
- Tabel padat menyediakan urutan, filter, dan pencarian yang benar-benar bekerja; jangan menampilkan 100 baris tanpa cara menyaring.

## 5. State matrix

Setiap layar dan komponen interaktif perlu jawaban untuk state ini:

| State | Isi yang benar | Aksi |
| --- | --- | --- |
| Default | Data nyata, layout stabil | Aksi utama terlihat |
| Loading | Skeleton sesuai bentuk konten (baris tabel, card, chart), bukan spinner di tengah layar penuh | Tidak ada aksi ganda; tombol submit disabled/berubah teks |
| Empty pertama kali | Menjelaskan apa yang akan muncul + aksi untuk memulai | Satu CTA utama |
| Empty hasil filter/cari | Menyebut kata kunci/filter yang tidak cocok + tombol reset | `Hapus filter` / `Cari semua` |
| Error | Apa yang gagal, dampaknya, dan cara mencoba lagi; data lain yang sudah tampil dipertahankan | `Coba lagi`, `Muat ulang`, atau alternatif |
| Sukses | Bukti nyata bahwa aksi berhasil: item muncul, angka berubah, status berubah | Aksi lanjutan yang masuk akal, bukan hanya toast |
| Partial/offline | Data lokal tetap terbaca, perubahan ditandai belum tersinkron | Jelaskan kapan akan tersimpan |

- Jangan menampilkan toast sukses kalau data tidak benar-benar berubah atau tidak tersimpan.
- Skeleton mengikuti bentuk konten aslinya; hindari kotak-kotak abu-abu yang menghasilkan layout shift saat data muncul.
- Error validasi tampil di dekat field; error sistem tampil sebagai pesan yang bisa ditindaklanjuti, bukan stack trace atau kode status mentah.
- State `disabled` harus punya alasan yang terlihat (misalnya tombol simpan nonaktif karena form belum berubah, dengan tooltip/teks bantuan saat relevan).

## 6. Form yang manusiawi

- **Label selalu terlihat** di atas atau di samping field. Placeholder hanya contoh isi, bukan label, dan hilang saat mengetik.
- Gunakan tipe input yang benar (`email`, `tel`, `number`, `date`, `url`), `inputmode`, dan `autocomplete` yang sesuai (`name`, `email`, `new-password`, `one-time-code`, dan seterusnya).
- Validasi saat blur atau submit, bukan menghukum setiap ketikan. Pengecualian: feedback positif seperti kekuatan password atau ketersediaan username boleh langsung.
- Pesan error menyebut field, masalah, dan perbaikan: `Kode pos harus 5 angka. Contoh: 55281`, bukan `Invalid input`.
- Error ringkasan di atas form berguna untuk form panjang; fokus otomatis ke field error pertama.
- Jangan pernah mengosongkan form saat gagal. Simpan isian di state (atau draft untuk form panjang), dan jangan kirim ulang saat tombol ditekan dua kali.
- Tombol submit menyebut hasil (`Simpan perubahan`, `Buat akun`), berubah menjadi `Menyimpan…` saat proses, dan disabled untuk mencegah duplikat.
- Format mengikuti locale user: `Rp 248.500`, `15 Des 2026`, bukan format campur aduk.
- Input panjang: dropdown dengan pencarian, bukan select 100 opsi tanpa bantuan.
- Aksi destruktif dipisah dari aksi utama dan tidak diletakkan di sebelah tombol simpan tanpa pembeda yang jelas.

## 7. Umpan balik, async, dan aksi berbahaya

- **Affordance**: hal yang bisa diklik terlihat bisa diklik (tombol punya batas/jarak jelas, baris list yang bisa dibuka punya chevron atau hover state). Link navigasi memakai tautan, aksi memakai tombol.
- **Async**: perubahan lokal kecil boleh optimistis (centang todo langsung muncul) dengan rollback + pesan error bila gagal. Untuk operasi penting (pembayaran, simpan data), gunakan konfirmasi dari server sebelum menandai selesai.
- **Undo vs konfirmasi**:

| Aksi | Pola |
| --- | --- |
| Hapus draft, arsipkan, tandai selesai | Langsung + undo (`Kembalikan`, 5-10 detik) |
| Hapus permanen, timpa data, kirim ke luar | Konfirmasi yang menyebut nama item dan akibatnya |
| Aksi biasa (simpan, buka, filter) | Tanpa dialog konfirmasi |

- Toast dipakai untuk feedback singkat yang tidak perlu ditindaklanjuti; jangan jadikan satu-satunya bukti bahwa data tersimpan.
- Aksi yang sedang berjalan harus mencegah double submit dan tetap menjaga data user di layar.
- Bila gagal, tampilkan langkah pemulihan yang konkret: `Coba lagi`, `Simpan ke perangkat`, atau `Salin detail`.

## 8. Mobile, keyboard, dan aksesibilitas UX

- Aksi utama dijangkau ibu jari (bawah layar pada mobile), tidak tersembunyi di menu jauh.
- Tidak ada fungsi yang hanya bisa diakses dengan hover.
- Elemen sentuh minimal 40-44px dengan jarak yang cukup antar target.
- Modal/drawer: fokus masuk saat dibuka, terkurung di dalamnya, `Esc` menutup, fokus kembali ke pemicu.
- Alur utama bisa diselesaikan tanpa mouse di web/desktop; focus ring terlihat di semua elemen interaktif.
- Di desktop, menu dan shortcut standar bekerja, fokus tidak terperangkap, dan window bisa di-resize tanpa merusak alur.
- Di mobile, tombol/gesture back, safe area, dan rotasi bekerja tanpa kehilangan isian.
- Status tidak disampaikan lewat warna saja; tambahkan ikon/teks.
- Mode gelap/terang tetap menjaga kontras; hormati pengaturan kurangi gerakan (`prefers-reduced-motion`, Reduce Motion, animator duration) dan zoom/ukuran teks sistem.
- Keyboard shortcut boleh ada di app padat, tapi semua aksi tetap tersedia lewat UI yang terlihat.

## 9. Microcopy UX

- **Error**: apa yang salah + kenapa + cara memperbaiki. Hindari menyalahkan user.
- **Empty state**: kenapa kosong + apa yang bisa dilakukan + satu tombol aksi.
- **Konfirmasi destruktif**: nama item, jumlah, dan akibat; tombol menyebut aksi (`Hapus 3 file`), tombol batal jelas.
- **Loading**: `Memuat laporan…`, `Menyimpan…`, bukan `Loading...` berulang di mana-mana.
- **Sukses**: `Laporan tersimpan` dan data di layar benar-benar berubah.

| Konteks | Kurang | Lebih baik |
| --- | --- | --- |
| Email salah | `Email tidak valid` | `Email harus berisi @ dan domain. Contoh: nama@toko.id` |
| Simpan gagal | `Terjadi kesalahan` | `Catatan belum tersimpan karena koneksi terputus. Isianmu masih aman. Coba lagi.` |
| Pencarian kosong | `No results` | `Tidak ada produk yang cocok dengan "kopi susu". Coba kata lain atau hapus filter.` |
| Hapus | `Are you sure?` | `Hapus catatan "Kopi Arabika 1 kg"? Stok akan dihitung ulang tanpa catatan ini.` |

## 10. Pola UX slop yang harus dihindari

| Slop | Kenapa buruk | Ganti dengan |
| --- | --- | --- |
| Tombol `Submit` tanpa reaksi | Tidak ada kepercayaan | Status proses, hasil nyata, error recovery |
| Semua fitur kelihatan di satu layar | Tidak ada prioritas | Primary flow + progressive disclosure |
| Navigasi hanya highlight, konten tetap | Terasa palsu | Route/state nyata, URL bisa di-refresh |
| Form hanya placeholder, error `Invalid` | User tersesat | Label terlihat, error spesifik di dekat field |
| Sukses lewat toast tapi data hilang saat refresh | Menipu user | Data benar-benar tersimpan |
| Konfirmasi untuk semua hal | Melelahkan | Undo untuk yang reversibel |
| Hapus langsung tanpa perlindungan | Merusak data user | Undo atau konfirmasi proporsional |
| Hanya state normal di screenshot | Rusak saat dipakai nyata | State matrix lengkap |
| Filter/pencarian tidak mengubah apa pun | Fitur dekoratif | Implementasi nyata atau hapus |
| Menu berisi fitur kosong | Janji palsu | Hanya tampilkan yang berfungsi |

## 11. Skenario verifikasi

Uji sendiri alur utama dengan skenario ini sebelum menyerahkan:

1. **First run** — mulai dari data kosong. Apakah empty state menjelaskan dan mengarahkan? Apakah user bisa mencapai tujuan sampai data benar-benar muncul?
2. **Refresh di tengah alur** — muat ulang di halaman detail/filter/tab. Apakah posisi dan data kembali benar?
3. **Back/forward** — navigasi mundur tidak memunculkan state aneh atau form yang terkirim dua kali.
4. **Double submit** — klik tombol simpan dua kali cepat; hanya satu data dibuat.
5. **Jaringan lambat/putus** — tampilkan loading yang benar dan error yang bisa dipulihkan tanpa kehilangan isian.
6. **Input salah** — kosongkan field wajib, isi format salah, coba lagi; error jelas dan fokus ke field bermasalah.
7. **Pencarian/filter kosong** — bedakan dari empty pertama kali, sediakan tombol reset.
8. **Aksi destruktif** — batalkan di tengah jalan; data tidak berubah; kalau jadi, ada undo atau konfirmasi yang jelas.
9. **Keyboard saja** — Tab melalui seluruh alur utama termasuk membuka/menutup modal dan mengirim form.
10. **Layar kecil (web 390px, ponsel 360-430dp)** — aksi utama terjangkau, tidak ada scroll horizontal, tidak ada teks terpotong, target sentuh cukup.
11. **Zoom 200% / teks diperbesar** — konten tetap bisa dibaca dan dioperasikan.
12. **Desktop** — resize window ke ukuran minimum dan lebar, jalankan alur utama dengan keyboard saja, restart untuk cek data dan state window.

## 12. Definisi selesai UX

- [ ] Pengguna, pekerjaan utama, aksi, kriteria selesai, dan non-goal jelas dan dipakai untuk memutuskan prioritas
- [ ] Primary flow terpendek bisa diselesaikan dari awal sampai bukti sukses terlihat
- [ ] Navigasi berbasis tugas user; posisi aktif, URL, refresh, dan back/forward bekerja
- [ ] Satu fokus hierarki per layar; detail sekunder tidak menumpuk di depan
- [ ] State matrix lengkap dan bisa dibedakan: default, loading, empty pertama, empty hasil filter, error, sukses, partial/offline
- [ ] Semua form punya label terlihat, validasi manusiawi, data tidak hilang saat gagal, dan perlindungan double submit
- [ ] Aksi destruktif memakai undo atau konfirmasi yang proporsional
- [ ] Setiap aksi punya umpan balik nyata; tidak ada tombol, filter, tab, atau halaman dekoratif tanpa fungsi
- [ ] Alur utama lolos skenario verifikasi 1-12 pada ponsel, tablet, dan desktop sesuai platform target, termasuk keyboard di web/desktop
- [ ] Semua microcopy menyebut masalah, akibat, dan langkah berikutnya dengan bahasa user
