# Ruang Disertasi — Panduan Pemasangan


> **Pembaruan 17 Des 2026:** aplikasi tidak lagi meminta izin Google Calendar, sehingga peringatan "Google belum memverifikasi aplikasi ini" tidak muncul. Agenda Angkatan dibaca dan ditulis oleh skrip server (`Code.gs`, aksi `agenda.daftar`, `agenda.simpan`, `agenda.hapus`) yang memakai layanan lanjutan **Google Calendar API** (ID `Calendar`, v3) di proyek Apps Script. Jadwal pribadi masuk ke Google Calendar lewat tombol "+ Google Calendar" (formulir acara yang sudah terisi). Izin yang diminta pengguna kini hanya `openid email profile`, `drive.appdata`, dan `drive.file`.

## Status pemasangan (S3 Seni ISI Bali Angkatan 2025)

| Bagian | Alamat / ID |
|---|---|
| Aplikasi | https://ruangdisertasi.online/ (alamat lama diditprast-bit.github.io/ruang-disertasi/ dialihkan otomatis) |
| Repositori GitHub | https://github.com/diditprast-bit/ruang-disertasi |
| Google Group | https://groups.google.com/g/s3seni-isibali-2025 (`s3seni-isibali-2025@googlegroups.com`, bergabung dengan persetujuan) |
| Kalender Agenda Angkatan | `50fec5d01085facd9a7443456177a844de8f910f083d1d224d7ae02047d458f0@group.calendar.google.com` (dibagikan ke grup) |
| Google Sheet data | `1l-xbDqtl_ynd7pHqOLnnfOLzrBf2TqqSYla48yIXndk` (hanya pengelola) |
| Proyek Apps Script | https://script.google.com/home/projects/1_b-tL9gZeW9PIgemi_CArAcAdPYgPeFkLQ-u0aJyAd1Q0WWRnIPr8VAy/edit |
| Formulir sertifikat & API (`FORM_URL`) | https://script.google.com/macros/s/AKfycbwyXJ7OrFUGqHjAU136w2ixAba4fAEgo8HXrn_oDEkuEpssP269V8oQfgCSJzMg6pvy/exec |
| Template sertifikat | https://docs.google.com/presentation/d/1lq32dL_xUu9EXBrZbPyJLcTjcnhdHdBGrbzmMzX5RP8/edit |
| Proyek Google Cloud | `ruang-disertasi` (OAuth Client ID `283228066252-m2150hbjtsm6u32irfmrlqr9ha7qq655.apps.googleusercontent.com`, status In production) |

Tugas rutin pengelola: menyetujui permintaan bergabung di Google Grup (**Orang › Anggota yang menunggu keputusan**), dan memperbarui `index.html` di GitHub (**Add file › Upload files**) bila ada versi baru.

Ruang Disertasi adalah aplikasi web untuk mahasiswa S3 PS-SPD ISI Bali. Setiap mahasiswa masuk dengan akun Google masing-masing. Tujuan utamanya adalah **memastikan tidak ada agenda penting yang terlewat**. Isinya:

- **Agenda Angkatan:** jadwal Seminar Publik dan ujian teman-teman, tenggat dari prodi, dan kegiatan bersama. Agenda ini terlihat oleh semua anggota dan tersimpan di satu Google Calendar angkatan, sehingga pengingatnya muncul di kalender masing-masing (email H-3, notifikasi H-1 dan 2 jam sebelum acara). Ada juga email pemberitahuan setiap kali ada agenda baru.
- Checklist bab–subbab untuk jalur Pengkajian atau Penciptaan, sesuai daftar isi di Pedoman 2026
- Checklist tahapan ujian, dari Seminar Publik sampai Ujian Terbuka
- Jadwal bimbingan dan logbook hasilnya, langsung masuk ke Google Calendar
- Daftar revisi yang dibuat otomatis dari hasil bimbingan
- File draf, revisi, dan berkas final yang disimpan atau ditautkan dari Google Drive
- **Daftar Angkatan:** nama, NIM, peminatan, bidang ilmu, judul, dan pembimbing seluruh angkatan. Setiap mahasiswa menandai barisnya sendiri ("Ini saya") dan bisa memperbaiki datanya, termasuk judul terbaru. Data ini juga mengisi Profil secara otomatis.
- **Sertifikat Seminar Publik otomatis:** pemateri cukup mengisi detail seminar dan mengunggah gambar cover. Peserta Zoom mengisi nama dan email lewat tautan formulir, lalu sertifikat PDF (memakai template dari pengelola) dikirim otomatis ke email masing-masing.
- Tenggat dengan pengingat di Google Calendar
- Catatan riset

