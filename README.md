<div align="center">

# 🎧 Nadex Player

**Pemutar musik Hi-Res untuk Windows dengan rasa perangkat studio analog**

![Versi](https://img.shields.io/badge/versi-0.8.3-E3A03A?style=for-the-badge)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-2C5C9E?style=for-the-badge&logo=windows&logoColor=white)
![Audio](https://img.shields.io/badge/DSP-64--bit-2E7444?style=for-the-badge)
![Output](https://img.shields.io/badge/WASAPI-Bit--perfect-A8302A?style=for-the-badge)

[⬇️ Unduh versi terbaru](../../releases/latest) · [🆕 Yang baru](#-yang-baru-di-083) · [📖 Panduan](#-panduan-pemakaian) · [🔬 Laporan presisi DSP](#-laporan-presisi-dsp) · [🗺️ Roadmap](#%EF%B8%8F-roadmap)

</div>

---

## ✨ Sekilas

| | |
|---|---|
| 🎚️ **NDX Console** | EQ grafis sampai 64 band, EQ parametrik sampai 32 band, tone, leveler dan kompresor, limiter true-peak, crossfeed, gambaran stereo |
| 🎯 **Bit-perfect** | WASAPI Exclusive dan mode Pure: file sampai ke DAC persis apa adanya |
| 🔁 **Gapless** | Album live dan mix DJ diputar tanpa jeda |
| 📈 **Meter analog** | VU meter, meter LED stereo, dan spectrum analyzer real-time |
| 📟 **Mode VU Meter** | Hanya meter bridge yang tampil, NDX Console terbuka dalam pop-up |
| 📝 **Lirik tersinkron** | Dari file .lrc, tag lagu, atau LRCLIB |
| 📻 **Radio internet** | Ribuan stasiun dari Radio-Browser |
| 🗂️ **Pustaka rapi** | Lagu, Album, Artis, dan Folder, dengan mode daftar dan grid |
| 🔒 **Privasi** | Tanpa akun, tanpa iklan, tanpa pelacakan |
| 🇮🇩 **Dwibahasa** | Bahasa Indonesia dan English |

---

## 🆕 Yang baru di 0.8.3

- 📊 **Meter puncak di panel Equalizer** kini berganti warna dengan benar, sama dengan meter LED di meter bridge: 🟢 hijau di bawah -12 dBFS, 🟡 kuning sampai -3, 🔴 merah di atasnya.

<details>
<summary><b>📜 Perubahan di 0.8.2</b></summary>

- 🔍 Pencarian lebih akurat: setiap kata dicari terpisah di judul, artis, album, genre, dan nama file atau folder.
- 🗂️ Tab baru **Folder** di Pustaka: lagu dikelompokkan persis seperti folder di komputer Anda.
- 📟 **Mode VU Meter** `BETA`: hanya meter bridge yang tampil, NDX Console terbuka dalam pop-up.
- 📘 **Panduan lengkap** di dalam NDX Console, lengkap dengan resep cepat.
- 🎛️ Klik dua kali titik EQ selalu kembali ke 0 dB.
- 🔌 Kabel patch selalu rapi, meter bridge lebih ringkas, tombol **RESET** untuk meter.
- 🚨 Lampu CLIP hanya menyala bila NDX Console sendiri yang membuat sinyal melewati batas.
- 🎶 Pemutaran lebih tahan putus-putus, juga di Bluetooth.
- 🇮🇩 Bahasa otomatis: Bahasa Indonesia untuk komputer di Indonesia, English di tempat lain.

</details>

---

## 📥 Instalasi

1. Buka halaman **[Releases](../../releases/latest)**.
2. Unduh `NadexPlayer-Setup-0.8.3-win64.exe`, lalu jalankan.
3. Bila Windows SmartScreen menampilkan *"Windows protected your PC"*, klik **More info**, lalu **Run anyway**. Peringatan ini muncul karena installer belum bertanda tangan digital.

Pilihan saat instalasi:

- 🖥️ **Ikon desktop**: pintasan Nadex di desktop.
- 📂 **Open with**: Nadex muncul di menu klik kanan *Open with* untuk file audio, tanpa mengambil alih pemutar bawaan Anda.

> 💼 **Versi portable:** ekstrak `NadexPlayer-portable-win64.zip`, lalu jalankan `NadexPlayer.exe`.

---

## 📖 Panduan Pemakaian

> Nama menu ditulis dalam bahasa Indonesia. Bila aplikasi memakai bahasa Inggris, nama aslinya ada di dalam tanda kurung.

### 🚀 Pertama kali dibuka

- Folder **Music** milik Windows dipindai otomatis. Folder lain ditambahkan di **Pengaturan › Folder musik › Tambah folder**.
- Pemindaian berjalan di latar belakang, aplikasi tetap bisa dipakai.
- File atau folder bisa diseret langsung ke jendela untuk diputar.
- Bila ada file yang tidak bisa dimasukkan, muncul jumlahnya dengan tombol **Lihat daftarnya**, berisi nama file dan alasannya (rusak, kosong, bukan audio, atau berisi video).

### 🎨 Tampilan

Nadex memakai gaya **Console**: panel konsol, knob dan fader seperti perangkat studio, aksen kayu, dan plat baja.

**Pengaturan › Tampilan (Appearance):**

| Pengaturan | Fungsi |
|---|---|
| 🌗 Tema | Gelap atau terang |
| 🎨 Warna indikator | Amber, Walnut (cokelat), Copper, Red, Green, Teal, Blue, atau Monochrome, untuk lampu, tombol aktif, slider, kurva EQ, dan sorotan |
| 🧱 Kedalaman panel | Seberapa tegas panel terlihat di atas sasis |
| 🔆 Teks kontras tinggi | Teks sekunder lebih terang (atau lebih gelap di mode terang) |
| 🔠 Lainnya | Kelengkungan sudut, ukuran teks, animasi, dan title bar Windows |

Sidebar berisi **Beranda, Pustaka, Radio, dan Playlist** di atas, daftar playlist Anda di tengah, serta **NDX Konsol, Pengaturan, dan Tentang** di bawah. Seret tepi kanannya untuk mengubah lebar; klik dua kali tepi itu atau tekan `Ctrl` + `B` untuk menciutkan.

### 🗂️ Pustaka dan Beranda

Pustaka punya empat tab: **Lagu, Album, Artis, dan Folder**. Tab Folder mengelompokkan lagu persis seperti folder di komputer Anda, jadi lagu dari satu folder selalu berkumpul walaupun tag albumnya berbeda-beda.

Empat mode tampilan, diingat per tab:

| Mode | Tampilan |
|---|---|
| ☰ Daftar ringkas | Baris rapat tanpa gambar besar |
| 📃 Daftar | Baris dengan artwork |
| ▦ Grid | Kartu artwork |
| ⊞ Grid besar | Kartu artwork yang lebih besar |

🔍 **Pencarian** mencari setiap kata secara terpisah di judul, artis, album, artis album, genre, dan nama file atau folder. Urutan kata tidak penting.

- Arahkan kursor ke baris lagu untuk memunculkan tombol ▶️ putar.
- Klik sekali untuk memilih; lagu yang dipilih tetap tersorot.
- Klik dua kali untuk memutar.
- Klik kanan untuk putar berikutnya, tambahkan ke antrean, tambahkan ke playlist, atau buka album dan artis.

🖼️ **Artwork dicari dengan urutan berikut:**

1. Gambar yang tertanam di file lagu.
2. Gambar di folder lagu (`cover.jpg`, `folder.jpg`, `front.jpg`, atau satu-satunya gambar di folder itu).
3. Subfolder `Artwork`, `Covers`, atau `Scans`, dan folder induk untuk album yang dibagi ke `CD1`, `CD2`, `Disc 1`, dan seterusnya.
4. Cover dari MusicBrainz dan Cover Art Archive, bila informasi online aktif.
5. Logo **ndx**, bila tidak ada sama sekali.

### 🎚️ NDX Konsol (NDX Console) `BETA`

Buka **NDX Konsol** di sidebar atau tekan `Ctrl` + `4`. Tombol **📘 Panduan** di bagian atas membuka buku panduan lengkap di dalam aplikasi.

| Tab | Isi |
|---|---|
| 🎛️ Equalizer | Graphic EQ 5 sampai 64 band (±24 dB), preset, Parametric EQ, fader Pre dan Master, meter puncak |
| 🔊 Nada dan Dinamika | Bass, treble, leveler dan kompresor, limiter true-peak |
| 🌐 Ruang | Crossfeed, balance, lebar stereo, mono |
| ⏯️ Pemutaran | Gapless dan ReplayGain |
| 🔌 Output | Perangkat, jenis koneksi, buffer, profil per perangkat |
| 💎 Hi-Fi | Mode Pure, mode eksklusif, status bit-perfect, uji perangkat, dither |

**Bagian atas halaman** menampilkan urutan pemrosesan yang aktif, tombol **Tahan untuk membandingkan** (selama ditahan, Anda mendengar suara asli), tombol reset, dan **meter bridge**:

- 📟 **VU meter**: level rata-rata (RMS), 0 VU = -14 dBFS RMS. Bergerak bila akselerasi hardware aktif.
- 🟢🟡🔴 **Meter LED**: puncak sinyal dalam dBFS. Hijau di bawah -12, kuning sampai -3, merah di atasnya. Satu LED menahan puncak terakhir selama 1,5 detik.
- 🔄 **RESET**: mengkalibrasi ulang jarum, bar LED, puncak yang ditahan, dan lampu CLIP, tanpa mengubah pengaturan suara.
- 📊 **Meter puncak** di panel Equalizer memakai warna yang sama dengan meter LED.

> 📟 **Mode VU Meter** `BETA`: klik **Mode VU Meter** di bilah judul untuk menampilkan hanya meter bridge, sebesar jendela. Tombol **NDX Konsol** di mode ini membuka semua pengaturan dalam pop-up. Klik **Tampilan penuh** untuk kembali.

**Unit rack.** Setiap bagian di tab Nada dan Dinamika, Ruang, Pemutaran, Output, dan Hi-Fi berbentuk unit rack. Tombol **IN** menyalakan dan mematikan unit (lampunya menyala saat aktif). Jendela berangka kuning menunjukkan gain reduction (GR). Kabel patch hanya hiasan.

**Label peringatan** (plakat kayu berwarna, arahkan kursor untuk penjelasan):

| Warna | Arti | Contoh |
|---|---|---|
| 🟦 Biru | Informasi | Efek sedang dilewati |
| 🟨 Kuning | Perhatian | Penguatan tinggi, dinamika berubah, risiko fase |
| 🟥 Merah | Risiko | Clipping karena limiter mati, limiter bekerja terlalu keras |

**Kontrol fader dan knob:**

| Aksi | Hasil |
|---|---|
| 🖱️ Scroll | 0,1 dB per langkah |
| 🖱️ Klik dua kali | Kembali ke 0 dB atau nilai bawaan |
| ✋ Tahan lalu geser | Memutar knob (tahan `Shift` untuk gerakan halus) |
| ⌨️ Klik dua kali angka | Mengetik nilai, lalu `Enter` (`Esc` membatalkan) |
| ⚖️ Balance | Ketik -100 sampai 100, atau `L`, `R`, `C` |

**Layar EQ:**

- 📊 Spektrum musik tampil real-time di belakang kurva. Lapisan redup sebelum NDX Konsol, lapisan terang sesudahnya, garis tipis puncak terakhir.
- **Graphic**: tarik titik band naik atau turun; klik dua kali titik untuk kembali ke 0 dB.
- **Parametric**: tarik titik untuk frekuensi dan gain, scroll untuk Q, klik dua kali tempat kosong untuk menambah band, klik kanan titik untuk menghapus.
- Di mode Fader, tahan klik di area band lalu geser ke samping untuk menggambar kurva.

**Predicted peak** (perkiraan puncak setelah semua EQ dan gain):

| Status | Arti |
|---|---|
| 🟢 Safe | Tidak akan clipping |
| 🟡 Peak | Lewat 0 dBFS sampai +3 dB, ditahan halus oleh limiter |
| 🔴 Clip | Lebih dari +3 dB, atau limiter mati |

**Gain otomatis** menurunkan Master sampai tepat aman. Lampu **CLIP** hanya menyala bila pengaturan NDX Konsol membuat sinyal melewati 0 dBFS sebelum limiter; sinyal yang tidak diubah tidak pernah menyalakannya. Klik lampunya untuk mereset.

> 📻 Saat memutar radio, NDX Konsol otomatis dilewati sehingga siaran terdengar apa adanya. Volume tetap berlaku.

### 💎 Bit-perfect untuk DAC

1. **NDX Konsol › Output**: pilih DAC Anda.
2. **NDX Konsol › Hi-Fi**: aktifkan **Mode eksklusif** dan **Mode Pure**.
3. Biarkan volume Nadex di **100%**, atur volume di DAC atau amplifier.
4. ✅ Baris **Bit-perfect** di tab Hi-Fi dan titik hijau di player bar menandakan sinyal sampai ke DAC tanpa diubah.

> ℹ️ Mode Pure melewati semua efek dan ReplayGain. Slider volume tetap berfungsi, tetapi bit-perfect hanya tercapai pada volume 100% dan tidak dibisukan.

**Catatan perangkat:**

- 🎧 Headphone atau IEM lewat DAC USB mendapat kualitas penuh. Pakai **Uji perangkat** di tab Hi-Fi untuk melihat format yang didukung.
- 📶 Headset Bluetooth selalu dikompres ulang oleh Windows, jadi Hi-Res tidak sampai ke telinga. Nadex menyebutkannya di tab Output.
- 🎛️ Untuk DSP hardware eksternal, pakai Mode Pure agar koreksi hanya dilakukan hardware itu.

### 🎵 Now Playing, lirik, dan playlist

- Klik cakram artwork di player bar untuk membuka **Now Playing** (tab Lirik dan Berikutnya). `Ctrl` + `L` langsung membuka lirik. Klik baris lirik untuk melompat ke bagian itu.
- 📝 Lirik dicari berurutan: file `.lrc` bernama sama di samping lagu, lirik di tag file, lalu LRCLIB (online).
- ➕ Playlist dibuat di **Playlist › Playlist baru** dengan nama, deskripsi, dan gambar. Tambahkan lagu lewat klik kanan › **Tambahkan ke playlist**. Bila lagu sudah ada, Nadex bertanya: **Tolak** atau **Tetap tambahkan**.
- 📌 Setiap playlist tampil di sidebar. Klik kanan untuk memutar, memutar acak, menambah ke antrean, menyematkan, mengedit, atau menghapus. Playlist yang disematkan selalu paling atas.
- Klik kanan kartu album, artis, atau folder untuk memutar, memutar berikutnya, menambah ke antrean, menambah ke playlist, atau membukanya.

### 📻 Radio

- 🧭 **Jelajahi**: stasiun populer, cari nama, filter genre dan negara, klik ❤️ untuk menyimpan.
- ⭐ **Tersimpan**: ganti nama, urutkan, hapus, tambah stasiun lewat alamat stream, import dan export M3U atau PLS.

### ⚙️ Pengaturan lain

- 🌐 **Umum › Bahasa**: Otomatis, English, atau Bahasa Indonesia. Otomatis memakai Bahasa Indonesia bila komputer berada di Indonesia, dan bahasa Inggris di tempat lain.
- 🔔 **Umum › Tetap memutar di area notifikasi saat ditutup**: tombol tutup menyembunyikan Nadex di dekat jam dan musik terus berjalan.
- 🖥️ **Preferensi › Kompatibilitas › Aktifkan akselerasi hardware**: matikan bila PC sudah tua, dipakai lewat Remote Desktop, atau jendela berkedip. Kualitas audio tidak terpengaruh.
- 🔌 **Preferensi › Lirik dan informasi online**: satu sakelar untuk mematikan semua koneksi internet kecuali siaran radio yang Anda putar sendiri.

Menu **Tentang** menampilkan versi, tombol **Periksa Pembaruan**, daftar fitur yang akan datang, dan tombol **Lihat lisensi**.

### ⌨️ Pintasan keyboard

| Tombol | Aksi |
|---|---|
| `Space` | Putar atau jeda |
| `Ctrl` + `Panah kanan` / `Panah kiri` | Lagu berikutnya / sebelumnya |
| `Panah kanan` / `Panah kiri` | Maju / mundur 5 detik |
| `Ctrl` + `Panah atas` / `Panah bawah` | Volume naik / turun |
| `Ctrl` + `M` | Bisukan |
| `Ctrl` + `S` | Acak |
| `Ctrl` + `R` | Ganti mode ulang |
| `Ctrl` + `F` | Cari |
| `Ctrl` + `L` | Lirik |
| `Ctrl` + `Q` | Antrean |
| `Ctrl` + `1` … `5` | Beranda, Pustaka, Playlist, NDX Konsol, Radio |
| `Ctrl` + `,` | Pengaturan |
| `Ctrl` + `B` | Ciutkan atau buka sidebar |
| ⏯️ Tombol media | Putar, jeda, berikutnya, sebelumnya (juga saat jendela tidak aktif) |

### 🛠️ Mengatasi masalah

<details>
<summary><b>Klik untuk membuka daftar solusi</b></summary>

| Gejala | Solusi |
|---|---|
| ❌ `VCRUNTIME140.dll not found` | Instal [Microsoft Visual C++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) |
| 🔇 Suara sesekali tersendat | Naikkan **Buffer length** di NDX Konsol › Output (misalnya 300 ms), terutama untuk Bluetooth |
| 🔇 Tidak ada suara di mode eksklusif | Perangkat dipakai aplikasi lain, atau DAC tidak mendukung sample rate lagu. Matikan mode eksklusif, atau di Windows buka *Sound settings › Device properties › Advanced* dan centang *Allow applications to take exclusive control* |
| ⬛ Jendela hitam atau berkedip | Matikan akselerasi hardware, lalu **Restart now**. Bila jendela tidak bisa dibuka, ubah registry `HKCU\Software\Nadex\Nadex Player\theme\hardwareAcceleration` menjadi `false` |
| 📝 Lirik tidak muncul | Pastikan informasi online aktif dan PC tersambung internet, atau letakkan file `.lrc` di samping lagu |
| 🖼️ Artwork tidak muncul | Pastikan file punya gambar tertanam atau ada `cover.jpg` / `folder.jpg` di foldernya, lalu klik **Pindai ulang** |
| ❓ Ada lagu yang tidak masuk | **Pengaturan › Folder musik › Lihat daftarnya** untuk melihat alasannya |
| 🔁 Mulai dari awal | Hapus `%APPDATA%\Nadex\Nadex Player` (pustaka dan antrean), `%LOCALAPPDATA%\Nadex\Nadex Player\cache` (cover dan lirik), dan registry `HKCU\Software\Nadex` (pengaturan) |

> 💡 File PCM atau RAW tanpa header dibaca sebagai 44,1 kHz, 16-bit, stereo. Ubah lewat registry `HKCU\Software\Nadex\Nadex Player\raw` (`sampleRate`, `channels`, `format`).

</details>

### 🔒 Privasi

Nadex hanya tersambung ke internet untuk:

- 📻 Direktori radio ([radio-browser.info](https://www.radio-browser.info)) dan siaran radio yang Anda pilih.
- 📝 Lirik ([lrclib.net](https://lrclib.net)): yang dikirim hanya judul, artis, album, dan durasi lagu.
- 🖼️ Informasi album dan cover ([musicbrainz.org](https://musicbrainz.org), [coverartarchive.org](https://coverartarchive.org)): hanya untuk lagu tanpa artwork.

✅ Semuanya bisa dimatikan sekaligus di Pengaturan. **Tidak ada akun, iklan, atau pelacakan.**

---

## 🔬 Laporan Presisi DSP

Semua pemrosesan Nadex dihitung dalam **64-bit floating point** dan hanya dibulatkan sekali di akhir, ke format DAC. Angka di bawah adalah hasil uji otomatis yang dijalankan di setiap build.

| # | Uji | Hasil | Status |
|:-:|---|---|:-:|
| 1 | 🎛️ Graphic EQ: nilai slider vs. respons tepat di tengah band | Galat terbesar **0,0049 dB** dari semua layout | ✅ |
| 2 | 🎵 Graphic EQ diukur dengan gelombang sinus asli | Selisih **0,000 dB** di semua titik uji | ✅ |
| 3 | 🎚️ Parametric EQ: peak 1 kHz +6 dB, low shelf 80 Hz +4 dB | Terukur **+6,000 dB** dan **+3,986 dB** | ✅ |
| 4 | ⚪ Null test: pengaturan netral harus identik bit demi bit | 96.000 sampel, **0 berbeda** | ✅ |
| 5 | 🧱 Limiter true-peak, ceiling -1,0 dBTP, drive +12 dB | Materi musik **-1,016 dBTP** | ✅ |
| 6 | 🎧 Crossfeed: konten mono harus lolos tanpa perubahan | Deviasi maksimal **2,22 × 10⁻¹⁶** | ✅ |
| 7 | 🌫️ Dither TPDF | RMS galat **0,501 LSB** (teori 0,5) | ✅ |
| 8 | 📉 Kompresor: kurva statis | **-10,496 dB** (teori -10,500 dB) | ✅ |
| 9 | 🔮 Prediksi headroom vs. puncak terukur | **+4,012 dB** vs. **+4,011 dB** | ✅ |
| 10 | ⚡ Beban CPU (rantai lengkap) | **1,95%** satu core di 48 kHz | ✅ |

<details>
<summary><b>📋 Rincian lengkap hasil uji</b></summary>

**[1] Graphic EQ: nilai slider vs. respons tepat di tengah band** (48 kHz)

| Jumlah band | Galat maksimal |
|:-:|:-:|
| 5 | 0,0049 dB |
| 8 | 0,0044 dB |
| 10 | 0,0041 dB |
| 16 | 0,0045 dB |
| 31 | 0,0041 dB |
| 32 | 0,0046 dB |
| 64 | 0,0040 dB |

Kasus terburuk dari semua layout dan sample rate: **0,0049 dB**.

**[2] Graphic EQ diukur dengan gelombang sinus asli** (31 band, 48 kHz)

| Frekuensi | Diatur | Terukur |
|--:|--:|--:|
| 50 Hz | +9,00 dB | +9,000 dB |
| 315 Hz | -6,50 dB | -6,500 dB |
| 1.000 Hz | +3,20 dB | +3,200 dB |
| 5.000 Hz | -12,00 dB | -12,000 dB |
| 16.000 Hz | +7,70 dB | +7,700 dB |

**[3] Parametric EQ:** peak 1 kHz +6 dB Q 1,0, low shelf 80 Hz +4 dB

- Terukur di 1 kHz: **+6,000 dB** (kurva analisis +5,992 dB)
- Terukur di 20 Hz: **+3,986 dB** (dataran shelf, diharapkan sekitar +4)

**[4] Null test:** pengaturan netral harus identik bit demi bit

- 96.000 sampel, **0 berbeda**

**[5] Limiter true-peak**, ceiling -1,0 dBTP, drive +12 dB

| Materi | Puncak sampel | True peak |
|---|--:|--:|
| Mirip program musik | -1,200 dBFS | -1,016 dBTP |
| Noise yang di-clip keras (terburuk) | -2,382 dBFS | -0,715 dBTP |

**[6] Crossfeed:** konten tengah (mono) harus lolos tanpa perubahan

| Level | Deviasi maksimal |
|:-:|:-:|
| 0 | 1,11 × 10⁻¹⁶ |
| 1 | 2,22 × 10⁻¹⁶ |
| 2 | 1,11 × 10⁻¹⁶ |

**[7] Dither:** statistik TPDF dan jalur transparan

- Input 0,300 LSB menjadi rata-rata 0,3008 LSB, RMS galat total **0,501 LSB** (teori 0,5)
- Dither mati pada bilangan bulat 16-bit: **identik bit demi bit**

**[8] Kurva statis kompresor:** sinus -6 dBFS, threshold -20, ratio 4:1, hard knee

- Gain **-10,496 dB** (diharapkan -10,500 dB)

**[9] Prediksi headroom vs. puncak terukur** (sweep sinus)

- Prediksi gain maksimal **+4,012 dB**, terukur pada nada uji **+4,011 dB**

**[10] Beban CPU:** 64 band grafis + 10 parametrik + tone + leveler + crossfeed + limiter

| Sample rate | Kecepatan | Beban |
|---|--:|--:|
| 48.000 Hz stereo | 51,3× lebih cepat dari real time | 1,95% satu core |
| 192.000 Hz stereo | 12,9× lebih cepat dari real time | 7,76% satu core |

🏁 **SEMUA LULUS**

</details>

---

## 🗺️ Roadmap

### 🛤️ Jalur rilis

| Versi | Isi | Status |
|:-:|---|:-:|
| 0.1 | Engine audio, WASAPI, pustaka, antrean, radio | ✅ Selesai |
| 0.2 | Pemrosesan suara 64-bit, EQ grafis dan parametrik, dinamika, mode Pure | ✅ Selesai |
| 0.3 | Lirik tersinkron, cover online, radio lengkap, FFmpeg khusus audio | ✅ Selesai |
| 0.4 | Playlist, tray, bahasa Indonesia dan Inggris, Periksa Pembaruan | ✅ Selesai |
| 0.5 | Gaya Console, VU meter, mode knob | ✅ Selesai |
| 0.6 | Tampilan realistis, nilai bisa diketik, bypass saat radio | ✅ Selesai |
| 0.7 | Analyzer real-time, EQ akurat, VU meter RMS | ✅ Selesai |
| **0.8** | **Satu gaya Console, warna indikator, mode grid dan daftar, artwork, NDX Console sebagai rack hardware, playlist di sidebar, mode VU Meter, tab Folder** | 🚀 **Rilis ini (0.8.3)** |
| 0.9 | Engine lanjutan: crossfade, resampler, loudness, mini player | 🔜 Direncanakan |
| 0.10 | Format dan perangkat: decoder khusus, CUE, CD, DSD, ASIO, editor tag | 🔜 Direncanakan |
| 1.0 RC | Kandidat rilis: fitur dibekukan, perbaikan bug, tanda tangan kode | 🔜 Direncanakan |
| **1.0** | **Rilis akhir untuk publik** | 🎯 Direncanakan |
| 1.x | Auto-EQ, pemisahan vokal, port macOS, plugin | 🌱 Sesudah 1.0 |

### ⚙️ 0.9: Engine lanjutan

- 🔀 Crossfade antar lagu, dengan pilihan agar album tetap gapless. Fade singkat saat putar, jeda, dan lompat.
- 🎼 Resampler berkualitas tinggi dari 44,1 sampai 768 kHz.
- 🔊 Smart Volume (EBU R128) dan pemindai ReplayGain.
- 🎚️ Volume hardware DAC.
- 🪟 Mini player dan layar penuh.
- 🌊 Seekbar berbentuk waveform.
- ⏯️ Kontrol media Windows (SMTC) dan tombol di thumbnail taskbar.
- ⏲️ Sleep timer dan rekam radio.

### 💿 0.10: Format dan perangkat

- 👾 Decoder khusus: chiptune, tracker, audio game, MIDI dengan SoundFont.
- 📀 CUE sheet dan pemutaran Audio CD langsung.
- 💎 DSD native dan DoP ke DAC.
- 🔌 Output ASIO.
- 🏷️ Editor tag, converter, dan smart playlist.

### 🧪 1.0 RC: Kandidat rilis

Tidak ada fitur baru. Fokusnya:

- 🐞 Membekukan fitur dan memperbaiki semua bug yang dilaporkan dari versi 0.x.
- 🔏 Sertifikat tanda tangan kode agar Windows SmartScreen tidak memberi peringatan.
- 🖥️ Pengujian di Windows 10 dan 11, kartu grafis lama dan baru, DAC USB, Bluetooth, dan HDMI.
- ⚡ Uji performa di PC spesifikasi rendah dan pustaka besar (lebih dari 100.000 lagu).
- 📜 Pemeriksaan ulang lisensi semua komponen.
- 🌐 Pemeriksaan terjemahan dan akses keyboard.

### 🎯 1.0: Rilis akhir

- 🚀 Rilis publik dengan installer bertanda tangan, versi portable, dan catatan rilis lengkap.
- ⬇️ Unduh dan pasang pembaruan langsung dari dalam aplikasi.
- 📖 Panduan pengguna final.

### 🌱 1.x: Sesudah rilis akhir

- 🎧 Auto-EQ: koreksi headphone dari sumber berizin, impor profil AutoEq, EqualizerAPO, dan Wavelet.
- 🏛️ Virtualizer dan simulasi ruangan.
- ⏩ Tempo dan pitch.
- ✨ HF Restoration untuk file lossy.
- 🎤 Pemisahan vokal dan instrumen di PC sendiri.
- 🧩 Host plugin VST3.
- 🍎 Versi macOS.

---

## 📜 Lisensi dan hak cipta

Nadex Player adalah perangkat lunak berpemilik.
**Copyright © 2026 Serenity Creative Labs. Hak cipta dilindungi undang-undang.**

Nadex memakai Qt dan FFmpeg di bawah lisensi GNU LGPL, sebagai file pustaka terpisah yang boleh Anda ganti. Kode sumber FFmpeg untuk setiap rilis dilampirkan di halaman rilis tersebut. Rincian lengkap ada di aplikasi (**Tentang › Lihat lisensi**) dan di file `THIRD-PARTY-NOTICES.txt` yang ikut terpasang.

Nama produk dan format seperti FLAC, DSD, Dolby, DTS, dan Windows adalah milik pemiliknya masing-masing dan hanya dipakai untuk menjelaskan kompatibilitas.

<div align="center">

---

Dibuat dengan 🎶 oleh **Serenity Creative Labs**

</div>