**Ada bagian bersama dan bagian pribadi.**

- **Bersama:** hanya Agenda Angkatan, yang tersimpan di Google Calendar angkatan.
- **Pribadi:** semua data lain (checklist, revisi, catatan, file) disimpan di folder tersembunyi aplikasi di Google Drive milik masing-masing. Data ini tidak bisa dilihat orang lain.

Aplikasi ini tidak memakai server sendiri.

Pemasangan cukup dilakukan **sekali oleh pengelola aplikasi (Didit Prasetyo Nugroho)**, kira-kira 30–45 menit. Setelah itu teman-teman tinggal bergabung ke grup angkatan, membuka tautan, lalu masuk dengan Gmail masing-masing.

---

## Coba dulu (mode demo)

Buka `index.html` langsung di browser. Selama `CLIENT_ID` di dalam file masih kosong, aplikasi berjalan dalam **mode demo**: data tersimpan di browser itu saja dan belum tersambung ke Calendar atau Drive. Mode ini cocok untuk mencoba tampilan dan alurnya.

---

## Langkah 1 — Buat proyek Google Cloud

1. Buka <https://console.cloud.google.com> dan masuk dengan akun Google pengelola.
2. Klik pemilih proyek di bagian atas, pilih **New Project**, beri nama `Ruang Disertasi`, lalu klik **Create**.
3. Buka **APIs & Services › Library**, lalu aktifkan (**Enable**) tiga API berikut:
   - **Google Drive API**
   - **Google Calendar API**
   - **Google Picker API** (opsional, untuk tombol "Pilih dari Drive")

## Langkah 2 — Atur layar izin (OAuth consent screen)

Buka **APIs & Services › OAuth consent screen** (di konsol baru namanya **Google Auth Platform**).

1. **Branding:** isi nama aplikasi `Ruang Disertasi`, email dukungan, dan email kontak developer.
2. **Audience / User type:**
   - Pilih **External** kalau teman-teman memakai Gmail biasa.
   - Pilih **Internal** kalau *semua* anggota angkatan memakai email kampus dari domain Google Workspace yang sama. Dengan Internal, peringatan "belum diverifikasi" tidak muncul.
3. **Data access / Scopes:** klik **Add or remove scopes**, lalu tambahkan:
   - `.../auth/drive.appdata` (menyimpan data aplikasi di Drive pengguna)
   - `.../auth/drive.file` (hanya file yang dibuat atau dipilih lewat aplikasi)
   - (tidak lagi dipakai) `.../auth/calendar.events` (membuat jadwal bimbingan, tenggat, dan agenda angkatan)
   - `.../auth/calendar.calendarlist` (menambahkan kalender angkatan ke kalender pengguna beserta pengingatnya)
4. **Audience › Publishing status:** klik **Publish app** sehingga statusnya menjadi **In production**. Dengan begitu, **siapa pun bisa masuk dengan akun Gmail sendiri** tanpa perlu didaftarkan. Daftar *Test users* tidak diperlukan.
5. **Verifikasi Google tidak wajib** untuk pemakaian satu angkatan. Konsekuensinya, saat masuk pertama kali pengguna melihat peringatan *"Google belum memverifikasi aplikasi ini"*, dan aplikasi yang belum diverifikasi dibatasi **100 pengguna**. Jumlah ini cukup untuk satu angkatan.

## Langkah 3 — Buat Client ID

1. Buka **APIs & Services › Credentials**, klik **Create credentials**, lalu pilih **OAuth client ID**.
2. Pada **Application type**, pilih **Web application**.
3. Di **Authorized JavaScript origins**, masukkan alamat tempat aplikasi akan dipasang (lihat Langkah 5). Contohnya:
   - `https://namaanda.github.io` (alamat GitHub Pages, **tanpa** nama repo dan tanpa garis miring di akhir)
   - `http://localhost:8000` (opsional, untuk uji coba di komputer sendiri)
4. **Redirect URI** tidak perlu diisi. Klik **Create**, lalu salin **Client ID** yang berakhiran `.apps.googleusercontent.com`.

**Opsional, untuk Google Picker:** di menu Credentials, pilih **Create credentials › API key**. Batasi kuncinya ke *Google Picker API* dan ke alamat situs Anda (HTTP referrer). Lalu catat **Project number** dari halaman **IAM & Admin › Settings**.

## Langkah 3b — Buat Google Group dan kalender Agenda Angkatan

Agenda Angkatan berisi jadwal dan tautan Zoom, jadi hanya anggota angkatan yang boleh membukanya. Supaya pengelola tidak perlu mencatat email satu per satu, aksesnya diatur lewat **Google Group**: teman bergabung sendiri ke grup, dan kalender dibagikan ke grup itu. Langkah ini dikerjakan pengelola lewat browser komputer.

**Buat grup angkatan** di <https://groups.google.com>:

1. Klik **Buat grup**. Beri nama, misalnya `S3 Seni ISI Bali 2025`, lalu tentukan alamat email grup (misalnya `s3seni-isibali-2025@googlegroups.com`).
2. Pada **Siapa yang dapat bergabung ke grup**, pilih **Semua orang di internet dapat meminta untuk bergabung**. Pengelola menyetujui setiap permintaan, sehingga orang asing tidak bisa masuk. Keanggotaan grup inilah yang dipakai skrip server untuk menentukan siapa yang boleh membuka data angkatan.
3. Salin tautan grup (misalnya `https://groups.google.com/g/s3seni-isibali-2025`) untuk dibagikan ke teman-teman.

**Buat kalender angkatan** di <https://calendar.google.com>:

1. Di panel kiri, klik **+** di samping **Kalender lain**, lalu pilih **Buat kalender baru**. Beri nama, misalnya `Agenda Angkatan S3 Seni ISI Bali 2025`, lalu klik **Buat kalender**.
2. Buka **Setelan dan berbagi** untuk kalender itu, lalu pilih **Bagikan dengan orang tertentu › Tambahkan orang**.
3. Masukkan **alamat email grup** (bukan email anggota satu per satu) dengan izin **Buat perubahan pada acara**. Semua anggota grup, termasuk yang bergabung belakangan, otomatis mendapat akses.
4. Gulir ke bagian **Integrasikan kalender**, lalu salin **ID kalender** (bentuknya seperti `abc123…@group.calendar.google.com`).

Aplikasi hanya mengizinkan pembuat agenda untuk mengubah atau menghapus agendanya sendiri. Namun karena izinnya "Buat perubahan pada acara", anggota secara teknis tetap bisa mengubah acara orang lain langsung dari Google Calendar. Sepakati di grup bahwa setiap orang hanya mengubah agendanya sendiri.

## Langkah 3c — Siapkan Google Sheet, template sertifikat, dan formulir peserta

Langkah ini menyiapkan Daftar Angkatan dan sertifikat otomatis. Semua berjalan di akun Google pengelola. File yang dipakai ada di folder `apps-script/`: `Code.gs`, `Form.html`, dan `appsscript.json`.

**A. Buat Sheet dan proyek skrip mandiri**

1. Buat Google Sheet baru bernama `Data Ruang Disertasi`. **Jangan bagikan** Sheet ini ke siapa pun. Anggota membaca dan mengubah data lewat aplikasi, melalui skrip server yang memeriksa identitas mereka.
2. Buka <https://script.google.com>, klik **Proyek baru**, lalu beri nama `Ruang Disertasi - Sertifikat`. Proyek ini sengaja dibuat terpisah dari Sheet, supaya tidak ada orang lain yang bisa mengubah skrip yang mengirim email atas nama pengelola.
3. Hapus isi `Kode.gs`, lalu tempel isi file `Code.gs`. Isi bagian `PENGATURAN` di atas: `SHEET_ID`, `CLIENT_ID` (Langkah 3), `GROUP_EMAIL`, dan `PENGELOLA_EMAIL`.
4. Klik **+ › HTML**, beri nama `Form`, lalu tempel isi `Form.html`.
5. Di **Layanan**, tambahkan **Google Slides API** (dibutuhkan saat membuat template).
6. Simpan.

**B. Isi data dan buat template** (pilih nama fungsi di bilah atas editor, lalu klik **Jalankan**; hasilnya tampil di Log eksekusi)

1. Jalankan `siapkanLembar` dan izinkan akses yang diminta. Lembar **Angkatan** (21 mahasiswa, lengkap dengan judul dari daftar persetujuan), **Seminar**, dan **Peserta** akan terbentuk.
2. Jalankan `buatTemplateAwal`. Google Slides ukuran A4 mendatar dibuat dengan tata letak seperti contoh sertifikat: kotak **COVER** di kiri, lalu teks *SERTIFIKAT*, `{{NOMOR}}`, `{{NAMA}}`, `{{JUDUL}}`, serta `{{KOTA}}, {{TANGGAL}} {{WAKTU}}`. Tautannya tampil di log.
3. Buka template itu, lalu tambahkan **logo, watermark, tanda tangan, dan stempel** sebagai gambar. Jenis huruf, warna, dan posisi bisa diubah bebas. Yang tidak boleh dihapus hanya kotak berjudul **COVER** dan teks `{{...}}`.
4. Jalankan `cekKeanggotaanGrup` dan izinkan akses Google Grup. Log harus menampilkan `pengelola anggota: true`.
5. Opsional: jalankan `kirimContoh` untuk melihat sertifikat contoh di email Anda.

**C. Terbitkan formulir peserta**

1. Di editor Apps Script, klik **Terapkan › Deployment baru › Aplikasi web**.
2. Pilih **Jalankan sebagai: Saya** dan **Yang memiliki akses: Siapa saja**, sehingga peserta seminar tidak perlu login.
3. Klik **Terapkan**, lalu salin **URL aplikasi web** (berakhiran `/exec`). URL ini menjadi `FORM_URL`. URL yang sama melayani dua hal: formulir peserta sertifikat (dibuka siapa saja) dan API data angkatan untuk aplikasi (hanya untuk anggota grup yang sudah login).
4. **Setiap kali `Code.gs` diubah**, buka **Terapkan › Kelola deployment**, klik ikon pensil, pilih **Versi baru**, lalu **Terapkan**. URL tidak berubah.
5. Opsional: di **Pemicu** (ikon jam), tambahkan pemicu harian untuk fungsi `kirimAntrean`. Sertifikat yang tertunda karena kuota email habis akan terkirim otomatis keesokan harinya.

**Kuota email:** akun Gmail biasa bisa mengirim sekitar **100 email per hari** lewat Apps Script. Untuk seminar dengan lebih dari 100 peserta, sisanya masuk antrean dan dikirim hari berikutnya. Akun Google Workspace kampus kuotanya lebih besar.

## Langkah 4 — Isi konfigurasi

Buka `index.html` dengan editor teks, cari bagian `CONFIG` di awal skrip, lalu isi:

```js
const CONFIG = {
  CLIENT_ID: "1234567890-xxxx.apps.googleusercontent.com",
  API_KEY: "",        // isi bila memakai Google Picker
  APP_ID: "",         // Project number, bila memakai Google Picker
  SHEET_ID: "1AbC...xyz",                                   // ID Sheet (Langkah 3c)
  FORM_URL: "https://script.google.com/macros/s/.../exec",  // URL aplikasi web (Langkah 3c)
  PENGELOLA_EMAIL: "email-anda@gmail.com",                  // boleh mengubah semua baris Daftar Angkatan
  SHARED_CALENDAR_ID: "abc123...@group.calendar.google.com", // dari Langkah 3b
  GROUP_EMAIL: "s3seni-isibali-2025@googlegroups.com",    // alamat grup (Langkah 3b)
  GROUP_URL: "https://groups.google.com/g/s3seni-isibali-2025", // tautan gabung grup
  ALLOWED_EMAILS: [],                                       // biarkan kosong agar semua Gmail bisa masuk
  ANGKATAN: "Angkatan 2025",
};
```

Keterangan:

- **`GROUP_EMAIL`** dipakai untuk undangan. Saat seseorang mengumumkan agenda dengan opsi "Kirim undangan", undangan dikirim ke alamat grup lalu diteruskan Google ke semua anggota, sehingga agenda juga masuk ke kalender pribadi mereka.
- **`GROUP_URL`** ditampilkan di aplikasi bagi pengguna yang belum bergabung ke grup, lengkap dengan tombol "Gabung ke grup angkatan".
- **`ALLOWED_EMAILS`** biarkan kosong. Isi hanya jika suatu saat login ingin dibatasi ke email tertentu.

## Langkah 5 — Pasang di internet (gratis)

**Pilihan A — GitHub Pages**

1. Buat akun di <https://github.com>, lalu buat repositori baru (misalnya `ruang-disertasi`) dengan visibilitas **Public**.
2. Klik **Add file › Upload files**, unggah `index.html`, lalu klik **Commit**.
3. Buka **Settings › Pages**. Pada **Source** pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu 1–2 menit. Aplikasi akan tersedia di `https://namaanda.github.io/ruang-disertasi/`.
5. Pastikan `https://namaanda.github.io` sudah terdaftar di *Authorized JavaScript origins* (Langkah 3).

**Pilihan B — Netlify Drop**

1. Buka <https://app.netlify.com/drop>, lalu seret folder berisi `index.html` ke halaman itu.
2. Salin alamat yang diberikan (misalnya `https://nama-acak.netlify.app`) dan daftarkan sebagai *Authorized JavaScript origin*.

## Langkah 6 — Bagikan ke teman seangkatan

1. Bagikan dua tautan: **tautan grup** (Langkah 3b) dan **tautan aplikasi**.
2. Teman bergabung ke grup memakai Gmail yang akan dipakai untuk masuk aplikasi.
3. Teman membuka tautan aplikasi, lalu menekan **Masuk dengan Google** dengan akun Gmail sendiri.
4. Saat pertama kali masuk, Google akan menampilkan peringatan *"Google belum memverifikasi aplikasi ini"*. Klik **Lanjutkan**, lalu **centang semua izin** (Drive dan Kalender).
5. Buka menu **Agenda Angkatan**, lalu ketuk **Aktifkan pengingat**. Kalender angkatan akan masuk ke Google Calendar masing-masing dengan pengingat otomatis.
6. Setiap anggota cukup mengumumkan jadwal seminar atau ujiannya sendiri, dari menu **Agenda Angkatan** atau dari tombol **Umumkan jadwal… ke angkatan** di menu **Tahapan Ujian**.

---

## Cara kerja dan privasi

| Bagian | Disimpan di | Siapa yang bisa melihat |
|---|---|---|
| **Daftar Angkatan** | Google Sheet milik pengelola, dibaca dan diubah lewat skrip server | Semua anggota grup yang disetujui. Email tiap orang tidak ditampilkan ke anggota lain. Tiap orang hanya bisa mengubah barisnya sendiri. |
| Data seminar dan daftar peserta | Google Sheet milik pengelola, lewat skrip server | Hanya pemateri seminar itu dan pengelola |
| PDF sertifikat peserta | Folder Drive pengelola ("Ruang Disertasi - Sertifikat Seminar") | Pengelola |
| Profil, checklist, revisi, tenggat, catatan | Folder tersembunyi aplikasi (*appDataFolder*) di Google Drive pengguna | Hanya pengguna itu sendiri |
| File yang diunggah lewat aplikasi | Folder **"Ruang Disertasi (file draf & revisi)"** di Drive pengguna | Pengguna sendiri, dan orang lain hanya jika pengguna membagikannya |
| Kalender Saya, jadwal bimbingan, tenggat pribadi | Drive pengguna; bila dicentang juga kalender utama pengguna dengan label `[Disertasi]` | Hanya pengguna itu sendiri (mengikuti pengaturan kalender pengguna) |
| **Agenda Angkatan** (seminar, ujian, tenggat prodi) | Google Calendar angkatan milik pengelola | **Semua anggota angkatan** |

Beberapa hal lain tentang izin dan data:

- **Akses Drive terbatas.** Aplikasi hanya bisa membuka file yang dibuat atau dipilih lewat aplikasi (`drive.file`), bukan seluruh isi Drive.
- **Tanpa izin Google Sheets.** Pengguna tidak memberi izin spreadsheet. Skrip server memeriksa token login (harus diterbitkan untuk Client ID aplikasi ini) dan keanggotaan grup sebelum melayani permintaan. Token hanya dipakai untuk pemeriksaan itu, tidak disimpan dan tidak dicatat.
- **Mencabut izin.** Pengguna bisa mencabut akses kapan saja di **Akun Google › Keamanan › Koneksi pihak ketiga**.
- **Pakai dari banyak perangkat.** Data bisa diakses dari laptop maupun ponsel karena tersimpan di Drive. Hindari mengedit dari dua perangkat pada saat yang sama, karena perubahan yang terakhir disimpan akan menimpa yang sebelumnya.

## Sertifikat Seminar Publik: alurnya

1. **Pengelola** menyiapkan template sekali saja (Langkah 3c). Desainnya sama untuk semua seminar.
2. **Pemateri** (mahasiswa yang seminar) membuka menu **Sertifikat** di Ruang Disertasi, lalu menekan **Daftarkan seminar** dan mengisi:
   - judul seminar, tanggal, dan jam (WITA),
   - kota,
   - nomor sertifikat dari prodi (sama untuk semua peserta, atau tambahkan `{urut}` untuk nomor urut),
   - **gambar cover**. Gambar dipotong otomatis mengikuti kotak cover dan bisa digeser.
3. Pemateri mendapat **tautan formulir** dan **kode QR**, ditambah tombol **Salin pesan untuk chat Zoom**.
4. Saat seminar daring berlangsung, panitia membagikan tautan itu di chat Zoom. **Peserta** mengisi nama lengkap (persis seperti yang akan dicetak) dan email, tanpa perlu login.
5. Dalam sekitar 10 detik, sertifikat PDF dibuat dari template (nama, nomor, judul, tanggal, jam, dan cover terisi otomatis) lalu **dikirim ke email peserta**. Salinannya disimpan di Drive pengelola.
6. Pemateri bisa memantau daftar peserta beserta status kirimnya di menu Sertifikat, juga menutup atau membuka kembali pengisian. Formulir tertutup otomatis 2 hari setelah tanggal seminar.

Email yang sama tidak menerima sertifikat ganda untuk seminar yang sama.

## Masalah umum

| Pesan | Penyebab dan solusi |
|---|---|
| `Error 400: origin_mismatch` | Alamat situs belum terdaftar di *Authorized JavaScript origins*, atau ada salah ketik (perhatikan `https`, dan jangan pakai garis miring di akhir). |
| "Anda belum punya akses ke data angkatan" | Pengguna belum bergabung ke grup, atau Sheet belum dibagikan ke alamat grup sebagai Editor. |
| Sertifikat tidak sampai ke email peserta | Minta peserta memeriksa folder spam. Lihat kolom Status di lembar Peserta; status *Antre* berarti kuota email harian habis, jalankan **Kirim ulang sertifikat yang tertunda** besok. |
| `Error 403: access_denied` | Status aplikasi masih *Testing*. Klik **Publish app** di Langkah 2. |
| Jendela login tidak muncul | Browser memblokir pop-up. Izinkan pop-up untuk situs ini. |
| Diminta masuk lagi | Wajar setelah lama tidak dipakai. Cukup ketuk Masuk dengan Google, data tetap aman. |
| "Izin Drive/Kalender tidak diberikan" | Saat masuk, centang semua kotak izin. |
| "Gabung dulu ke grup angkatan" | Pengguna belum menjadi anggota Google Group, atau bergabung dengan email lain. Gabung lewat tautan grup memakai Gmail yang sama, lalu muat ulang. |
| Pengingat agenda tidak muncul | Ketuk **Aktifkan pengingat** di menu Agenda Angkatan, lalu pastikan notifikasi Google Calendar di ponsel menyala. |

---

*Ketentuan tahapan dan struktur bab diringkas dari Pedoman Proposal dan Disertasi PS-SPD ISI Bali 2026 (Bab IV.4–VI.1 dan lampiran daftar isi).*
