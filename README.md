# OrderFlowSuite CryptoPerp v2 · Gemini Revised vs Codex Independent

**Audit statis C# dan template Quantower · 13 Desember 2026 · Perpetual 24/7 · UTC Daily**

**Rekomendasi operasional saya adalah CDX dengan Imbalance 5M sebagai penerbit utama.** Gunakan Imbalance 30s hanya jika level mikro memang boleh memengaruhi 5M. Pilih GEM bila Anda lebih membutuhkan pratinjau, peringatan sentuh dan waktu retest panjang. Pada kedua set, aktifkan satu keluarga preset saja per koneksi dan simbol.

**Status pengiriman** — 32 XML lolos validasi di [folder template lokal](Quantower/Settings/Defaults/Indicators/). Volume `/mnt/c` dipasang hanya-baca selama audit dan menolak pembuatan file dengan `Errno 30`. Belum ada template baru yang dipasang di Windows. [Pemasangan dan daftar file](#pasang) mencakup penyalinan tanpa penimpaan dan verifikasi isi. Validasi bersifat statis. Impor Quantower, kinerja CPU aktual, frekuensi kejadian dan hasil pasar belum diuji.

[Ringkasan](#ringkas) · [Rumus dan sensitivitas](#rumus) · [Bus](#bus) · [Profil](#profil) · [Eksekusi](#eksekusi) · [CPU](#cpu) · [Pemasangan](#pasang) · [Matriks lengkap](#matriks) · [Validasi](#validasi)

<a id="ringkas"></a>
## 1. Keputusan utama

Sumber lokal terdiri dari 65 berkas C# aplikasi dan metadata di `src/` di luar `obj/`, enam proyek v2, [Markdown Gemini](OrderFlowSuite_CryptoPerp_Final_Settings.md), tiga revisi pengguna dan tujuh XML SEED. Angka di tabel adalah nilai final yang dipasang dalam preset. Kode menetapkan perilaku tiap ambang. Pemilihan ambang CDX mengutamakan kejelasan asal konfluensi, ketepatan jarak dan beban tampilan. Keunggulan statistik universal tidak bisa ditetapkan dari source tanpa rekaman order flow per instrumen.

| Keputusan | GEM v2 Revised | CDX Independent | Dampak yang bisa diuji |
|---|---|---|---|
| Jendela gambar HVN menurut chart 1H / 15M / 5M | 1000 / 1440 / 1152 | 504 / 672 / 576 | Lebih sedikit profil lama masuk loop gambar CDX. Histori perhitungan tetap mengikuti chart. |
| Pratinjau | HVN W, ON, 4H dan Delta ON, RTH, 4H, 1H | Semua preview profil mati | GEM memperlihatkan pembentukan profil. CDX mengurangi pekerjaan saat volume berubah. |
| A+ lewat Delta | Klasifikasi HVN/LVN internal aktif | Klasifikasi internal mati | CDX menutup jalur A+ dari label LVN Delta sendiri. Jalur struktur + IMB tetap ada. |
| Delta 4H / 1H | Top 3, proyeksi 12 / 4 jam | Top 2, proyeksi 8 / 3 jam | Batas teoretis gabungan sebelum merge turun dari 21 menjadi 10 baris aktif untuk dua profil ini pada grid waktu lengkap. |
| Imbalance 30s opsional | 3 diagonal, Z ≥ 1,50 dan k = 1,50 | 2 diagonal, Z ≥ 2 dan k = 1,75 | CDX menerima pola lebih pendek dengan tuntutan per baris lebih tinggi. |
| Markers 30s | 10 tick, dominasi 25%, Z dan k 1,50 | 6 tick, dominasi 30%, Z dan k 1,25 | CDX mempersempit lokasi, melonggarkan dua tes notional simultan dan memperketat arah. |
| Kedua consumer | 1,5 step, grace 2 / 4 bar | 1 step, grace 1 / 2 bar | Jangkauan satu sisi turun sepertiga. Masa ingat setelah bar sentuh turun setengah. |
| Heavy | Robust MAD, Z 2,75, k 2,50, Lookback 100 | Robust MAD, Z 2,75, k 2,50, Lookback 24 / 48 | Dengan RobustZ aktif, perubahan Lookback hanya mengurangi retensi sampel jalur lama. |

### Rekonsiliasi dengan Gemini

1. **MaxBars.** GEM memakai 1000 pada 1H, 1440 pada ketiga profil 15M dan 1152 pada 5M. Dua pilihan terakhir ada dalam rentang revisi dan mewakili 15 dan 4 hari utuh. Angka 25000 dari dokumen awal dan SEED tidak digunakan.
2. **Dust.** Saya menerapkan revisi lintas pair ke semua masukan floor USD, termasuk `MinRowNotionalUsd`, `BarDustFloorUsd`, `ZoneDustFloorUsd` dan kedua `DustFloorUsd`. Nilai semuanya 0 di kedua set. Angka BTC dan tier lain pada dokumen awal digantikan. `Minimum volume` Heavy sebesar 150 tetap warisan SEED dan nonaktif. Floor 0 menghapus batas absolut, sementara syarat pemanasan, median, dispersi dan arah tetap berlaku.
3. **Heavy.** Label exact `Robust MAD` disimpan sebagai `ThresholdMode.RobustMad = 0`. Kedua set juga mengaktifkan `EnableRobustZ`. Kedua kontrol ini memiliki jalur eksekusi berbeda.
4. **Distribusi file.** Markdown menyatukan ON, RTH dan 4H pada satu Delta 15M. Untuk memenuhi lima nama file yang diminta dan warna per profil, setiap XML Delta mengaktifkan tepat satu jenis blok. Ada lima instance Delta per set. Tiga timeline 15M tetap terpisah seperti desain `DeltaProfileIndicator.cs:683–712` dan `ProfileTimeline.cs:26–34`. Jangan tambahkan instance Delta gabungan. Di 15M, satu instance gabungan dapat menghemat pembacaan bar tetapi tidak dapat memberi warna dan parameter berbeda per timeline.
5. **Pilihan tambahan.** Nilai yang tidak diatur Gemini mengikuti SEED, kecuali palet yang dijelaskan di bawah. Imbalance 15M tidak disertakan karena tidak ada filter asal timeframe di consumer. Satu lagi penerbit menambah sumber yang bisa memicu A+ pada kedua chart eksekusi.

<a id="rumus"></a>
## 2. Apa yang benar-benar dihitung

### 2.1 Ambang notional bersama

[CryptoMath.cs L37–96](src/Shared/CryptoMath.cs#L37) membuang sampel non-finite. `NotionalWindow.Commit` juga menolak nilai negatif, menerima nol dan menyimpan antrean bergulir. Default kapasitas 512 sampel, minimum 10. Untuk sampel valid, definisikan median M, MAD = median dari simpangan absolut terhadap M, dan σ = 1,4826 × MAD. Bila σ ≤ 10⁻¹², kode mencoba 1,253314 × rata-rata simpangan absolut terhadap M, lalu standar deviasi sampel terhadap mean. Saat warm-up atau σ tetap terlalu kecil, Z bernilai 0. Seluruh preset memakai Z minimum positif.

```text
n_row = harga × volume
n_bar = ((high + low + close) / 3) × volume
Z(n)  = (n − M) / (σ + 10⁻⁹)
lolos = finite(n) AND sudah hangat AND Z(n) ≥ z AND n ≥ max(dust, k × M)
n_min = max(dust, k × M, M + z × (σ + 10⁻⁹))     jika σ > 10⁻¹²
```

Untuk M positif, floor nol dan mengabaikan epsilon kecil, ambang dalam kelipatan median adalah `max(k, 1 + z × σ/M)`. Peralihan cabang terjadi di `σ/M ≈ (k−1)/z`. Z dan k yang sama angkanya tidak menggandakan bobot. Kedua syarat diuji dengan AND, sehingga ambang tertinggi menentukan hasil.

| z / k | σ/M = 0,10 | σ/M = 0,50 | σ/M = 1,00 | Penerapan |
|---|---:|---:|---:|---|
| 1,25 / 1,25 | 1,25× | 1,625× | 2,25× | Markers CDX 30s |
| 1,50 / 1,50 | 1,50× | 1,75× | 2,50× | 1H taktis, Imbalance 5M, Markers 5M dan beberapa layer lainnya |
| 1,60 / 1,60 | 1,60× | 1,80× | 2,60× | ON dan RTH, juga 4H GEM |
| 1,75 / 1,75 | 1,75× | 1,875× | 2,75× | Weekly |
| 2,00 / 1,75 | 1,75× | 2,00× | 3,00× | Imbalance CDX 30s |
| 2,75 / 2,50 | 2,50× | 2,50× | 3,75× | Heavy |

**Contoh terukur.** M = 1000 dan σ = 500 memberi batas sekitar 1750 untuk z = k = 1,50. Jika dust tetap 25000, pengamatan 2000 gagal. Dengan dust 0, pengamatan itu lolos uji notional. Pada M = 100 dan σ = 50, dust 500 akan menaikkan batas sekitar 175 menjadi 500. Itu sebabnya saya setuju dengan 0 untuk kalibrasi relatif. Jika sampel konstan, z positif tetap gagal. Pada pasar tipis, kenaikan kecil secara absolut bisa lolos ketika M dan σ kecil. Kode hanya mengalikan harga dengan volume. Verifikasi satuan volume dan mata uang kuotasi feed sebelum membaca angka sebagai USD. Tidak ada pengali kontrak atau konversi FX di rumus ini.

| Mesin | Objek yang dinilai | Acuan sebelum evaluasi | Risiko interpretasi |
|---|---|---|---|
| Delta | Harga bucket × (Ask + Bid) | Hingga 512 baris profil per timeline. Commit normal setelah analisis blok lengkap | Blok pertama biasanya belum menghasilkan zona. Jika blok akhir berisi 700 baris berurutan, antrean hanya menyisakan 512 terakhir yang condong ke harga tinggi. |
| Imbalance | Harga bucket sisi dominan × Total baris | Hingga 512 baris hasil regroup dari bar tertutup terdahulu | Jika 32 bucket per bar, jendela setara sekitar 16 bar. Referensi berubah dengan kepadatan bucket. |
| Markers | HLC3 × total bar serta harga anchor × volume pada satu tick | 100 bar dan 512 anchor positif bersama untuk dua sisi. Ada juga 100 range untuk fallback | Satu kandidat harus lulus dua uji dengan median dan σ berbeda. `Minimum bar Z` berlaku juga pada anchor. |
| Heavy | Harga × Total pada baris native yang masuk wick | Hingga 512 baris semua harga dari bar terdahulu dalam satu pool crypto | 128 baris per bar berarti sekitar empat bar. Satu bar padat bisa mengganti seluruh referensi. |

Rujukan tambahan terdapat di `ProfileTimeline.cs:26–34,113–174,232–257`, `DeltaProfileEngine.cs:49–73`, `ImbalanceLevelsEngine.cs:319–347,660–694`, `AbsorptionEngine.cs:9–23,131–147` dan `HeavyAbsorptionEngine.cs:9–11,110–117,269–316`. Delta dan Imbalance memproses baris terurut naik. Heavy menyortir baris native di `HeavyAbsorption.cs:790–820`. Ketiganya dapat memiliki bias ekor serupa bila satu batch lebih besar dari kapasitas. Pergantian UTC tidak mengosongkan antrean ini secara otomatis.

### 2.2 Grid dan jam UTC

[CanonicalEffectiveStep.cs L53–135](src/Shared/CanonicalEffectiveStep.cs#L53) memproses bar tertutup yang waktunya naik. Dalam mode otomatis, selama warm-up `raw = 1,5 × close × bps × 10⁻⁴`. Saat terkunci `raw = max(median(high−low) / targetRows, close × bps × 10⁻⁴)`. `Snap` membulatkan ke mantisa 1, 2, 2,5, 5 atau 10 kali pangkat sepuluh, lalu menyelaraskan tick native. `PriceGrid.ToBucketId` membulatkan harga/step dengan `AwayFromZero` dan mengembalikan pusat bucket saat dikonversi lagi.

- Saya mempertahankan 28 / 1 bp / 24 / 12. Nilai ini sama dengan `StepOptions` lokal. Di 1H, 15M, 5M dan 30s, 24 bar mencakup 24 jam, 6 jam, 2 jam dan 12 menit. Dua belas bar setara 12 jam, 3 jam, 1 jam dan 6 menit. Pada cold start bar valid ke-12 dapat mengunci dengan hanya 12 range. Rollover yang lebih awal juga bisa mengunci. Antrean range dan hitungan bar tidak direset setiap hari. Grid dihitung ulang saat warm-up, transisi kunci atau perubahan hari, kemudian tetap stabil di antara peristiwa tersebut.
- Angka 28 adalah pembagi target. Bila harga 60000, tick 0,1 dan median range 84, `raw = max(3, 6) = 6`, lalu `Snap = 5`. Rentang tersebut mencakup sekitar 16,8 step. Floor 1 bp berlaku sebelum pembulatan sehingga step final bisa kurang dari 1 bp. Toleransi 1,5 dan 1 step pada contoh ini berarti 7,5 dan 5 unit harga. Lebar band Markers 10 tick hanya mencakup 10 posisi harga native.
- [CryptoCalendar L10–49](src/Shared/CanonicalEffectiveStep.cs#L10) menempatkan Weekly mulai Senin 00:00 UTC, RTH 00:00–08:00, ON 08:00–00:00 berikutnya, 4H pada jam 00/04/08/12/16/20 dan 1H setiap jam. ID 390 dan 930 memilih slot. Durasi aktualnya 8 dan 16 jam. Tidak ada reset khusus pendanaan pada 08:00 atau 16:00. `QbitCalendar.cs:188–198` meminta periode chart pembagi 30 menit untuk ON/RTH dan pembagi satu jam untuk lainnya.
- Di Delta, jalur crypto `BlockCalendar.cs:54–74` memakai UtcDaily meski menu Anchor atau deskripsi Weekly menyebut ET. `Session.cs:23–25` mengelompokkan Markers pada tanggal UTC dengan label internal Overnight sepanjang hari. Heavy tetap bisa menampilkan nama sesi ET karena klasifikasi label terpisah dari pemilihan referensi global.

<a id="bus"></a>
## 3. Audit OrderFlowLevelBus

### 3.1 Ruang kunci, urutan dan duplikasi

[BusHistory.cs L10–108](src/Shared/BusHistory.cs#L10) menyimpan channel di AppDomain. `LevelScope` membentuk kunci dari panjang dan isi ConnectionId serta SymbolId. `StepScope` menambahkan BasePeriod/PeriodMultiplier untuk chart waktu, atau judul agregasi sebagai fallback. ID kosong menghasilkan kunci kosong. Dua koneksi dengan simbol bernama sama tetapi ID koneksi berbeda terpisah. Dua chart identik pada koneksi yang sama berbagi kedua scope, termasuk jika tampil dalam layout berbeda di AppDomain yang sama.

- Penerbit memakai GUID per instance di `HvnProfile.cs:208`, `DeltaProfileIndicator.cs:14` dan `ImbalanceLevels.cs:84`. Slot per penerbit mencegah penimpaan antar-instance. Dalam penerbit yang sama, timestamp identik mengganti snapshot, dan snapshot identik berurutan bisa dihemat. `LevelsAt` mengambil snapshot terakhir dengan waktu ≤ permintaan per penerbit dan menggabungkannya tanpa deduplikasi harga, label, jenis atau timeframe. Tidak ada TTL umum. Bila penerbit tertinggal, snapshot terakhir dapat bertahan sampai diperbarui atau dibersihkan. Nama slot internal di `OrderFlowLevelBus.cs:60` masih bersufiks `.v1` dalam source v2. Sufiks itu sendiri tidak menyediakan isolasi versi. Risiko benturan antarmodul bergantung pada penggunaan nama dan tipe slot yang sama di AppDomain tersebut.
- [OrderFlowLevelBus.cs L214–400](src/Shared/OrderFlowLevelBus.cs#L214) menghitung `MatchedCount` dari seluruh hit, sementara ringkasan menyingkirkan label identik dan memotong setelah empat label. Dua POC identik menghasilkan dua hit, satu label, dan tetap hanya InZone bila tanpa bukti lain. Zona dari profil waktu tumpang tindih dapat dibentuk oleh transaksi yang sama. Angka hit tidak mengukur banyaknya observasi independen.
- `StepAt` mengutamakan status locked, kemudian step terkecil. Contoh locked 5, locked 10 dan warm-up 2 menghasilkan 5. Jika hanya ada warm-up 2, step positif itu tetap dipakai. [StepReader L118–129](src/Shared/BusHistory.cs#L118) selalu memperbarui kuantisasi lokal sebelum memilih step terbitan. Pada 30s tanpa HVN, parameter lokal berasal dari default tanpa kontrol grid tersendiri di XML. Ketiga HVN 15M memakai opsi grid identik dan hanya 4H menampilkan HUD. Perbedaan awal histori masih bisa memengaruhi lock.
- Efek antarchart berjalan dua arah. IMB 30s bisa memberi A+ pada 5M. Label `ImbalanceLevelsTypes.cs:81–85` menampilkan arah, Z dan volume relatif tanpa asal timeframe. Jangan memakai dua set bersamaan untuk membandingkan hasil. Jalankan bergantian setelah melepas penerbit lama dan memuat ulang consumer. Memasang file di folder tidak memublikasikan apa pun.

### 3.2 Kapan level tersedia

| Komponen | Timestamp dan kejadian | Implikasi |
|---|---|---|
| HVN | Step dicatat dengan waktu buka bar tertutup. Level dicatat setelah pemrosesan pada waktu buka + durasi, `HvnProfile.cs:481–493,1294–1305` | Step yang dihitung memakai HLC bar itu memiliki timestamp buka. Jangan pakai sebagai bukti bahwa nilai telah diketahui saat open. |
| Delta | `DeltaProfileIndicator.cs:947–972` menutup buku zona lama dengan high/low, membuang expiry lalu menambah zona T0 di `next.TimeLeft` | Tidak ada self-touch oleh bar pembentuk pada buku histori. Bila ada gap, waktu observasi berikutnya bisa lebih lambat dari akhir blok. |
| Imbalance | `ImbalanceLevels.cs:215–218,310–350` merekam di `next.TimeLeft` setelah bar tutup, hanya active armed atau touched grace | Preview tidak masuk histori. |
| Consumer | `AbsorptionMarkersIndicator.cs:435–475` dan `HeavyAbsorption.cs:270–281,809–820` memanggil `armed.Close` dengan waktu **buka** bar yang sudah tutup | Kandidat di 09:55–10:00 tidak melihat level yang baru tersedia 10:00. Bar 10:00–10:05 dapat melihatnya saat dinilai setelah tutup. |

`ArmedLevels.Close` menyimpan subset level yang beririsan dengan rentang bar diperluas toleransi. `Match` menilai harga anchor/peak terhadap tiap snapshot terpisah dengan jarak yang dibekukan saat itu, memilih tier tertinggi dan memilih yang lebih baru saat seri. Dua bukti dari dua entri berbeda tidak dijumlahkan menjadi A+. Dengan grace g, bar sentuh serta g bar berikutnya dapat ikut karena syarat pembuangan `selisih > g`. Ini juga bisa mempertahankan level yang sudah hilang dari penerbit. Konfluensi sinyal yang telah ditutup dibekukan. Publikasi terlambat tidak otomatis mengoreksi histori consumer. [BusHistory.cs L131–164](src/Shared/BusHistory.cs#L131), `AbsorptionMarkersIndicator.cs:715–731`.

**Perubahan pengaturan.** Di `HvnProfile.cs:309–311,1078–1095` pemicu eksplisit reset dan replay meliputi opsi grid, frame dan persen VA. Smoothing, Gap dan Threshold tidak termasuk dalam pembanding tersebut. Untuk menghindari campuran hasil lama dan baru, lakukan reload penuh saat mengubah parameter pembentuk profil.

**Pemisahan sentuhan.** HVN mengabaikan sentuhan awal selama grace produsen dan memensiunkan band setelahnya. Delta menaikkan nomor T saat transisi dari luar ke dalam rentang bar, dan tidak menaikkan T pada bar berurutan yang tetap di zona. `ToleranceTicks=2` berarti dua tick native, bahkan saat SyncStep aktif. Alert live Delta memakai trade terakhir melalui tracker tersendiri sehingga nomor alert bisa berbeda dari T pada bus. Lihat `TouchTracker.cs:42–61,82–113`, `DeltaProfileIndicator.cs:960,1000–1037`. IMB menahan zona sesudah tersentuh. Grace consumer dapat memperpanjang penggunaan snapshot itu lagi. Jam penerbit dan consumer berbeda, sehingga penjumlahan hitungan bar lintas chart tanpa konversi waktu keliru.

### 3.3 Syarat A+ dan risiko bukti ganda

| Bukti yang cocok pada satu snapshot | Hasil kode saat arah consumer diketahui |
|---|---|
| POC tunggal, dua HVN identik, Delta tunggal netral, atau IMB searah tanpa struktur | InZone |
| IMB berlawanan sendirian | Tidak dihitung sebagai hit |
| Delta T0 atau T1 dengan flag internal LVN, meski tanpa level HVN eksternal | A+ jalur LVN pada GEM |
| Delta T0 atau T1 dengan LVN profil, VAH/VAL atau tepi band HVN/POC | A+ dengan prioritas LVN, lalu VA, lalu edge |
| IMB searah ditambah HVN, LVN, POC, VAH, VAL atau Delta | A+, termasuk Delta T2 atau lebih pada jalur ini |

Arah yang diharapkan hanya menyaring IMB. Arah Delta tidak wajib searah sinyal. Untuk jalur Delta, harga harus cocok dengan Delta segar. Pencarian tambahan membandingkan interval Delta diperluas toleransi terhadap LVN, atau terhadap VA dan edge yang juga diperluas. Pada dua interval yang sama-sama diperluas, jarak antarujung dapat mencapai 2 × toleransi. Pada contoh step 5, batas geometris ini turun dari 15 ke 10 ketika berpindah ke CDX. Pencarian terbatas pada subset yang sebelumnya disentuh dalam entri bersangkutan.

**Kontrol CDX.** `ComputeHvnLvn=false` mengembalikan Neutral dari classifier Delta, `LabelOverlap=false` menghindari label tak berguna, dan `OnlyOverlap=false` menjaga zona netral terbit. Mematikan classifier tidak menghapus level HVN eksternal. GEM dapat menampilkan konfluensi lebih awal saat LVN lokal bermakna, namun flag tersebut berasal dari volume satu baris representatif pada profil yang sama. CDX masih memungkinkan konfluensi antarsumber berkorelasi. `Highlight first-touch A+` hanya menggambar sorotan. Untuk Markers gerbang mensyaratkan minimal InZone, untuk Heavy wajib HasAPlus. Opsi Hide hanya menyembunyikan OutOfZone. Gerbang armed aktif adalah pengaman saat tidak ada data.

<a id="profil"></a>
## 4. Profil dan alasan per selisih

### 4.1 HVN, POC, value area dan LVN

`HvnProfile.cs:390–402,569–668` mengakumulasi harga lalu melakukan regroup saat membangun profil. Weekly yang melintasi beberapa grid harian memakai grid saat Build. POC, VA dan LVN dihitung dari histogram bucket mentah sebelum smoothing. Tiap pass mengganti volume dengan rata-rata pusat serta tetangga positif yang ada. Kandidat puncak harus maksimum lokal dan minimal persentase `DisplayMax` sesudah smoothing. POC mentah selalu ditambahkan. `DropOff` menguji tetangga mentah terhadap persentase volume mentah puncak lokal. POC pada bus adalah band yang mencakup POC, sedangkan garis layar menunjukkan satu harga.

- **Parameter bersama.** Urutan W / ON / RTH / 4H / 1H memakai smoothing 2/1/1/1/0 dan ambang 70/70/70/72/75 persen. Dua pass meredam puncak sempit pada blok panjang. Nol pass mempertahankan lokasi mentah pada blok 12 bar. Drop-off 78/80/80/82/85 persen makin membatasi perluasan relatif menuju 1H. Pada puncak 100, tetangga 81 lolos pada 78 dan 80, gugur pada 82 dan 85. VA 70% diekspansi dari POC berdasarkan volume tetangga terbesar. Seri diselesaikan menurut jarak dan tetangga berikutnya. Kedua sisi dapat masuk sekaligus sehingga volume yang tercakup dapat melebihi 70% (`HvnProfile.cs:671–805`).
- **Lebar dan gap.** `MinTicks` 3/3/3/2/2 memberi padding, termasuk satu tick ekstra ke bawah bila kekurangan ganjil. Ini dapat menambah harga yang tidak diperdagangkan. Merge terjadi bila `lowBerikut ≤ highLama + Gap × step`. Pada Weekly dan ON, GEM 2 dapat menjembatani satu bucket kosong. CDX 1 mempertahankan pemisahan bila ada lubang tersebut. Profil lain sudah memakai 1. Alasan memilih 1 adalah menjaga edge dari dua klaster berdekatan.
- **LVN.** `HvnProfile.cs:808–835` mencari deret baris yang ada, volumenya ≤ persentase POC, diapit dua baris di atas ambang. Lubang tanpa baris tidak otomatis menjadi LVN. Weekly 22% dan sesi 25% dengan minimal 2 baris dipertahankan. CDX mengubah minimum 4H dan 1H dari 1 menjadi 2 serta batas 1H dari 28% menjadi 25%. Dengan POC 100, satu baris 24 diapit 40 gugur karena panjang. Dua baris 26 diapit 40 masih lolos GEM 1H, gugur di CDX. GEM lebih sensitif pada lembah sempit. CDX mengurangi pemicu LVN dari satu baris tipis.
- **Grace.** `bar.Index > profile.End + Grace` di `HvnProfile.cs:505–555` berarti nilai 1 baru mengizinkan penghentian pada bar ke-2 setelah akhir profil. Pada ON dan RTH, GEM 2 mengabaikan 30 menit pertama, CDX 1 mengabaikan 15 menit pertama. Ini memberi kesempatan mengamati transisi dan mengurangi umur band yang sudah diuji. Weekly 1, 4H 1 dan 1H 1 tetap memberi satu bar transisi pada skala chart masing-masing.
- **Ekstensi.** Weekly satu blok berarti tujuh hari. 4H berubah 3 → 2 dari 12 ke 8 jam, 1H berubah 4 → 3 dari 4 ke 3 jam. CDX membatasi peta 4H pada dua blok terakhir dan peta taktis pada tiga rotasi jam. GEM memberi lebih banyak ruang bagi retest lambat. `ExtendPoc`, `ExtendLvn` dan `ExtendValueArea` mengatur penggambaran. `BuildBusLevels` bergantung pada daftar open, filter serta `ShowLvn/ShowVah/ShowVal` masing-masing (`HvnProfile.cs:1126–1207`).
- **Perbedaan sesi yang tetap ada.** HVN `Expiry` mengulang `ProfileEnd(Start(end+20 jam))`. Satu blok setelah RTH berakhir 08:00 membawa batas ke 08:00 esok. Setelah ON berakhir 00:00 batas menjadi 00:00 esok. Delta memakai tambahan tetap 16 jam sesudah RTH dan 8 jam sesudah ON meski `ExtendBlocks=3`. Jadi kedaluwarsa kedua indikator tidak sinkron. HVN memeriksa `bar.Time ≥ ProjectUntilUtc` dan merekam hasil di akhir bar, sehingga snapshot bisa bertahan satu bar tambahan. Lihat `HvnProfile.cs:318–324,505–542` dan `BlockCalendar.cs:100–107`. Bar di luar slot ON/RTH bisa menghasilkan preview awal semu sebelum pemeriksaan `until > PeriodEndUtc` saat tutup. CDX mematikan preview.

### 4.2 Delta Profile

`SideVolume.cs:7–31` memberi V = Ask + Bid, Δ = Ask − Bid, r = Δ/V dan Z lama = Δ/√V. `DeltaProfileEngine.cs:49–146` menyatukan baris ke grid terakhir blok dan menyimpan koordinat tick native. Satu baris dapat memiliki low = high walau gambar minimal 3 piksel. `RowSizeTicks` tidak menentukan lebar saat sync. Volume block minimum dan floor volume lama dilewati ketika DualGate aktif. Pertahankan `FloorType=0` karena `None` dalam Mode B dapat memaksa `UseZFilter` kembali aktif di `ProfileSettings.cs:54–77`.

1. **Seleksi.** Mode B, `MinAbsRatio=0,30`, `OpposingDeltaPctThreshold=0,30` dan opposing aktif. Batas efektif r adalah maksimum kedua ambang. Nilai 0,30 berarti sisi dominan minimal 65% dari volume terklasifikasi. Ketika close berbeda dari open blok, `(close−open) × Δ < 0` diwajibkan. Doji membebaskan syarat tanda. `UseZFilter=false` mencegah uji kedua Δ/√V yang peka terhadap perubahan skala kontrak. `BlocksPerComposite=1` menjaga statistik per blok, dan untuk sesi maupun Weekly kedalaman dipaksa satu.
2. **Urutan kekuatan.** `TopK` mengurutkan |r| menurun, lalu V menurun, lalu indeks harga naik sebelum merge. Merge menyatukan baris berjarak satu stride tanpa memeriksa tanda. Pada doji, dua baris bertanda berlawanan dapat saling meniadakan. Klasifikasi internal memakai baris ber-|Δ| terbesar dalam hasil gabungan terhadap volume maksimum blok, berbeda dari algoritme lembah yang diapit dua sisi. `OnlyOverlap` hanya menyaring Delta netral, tanpa mengatur publikasi VA oleh HVN.
3. **Kalibrasi.** Weekly 1,75/1,75 dan ON serta RTH 1,60/1,60 dipertahankan karena satu level dipakai lama. Top 3 membatasi tiga kandidat sebelum merge. CDX menurunkan Z dan k 4H ke 1,50/1,50 supaya blok 16 bar dapat mengajukan lebih banyak kandidat sebelum disaring Top 2. Pada σ/M = 0,5 ambang turun dari 1,80× ke 1,75×. Pada 1H taktis kedua set tetap memakai 1,50/1,50 untuk blok 12 bar. Dua profil cepat CDX membatasi dua ekstrem per blok dan mengurangi proyeksi seperti HVN. Batas baris aktif GEM adalah 3×3 + 3×4 = 21, CDX 2×2 + 2×3 = 10. Ini batas atas tanpa merge dan tanpa penolakan lain.
4. **Pratinjau dan notifikasi.** GEM mengaktifkan developing pada empat Delta non-Weekly untuk memantau zona sementara. `ProfileTimeline.Forming` membuat blok dari open bar aktif, menyalin rows pending, lalu menguji `close−open` dari konstruksi itu. Tanda preview bisa berbeda dari blok final. CDX memilih hanya blok tutup dan mematikan alert sentuh Delta serta HVN agar notifikasi eksekusi datang dari consumer. `AlertOnTouch=false` masih membiarkan tracker memproses trade. Lihat `ProfileTimeline.cs:177–205,221–235` dan `DeltaProfileIndicator.cs:748–850,1000–1038`.

<a id="eksekusi"></a>
## 5. Eksekusi 5M dan 30s

### 5.1 Imbalance Levels

`ImbalanceLevelsEngine.cs:638–754` membandingkan Ask baris atas dengan Bid baris bawah untuk buy, dan sebaliknya untuk sell. `Ratio=450` mensyaratkan `dom > 4,5 × opp` secara ketat. Pada opp 10, dom 45 gagal dan 46 lolos tes rasio. Denominator nol gagal karena GuardZero aktif walaupun IgnoreZeros false. Gap langkah 0 hanya menerima tetangga satu bucket. `MaxGapTicks` dilewati saat sync. Z membandingkan harga × Total baris dominan dengan referensi, sedangkan rasio memakai pasangan diagonal. Dual aktif melewati minimum volume stack. Midpoint wajib di bawah close untuk buy atau di atas close untuk sell.

- **5M.** Setuju pada tiga diagonal berurutan, minimal empat bucket, rasio 450, Z dan k 1,50. Tiga tes memerlukan tiga baris dominan sekaligus sehingga satu tekanan tunggal tidak cukup membentuk stack. Zona dibuat belum armed. Buy memerlukan bar berikut dengan Low > High zona, sell memerlukan High < Low zona. Close menembus sisi jauh sebelum armed dapat membatalkan zona. Sesudah armed, sentuh buy memakai Low ≤ High zona, sell memakai High ≥ Low zona. Lompatan harga melewati zona juga bisa dihitung sebagai sentuhan.
- **30s.** Pada chart dengan tiga bucket bersebelahan, pola tiga diagonal mustahil. Dua diagonal CDX cukup, tetapi masing-masing perlu Z ≥ 2 dan k = 1,75. GEM mempertahankan 3 / 1,50 / 1,50. Contoh dua diagonal dengan rasio masing-masing 5× dan Z 2,2 serta 2,1 dapat lolos CDX jika floor dan posisi close terpenuhi. Tiga diagonal dengan Z minimum 1,8 bisa lolos GEM dan gagal CDX. Dengan dua bucket atau kurang, keduanya gagal. Aktifkan layer ini hanya untuk cakupan mikro dua arah.
- **Extreme.** Saya mempertahankan 3,50. `IsExtremeTier` meminta `min(Z_i) > 3,50`, jadi 3,50 persis gagal. Ini menandai seluruh stack yang baris terlemahnya pun ekstrem. Mengubahnya tidak menyaring zona bus. Parameter ini dipakai di label dan border emas aktif, di luar `BuildSettings`. Opasitas memakai 40% rasio, 35% volume relatif dan 25% Z ternormalisasi. Lihat `ImbalanceLevelsEngine.cs:794–854` dan `ImbalanceLevels.cs:135–150,385–390,434–469`.
- **Usia dan grace.** GEM 144/240 berarti nominal 12 jam / 2 jam. CDX 96/120 berarti 8 jam / 1 jam, selaras dengan dua blok 4H atau satu jam taktis. `age > MaxAgeBars` baru menghapus zona setelah batas dilewati. Sentuhan zona armed diuji sebelum expiry. GEM menahan sentuhan selama 3/4 bar berikutnya (15 menit / 2 menit), CDX 1/2 (5 menit / 1 menit), selain bar sentuh. `ImbalanceLevelsEngine.cs:243–308,813–830`. CSV dimatikan. Jika digunakan kemudian, pisahkan folder tiap timeframe karena `ImbalanceCsvLogger.cs:49–65,115–129` memilih berkas menurut simbol dan kunci deduplikasi tidak memuat periode.

### 5.2 Absorption Markers

`FootprintBuilder.cs:21–53` membatasi lebar tiap sisi pada `min(clamp(BandTicks,1,10), floor((rangeTicks+1)/2))` untuk range positif. Misalnya range 7 menghasilkan 4 tick per sisi pada kedua set. Range 30 memberi 10 atau 6 tick. Seluruhnya tick native. Pada 5M saya mempertahankan 10 untuk menangkap area ekstrem lebih luas. Di 30s CDX 6 mengurangi peluang bagian tengah candle ikut terhitung saat range kecil hingga menengah. Dengan tick sangat halus, lebar maksimum ini masih dapat terlalu sempit. `CandleFootprint.cs:45–94` memilih anchor Bid dari delta paling negatif dekat low atau Ask paling positif dekat high. Volume anchor hanya satu tick.

- `AbsorptionEngine.cs:131–197` menolak close tepat di tengah. Close dekat high memilih Bid, close dekat low memilih Ask. Grinding menerima range ≤ 75% median. Alternatif snapback untuk range yang lebih besar memerlukan body ≤ 45% median range, close ≥ 65% dari low untuk Bid atau ≤ 35% untuk Ask. Syarat wick ≥ 30% dari range dan tanda delta lokal tetap berlaku. Ketiga penyebut itu berbeda. Saya mempertahankan angka Gemini untuk membedakan kompresi dan penolakan harga.
- CDX menaikkan dominasi 30s dari 25 ke 30 persen. Karena dominasi = |Δ|/V, bagian sisi dominan naik dari 62,5% menjadi 65%. Sebagai penyeimbang, Z dan k 30s untuk **bar dan anchor** turun dari 1,50 ke 1,25. Jika σ/M masing-masing 0,5, ambang tiap tes turun dari 1,75× ke 1,625×. Kedua tes tetap wajib, tanpa asumsi independensi probabilitas. Pada 5M saya mempertahankan 25% dan 1,50.
- Baseline GEM 14 dan CDX 7 berarti jumlah sesi sebelumnya yang berisi sampel. Tujuh sesi mencakup satu siklus mingguan penuh bila datanya lengkap dan mengurangi pengaruh rezim lama. Empat belas memberi kestabilan lebih tinggi saat kondisi serupa bertahan. Sesi pertama yang dimuat bisa parsial. Bila median sesi belum tersedia, range bergulir bisa menjadi fallback setelah pemanasan. Dual aktif melewati syarat 60 sampel per sisi dan P90 untuk kelulusan, sedangkan P90 masih dipakai untuk ukuran relatif 1,5× / 2,2×. Tanpa threshold positif, lebar memakai 250/500. `MarkerPainter.cs:201–227` membatasi diameter menurut lebar bar dan diameter dasar. Lihat juga `AbsorptionEngine.cs:35–101,131–147,177–185` dan `AbsorptionSettings.cs:29–44`.

### 5.3 Heavy Absorption

`HeavyAbsorptionTypes.cs:5–17` menetapkan RobustMad = 0 dan HideOutOfZone = 2. Di `HeavyAbsorptionEngine.cs:73–117`, operasi OR berhenti pada RobustZ aktif, sehingga `TryComputeThreshold` tidak dipanggil. Dengan set ini, perubahan Lookback, Threshold multiplier, Threshold mode dan Threshold percentile tidak mengubah keputusan ambang masuk. Jika RobustZ dimatikan, Robust MAD lama menunggu Lookback penuh dan memakai median sampel sisi positif + multiplier × 1,4826 × MAD, dengan mean + simpangan baku sebagai fallback (`HeavyAbsorptionEngine.cs:145–211`).

- **Lookback.** Mesin tetap membangun dan menyimpan array sisi positif per bar. GEM mewarisi 100 dari SEED. CDX menyimpan 24 di 5M dan 48 di 30s. Itu mewakili 2 jam dan 24 menit data cadangan, 76% dan 52% lebih sedikit slot bar setelah penuh. Penghematan byte bergantung jumlah baris. Ekstraksi per bar tetap dilakukan. Jendela notional aktif terus berkapasitas 512 baris.
- **Ambang aktif.** Wick atas meminta Ask positif di atas max(open,close), wick bawah Bid positif di bawah min(open,close). Setiap baris diuji dengan harga × Total terhadap 2,75σ di atas median serta minimal 2,50× median. Pada σ/M = 0,5, syarat median mendominasi, sedangkan pada 1,0 Z mendominasi. Saya mempertahankan keduanya untuk memisahkan kejadian Heavy dari Markers. Hanya baris yang lolos dijumlahkan untuk dominasi sisi. Nilai 25% dipertahankan di 5M dan dinaikkan menjadi 30% untuk CDX 30s agar arah tekanan mikro konsisten dengan Markers. Z binomial minimum efektif menjadi nol. Lokasi dot dipilih dari volume sisi terbesar di antara baris lolos. `HeavyAbsorptionEngine.cs:269–359`.
- **Cara membaca.** `HeavyAbsorption.cs:239–244,394,578–597` memetakan `Buy=true` ke ASK wick atas, arah bus Sell, tetapi memakai **Bull circle color** saat menggambar. Saya memberi warna merah pada kontrol Bull dan hijau pada Bear di kedua set supaya selaras dengan Ask/Bid Markers. Z di detail adalah |Δ|/√V dan threshold yang ditampilkan berasal dari cabang Z dibagi harga peak. Keduanya tidak menampilkan seluruh DualGate. Label sesi ET tidak memisahkan referensi 24/7.
- **Outcome kedua consumer.** Grace CDX turun dari 2 ke 1 bar di 5M dan 4 ke 2 di 30s, sehingga masing-masing mempertahankan 5 menit dan 1 menit tambahan. Toleransi 1 step mengurangi pencocokan level berjauhan. Tracking tetap 3 bar 5M atau 5 bar 30s, yaitu 15 menit atau 150 detik. Bid/wick bawah dikonfirmasi bila close berikutnya melampaui high bar sinyal, gagal bila di bawah low. Ask/wick atas kebalikannya. Kesetaraan masih pending, lalu neutral ketika horizon habis tanpa penembusan. Lihat `OutOfZoneMode.cs:18–43`, `AbsorptionMarkersIndicator.cs:495–528` dan `HeavyAbsorptionEngine.cs:362–416`. Heavy dapat menampilkan dot live sebelum penutupan, sedangkan Markers memproses bar tutup. Gunakan status CLOSED untuk membandingkan.

<a id="cpu"></a>
## 6. Beban 4-chart dan pilihan kondisi pasar

| Chart | GEM → CDX | Dampak implementasi |
|---|---|---|
| 1H Weekly | 1000 → 504 bar gambar | Sekitar 5,95 → 3 minggu. CDX mempertahankan label volume Weekly, mematikan preview yang berpotensi melakukan regroup atas akumulasi seminggu. |
| 15M ON / RTH / 4H | 1440 → 672 masing-masing | 15 → 7 hari. Sekitar 90 → 42 blok 4H per jendela. Label volume ON dimatikan supaya tidak bertumpuk. Menghapus preview tiga Delta dan dua HVN mengurangi pekerjaan pada pembaruan live. |
| 5M 1H + eksekusi | 1152 → 576 | 4 → 2 hari, sekitar 96 → 48 profil sejam. Delta developing dimatikan dan jumlah zona aktif dibatasi. |
| 30s eksekusi | 14 → 7 sesi Markers | 40320 → 20160 bar sebelum hari berjalan bila data lengkap, 2880 bar per hari. Menurunkan BaselineSessions mengurangi agregasi baseline, sedangkan panjang history chart menentukan total bar yang diproses. |

**MaxBars tidak membatasi indexing.** `HvnProfile.cs:891–920` membuat daftar dari seluruh `finished` dengan syarat `End ≥ LastIndex − MaxBars`. Biaya pemindaian awal tetap tumbuh dengan histori. Jendela inklusif dan penyelarasan blok dapat menambah satu profil. `Synchronize` masih membaca bar terdahulu dan menyortir footprint live saat update maupun paint (`1260–1396`). Volume labels memicu pencarian maksimum dan penyesuaian alpha. Preview yang aktif menyalin akumulasi dan memanggil Build ketika data berubah. Pemangkasan histori chart sungguhan juga mengubah cakupan dan baseline sehingga harus dijaga sama saat menguji.

Delta dengan preview mati melewati pembacaan forming pada `DeltaProfileIndicator.cs:748–758`. Pembaruan trade dan event volume masih memanggil Pump. Renderer membatasi pencarian blok dengan LowerBound dan cache brush (`ChartRenderer.cs:82–104,300–343`). Imbalance memindai seluruh History lalu melakukan clipping. MaxAge membatasi daftar aktif tanpa menghapus seluruh history gambar (`ImbalanceLevels.cs:395–431`). Markers memakai pencarian rentang terlihat, tetapi saat reset mengosongkan enam seri × jumlah bar. Heavy menyalin snapshot dot saat update dan mengiterasi closed serta live saat draw. Keduanya memindai daftar sinyal untuk outcome. Lihat `MarkerPainter.cs:26–49`, `AbsorptionMarkersIndicator.cs:495–528,644–667`, `HeavyAbsorption.cs:329–366,709–720` dan `HeavyAbsorptionEngine.cs:389–415`.

Di bus, untuk P penerbit dengan S snapshot per penerbit dan L level pada snapshot terpilih, pembacaan mengurutkan sumber, mencari biner per sumber lalu mengalokasikan gabungan level. Perkiraannya O(P log P + P log S + L). Evaluasi dapat memeriksa ulang L level untuk tiap Delta segar. Dedup label menggunakan pencarian linear. Tidak ada persentase penurunan CPU yang bisa disimpulkan hanya dari jumlah bar. Konfigurasi standar per set berjumlah 15 instance, atau 16 dengan IMB 30s. Dari jumlah itu 11 atau 12 adalah penerbit level.

| Kondisi pengamatan | Pilihan yang saya prioritaskan | Konsekuensi |
|---|---|---|
| Range lebar, retest tertunda, pemantauan perkembangan sesi | GEM | Proyeksi, toleransi dan grace lebih panjang. Lebih mudah menggunakan bukti lama. |
| Struktur rapat, banyak overlap, layar sibuk atau perubahan rezim cepat | CDX | Grace lebih pendek, tanpa preview profil dan tanpa A+ mandiri internal Delta. Dapat melewatkan retest terlambat. |
| 30s kerap hanya punya tiga bucket terisi | CDX IMB opsional | Dua diagonal mungkin terbentuk. Tuntutan Z lebih tinggi dapat tetap menggugurkan keduanya. |
| Tekanan tersebar pada tiga diagonal dengan Z moderat | GEM IMB | GEM dapat menerima saat CDX menolak Z di bawah 2. |
| Sesi tipis atau feed dengan satuan kontrak belum dipahami | Tinjau data lebih dahulu | Kedua set relatif. Aktivitas kecil bisa tampak ekstrem. Tidak ada jaminan likuiditas dari label A+. |

**Cara menguji secara adil.** Gunakan replay bergantian dengan koneksi, simbol, bar awal, rentang evaluasi dan status IMB 30s yang identik. Hangatkan dengan data yang sama, sisihkan sesi uji di luar kalibrasi, pisahkan 00–08 dan 08–24 UTC, lalu bandingkan jumlah InZone, A+, confirmed, failed dan neutral per 1000 bar tertutup. Pisahkan rute A+ internal dari rute IMB. Catat latensi reload dan waktu paint persentil 95 pada viewport sama. Jangan menghitung ulang satu sinyal berulang di dua chart sebagai dua pembuktian independen. Definisi outcome memakai penembusan OHLC, tanpa biaya transaksi maupun pengukuran hasil eksekusi.

<a id="pasang"></a>
## 7. Pemasangan dan urutan load

Berkas siap disalin dari `~/OrderFlowSuite_CryptoPerp_v2/Quantower/Settings/Defaults/Indicators/` ke `/mnt/c/Quantower/Settings/Defaults/Indicators/`. Lokasi tujuan terpasang `ro` saat audit. Jalankan blok ini dari terminal WSL yang memiliki akses tulis ke C:. Blok memverifikasi daftar dan isi 32 XML sebelum penyalinan, memeriksa seluruh konflik lebih dulu, melewati salinan identik dan memakai pembuatan eksklusif. Bila terjadi kesalahan I/O di tengah proses, periksa file yang dilaporkan sebelum mengulang.

```bash
python3 -B - <<'PY'
from pathlib import Path
import hashlib, xml.etree.ElementTree as ET
src = Path.home() / "OrderFlowSuite_CryptoPerp_v2/Quantower/Settings/Defaults/Indicators"
dst = Path("/mnt/c/Quantower/Settings/Defaults/Indicators")
files = sorted(f for f in src.glob("*/*.xml") if f.name.startswith(("GEM_", "CDX_")))
if len(files) != 32:
    raise SystemExit("Jumlah sumber berbeda dari 32")
def checksum(f):
    return hashlib.sha256(f.read_bytes()).hexdigest()
manifest = "".join(checksum(f) + "  " + f.relative_to(src).as_posix() + "\n" for f in files)
if hashlib.sha256(manifest.encode()).hexdigest() != "313ef5842e3c46aa33d5bd91390ff3a007f61d0ee8eacda68ad06e69c93b0072":
    raise SystemExit("Nama atau isi template sumber berubah")
pending = []
for f in files:
    ET.parse(f)
    out = dst / f.relative_to(src)
    if not out.parent.is_dir() or out.is_symlink():
        raise SystemExit(f"Tujuan tidak sesuai {out}")
    if out.exists():
        if checksum(out) != checksum(f):
            raise SystemExit(f"Konflik, file dipertahankan {out}")
    else:
        pending.append((f, out))
for f, out in pending:
    with out.open("xb") as stream:
        stream.write(f.read_bytes())
if not all(checksum(f) == checksum(dst / f.relative_to(src)) for f in files):
    raise SystemExit("Verifikasi gagal")
print(len(pending), "baru dan 32/32 cocok")
PY
```

### Urutan load setelah file terpasang

1. **Persiapan.** Pilih koneksi serta SymbolId identik di keempat chart waktu. Gunakan indikator dengan nama persis seperti subfolder dan pastikan build yang aktif sesuai source v2. Siapkan Volume Analysis beserta price levels dan buy/sell yang diklasifikasi. Hapus instance lama dari chart saat berpindah preset. Pertahankan file SEED.
2. **Chart 1H.** Muat HVN Weekly, tunggu footprint selesai dan cek HUD, lalu Delta Weekly. Agar blok Weekly terakhir punya referensi, sediakan setidaknya dua minggu penuh yang sudah tutup dan ≥ 10 baris acuan valid sebelum minggu yang dinilai. Tiga minggu histori atau lebih memberi ruang untuk minggu berjalan. Jika menambah histori setelah indeks jadi, muat ulang Delta dari awal karena jalur frozen dapat mempertahankan blok lama (`DeltaProfileIndicator.cs:667–682`).
3. **Chart 15M.** Tambahkan tiga HVN ON, RTH dan 4H terpisah. Hanya 4H menampilkan HUD. Setelah data siap, tambahkan tiga Delta ON, RTH dan 4H terpisah. Pada masing-masing Delta pastikan hanya satu Enable profil aktif. Gunakan riwayat yang mencakup blok terdahulu untuk tiap slot.
4. **Chart 5M.** Muat HVN 1H, lalu Delta 1H, lalu Imbalance 5M. Tunggu semua producer selesai mengindeks. Sisakan consumer sampai seluruh publisher termasuk opsi 30s siap.
5. **Chart 30s.** Tanpa HVN dan Delta. Bila dipilih, muat Imbalance 30s sekarang. Langkah ini juga menambah sumber ke 5M. Kembali ke 5M untuk memasang Markers dan Heavy, lalu pasang Markers dan Heavy di 30s. Untuk baseline penuh siapkan hari berjalan ditambah 14 hari UTC lengkap untuk GEM atau 7 untuk CDX pada kedua chart eksekusi. Cakupan publisher perlu mencakup interval sinyal yang ingin dievaluasi.
6. **Sesudah perubahan.** Jika grid atau histori HVN berubah, bangun ulang HVN terlebih dahulu lalu muat ulang Delta dan Imbalance yang membaca step terkait. Setelah semua publisher siap, muat ulang kedua consumer pada **kedua** chart agar histori sinyal dihitung ulang. Mengganti tampilan saja tidak memutar ulang snapshot. Pastikan tidak ada pesan missing footprint. Bila tidak ada sinyal, cek sumber waktu, klasifikasi, pemanasan dan gerbang InZone/A+ sebelum menurunkan ambang.

**Cek manual.** Semua input indikator tersimpan. Nama file tidak memaksa periode chart. XML tidak menetapkan koneksi, SymbolId, histori yang diunduh, kesiapan footprint, kualitas feed, unit kontrak, instance lain yang memakai bus, urutan startup maupun status lock. `ClockOffset` pada `HvnProfile.cs:175` tidak diberi InputParameter dan tidak dipakai untuk kalender crypto. Kapasitas notional, minimum sampel robust, pilihan step lokal 30s dan logika A+ tertanam di kode. `UpdateType`, `TimeFrameConfig`, rentang visibilitas, posisi indikator dan enam grup seri Markers mengikuti SEED. Periksa juga lokasi `CsvFolder` Delta bila logging kelak diaktifkan.

### Daftar berkas tervalidasi

Setiap nama di bawah menautkan XML lokal. Keluarga GEM dan CDX boleh disimpan berdampingan. Gunakan satu keluarga saat mengaktifkan indikator.

#### HVN Profile (Qbit port) [CryptoPerp]

SEED `HVN Profile 1H.xml` · 45 input · 10 XML

| Chart / layer | GEM | CDX |
|---|---|---|
| 1H / Weekly | [GEM_1H_Weekly.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_1H_Weekly.xml) | [CDX_1H_Weekly.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_1H_Weekly.xml) |
| 15M / ON | [GEM_15M_ON.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_15M_ON.xml) | [CDX_15M_ON.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_15M_ON.xml) |
| 15M / RTH | [GEM_15M_RTH.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_15M_RTH.xml) | [CDX_15M_RTH.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_15M_RTH.xml) |
| 15M / 4H | [GEM_15M_4H.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_15M_4H.xml) | [CDX_15M_4H.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_15M_4H.xml) |
| 5M / 1H | [GEM_5M_1H.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_5M_1H.xml) | [CDX_5M_1H.xml](Quantower/Settings/Defaults/Indicators/HVN%20Profile%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_5M_1H.xml) |

#### Delta Profile [CryptoPerp]

SEED `Delta Profile 1H.xml` · 63 input · 10 XML

| Chart / layer | GEM | CDX |
|---|---|---|
| 1H / Weekly | [GEM_1H_Weekly.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/GEM_1H_Weekly.xml) | [CDX_1H_Weekly.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/CDX_1H_Weekly.xml) |
| 15M / ON | [GEM_15M_ON.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/GEM_15M_ON.xml) | [CDX_15M_ON.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/CDX_15M_ON.xml) |
| 15M / RTH | [GEM_15M_RTH.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/GEM_15M_RTH.xml) | [CDX_15M_RTH.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/CDX_15M_RTH.xml) |
| 15M / 4H | [GEM_15M_4H.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/GEM_15M_4H.xml) | [CDX_15M_4H.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/CDX_15M_4H.xml) |
| 5M / 1H | [GEM_5M_1H.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/GEM_5M_1H.xml) | [CDX_5M_1H.xml](Quantower/Settings/Defaults/Indicators/Delta%20Profile%20%5BCryptoPerp%5D/CDX_5M_1H.xml) |

#### Imbalance Levels (Qbit port) [CryptoPerp]

SEED `Imbalance.xml` · 23 input · 4 XML

| Chart / layer | GEM | CDX |
|---|---|---|
| 5M | [GEM_5M.xml](Quantower/Settings/Defaults/Indicators/Imbalance%20Levels%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_5M.xml) | [CDX_5M.xml](Quantower/Settings/Defaults/Indicators/Imbalance%20Levels%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_5M.xml) |
| 30s | [GEM_30s.xml](Quantower/Settings/Defaults/Indicators/Imbalance%20Levels%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_30s.xml) | [CDX_30s.xml](Quantower/Settings/Defaults/Indicators/Imbalance%20Levels%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_30s.xml) |

#### Absorption Markers [CryptoPerp]

SEED `Absorption Markers.xml` · 44 input · 4 XML

| Chart / layer | GEM | CDX |
|---|---|---|
| 5M | [GEM_5M.xml](Quantower/Settings/Defaults/Indicators/Absorption%20Markers%20%5BCryptoPerp%5D/GEM_5M.xml) | [CDX_5M.xml](Quantower/Settings/Defaults/Indicators/Absorption%20Markers%20%5BCryptoPerp%5D/CDX_5M.xml) |
| 30s | [GEM_30s.xml](Quantower/Settings/Defaults/Indicators/Absorption%20Markers%20%5BCryptoPerp%5D/GEM_30s.xml) | [CDX_30s.xml](Quantower/Settings/Defaults/Indicators/Absorption%20Markers%20%5BCryptoPerp%5D/CDX_30s.xml) |

#### Heavy Absorption (Qbit port) [CryptoPerp]

SEED `Heavy Absorption.xml` · 32 input · 4 XML

| Chart / layer | GEM | CDX |
|---|---|---|
| 5M | [GEM_5M.xml](Quantower/Settings/Defaults/Indicators/Heavy%20Absorption%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_5M.xml) | [CDX_5M.xml](Quantower/Settings/Defaults/Indicators/Heavy%20Absorption%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_5M.xml) |
| 30s | [GEM_30s.xml](Quantower/Settings/Defaults/Indicators/Heavy%20Absorption%20%28Qbit%20port%29%20%5BCryptoPerp%5D/GEM_30s.xml) | [CDX_30s.xml](Quantower/Settings/Defaults/Indicators/Heavy%20Absorption%20%28Qbit%20port%29%20%5BCryptoPerp%5D/CDX_30s.xml) |

<a id="matriks"></a>
## 8. Matriks lengkap per chart, composite dan layer eksekusi

Matriks berasal dari nilai aktual 32 XML. Setiap parameter ditampilkan sekali per pasangan, termasuk input pasif. **Tebal** menandai perbedaan nilai CDX. Kolom parameter memakai nama exact InputParameter/Name SEED dengan tautan ke atribut C#. Bila teks UI Delta berbeda, labelnya muncul sesudah nama XML. Nama field kode ditambahkan ketika berbeda. Nilai selector memuat kode tersimpan dan label. String kosong ditulis `""`.

**Warna.** Format SEED adalah R,G,B,A. POC line Weekly dari ARGB 180,255,165,0 menjadi RGBA 255,165,0,180. POC line, LVN fill, VAH dan VAL kedua set mengikuti Gemini, sedangkan warna dasar profil W / ON / RTH / 4H / 1H dibedakan dengan nila, biru langit, toska, biru dan biru abu-abu. Delta membedakan nuansa hijau serta merah per horizon sambil mempertahankan arah. Warna Heavy mengikuti arah reaksi sebagaimana §5.3. Imbalance menggambar warna secara langsung di `ImbalanceLevels.cs:448–452`, tanpa input warna.

Singkatan HVN = HVN Profile, Delta = Delta Profile, Imbalance = Imbalance Levels, Markers = Absorption Markers, Heavy = Heavy Absorption. Untuk rujukan L tanpa nama file, gunakan HvnProfile.cs pada tabel HVN dan ImbalanceLevelsEngine.cs pada tabel Imbalance. Semua nomor diambil dari snapshot source yang diaudit.

[1H · Weekly](#t1) · [15M · Overnight (ON)](#t2) · [15M · RTH](#t3) · [15M · 4H](#t4) · [5M · 1H](#t5) · [5M · Eksekusi](#t6) · [30s · Eksekusi](#t7)

<a id="t1"></a>
### 8.1 1H · Weekly

#### HVN Profile (Qbit port) [CryptoPerp] · 1H_Weekly

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| HVN | [`Time frame`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L101)<br>`Frame` | `10080` Weekly | `10080` Weekly | ID slot dari PeriodChoice. Durasi UTC mengikuti CryptoCalendar L18–49. |
| HVN | [`Profile width (bars)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L118)<br>`WidthBars` | `30` | `30` | Lebar gambar dibatasi juga oleh lebar blok. Proporsi berkurang untuk profil pendek, HvnProfile L903–920. |
| HVN | [`Smoothing passes`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L121)<br>`Smoothing` | `2` | `2` | Rata-rata pusat dan tetangga terisi, sebelum pencarian puncak. POC/VA/LVN tetap mentah, L594–618. |
| HVN | [`HVN min % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L124)<br>`Threshold` | `70` | `70` | Puncak lokal ≥ persentase DisplayMax hasil smoothing. POC mentah selalu masuk, L615–618. |
| HVN | [`Cluster drop-off %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L127)<br>`DropOff` | `78` | `78` | Ambang ekspansi = volume puncak mentah × persentase. Nilai tinggi menghasilkan band lebih ketat, L620–640. |
| HVN | [`Min cluster ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L130)<br>`MinTicks` | `3` | `3` | Padding lebar minimum dalam step. Kekurangan ganjil menambah sisi bawah dahulu, L641–642. |
| HVN | [`Gap tolerance (ticks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L133)<br>`Gap` | `2` | **`1`** | Merge saat low berikut ≤ high + Gap × step. Satu menjaga lubang satu bucket, dua dapat menjembataninya, L644–655. |
| HVN | [`Touch grace bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L136)<br>`Grace` | `1` | `1` | Sentuh hanya saat indeks > End + Grace. CDX memakai satu bar transisi, L505–555. |
| HVN | [`Extend POC until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L139)<br>`ExtendPoc` | `true` | `true` | Garis POC mengikuti band. Band yang belum pensiun bisa tetap menjadi level bus, L951–954 dan L1158–1166. |
| HVN | [`Max bars back`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L142)<br>`MaxBars` | `1000` | **`504`** | Filter End ≥ LastIndex − MaxBars pada Draw L893. Jendela CDX lebih pendek, lihat §6. |
| HVN | [`Show volume labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L145)<br>`ShowVolumeLabels` | `true` | `true` | Menghitung maksimum dan mengubah alpha. CDX mempertahankan label volume Weekly saja, L894–895 dan L947–959. |
| HVN | [`Min volume filter`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L148)<br>`Filter` | `false` | `false` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`Min volume`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L151)<br>`Minimum` | `0` | `0` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`HVN touch alert`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L154)<br>`TouchAlert` | `true` | **`false`** | Peringatan bisa dipicu preview sentuhan. CDX memusatkan alert pada consumer, L442–447 dan L513–519. |
| HVN | [`Profile bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L157)<br>`BarColor` | `138,147,255,36` | `138,147,255,36` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L160)<br>`PocBar` | `255,165,0,44` | `255,165,0,44` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Live transparency`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L163)<br>`LiveAlpha` | `15` | `15` | Alpha 0–255 untuk profil live. Tidak terlihat saat ShowDeveloping mati, L917–954. |
| HVN | [`HVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L166)<br>`Fill` | `138,147,255,46` | `138,147,255,46` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L169)<br>`PocFill` | `255,165,0,48` | `255,165,0,48` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`POC line`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L172)<br>`PocLine` | `255,165,0,180` | `255,165,0,180` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Show LVN zones`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L177)<br>`ShowLvn` | `true` | `true` | Mengatur gambar dan izin publikasi LVN, L962 dan L1137–1150. |
| HVN | [`LVN max % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L180)<br>`LvnPercent` | `22` | `22` | Batas = volume POC mentah × persen. CDX memakai 25% di 1H untuk mengurangi lembah dangkal, L808–831. |
| HVN | [`LVN min consecutive ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L183)<br>`LvnMinTicks` | `2` | `2` | Deret ≤ batas harus diapit volume lebih tinggi. Dua baris menyaring cekungan tunggal, L814–826. |
| HVN | [`LVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L186)<br>`LvnFill` | `186,103,255,55` | `186,103,255,55` | Ungu menandai lembah. Alpha preview sekitar setengah, L861–862. |
| HVN | [`Extend LVN until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L189)<br>`ExtendLvn` | `true` | `true` | Tampilan mengikuti End atau LastIndex, masa aktif dibatasi secara terpisah, L866–874. |
| HVN | [`Show developing profile`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L234)<br>`ShowDeveloping` | `true` | **`false`** | Build sementara menyalin akumulasi saat live. CDX mematikannya untuk mengurangi beban, L437–461. |
| HVN | [`Extend right (blocks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L237)<br>`ExtendBlocks` | `1` | `1` | Batas proyeksi kalender HVN. Satu blok ON/RTH menambah 24 jam, L318–324. Lihat §4.1. |
| HVN | [`Show VAH`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L240)<br>`ShowVah` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Show VAL`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L243)<br>`ShowVal` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Value area %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L246)<br>`ValueAreaPercent` | `70` | `70` | Target akumulasi 70% dari volume positif dengan ekspansi dari POC, L671–805. |
| HVN | [`Extend VAH/VAL until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L249)<br>`ExtendValueArea` | `true` | `true` | Garis VA mengikuti sentuhan atau akhir proyeksi, L1019–1024. |
| HVN | [`Show VAH/VAL labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L252)<br>`ShowValueAreaLabels` | `true` | `true` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`VAH line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L255)<br>`VahColor` | `0,210,255,220` | `0,210,255,220` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAL line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L258)<br>`ValColor` | `255,90,145,220` | `255,90,145,220` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAH/VAL line width`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L261)<br>`ValueAreaLineWidth` | `3` | `3` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`[Crypto] Enable 24/7 Calendar (No Weekend Skip)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L264)<br>`EnableCryptoCalendar` | `true` | `true` | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Session mode`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L267)<br>`CryptoSessionMode` | `0` UtcDaily | `0` UtcDaily | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Enable Canonical Effective Step`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L270)<br>`EnableCanonicalStep` | `true` | `true` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Manual step override (0 = auto)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L273)<br>`ManualStepOverride` | `0` | `0` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Target rows per bar`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L276)<br>`TargetRowsPerBar` | `28` | `28` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Minimum step (bps)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L279)<br>`MinStepBps` | `1` | `1` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Range lookback bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L282)<br>`RangeLookbackBars` | `24` | `24` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Minimum warm-up bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L285)<br>`MinWarmupBars` | `12` | `12` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Enable Integer Bucket Re-Bucketing`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L288)<br>`EnableIntegerBuckets` | `true` | `true` | Pembulatan ke bucket terdekat dengan AwayFromZero, CryptoMath L7–33 dan HvnProfile L569–578. |
| HVN | [`[Crypto] Show Step & Warm-Up HUD`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L291)<br>`ShowStepHud` | `true` | `true` | Satu HUD per periode pada Weekly, 4H atau 1H agar status tidak menumpuk, L434–435 dan L987–991. |

#### Delta Profile [CryptoPerp] · 1H_Weekly

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Delta | [`Enable4H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L56)<br>UI `Enable 4H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Enable1H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L59)<br>UI `Enable 1H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Anchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L62)<br>UI `Anchor 4H` | `0` Globex 18:00 ET | `0` Globex 18:00 ET | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CustomAnchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L65)<br>UI `Custom anchor (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`BlocksPerComposite`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L68)<br>UI `Blocks per composite` | `1` | `1` | Satu blok mandiri. Weekly dan sesi memaksa kedalaman satu, ProfileTimeline L57–68. |
| Delta | [`MinBlockVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L71)<br>UI `Min block volume` | `0` | `0` | Minimum efektif 0 saat DualGate aktif, ProfileTimeline L132–145. |
| Delta | [`RowSizeTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L74)<br>UI `Row size (ticks)` | `4` | `4` | SyncStep memakai pusat bucket dan stride grid dalam tick native, DeltaProfileEngine L26–59. |
| Delta | [`Mode`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L77)<br>UI `Selection mode` | `1` B: RatioWithFloor | `1` B: RatioWithFloor | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`RawDeltaPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L80)<br>UI `Raw delta (% of max abs delta)` | `50` | `50` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MinAbsRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L83)<br>UI `Min abs delta ratio` | `0.3` | `0.3` | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`FloorType`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L86)<br>UI `Volume floor type` | `0` PctOfMaxVolume | `0` PctOfMaxVolume | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`FloorValue`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L89)<br>UI `Volume floor value` | `15` | `15` | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`UseZFilter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L92)<br>UI `Use z filter` | `false` | `false` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`MinAbsZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L95)<br>UI `Min abs z` | `2` | `2` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`UseTopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L98)<br>UI `Use top K` | `true` | `true` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`TopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L101)<br>UI `Top K` | `3` | `3` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`RandomSeed`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L104)<br>UI `Control random seed` | `12345` | `12345` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MergeAdjacentRows`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L107)<br>UI `Merge adjacent rows` | `true` | `true` | Gabungkan indeks dengan selisih satu stride. Waspadai doji berlainan tanda, DeltaProfileEngine L98–117. |
| Delta | [`ComputeHvnLvn`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L110)<br>UI `Compute HVN/LVN` | `true` | **`false`** | CDX memaksa klasifikasi netral agar Delta tidak memberi bukti LVN sendiri, DeltaProfileEngine L132–146. |
| Delta | [`HvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L113)<br>UI `HVN threshold (% of max volume)` | `70` | `70` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`LvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L116)<br>UI `LVN threshold (% of max volume)` | `25` | `25` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`OnlyOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L119)<br>UI `Show only HVN/LVN overlap` | `false` | `false` | False mempertahankan Delta netral, sangat penting saat classifier mati. DeltaProfileIndicator L964–968. |
| Delta | [`ToleranceTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L122)<br>UI `Touch tolerance (ticks)` | `2` | `2` | Dua tick native untuk buku zona dan trade live, DeltaProfileIndicator L960 dan L1022. |
| Delta | [`ExtendBlocks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L125)<br>UI `Extend right (blocks)` | `1` | `1` | ON/RTH memakai 8/16 jam tambahan tetap. Pada 4H dan 1H CDX memperpendek proyeksi, BlockCalendar L100–107. |
| Delta | [`ShowForming`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L128)<br>UI `Show forming block profile` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`ShowHistogram`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L131)<br>UI `Draw histogram beside block` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`HistogramWidth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L134)<br>UI `Histogram width (px)` | `80` | `80` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`BuyColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L137)<br>UI `Buy-dominant color` | `35,209,136,255` | `35,209,136,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`SellColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L140)<br>UI `Sell-dominant color` | `250,83,105,255` | `250,83,105,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`ScaleOpacity`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L143)<br>UI `Opacity scaled by abs ratio` | `true` | `true` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMin`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L146)<br>UI `Fill opacity min (%)` | `25` | `25` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMax`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L149)<br>UI `Fill opacity max (%)` | `70` | `70` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`LabelRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L152)<br>UI `Label: delta ratio %` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`LabelDelta`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L155)<br>UI `Label: delta` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L158)<br>UI `Label: volume` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L161)<br>UI `Label: z-score` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L164)<br>UI `Label: HVN/LVN flag` | `true` | **`false`** | CDX menyembunyikan klasifikasi internal yang nonaktif, ChartRenderer L270–272. |
| Delta | [`LabelBlock`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L167)<br>UI `Label: block (1H or 4H)` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`FontSize`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L170)<br>UI `Label font size` | `9` | `9` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`FontColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L173)<br>UI `Label color` | `255,255,255,255` | `255,255,255,255` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`ShowDiagnostics`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L176)<br>UI `Show diagnostics` | `false` | `false` | Korelasi dan label waktu ET hanya untuk diagnosis visual, ChartRenderer L216–233. |
| Delta | [`ShowDevelopingZone`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L179)<br>UI `Show developing zone` | `false` | `false` | Preview terpisah dari publikasi final. CDX menghindari Analyze sementara, ProfileTimeline L177–205. |
| Delta | [`AlertOnTouch`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L182)<br>UI `Alert on touch` | `true` | **`false`** | Alert trade live dapat berbeda dari touch bar. CDX memakai alert consumer saja, DeltaProfileIndicator L1000–1037. |
| Delta | [`LogLevels`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L185)<br>UI `Log levels to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`LogTouches`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L188)<br>UI `Log touches to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`CsvFolder`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L191)<br>UI `CSV path` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`EnableRth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L194)<br>UI `Enable RTH` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableOvernight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L197)<br>UI `Enable Overnight` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`CashOpen`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L200)<br>UI `Cash open (HH:mm ET)` | `09:30` | `09:30` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashClose`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L203)<br>UI `Cash close (HH:mm ET)` | `16:00` | `16:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`OvernightStart`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L206)<br>UI `Overnight start (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashCalendarOverrides`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L209)<br>UI `Cash calendar overrides` | `""` | `""` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`TextOnRight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L283)<br>UI `Text on the right` | `true` | `true` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`EnableWeekly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L286)<br>UI `Enable Weekly (W)` | `true` | `true` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableMonthly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L289)<br>UI `Enable Monthly (M)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`[Crypto] Enable 24/7 Crypto Sessions`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L292)<br>`EnableCryptoSessions` | `true` | `true` | Blok crypto UTC 24/7 tanpa pengecualian akhir pekan, BlockCalendar L54–74. |
| Delta | [`[Crypto] Sync to Canonical Effective Step`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L295)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Delta | [`[Crypto] Enable Adaptive Dual-Gate (USD + MAD Z)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L298)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Delta | [`[Crypto] Minimum row Z`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L301)<br>`MinRowZ` | `1.75` | `1.75` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Dust floor (USD)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L304)<br>`MinRowNotionalUsd` | `0` | `0` | Revisi dust 0. Floor tersisa k × median baris profil, DeltaProfileEngine L68–70. |
| Delta | [`[Crypto] Median multiplier`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L307)<br>`MedianMultiplier` | `1.75` | `1.75` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Enable Opposing Delta % Filter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L310)<br>`EnableOpposingDelta` | `true` | `true` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |
| Delta | [`[Crypto] Opposing delta fraction`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L313)<br>`OpposingDeltaPctThreshold` | `0.3` | `0.3` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |

[Kembali ke matriks](#matriks)

<a id="t2"></a>
### 8.2 15M · Overnight (ON)

#### HVN Profile (Qbit port) [CryptoPerp] · 15M_ON

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| HVN | [`Time frame`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L101)<br>`Frame` | `930` Overnight | `930` Overnight | ID slot dari PeriodChoice. Durasi UTC mengikuti CryptoCalendar L18–49. |
| HVN | [`Profile width (bars)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L118)<br>`WidthBars` | `20` | `20` | Lebar gambar dibatasi juga oleh lebar blok. Proporsi berkurang untuk profil pendek, HvnProfile L903–920. |
| HVN | [`Smoothing passes`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L121)<br>`Smoothing` | `1` | `1` | Rata-rata pusat dan tetangga terisi, sebelum pencarian puncak. POC/VA/LVN tetap mentah, L594–618. |
| HVN | [`HVN min % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L124)<br>`Threshold` | `70` | `70` | Puncak lokal ≥ persentase DisplayMax hasil smoothing. POC mentah selalu masuk, L615–618. |
| HVN | [`Cluster drop-off %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L127)<br>`DropOff` | `80` | `80` | Ambang ekspansi = volume puncak mentah × persentase. Nilai tinggi menghasilkan band lebih ketat, L620–640. |
| HVN | [`Min cluster ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L130)<br>`MinTicks` | `3` | `3` | Padding lebar minimum dalam step. Kekurangan ganjil menambah sisi bawah dahulu, L641–642. |
| HVN | [`Gap tolerance (ticks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L133)<br>`Gap` | `2` | **`1`** | Merge saat low berikut ≤ high + Gap × step. Satu menjaga lubang satu bucket, dua dapat menjembataninya, L644–655. |
| HVN | [`Touch grace bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L136)<br>`Grace` | `2` | **`1`** | Sentuh hanya saat indeks > End + Grace. CDX memakai satu bar transisi, L505–555. |
| HVN | [`Extend POC until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L139)<br>`ExtendPoc` | `true` | `true` | Garis POC mengikuti band. Band yang belum pensiun bisa tetap menjadi level bus, L951–954 dan L1158–1166. |
| HVN | [`Max bars back`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L142)<br>`MaxBars` | `1440` | **`672`** | Filter End ≥ LastIndex − MaxBars pada Draw L893. Jendela CDX lebih pendek, lihat §6. |
| HVN | [`Show volume labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L145)<br>`ShowVolumeLabels` | `true` | **`false`** | Menghitung maksimum dan mengubah alpha. CDX mempertahankan label volume Weekly saja, L894–895 dan L947–959. |
| HVN | [`Min volume filter`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L148)<br>`Filter` | `false` | `false` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`Min volume`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L151)<br>`Minimum` | `0` | `0` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`HVN touch alert`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L154)<br>`TouchAlert` | `true` | **`false`** | Peringatan bisa dipicu preview sentuhan. CDX memusatkan alert pada consumer, L442–447 dan L513–519. |
| HVN | [`Profile bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L157)<br>`BarColor` | `61,185,241,24` | `61,185,241,24` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L160)<br>`PocBar` | `255,165,0,32` | `255,165,0,32` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Live transparency`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L163)<br>`LiveAlpha` | `12` | `12` | Alpha 0–255 untuk profil live. Tidak terlihat saat ShowDeveloping mati, L917–954. |
| HVN | [`HVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L166)<br>`Fill` | `61,185,241,36` | `61,185,241,36` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L169)<br>`PocFill` | `255,165,0,36` | `255,165,0,36` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`POC line`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L172)<br>`PocLine` | `255,165,0,130` | `255,165,0,130` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Show LVN zones`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L177)<br>`ShowLvn` | `true` | `true` | Mengatur gambar dan izin publikasi LVN, L962 dan L1137–1150. |
| HVN | [`LVN max % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L180)<br>`LvnPercent` | `25` | `25` | Batas = volume POC mentah × persen. CDX memakai 25% di 1H untuk mengurangi lembah dangkal, L808–831. |
| HVN | [`LVN min consecutive ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L183)<br>`LvnMinTicks` | `2` | `2` | Deret ≤ batas harus diapit volume lebih tinggi. Dua baris menyaring cekungan tunggal, L814–826. |
| HVN | [`LVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L186)<br>`LvnFill` | `186,103,255,48` | `186,103,255,48` | Ungu menandai lembah. Alpha preview sekitar setengah, L861–862. |
| HVN | [`Extend LVN until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L189)<br>`ExtendLvn` | `true` | `true` | Tampilan mengikuti End atau LastIndex, masa aktif dibatasi secara terpisah, L866–874. |
| HVN | [`Show developing profile`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L234)<br>`ShowDeveloping` | `true` | **`false`** | Build sementara menyalin akumulasi saat live. CDX mematikannya untuk mengurangi beban, L437–461. |
| HVN | [`Extend right (blocks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L237)<br>`ExtendBlocks` | `1` | `1` | Batas proyeksi kalender HVN. Satu blok ON/RTH menambah 24 jam, L318–324. Lihat §4.1. |
| HVN | [`Show VAH`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L240)<br>`ShowVah` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Show VAL`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L243)<br>`ShowVal` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Value area %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L246)<br>`ValueAreaPercent` | `70` | `70` | Target akumulasi 70% dari volume positif dengan ekspansi dari POC, L671–805. |
| HVN | [`Extend VAH/VAL until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L249)<br>`ExtendValueArea` | `true` | `true` | Garis VA mengikuti sentuhan atau akhir proyeksi, L1019–1024. |
| HVN | [`Show VAH/VAL labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L252)<br>`ShowValueAreaLabels` | `true` | `true` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`VAH line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L255)<br>`VahColor` | `0,200,255,185` | `0,200,255,185` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAL line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L258)<br>`ValColor` | `255,100,150,185` | `255,100,150,185` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAH/VAL line width`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L261)<br>`ValueAreaLineWidth` | `2` | `2` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`[Crypto] Enable 24/7 Calendar (No Weekend Skip)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L264)<br>`EnableCryptoCalendar` | `true` | `true` | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Session mode`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L267)<br>`CryptoSessionMode` | `0` UtcDaily | `0` UtcDaily | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Enable Canonical Effective Step`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L270)<br>`EnableCanonicalStep` | `true` | `true` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Manual step override (0 = auto)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L273)<br>`ManualStepOverride` | `0` | `0` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Target rows per bar`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L276)<br>`TargetRowsPerBar` | `28` | `28` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Minimum step (bps)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L279)<br>`MinStepBps` | `1` | `1` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Range lookback bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L282)<br>`RangeLookbackBars` | `24` | `24` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Minimum warm-up bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L285)<br>`MinWarmupBars` | `12` | `12` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Enable Integer Bucket Re-Bucketing`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L288)<br>`EnableIntegerBuckets` | `true` | `true` | Pembulatan ke bucket terdekat dengan AwayFromZero, CryptoMath L7–33 dan HvnProfile L569–578. |
| HVN | [`[Crypto] Show Step & Warm-Up HUD`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L291)<br>`ShowStepHud` | `false` | `false` | Satu HUD per periode pada Weekly, 4H atau 1H agar status tidak menumpuk, L434–435 dan L987–991. |

#### Delta Profile [CryptoPerp] · 15M_ON

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Delta | [`Enable4H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L56)<br>UI `Enable 4H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Enable1H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L59)<br>UI `Enable 1H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Anchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L62)<br>UI `Anchor 4H` | `0` Globex 18:00 ET | `0` Globex 18:00 ET | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CustomAnchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L65)<br>UI `Custom anchor (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`BlocksPerComposite`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L68)<br>UI `Blocks per composite` | `1` | `1` | Satu blok mandiri. Weekly dan sesi memaksa kedalaman satu, ProfileTimeline L57–68. |
| Delta | [`MinBlockVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L71)<br>UI `Min block volume` | `0` | `0` | Minimum efektif 0 saat DualGate aktif, ProfileTimeline L132–145. |
| Delta | [`RowSizeTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L74)<br>UI `Row size (ticks)` | `4` | `4` | SyncStep memakai pusat bucket dan stride grid dalam tick native, DeltaProfileEngine L26–59. |
| Delta | [`Mode`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L77)<br>UI `Selection mode` | `1` B: RatioWithFloor | `1` B: RatioWithFloor | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`RawDeltaPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L80)<br>UI `Raw delta (% of max abs delta)` | `50` | `50` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MinAbsRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L83)<br>UI `Min abs delta ratio` | `0.3` | `0.3` | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`FloorType`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L86)<br>UI `Volume floor type` | `0` PctOfMaxVolume | `0` PctOfMaxVolume | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`FloorValue`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L89)<br>UI `Volume floor value` | `15` | `15` | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`UseZFilter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L92)<br>UI `Use z filter` | `false` | `false` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`MinAbsZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L95)<br>UI `Min abs z` | `2` | `2` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`UseTopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L98)<br>UI `Use top K` | `true` | `true` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`TopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L101)<br>UI `Top K` | `3` | `3` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`RandomSeed`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L104)<br>UI `Control random seed` | `12345` | `12345` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MergeAdjacentRows`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L107)<br>UI `Merge adjacent rows` | `true` | `true` | Gabungkan indeks dengan selisih satu stride. Waspadai doji berlainan tanda, DeltaProfileEngine L98–117. |
| Delta | [`ComputeHvnLvn`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L110)<br>UI `Compute HVN/LVN` | `true` | **`false`** | CDX memaksa klasifikasi netral agar Delta tidak memberi bukti LVN sendiri, DeltaProfileEngine L132–146. |
| Delta | [`HvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L113)<br>UI `HVN threshold (% of max volume)` | `70` | `70` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`LvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L116)<br>UI `LVN threshold (% of max volume)` | `25` | `25` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`OnlyOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L119)<br>UI `Show only HVN/LVN overlap` | `false` | `false` | False mempertahankan Delta netral, sangat penting saat classifier mati. DeltaProfileIndicator L964–968. |
| Delta | [`ToleranceTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L122)<br>UI `Touch tolerance (ticks)` | `2` | `2` | Dua tick native untuk buku zona dan trade live, DeltaProfileIndicator L960 dan L1022. |
| Delta | [`ExtendBlocks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L125)<br>UI `Extend right (blocks)` | `3` | `3` | ON/RTH memakai 8/16 jam tambahan tetap. Pada 4H dan 1H CDX memperpendek proyeksi, BlockCalendar L100–107. |
| Delta | [`ShowForming`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L128)<br>UI `Show forming block profile` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`ShowHistogram`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L131)<br>UI `Draw histogram beside block` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`HistogramWidth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L134)<br>UI `Histogram width (px)` | `80` | `80` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`BuyColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L137)<br>UI `Buy-dominant color` | `28,192,172,255` | `28,192,172,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`SellColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L140)<br>UI `Sell-dominant color` | `246,115,88,255` | `246,115,88,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`ScaleOpacity`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L143)<br>UI `Opacity scaled by abs ratio` | `true` | `true` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMin`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L146)<br>UI `Fill opacity min (%)` | `20` | `20` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMax`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L149)<br>UI `Fill opacity max (%)` | `60` | `60` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`LabelRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L152)<br>UI `Label: delta ratio %` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`LabelDelta`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L155)<br>UI `Label: delta` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L158)<br>UI `Label: volume` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L161)<br>UI `Label: z-score` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L164)<br>UI `Label: HVN/LVN flag` | `true` | **`false`** | CDX menyembunyikan klasifikasi internal yang nonaktif, ChartRenderer L270–272. |
| Delta | [`LabelBlock`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L167)<br>UI `Label: block (1H or 4H)` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`FontSize`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L170)<br>UI `Label font size` | `9` | `9` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`FontColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L173)<br>UI `Label color` | `255,255,255,255` | `255,255,255,255` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`ShowDiagnostics`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L176)<br>UI `Show diagnostics` | `false` | `false` | Korelasi dan label waktu ET hanya untuk diagnosis visual, ChartRenderer L216–233. |
| Delta | [`ShowDevelopingZone`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L179)<br>UI `Show developing zone` | `true` | **`false`** | Preview terpisah dari publikasi final. CDX menghindari Analyze sementara, ProfileTimeline L177–205. |
| Delta | [`AlertOnTouch`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L182)<br>UI `Alert on touch` | `true` | **`false`** | Alert trade live dapat berbeda dari touch bar. CDX memakai alert consumer saja, DeltaProfileIndicator L1000–1037. |
| Delta | [`LogLevels`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L185)<br>UI `Log levels to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`LogTouches`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L188)<br>UI `Log touches to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`CsvFolder`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L191)<br>UI `CSV path` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`EnableRth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L194)<br>UI `Enable RTH` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableOvernight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L197)<br>UI `Enable Overnight` | `true` | `true` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`CashOpen`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L200)<br>UI `Cash open (HH:mm ET)` | `09:30` | `09:30` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashClose`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L203)<br>UI `Cash close (HH:mm ET)` | `16:00` | `16:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`OvernightStart`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L206)<br>UI `Overnight start (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashCalendarOverrides`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L209)<br>UI `Cash calendar overrides` | `""` | `""` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`TextOnRight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L283)<br>UI `Text on the right` | `true` | `true` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`EnableWeekly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L286)<br>UI `Enable Weekly (W)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableMonthly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L289)<br>UI `Enable Monthly (M)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`[Crypto] Enable 24/7 Crypto Sessions`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L292)<br>`EnableCryptoSessions` | `true` | `true` | Blok crypto UTC 24/7 tanpa pengecualian akhir pekan, BlockCalendar L54–74. |
| Delta | [`[Crypto] Sync to Canonical Effective Step`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L295)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Delta | [`[Crypto] Enable Adaptive Dual-Gate (USD + MAD Z)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L298)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Delta | [`[Crypto] Minimum row Z`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L301)<br>`MinRowZ` | `1.6` | `1.6` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Dust floor (USD)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L304)<br>`MinRowNotionalUsd` | `0` | `0` | Revisi dust 0. Floor tersisa k × median baris profil, DeltaProfileEngine L68–70. |
| Delta | [`[Crypto] Median multiplier`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L307)<br>`MedianMultiplier` | `1.6` | `1.6` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Enable Opposing Delta % Filter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L310)<br>`EnableOpposingDelta` | `true` | `true` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |
| Delta | [`[Crypto] Opposing delta fraction`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L313)<br>`OpposingDeltaPctThreshold` | `0.3` | `0.3` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |

[Kembali ke matriks](#matriks)

<a id="t3"></a>
### 8.3 15M · RTH

#### HVN Profile (Qbit port) [CryptoPerp] · 15M_RTH

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| HVN | [`Time frame`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L101)<br>`Frame` | `390` RTH | `390` RTH | ID slot dari PeriodChoice. Durasi UTC mengikuti CryptoCalendar L18–49. |
| HVN | [`Profile width (bars)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L118)<br>`WidthBars` | `14` | `14` | Lebar gambar dibatasi juga oleh lebar blok. Proporsi berkurang untuk profil pendek, HvnProfile L903–920. |
| HVN | [`Smoothing passes`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L121)<br>`Smoothing` | `1` | `1` | Rata-rata pusat dan tetangga terisi, sebelum pencarian puncak. POC/VA/LVN tetap mentah, L594–618. |
| HVN | [`HVN min % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L124)<br>`Threshold` | `70` | `70` | Puncak lokal ≥ persentase DisplayMax hasil smoothing. POC mentah selalu masuk, L615–618. |
| HVN | [`Cluster drop-off %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L127)<br>`DropOff` | `80` | `80` | Ambang ekspansi = volume puncak mentah × persentase. Nilai tinggi menghasilkan band lebih ketat, L620–640. |
| HVN | [`Min cluster ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L130)<br>`MinTicks` | `3` | `3` | Padding lebar minimum dalam step. Kekurangan ganjil menambah sisi bawah dahulu, L641–642. |
| HVN | [`Gap tolerance (ticks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L133)<br>`Gap` | `1` | `1` | Merge saat low berikut ≤ high + Gap × step. Satu menjaga lubang satu bucket, dua dapat menjembataninya, L644–655. |
| HVN | [`Touch grace bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L136)<br>`Grace` | `2` | **`1`** | Sentuh hanya saat indeks > End + Grace. CDX memakai satu bar transisi, L505–555. |
| HVN | [`Extend POC until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L139)<br>`ExtendPoc` | `true` | `true` | Garis POC mengikuti band. Band yang belum pensiun bisa tetap menjadi level bus, L951–954 dan L1158–1166. |
| HVN | [`Max bars back`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L142)<br>`MaxBars` | `1440` | **`672`** | Filter End ≥ LastIndex − MaxBars pada Draw L893. Jendela CDX lebih pendek, lihat §6. |
| HVN | [`Show volume labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L145)<br>`ShowVolumeLabels` | `false` | `false` | Menghitung maksimum dan mengubah alpha. CDX mempertahankan label volume Weekly saja, L894–895 dan L947–959. |
| HVN | [`Min volume filter`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L148)<br>`Filter` | `false` | `false` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`Min volume`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L151)<br>`Minimum` | `0` | `0` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`HVN touch alert`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L154)<br>`TouchAlert` | `false` | `false` | Peringatan bisa dipicu preview sentuhan. CDX memusatkan alert pada consumer, L442–447 dan L513–519. |
| HVN | [`Profile bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L157)<br>`BarColor` | `58,206,188,20` | `58,206,188,20` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L160)<br>`PocBar` | `255,190,80,26` | `255,190,80,26` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Live transparency`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L163)<br>`LiveAlpha` | `5` | `5` | Alpha 0–255 untuk profil live. Tidak terlihat saat ShowDeveloping mati, L917–954. |
| HVN | [`HVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L166)<br>`Fill` | `58,206,188,32` | `58,206,188,32` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L169)<br>`PocFill` | `255,190,80,30` | `255,190,80,30` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`POC line`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L172)<br>`PocLine` | `255,190,80,90` | `255,190,80,90` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Show LVN zones`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L177)<br>`ShowLvn` | `true` | `true` | Mengatur gambar dan izin publikasi LVN, L962 dan L1137–1150. |
| HVN | [`LVN max % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L180)<br>`LvnPercent` | `25` | `25` | Batas = volume POC mentah × persen. CDX memakai 25% di 1H untuk mengurangi lembah dangkal, L808–831. |
| HVN | [`LVN min consecutive ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L183)<br>`LvnMinTicks` | `2` | `2` | Deret ≤ batas harus diapit volume lebih tinggi. Dua baris menyaring cekungan tunggal, L814–826. |
| HVN | [`LVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L186)<br>`LvnFill` | `170,110,240,40` | `170,110,240,40` | Ungu menandai lembah. Alpha preview sekitar setengah, L861–862. |
| HVN | [`Extend LVN until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L189)<br>`ExtendLvn` | `true` | `true` | Tampilan mengikuti End atau LastIndex, masa aktif dibatasi secara terpisah, L866–874. |
| HVN | [`Show developing profile`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L234)<br>`ShowDeveloping` | `false` | `false` | Build sementara menyalin akumulasi saat live. CDX mematikannya untuk mengurangi beban, L437–461. |
| HVN | [`Extend right (blocks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L237)<br>`ExtendBlocks` | `1` | `1` | Batas proyeksi kalender HVN. Satu blok ON/RTH menambah 24 jam, L318–324. Lihat §4.1. |
| HVN | [`Show VAH`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L240)<br>`ShowVah` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Show VAL`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L243)<br>`ShowVal` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Value area %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L246)<br>`ValueAreaPercent` | `70` | `70` | Target akumulasi 70% dari volume positif dengan ekspansi dari POC, L671–805. |
| HVN | [`Extend VAH/VAL until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L249)<br>`ExtendValueArea` | `true` | `true` | Garis VA mengikuti sentuhan atau akhir proyeksi, L1019–1024. |
| HVN | [`Show VAH/VAL labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L252)<br>`ShowValueAreaLabels` | `true` | `true` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`VAH line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L255)<br>`VahColor` | `80,210,230,150` | `80,210,230,150` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAL line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L258)<br>`ValColor` | `240,130,170,150` | `240,130,170,150` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAH/VAL line width`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L261)<br>`ValueAreaLineWidth` | `2` | `2` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`[Crypto] Enable 24/7 Calendar (No Weekend Skip)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L264)<br>`EnableCryptoCalendar` | `true` | `true` | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Session mode`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L267)<br>`CryptoSessionMode` | `0` UtcDaily | `0` UtcDaily | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Enable Canonical Effective Step`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L270)<br>`EnableCanonicalStep` | `true` | `true` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Manual step override (0 = auto)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L273)<br>`ManualStepOverride` | `0` | `0` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Target rows per bar`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L276)<br>`TargetRowsPerBar` | `28` | `28` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Minimum step (bps)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L279)<br>`MinStepBps` | `1` | `1` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Range lookback bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L282)<br>`RangeLookbackBars` | `24` | `24` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Minimum warm-up bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L285)<br>`MinWarmupBars` | `12` | `12` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Enable Integer Bucket Re-Bucketing`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L288)<br>`EnableIntegerBuckets` | `true` | `true` | Pembulatan ke bucket terdekat dengan AwayFromZero, CryptoMath L7–33 dan HvnProfile L569–578. |
| HVN | [`[Crypto] Show Step & Warm-Up HUD`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L291)<br>`ShowStepHud` | `false` | `false` | Satu HUD per periode pada Weekly, 4H atau 1H agar status tidak menumpuk, L434–435 dan L987–991. |

#### Delta Profile [CryptoPerp] · 15M_RTH

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Delta | [`Enable4H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L56)<br>UI `Enable 4H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Enable1H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L59)<br>UI `Enable 1H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Anchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L62)<br>UI `Anchor 4H` | `0` Globex 18:00 ET | `0` Globex 18:00 ET | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CustomAnchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L65)<br>UI `Custom anchor (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`BlocksPerComposite`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L68)<br>UI `Blocks per composite` | `1` | `1` | Satu blok mandiri. Weekly dan sesi memaksa kedalaman satu, ProfileTimeline L57–68. |
| Delta | [`MinBlockVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L71)<br>UI `Min block volume` | `0` | `0` | Minimum efektif 0 saat DualGate aktif, ProfileTimeline L132–145. |
| Delta | [`RowSizeTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L74)<br>UI `Row size (ticks)` | `4` | `4` | SyncStep memakai pusat bucket dan stride grid dalam tick native, DeltaProfileEngine L26–59. |
| Delta | [`Mode`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L77)<br>UI `Selection mode` | `1` B: RatioWithFloor | `1` B: RatioWithFloor | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`RawDeltaPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L80)<br>UI `Raw delta (% of max abs delta)` | `50` | `50` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MinAbsRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L83)<br>UI `Min abs delta ratio` | `0.3` | `0.3` | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`FloorType`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L86)<br>UI `Volume floor type` | `0` PctOfMaxVolume | `0` PctOfMaxVolume | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`FloorValue`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L89)<br>UI `Volume floor value` | `15` | `15` | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`UseZFilter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L92)<br>UI `Use z filter` | `false` | `false` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`MinAbsZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L95)<br>UI `Min abs z` | `2` | `2` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`UseTopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L98)<br>UI `Use top K` | `true` | `true` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`TopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L101)<br>UI `Top K` | `3` | `3` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`RandomSeed`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L104)<br>UI `Control random seed` | `12345` | `12345` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MergeAdjacentRows`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L107)<br>UI `Merge adjacent rows` | `true` | `true` | Gabungkan indeks dengan selisih satu stride. Waspadai doji berlainan tanda, DeltaProfileEngine L98–117. |
| Delta | [`ComputeHvnLvn`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L110)<br>UI `Compute HVN/LVN` | `true` | **`false`** | CDX memaksa klasifikasi netral agar Delta tidak memberi bukti LVN sendiri, DeltaProfileEngine L132–146. |
| Delta | [`HvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L113)<br>UI `HVN threshold (% of max volume)` | `70` | `70` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`LvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L116)<br>UI `LVN threshold (% of max volume)` | `25` | `25` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`OnlyOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L119)<br>UI `Show only HVN/LVN overlap` | `false` | `false` | False mempertahankan Delta netral, sangat penting saat classifier mati. DeltaProfileIndicator L964–968. |
| Delta | [`ToleranceTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L122)<br>UI `Touch tolerance (ticks)` | `2` | `2` | Dua tick native untuk buku zona dan trade live, DeltaProfileIndicator L960 dan L1022. |
| Delta | [`ExtendBlocks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L125)<br>UI `Extend right (blocks)` | `3` | `3` | ON/RTH memakai 8/16 jam tambahan tetap. Pada 4H dan 1H CDX memperpendek proyeksi, BlockCalendar L100–107. |
| Delta | [`ShowForming`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L128)<br>UI `Show forming block profile` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`ShowHistogram`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L131)<br>UI `Draw histogram beside block` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`HistogramWidth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L134)<br>UI `Histogram width (px)` | `80` | `80` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`BuyColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L137)<br>UI `Buy-dominant color` | `87,195,128,255` | `87,195,128,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`SellColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L140)<br>UI `Sell-dominant color` | `238,112,151,255` | `238,112,151,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`ScaleOpacity`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L143)<br>UI `Opacity scaled by abs ratio` | `true` | `true` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMin`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L146)<br>UI `Fill opacity min (%)` | `20` | `20` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMax`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L149)<br>UI `Fill opacity max (%)` | `60` | `60` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`LabelRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L152)<br>UI `Label: delta ratio %` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`LabelDelta`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L155)<br>UI `Label: delta` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L158)<br>UI `Label: volume` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L161)<br>UI `Label: z-score` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L164)<br>UI `Label: HVN/LVN flag` | `true` | **`false`** | CDX menyembunyikan klasifikasi internal yang nonaktif, ChartRenderer L270–272. |
| Delta | [`LabelBlock`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L167)<br>UI `Label: block (1H or 4H)` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`FontSize`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L170)<br>UI `Label font size` | `9` | `9` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`FontColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L173)<br>UI `Label color` | `255,255,255,255` | `255,255,255,255` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`ShowDiagnostics`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L176)<br>UI `Show diagnostics` | `false` | `false` | Korelasi dan label waktu ET hanya untuk diagnosis visual, ChartRenderer L216–233. |
| Delta | [`ShowDevelopingZone`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L179)<br>UI `Show developing zone` | `true` | **`false`** | Preview terpisah dari publikasi final. CDX menghindari Analyze sementara, ProfileTimeline L177–205. |
| Delta | [`AlertOnTouch`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L182)<br>UI `Alert on touch` | `true` | **`false`** | Alert trade live dapat berbeda dari touch bar. CDX memakai alert consumer saja, DeltaProfileIndicator L1000–1037. |
| Delta | [`LogLevels`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L185)<br>UI `Log levels to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`LogTouches`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L188)<br>UI `Log touches to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`CsvFolder`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L191)<br>UI `CSV path` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`EnableRth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L194)<br>UI `Enable RTH` | `true` | `true` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableOvernight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L197)<br>UI `Enable Overnight` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`CashOpen`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L200)<br>UI `Cash open (HH:mm ET)` | `09:30` | `09:30` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashClose`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L203)<br>UI `Cash close (HH:mm ET)` | `16:00` | `16:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`OvernightStart`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L206)<br>UI `Overnight start (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashCalendarOverrides`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L209)<br>UI `Cash calendar overrides` | `""` | `""` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`TextOnRight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L283)<br>UI `Text on the right` | `true` | `true` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`EnableWeekly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L286)<br>UI `Enable Weekly (W)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableMonthly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L289)<br>UI `Enable Monthly (M)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`[Crypto] Enable 24/7 Crypto Sessions`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L292)<br>`EnableCryptoSessions` | `true` | `true` | Blok crypto UTC 24/7 tanpa pengecualian akhir pekan, BlockCalendar L54–74. |
| Delta | [`[Crypto] Sync to Canonical Effective Step`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L295)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Delta | [`[Crypto] Enable Adaptive Dual-Gate (USD + MAD Z)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L298)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Delta | [`[Crypto] Minimum row Z`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L301)<br>`MinRowZ` | `1.6` | `1.6` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Dust floor (USD)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L304)<br>`MinRowNotionalUsd` | `0` | `0` | Revisi dust 0. Floor tersisa k × median baris profil, DeltaProfileEngine L68–70. |
| Delta | [`[Crypto] Median multiplier`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L307)<br>`MedianMultiplier` | `1.6` | `1.6` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Enable Opposing Delta % Filter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L310)<br>`EnableOpposingDelta` | `true` | `true` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |
| Delta | [`[Crypto] Opposing delta fraction`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L313)<br>`OpposingDeltaPctThreshold` | `0.3` | `0.3` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |

[Kembali ke matriks](#matriks)

<a id="t4"></a>
### 8.4 15M · 4H

#### HVN Profile (Qbit port) [CryptoPerp] · 15M_4H

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| HVN | [`Time frame`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L101)<br>`Frame` | `240` 4H | `240` 4H | ID slot dari PeriodChoice. Durasi UTC mengikuti CryptoCalendar L18–49. |
| HVN | [`Profile width (bars)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L118)<br>`WidthBars` | `10` | `10` | Lebar gambar dibatasi juga oleh lebar blok. Proporsi berkurang untuk profil pendek, HvnProfile L903–920. |
| HVN | [`Smoothing passes`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L121)<br>`Smoothing` | `1` | `1` | Rata-rata pusat dan tetangga terisi, sebelum pencarian puncak. POC/VA/LVN tetap mentah, L594–618. |
| HVN | [`HVN min % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L124)<br>`Threshold` | `72` | `72` | Puncak lokal ≥ persentase DisplayMax hasil smoothing. POC mentah selalu masuk, L615–618. |
| HVN | [`Cluster drop-off %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L127)<br>`DropOff` | `82` | `82` | Ambang ekspansi = volume puncak mentah × persentase. Nilai tinggi menghasilkan band lebih ketat, L620–640. |
| HVN | [`Min cluster ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L130)<br>`MinTicks` | `2` | `2` | Padding lebar minimum dalam step. Kekurangan ganjil menambah sisi bawah dahulu, L641–642. |
| HVN | [`Gap tolerance (ticks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L133)<br>`Gap` | `1` | `1` | Merge saat low berikut ≤ high + Gap × step. Satu menjaga lubang satu bucket, dua dapat menjembataninya, L644–655. |
| HVN | [`Touch grace bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L136)<br>`Grace` | `1` | `1` | Sentuh hanya saat indeks > End + Grace. CDX memakai satu bar transisi, L505–555. |
| HVN | [`Extend POC until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L139)<br>`ExtendPoc` | `true` | `true` | Garis POC mengikuti band. Band yang belum pensiun bisa tetap menjadi level bus, L951–954 dan L1158–1166. |
| HVN | [`Max bars back`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L142)<br>`MaxBars` | `1440` | **`672`** | Filter End ≥ LastIndex − MaxBars pada Draw L893. Jendela CDX lebih pendek, lihat §6. |
| HVN | [`Show volume labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L145)<br>`ShowVolumeLabels` | `false` | `false` | Menghitung maksimum dan mengubah alpha. CDX mempertahankan label volume Weekly saja, L894–895 dan L947–959. |
| HVN | [`Min volume filter`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L148)<br>`Filter` | `false` | `false` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`Min volume`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L151)<br>`Minimum` | `0` | `0` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`HVN touch alert`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L154)<br>`TouchAlert` | `false` | `false` | Peringatan bisa dipicu preview sentuhan. CDX memusatkan alert pada consumer, L442–447 dan L513–519. |
| HVN | [`Profile bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L157)<br>`BarColor` | `99,146,218,17` | `99,146,218,17` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L160)<br>`PocBar` | `255,165,0,20` | `255,165,0,20` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Live transparency`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L163)<br>`LiveAlpha` | `10` | `10` | Alpha 0–255 untuk profil live. Tidak terlihat saat ShowDeveloping mati, L917–954. |
| HVN | [`HVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L166)<br>`Fill` | `99,146,218,27` | `99,146,218,27` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L169)<br>`PocFill` | `255,165,0,25` | `255,165,0,25` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`POC line`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L172)<br>`PocLine` | `255,165,0,75` | `255,165,0,75` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Show LVN zones`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L177)<br>`ShowLvn` | `true` | `true` | Mengatur gambar dan izin publikasi LVN, L962 dan L1137–1150. |
| HVN | [`LVN max % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L180)<br>`LvnPercent` | `25` | `25` | Batas = volume POC mentah × persen. CDX memakai 25% di 1H untuk mengurangi lembah dangkal, L808–831. |
| HVN | [`LVN min consecutive ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L183)<br>`LvnMinTicks` | `1` | **`2`** | Deret ≤ batas harus diapit volume lebih tinggi. Dua baris menyaring cekungan tunggal, L814–826. |
| HVN | [`LVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L186)<br>`LvnFill` | `186,103,255,45` | `186,103,255,45` | Ungu menandai lembah. Alpha preview sekitar setengah, L861–862. |
| HVN | [`Extend LVN until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L189)<br>`ExtendLvn` | `true` | `true` | Tampilan mengikuti End atau LastIndex, masa aktif dibatasi secara terpisah, L866–874. |
| HVN | [`Show developing profile`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L234)<br>`ShowDeveloping` | `true` | **`false`** | Build sementara menyalin akumulasi saat live. CDX mematikannya untuk mengurangi beban, L437–461. |
| HVN | [`Extend right (blocks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L237)<br>`ExtendBlocks` | `3` | **`2`** | Batas proyeksi kalender HVN. Satu blok ON/RTH menambah 24 jam, L318–324. Lihat §4.1. |
| HVN | [`Show VAH`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L240)<br>`ShowVah` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Show VAL`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L243)<br>`ShowVal` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Value area %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L246)<br>`ValueAreaPercent` | `70` | `70` | Target akumulasi 70% dari volume positif dengan ekspansi dari POC, L671–805. |
| HVN | [`Extend VAH/VAL until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L249)<br>`ExtendValueArea` | `true` | `true` | Garis VA mengikuti sentuhan atau akhir proyeksi, L1019–1024. |
| HVN | [`Show VAH/VAL labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L252)<br>`ShowValueAreaLabels` | `true` | `true` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`VAH line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L255)<br>`VahColor` | `0,190,240,135` | `0,190,240,135` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAL line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L258)<br>`ValColor` | `255,100,150,135` | `255,100,150,135` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAH/VAL line width`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L261)<br>`ValueAreaLineWidth` | `1` | `1` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`[Crypto] Enable 24/7 Calendar (No Weekend Skip)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L264)<br>`EnableCryptoCalendar` | `true` | `true` | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Session mode`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L267)<br>`CryptoSessionMode` | `0` UtcDaily | `0` UtcDaily | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Enable Canonical Effective Step`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L270)<br>`EnableCanonicalStep` | `true` | `true` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Manual step override (0 = auto)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L273)<br>`ManualStepOverride` | `0` | `0` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Target rows per bar`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L276)<br>`TargetRowsPerBar` | `28` | `28` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Minimum step (bps)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L279)<br>`MinStepBps` | `1` | `1` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Range lookback bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L282)<br>`RangeLookbackBars` | `24` | `24` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Minimum warm-up bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L285)<br>`MinWarmupBars` | `12` | `12` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Enable Integer Bucket Re-Bucketing`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L288)<br>`EnableIntegerBuckets` | `true` | `true` | Pembulatan ke bucket terdekat dengan AwayFromZero, CryptoMath L7–33 dan HvnProfile L569–578. |
| HVN | [`[Crypto] Show Step & Warm-Up HUD`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L291)<br>`ShowStepHud` | `true` | `true` | Satu HUD per periode pada Weekly, 4H atau 1H agar status tidak menumpuk, L434–435 dan L987–991. |

#### Delta Profile [CryptoPerp] · 15M_4H

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Delta | [`Enable4H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L56)<br>UI `Enable 4H` | `true` | `true` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Enable1H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L59)<br>UI `Enable 1H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Anchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L62)<br>UI `Anchor 4H` | `0` Globex 18:00 ET | `0` Globex 18:00 ET | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CustomAnchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L65)<br>UI `Custom anchor (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`BlocksPerComposite`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L68)<br>UI `Blocks per composite` | `1` | `1` | Satu blok mandiri. Weekly dan sesi memaksa kedalaman satu, ProfileTimeline L57–68. |
| Delta | [`MinBlockVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L71)<br>UI `Min block volume` | `0` | `0` | Minimum efektif 0 saat DualGate aktif, ProfileTimeline L132–145. |
| Delta | [`RowSizeTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L74)<br>UI `Row size (ticks)` | `4` | `4` | SyncStep memakai pusat bucket dan stride grid dalam tick native, DeltaProfileEngine L26–59. |
| Delta | [`Mode`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L77)<br>UI `Selection mode` | `1` B: RatioWithFloor | `1` B: RatioWithFloor | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`RawDeltaPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L80)<br>UI `Raw delta (% of max abs delta)` | `50` | `50` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MinAbsRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L83)<br>UI `Min abs delta ratio` | `0.3` | `0.3` | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`FloorType`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L86)<br>UI `Volume floor type` | `0` PctOfMaxVolume | `0` PctOfMaxVolume | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`FloorValue`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L89)<br>UI `Volume floor value` | `15` | `15` | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`UseZFilter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L92)<br>UI `Use z filter` | `false` | `false` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`MinAbsZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L95)<br>UI `Min abs z` | `2` | `2` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`UseTopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L98)<br>UI `Use top K` | `true` | `true` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`TopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L101)<br>UI `Top K` | `3` | **`2`** | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`RandomSeed`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L104)<br>UI `Control random seed` | `12345` | `12345` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MergeAdjacentRows`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L107)<br>UI `Merge adjacent rows` | `true` | `true` | Gabungkan indeks dengan selisih satu stride. Waspadai doji berlainan tanda, DeltaProfileEngine L98–117. |
| Delta | [`ComputeHvnLvn`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L110)<br>UI `Compute HVN/LVN` | `true` | **`false`** | CDX memaksa klasifikasi netral agar Delta tidak memberi bukti LVN sendiri, DeltaProfileEngine L132–146. |
| Delta | [`HvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L113)<br>UI `HVN threshold (% of max volume)` | `70` | `70` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`LvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L116)<br>UI `LVN threshold (% of max volume)` | `25` | `25` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`OnlyOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L119)<br>UI `Show only HVN/LVN overlap` | `false` | `false` | False mempertahankan Delta netral, sangat penting saat classifier mati. DeltaProfileIndicator L964–968. |
| Delta | [`ToleranceTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L122)<br>UI `Touch tolerance (ticks)` | `2` | `2` | Dua tick native untuk buku zona dan trade live, DeltaProfileIndicator L960 dan L1022. |
| Delta | [`ExtendBlocks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L125)<br>UI `Extend right (blocks)` | `3` | **`2`** | ON/RTH memakai 8/16 jam tambahan tetap. Pada 4H dan 1H CDX memperpendek proyeksi, BlockCalendar L100–107. |
| Delta | [`ShowForming`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L128)<br>UI `Show forming block profile` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`ShowHistogram`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L131)<br>UI `Draw histogram beside block` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`HistogramWidth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L134)<br>UI `Histogram width (px)` | `80` | `80` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`BuyColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L137)<br>UI `Buy-dominant color` | `46,167,144,255` | `46,167,144,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`SellColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L140)<br>UI `Sell-dominant color` | `220,97,96,255` | `220,97,96,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`ScaleOpacity`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L143)<br>UI `Opacity scaled by abs ratio` | `true` | `true` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMin`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L146)<br>UI `Fill opacity min (%)` | `20` | `20` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMax`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L149)<br>UI `Fill opacity max (%)` | `60` | `60` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`LabelRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L152)<br>UI `Label: delta ratio %` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`LabelDelta`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L155)<br>UI `Label: delta` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L158)<br>UI `Label: volume` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L161)<br>UI `Label: z-score` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L164)<br>UI `Label: HVN/LVN flag` | `true` | **`false`** | CDX menyembunyikan klasifikasi internal yang nonaktif, ChartRenderer L270–272. |
| Delta | [`LabelBlock`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L167)<br>UI `Label: block (1H or 4H)` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`FontSize`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L170)<br>UI `Label font size` | `9` | `9` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`FontColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L173)<br>UI `Label color` | `255,255,255,255` | `255,255,255,255` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`ShowDiagnostics`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L176)<br>UI `Show diagnostics` | `false` | `false` | Korelasi dan label waktu ET hanya untuk diagnosis visual, ChartRenderer L216–233. |
| Delta | [`ShowDevelopingZone`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L179)<br>UI `Show developing zone` | `true` | **`false`** | Preview terpisah dari publikasi final. CDX menghindari Analyze sementara, ProfileTimeline L177–205. |
| Delta | [`AlertOnTouch`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L182)<br>UI `Alert on touch` | `true` | **`false`** | Alert trade live dapat berbeda dari touch bar. CDX memakai alert consumer saja, DeltaProfileIndicator L1000–1037. |
| Delta | [`LogLevels`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L185)<br>UI `Log levels to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`LogTouches`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L188)<br>UI `Log touches to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`CsvFolder`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L191)<br>UI `CSV path` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`EnableRth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L194)<br>UI `Enable RTH` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableOvernight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L197)<br>UI `Enable Overnight` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`CashOpen`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L200)<br>UI `Cash open (HH:mm ET)` | `09:30` | `09:30` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashClose`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L203)<br>UI `Cash close (HH:mm ET)` | `16:00` | `16:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`OvernightStart`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L206)<br>UI `Overnight start (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashCalendarOverrides`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L209)<br>UI `Cash calendar overrides` | `""` | `""` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`TextOnRight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L283)<br>UI `Text on the right` | `true` | `true` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`EnableWeekly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L286)<br>UI `Enable Weekly (W)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableMonthly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L289)<br>UI `Enable Monthly (M)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`[Crypto] Enable 24/7 Crypto Sessions`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L292)<br>`EnableCryptoSessions` | `true` | `true` | Blok crypto UTC 24/7 tanpa pengecualian akhir pekan, BlockCalendar L54–74. |
| Delta | [`[Crypto] Sync to Canonical Effective Step`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L295)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Delta | [`[Crypto] Enable Adaptive Dual-Gate (USD + MAD Z)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L298)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Delta | [`[Crypto] Minimum row Z`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L301)<br>`MinRowZ` | `1.6` | **`1.5`** | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Dust floor (USD)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L304)<br>`MinRowNotionalUsd` | `0` | `0` | Revisi dust 0. Floor tersisa k × median baris profil, DeltaProfileEngine L68–70. |
| Delta | [`[Crypto] Median multiplier`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L307)<br>`MedianMultiplier` | `1.6` | **`1.5`** | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Enable Opposing Delta % Filter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L310)<br>`EnableOpposingDelta` | `true` | `true` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |
| Delta | [`[Crypto] Opposing delta fraction`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L313)<br>`OpposingDeltaPctThreshold` | `0.3` | `0.3` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |

[Kembali ke matriks](#matriks)

<a id="t5"></a>
### 8.5 5M · 1H

#### HVN Profile (Qbit port) [CryptoPerp] · 5M_1H

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| HVN | [`Time frame`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L101)<br>`Frame` | `60` 1H | `60` 1H | ID slot dari PeriodChoice. Durasi UTC mengikuti CryptoCalendar L18–49. |
| HVN | [`Profile width (bars)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L118)<br>`WidthBars` | `8` | `8` | Lebar gambar dibatasi juga oleh lebar blok. Proporsi berkurang untuk profil pendek, HvnProfile L903–920. |
| HVN | [`Smoothing passes`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L121)<br>`Smoothing` | `0` | `0` | Rata-rata pusat dan tetangga terisi, sebelum pencarian puncak. POC/VA/LVN tetap mentah, L594–618. |
| HVN | [`HVN min % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L124)<br>`Threshold` | `75` | `75` | Puncak lokal ≥ persentase DisplayMax hasil smoothing. POC mentah selalu masuk, L615–618. |
| HVN | [`Cluster drop-off %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L127)<br>`DropOff` | `85` | `85` | Ambang ekspansi = volume puncak mentah × persentase. Nilai tinggi menghasilkan band lebih ketat, L620–640. |
| HVN | [`Min cluster ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L130)<br>`MinTicks` | `2` | `2` | Padding lebar minimum dalam step. Kekurangan ganjil menambah sisi bawah dahulu, L641–642. |
| HVN | [`Gap tolerance (ticks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L133)<br>`Gap` | `1` | `1` | Merge saat low berikut ≤ high + Gap × step. Satu menjaga lubang satu bucket, dua dapat menjembataninya, L644–655. |
| HVN | [`Touch grace bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L136)<br>`Grace` | `1` | `1` | Sentuh hanya saat indeks > End + Grace. CDX memakai satu bar transisi, L505–555. |
| HVN | [`Extend POC until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L139)<br>`ExtendPoc` | `true` | `true` | Garis POC mengikuti band. Band yang belum pensiun bisa tetap menjadi level bus, L951–954 dan L1158–1166. |
| HVN | [`Max bars back`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L142)<br>`MaxBars` | `1152` | **`576`** | Filter End ≥ LastIndex − MaxBars pada Draw L893. Jendela CDX lebih pendek, lihat §6. |
| HVN | [`Show volume labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L145)<br>`ShowVolumeLabels` | `false` | `false` | Menghitung maksimum dan mengubah alpha. CDX mempertahankan label volume Weekly saja, L894–895 dan L947–959. |
| HVN | [`Min volume filter`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L148)<br>`Filter` | `false` | `false` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`Min volume`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L151)<br>`Minimum` | `0` | `0` | Tanpa ambang volume absolut pada gambar maupun bus, L925 dan L1154. |
| HVN | [`HVN touch alert`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L154)<br>`TouchAlert` | `false` | `false` | Peringatan bisa dipicu preview sentuhan. CDX memusatkan alert pada consumer, L442–447 dan L513–519. |
| HVN | [`Profile bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L157)<br>`BarColor` | `136,168,191,14` | `136,168,191,14` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC bar color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L160)<br>`PocBar` | `255,165,0,16` | `255,165,0,16` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Live transparency`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L163)<br>`LiveAlpha` | `5` | `5` | Alpha 0–255 untuk profil live. Tidak terlihat saat ShowDeveloping mati, L917–954. |
| HVN | [`HVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L166)<br>`Fill` | `136,168,191,22` | `136,168,191,22` | Warna struktur per profil dalam RGBA. Alpha band dapat dihitung ulang saat label volume aktif, L916–949. |
| HVN | [`POC fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L169)<br>`PocFill` | `255,165,0,20` | `255,165,0,20` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`POC line`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L172)<br>`PocLine` | `255,165,0,55` | `255,165,0,55` | Nuansa emas. Histogram memakai puncak smoothed, garis mengikuti POC mentah, L916–954. |
| HVN | [`Show LVN zones`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L177)<br>`ShowLvn` | `true` | `true` | Mengatur gambar dan izin publikasi LVN, L962 dan L1137–1150. |
| HVN | [`LVN max % of POC`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L180)<br>`LvnPercent` | `28` | **`25`** | Batas = volume POC mentah × persen. CDX memakai 25% di 1H untuk mengurangi lembah dangkal, L808–831. |
| HVN | [`LVN min consecutive ticks`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L183)<br>`LvnMinTicks` | `1` | **`2`** | Deret ≤ batas harus diapit volume lebih tinggi. Dua baris menyaring cekungan tunggal, L814–826. |
| HVN | [`LVN fill`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L186)<br>`LvnFill` | `186,103,255,38` | `186,103,255,38` | Ungu menandai lembah. Alpha preview sekitar setengah, L861–862. |
| HVN | [`Extend LVN until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L189)<br>`ExtendLvn` | `true` | `true` | Tampilan mengikuti End atau LastIndex, masa aktif dibatasi secara terpisah, L866–874. |
| HVN | [`Show developing profile`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L234)<br>`ShowDeveloping` | `false` | `false` | Build sementara menyalin akumulasi saat live. CDX mematikannya untuk mengurangi beban, L437–461. |
| HVN | [`Extend right (blocks)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L237)<br>`ExtendBlocks` | `4` | **`3`** | Batas proyeksi kalender HVN. Satu blok ON/RTH menambah 24 jam, L318–324. Lihat §4.1. |
| HVN | [`Show VAH`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L240)<br>`ShowVah` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Show VAL`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L243)<br>`ShowVal` | `true` | `true` | Mengizinkan edge value area masuk bus dan layar, L1000–1014 dan L1169–1206. |
| HVN | [`Value area %`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L246)<br>`ValueAreaPercent` | `70` | `70` | Target akumulasi 70% dari volume positif dengan ekspansi dari POC, L671–805. |
| HVN | [`Extend VAH/VAL until touched`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L249)<br>`ExtendValueArea` | `true` | `true` | Garis VA mengikuti sentuhan atau akhir proyeksi, L1019–1024. |
| HVN | [`Show VAH/VAL labels`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L252)<br>`ShowValueAreaLabels` | `false` | `false` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`VAH line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L255)<br>`VahColor` | `0,180,230,100` | `0,180,230,100` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAL line color`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L258)<br>`ValColor` | `230,100,150,100` | `230,100,150,100` | VAH sian, VAL merah muda. Alpha garis final disesuaikan antarprofil, L1034–1047. |
| HVN | [`VAH/VAL line width`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L261)<br>`ValueAreaLineWidth` | `1` | `1` | Hierarki visual menurut horizon. Teks hanya pada profil final yang cukup lebar, L1038–1060. |
| HVN | [`[Crypto] Enable 24/7 Calendar (No Weekend Skip)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L264)<br>`EnableCryptoCalendar` | `true` | `true` | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Session mode`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L267)<br>`CryptoSessionMode` | `0` UtcDaily | `0` UtcDaily | Kalender 24/7 dengan pergantian hari UTC dan Weekly Senin, CanonicalEffectiveStep L10–49. |
| HVN | [`[Crypto] Enable Canonical Effective Step`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L270)<br>`EnableCanonicalStep` | `true` | `true` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Manual step override (0 = auto)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L273)<br>`ManualStepOverride` | `0` | `0` | Mode otomatis memublikasikan step per periode chart, HvnProfile L481–493. |
| HVN | [`[Crypto] Target rows per bar`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L276)<br>`TargetRowsPerBar` | `28` | `28` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Minimum step (bps)`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L279)<br>`MinStepBps` | `1` | `1` | Raw terkunci = max(median range / 28, close × 0,0001), lalu Snap. Lihat §2.2. |
| HVN | [`[Crypto] Range lookback bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L282)<br>`RangeLookbackBars` | `24` | `24` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Minimum warm-up bars`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L285)<br>`MinWarmupBars` | `12` | `12` | Sama dengan fallback StepReader. Window bergulir dan lock awal atau rollover, CanonicalEffectiveStep L77–96. |
| HVN | [`[Crypto] Enable Integer Bucket Re-Bucketing`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L288)<br>`EnableIntegerBuckets` | `true` | `true` | Pembulatan ke bucket terdekat dengan AwayFromZero, CryptoMath L7–33 dan HvnProfile L569–578. |
| HVN | [`[Crypto] Show Step & Warm-Up HUD`](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs#L291)<br>`ShowStepHud` | `true` | `true` | Satu HUD per periode pada Weekly, 4H atau 1H agar status tidak menumpuk, L434–435 dan L987–991. |

#### Delta Profile [CryptoPerp] · 5M_1H

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Delta | [`Enable4H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L56)<br>UI `Enable 4H` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Enable1H`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L59)<br>UI `Enable 1H` | `true` | `true` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`Anchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L62)<br>UI `Anchor 4H` | `0` Globex 18:00 ET | `0` Globex 18:00 ET | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CustomAnchor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L65)<br>UI `Custom anchor (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`BlocksPerComposite`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L68)<br>UI `Blocks per composite` | `1` | `1` | Satu blok mandiri. Weekly dan sesi memaksa kedalaman satu, ProfileTimeline L57–68. |
| Delta | [`MinBlockVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L71)<br>UI `Min block volume` | `0` | `0` | Minimum efektif 0 saat DualGate aktif, ProfileTimeline L132–145. |
| Delta | [`RowSizeTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L74)<br>UI `Row size (ticks)` | `4` | `4` | SyncStep memakai pusat bucket dan stride grid dalam tick native, DeltaProfileEngine L26–59. |
| Delta | [`Mode`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L77)<br>UI `Selection mode` | `1` B: RatioWithFloor | `1` B: RatioWithFloor | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`RawDeltaPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L80)<br>UI `Raw delta (% of max abs delta)` | `50` | `50` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MinAbsRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L83)<br>UI `Min abs delta ratio` | `0.3` | `0.3` | Mode rasio. \|Δ\|/V ≥ 0,30 setara 65% volume dominan, DeltaProfileEngine L82–98. |
| Delta | [`FloorType`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L86)<br>UI `Volume floor type` | `0` PctOfMaxVolume | `0` PctOfMaxVolume | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`FloorValue`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L89)<br>UI `Volume floor value` | `15` | `15` | Floor volume lama dilewati DualGate. Memilih None dapat mengaktifkan z lama, ProfileSettings L58–74. |
| Delta | [`UseZFilter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L92)<br>UI `Use z filter` | `false` | `false` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`MinAbsZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L95)<br>UI `Min abs z` | `2` | `2` | Z lama = Δ/√V. Dinonaktifkan untuk memisahkannya dari Z notional, SideVolume L23–31. |
| Delta | [`UseTopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L98)<br>UI `Use top K` | `true` | `true` | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`TopK`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L101)<br>UI `Top K` | `3` | **`2`** | Ambil K baris sebelum merge menurut \|r\|, V, harga. CDX membatasi dua untuk blok cepat, DeltaProfileEngine L121–130. |
| Delta | [`RandomSeed`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L104)<br>UI `Control random seed` | `12345` | `12345` | Masukan jalur A atau C yang tidak dipakai di Mode B, DeltaProfileEngine L82–98. |
| Delta | [`MergeAdjacentRows`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L107)<br>UI `Merge adjacent rows` | `true` | `true` | Gabungkan indeks dengan selisih satu stride. Waspadai doji berlainan tanda, DeltaProfileEngine L98–117. |
| Delta | [`ComputeHvnLvn`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L110)<br>UI `Compute HVN/LVN` | `true` | **`false`** | CDX memaksa klasifikasi netral agar Delta tidak memberi bukti LVN sendiri, DeltaProfileEngine L132–146. |
| Delta | [`HvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L113)<br>UI `HVN threshold (% of max volume)` | `70` | `70` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`LvnPct`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L116)<br>UI `LVN threshold (% of max volume)` | `25` | `25` | Persen dari V maksimum untuk baris wakil. Hanya berlaku bila classifier internal aktif, DeltaProfileEngine L110–146. |
| Delta | [`OnlyOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L119)<br>UI `Show only HVN/LVN overlap` | `false` | `false` | False mempertahankan Delta netral, sangat penting saat classifier mati. DeltaProfileIndicator L964–968. |
| Delta | [`ToleranceTicks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L122)<br>UI `Touch tolerance (ticks)` | `2` | `2` | Dua tick native untuk buku zona dan trade live, DeltaProfileIndicator L960 dan L1022. |
| Delta | [`ExtendBlocks`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L125)<br>UI `Extend right (blocks)` | `4` | **`3`** | ON/RTH memakai 8/16 jam tambahan tetap. Pada 4H dan 1H CDX memperpendek proyeksi, BlockCalendar L100–107. |
| Delta | [`ShowForming`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L128)<br>UI `Show forming block profile` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`ShowHistogram`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L131)<br>UI `Draw histogram beside block` | `false` | `false` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`HistogramWidth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L134)<br>UI `Histogram width (px)` | `80` | `80` | Histogram dimatikan untuk menghindari duplikasi visual. Lebar hanya berlaku jika digambar, ChartRenderer L60–66 dan L94–96. |
| Delta | [`BuyColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L137)<br>UI `Buy-dominant color` | `90,159,132,255` | `90,159,132,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`SellColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L140)<br>UI `Sell-dominant color` | `196,103,119,255` | `196,103,119,255` | RGBA sesuai arah Delta dan profil. Fill final memakai alpha hasil ScaleOpacity, ChartRenderer L125–128. |
| Delta | [`ScaleOpacity`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L143)<br>UI `Opacity scaled by abs ratio` | `true` | `true` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMin`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L146)<br>UI `Fill opacity min (%)` | `18` | `18` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`OpacityMax`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L149)<br>UI `Fill opacity max (%)` | `55` | `55` | Opasitas (%) = min + (max − min) × \|r\|. Profil cepat lebih transparan, ChartRenderer L127–128. |
| Delta | [`LabelRatio`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L152)<br>UI `Label: delta ratio %` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`LabelDelta`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L155)<br>UI `Label: delta` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelVolume`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L158)<br>UI `Label: volume` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelZ`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L161)<br>UI `Label: z-score` | `false` | `false` | Mengurangi teks. Label Z memakai Δ/√V, terpisah dari Z robust, ChartRenderer L258–269. |
| Delta | [`LabelOverlap`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L164)<br>UI `Label: HVN/LVN flag` | `true` | **`false`** | CDX menyembunyikan klasifikasi internal yang nonaktif, ChartRenderer L270–272. |
| Delta | [`LabelBlock`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L167)<br>UI `Label: block (1H or 4H)` | `true` | `true` | Identifikasi arah relatif dan horizon blok pada layar, ChartRenderer L242–257. |
| Delta | [`FontSize`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L170)<br>UI `Label font size` | `8` | `8` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`FontColor`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L173)<br>UI `Label color` | `255,255,255,255` | `255,255,255,255` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`ShowDiagnostics`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L176)<br>UI `Show diagnostics` | `false` | `false` | Korelasi dan label waktu ET hanya untuk diagnosis visual, ChartRenderer L216–233. |
| Delta | [`ShowDevelopingZone`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L179)<br>UI `Show developing zone` | `true` | **`false`** | Preview terpisah dari publikasi final. CDX menghindari Analyze sementara, ProfileTimeline L177–205. |
| Delta | [`AlertOnTouch`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L182)<br>UI `Alert on touch` | `false` | `false` | Alert trade live dapat berbeda dari touch bar. CDX memakai alert consumer saja, DeltaProfileIndicator L1000–1037. |
| Delta | [`LogLevels`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L185)<br>UI `Log levels to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`LogTouches`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L188)<br>UI `Log touches to CSV` | `false` | `false` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`CsvFolder`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L191)<br>UI `CSV path` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | `C:\Users\User\OneDrive\Documents\Quantower\DeltaProfile_Crypto` | Perekaman mati. Lokasi SEED hanya digunakan bila logging diaktifkan, DeltaProfileIndicator L1023–1049. |
| Delta | [`EnableRth`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L194)<br>UI `Enable RTH` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableOvernight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L197)<br>UI `Enable Overnight` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`CashOpen`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L200)<br>UI `Cash open (HH:mm ET)` | `09:30` | `09:30` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashClose`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L203)<br>UI `Cash close (HH:mm ET)` | `16:00` | `16:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`OvernightStart`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L206)<br>UI `Overnight start (HH:mm ET)` | `18:00` | `18:00` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`CashCalendarOverrides`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L209)<br>UI `Cash calendar overrides` | `""` | `""` | Nilai SEED jalur kalender lama. Crypto memakai UtcDaily di BlockCalendar L54–74. |
| Delta | [`TextOnRight`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L283)<br>UI `Text on the right` | `true` | `true` | Label di kanan dengan penggeseran bila ruang sempit, ZoneLabelRenderer L6–22. |
| Delta | [`EnableWeekly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L286)<br>UI `Enable Weekly (W)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`EnableMonthly`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L289)<br>UI `Enable Monthly (M)` | `false` | `false` | Tepat satu timeline per file. Menghindari publikasi profil sama dari dua instance, DeltaProfileIndicator L683–712. |
| Delta | [`[Crypto] Enable 24/7 Crypto Sessions`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L292)<br>`EnableCryptoSessions` | `true` | `true` | Blok crypto UTC 24/7 tanpa pengecualian akhir pekan, BlockCalendar L54–74. |
| Delta | [`[Crypto] Sync to Canonical Effective Step`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L295)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Delta | [`[Crypto] Enable Adaptive Dual-Gate (USD + MAD Z)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L298)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Delta | [`[Crypto] Minimum row Z`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L301)<br>`MinRowZ` | `1.5` | `1.5` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Dust floor (USD)`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L304)<br>`MinRowNotionalUsd` | `0` | `0` | Revisi dust 0. Floor tersisa k × median baris profil, DeltaProfileEngine L68–70. |
| Delta | [`[Crypto] Median multiplier`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L307)<br>`MedianMultiplier` | `1.5` | `1.5` | Uji Z dan k berdasarkan baris blok terdahulu. 4H CDX turun ke 1,50 sebelum Top 2, lihat §2 dan §4.2. |
| Delta | [`[Crypto] Enable Opposing Delta % Filter`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L310)<br>`EnableOpposingDelta` | `true` | `true` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |
| Delta | [`[Crypto] Opposing delta fraction`](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs#L313)<br>`OpposingDeltaPctThreshold` | `0.3` | `0.3` | Wajib \|r\| ≥ 0,30 dan move × Δ < 0 kecuali move nol, DeltaProfileEngine L71–73. |

[Kembali ke matriks](#matriks)

<a id="t6"></a>
### 8.6 5M · Eksekusi

#### Imbalance Levels (Qbit port) [CryptoPerp] · 5M

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Imbalance | [`Min imbalance ratio (%)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L13)<br>`Ratio` | `450` | `450` | Dominan > 4,5 × lawan secara ketat. Nilai tepat 4,5 gagal, ImbalanceLevelsEngine L660–688. |
| Imbalance | [`Min stack range`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L16)<br>`Stack` | `3` | `3` | N diagonal memerlukan minimal N+1 bucket rapat. CDX 30s memakai dua dengan Z lebih tinggi, L716–743. |
| Imbalance | [`Min volume`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L19)<br>`MinVolume` | `0` | `0` | Jalur Dual melewati batas volume lama, L717. |
| Imbalance | [`Ignore zero values`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L22)<br>`IgnoreZeros` | `false` | `false` | Guard aktif menolak denominator nol walau IgnoreZeros mati, L684–688. |
| Imbalance | [`Touch alert`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L25)<br>`TouchAlert` | `false` | `false` | Menghindari alert intrabar saat sentuh. Pembentukan level tetap di bar tutup, ImbalanceLevels L196–218. |
| Imbalance | [`Min row Z-score (0 = legacy)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L28)<br>`MinRowZ` | `1.5` | `1.5` | Notional baris dominan diuji per diagonal. CDX 30s mengimbangi stack pendek, §5.1. |
| Imbalance | [`Max gap ticks`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L31)<br>`MaxGapTicks` | `0` | `0` | Dengan sync, hanya jarak satu bucket. MaxGapTicks lama tidak digunakan, ImbalanceLevelsEngine L666–678. |
| Imbalance | [`Scale opacity by strength`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L34)<br>`ScaleOpacityByStrength` | `true` | `true` | Kekuatan = 0,40 rasio + 0,35 volume relatif + 0,25 Z setelah normalisasi, L838–854. |
| Imbalance | [`Extreme Z-score threshold (0 = off)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L37)<br>`ExtremeZThreshold` | `3.5` | `3.5` | Hanya label EXT dan border aktif jika minimum Z stack > ambang, L799–810 dan ImbalanceLevels L445–452. |
| Imbalance | [`Show intrabar preview`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L40)<br>`ShowIntrabarPreview` | `false` | `false` | Tanpa kandidat sementara. Histori diterbitkan hanya saat tutup, ImbalanceLevels L215–218. |
| Imbalance | [`Require armed (anti-zombie)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L43)<br>`RequireArmed` | `true` | `true` | Perlu bar terpisah sepenuhnya dari zona sebelum armed, ImbalanceLevelsEngine L255–277 dan L818–830. |
| Imbalance | [`Bus touch grace bars`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L46)<br>`BusTouchGraceBars` | `3` | **`1`** | Produsen mempertahankan touched hingga selisih indeks > g. Jendela CDX lebih pendek, L243–250. |
| Imbalance | [`Max zone age bars (0 = unlimited)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L49)<br>`MaxAgeBars` | `144` | **`96`** | Expiry saat usia > batas, sentuh armed didahulukan. CDX membatasi 8 jam atau 1 jam, L281–308 dan L813–816. |
| Imbalance | [`Log stacks to CSV (shadow)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L52)<br>`LogStacksCsv` | `false` | `false` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`CSV folder (empty = default)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L55)<br>`CsvFolder` | `""` | `""` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`CSV outcome bars (MFE/MAE)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L58)<br>`CsvOutcomeBars` | `12` | `12` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`[Crypto] Sync to Canonical Effective Step`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L61)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Imbalance | [`[Crypto] Max gap steps`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L64)<br>`MaxGapSteps` | `0` | `0` | Dengan sync, hanya jarak satu bucket. MaxGapTicks lama tidak digunakan, ImbalanceLevelsEngine L666–678. |
| Imbalance | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L67)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Imbalance | [`[Crypto] Enable Adaptive Dual-Gate (USD + Median)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L70)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Imbalance | [`[Crypto] Dust floor (USD)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L73)<br>`DustFloorUsd` | `0` | `0` | Revisi 0 menghapus floor USD absolut. Median dan Z tetap aktif, §2.1. |
| Imbalance | [`[Crypto] Median multiplier`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L76)<br>`MedianMultiplier` | `1.5` | `1.5` | Notional baris dominan diuji per diagonal. CDX 30s mengimbangi stack pendek, §5.1. |
| Imbalance | [`[Crypto] Enable Zero-Denominator Guard`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L79)<br>`EnableZeroGuard` | `true` | `true` | Guard aktif menolak denominator nol walau IgnoreZeros mati, L684–688. |

#### Absorption Markers [CryptoPerp] · 5M

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Markers | [`Bid color`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L14)<br>`BidColor` | `41,206,137,255` | `41,206,137,255` | Bid dekat low hijau dan Ask dekat high merah. Konsisten dengan seri SEED dan MarkerPainter L81–86. |
| Markers | [`Ask color`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L17)<br>`AskColor` | `240,91,98,255` | `240,91,98,255` | Bid dekat low hijau dan Ask dekat high merah. Konsisten dengan seri SEED dan MarkerPainter L81–86. |
| Markers | [`Marker length (px)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L20)<br>`MarkerLength` | `11` | `11` | Ukuran dasar piksel dari SEED. Diameter akhir dibatasi lebar bar, MarkerPainter L66–80 dan L201–227. |
| Markers | [`Medium marker \|delta\|`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L23)<br>`MediumDelta` | `250` | `250` | Ambang absolut cadangan saat threshold relatif belum positif, AbsorptionSettings L29–44. |
| Markers | [`Thick marker \|delta\|`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L26)<br>`ThickDelta` | `500` | `500` | Ambang absolut cadangan saat threshold relatif belum positif, AbsorptionSettings L29–44. |
| Markers | [`Show details on hover`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L29)<br>`ShowHover` | `true` | `true` | Detail saat hover. Diagnostik rutin mati untuk mengurangi teks, MarkerPainter L160–174. |
| Markers | [`Show baseline diagnostics`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L32)<br>`ShowDiagnostics` | `false` | `false` | Detail saat hover. Diagnostik rutin mati untuk mengurangi teks, MarkerPainter L160–174. |
| Markers | [`Bubble diameter (px)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L35)<br>`BubbleDiameter` | `15` | `15` | Ukuran dasar piksel dari SEED. Diameter akhir dibatasi lebar bar, MarkerPainter L66–80 dan L201–227. |
| Markers | [`Scale bubbles to session threshold`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L38)<br>`ScaleBubbleToThreshold` | `true` | `true` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Baseline sessions`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L41)<br>`BaselineSessions` | `14` | **`7`** | Sesi bersampel sebelumnya menentukan median range dan skala. CDX memakai satu pekan, AbsorptionEngine L51–71. |
| Markers | [`Minimum samples per side`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L44)<br>`MinimumSamples` | `60` | `60` | Dual melewati syarat jumlah minimum dan ambang persentil. P90 masih mengatur ukuran, AbsorptionEngine L94–101 dan L177–184. |
| Markers | [`Local delta percentile`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L47)<br>`DeltaPercentile` | `90` | `90` | Dual melewati syarat jumlah minimum dan ambang persentil. P90 masih mengatur ukuran, AbsorptionEngine L94–101 dan L177–184. |
| Markers | [`Maximum range (% of session median)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L50)<br>`MaximumRangePercent` | `75` | `75` | Grinding bila range ≤ 0,75 × median range, AbsorptionEngine L164. |
| Markers | [`Minimum local dominance (%)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L53)<br>`MinimumDominancePercent` | `25` | `25` | \|Δ band\| / V band. CDX 30s menuntut sisi dominan 65%, AbsorptionEngine L177–182. |
| Markers | [`Extreme band width (ticks)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L56)<br>`BandTicks` | `10` | `10` | Lebar dalam tick native, dibatasi separuh posisi range. CDX 30s mempersempit ekstrem, FootprintBuilder L27–33. |
| Markers | [`Allow wick-snapback absorption`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L59)<br>`AllowWickSnapback` | `true` | `true` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Max snapback body (% of median range)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L62)<br>`MaxSnapbackBodyPercent` | `45` | `45` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Min snapback close (%)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L65)<br>`MinSnapbackClosePercent` | `65` | `65` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Use relative sizing`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L68)<br>`UseRelativeSizing` | `true` | `true` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Medium threshold multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L71)<br>`MediumThresholdMultiplier` | `1.5` | `1.5` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Thick threshold multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L74)<br>`ThickThresholdMultiplier` | `2.2` | `2.2` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Restrict to 30s/1m timeframes`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L77)<br>`RestrictToDefaultTimeframes` | `false` | `false` | False mengizinkan 5M dan 30s pada bar waktu intraday, AbsorptionMarkersIndicator L572–582. |
| Markers | [`Enable live alerts`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L80)<br>`EnableAlert` | `true` | `true` | Alert marker setelah close dan initial load. Alert outcome diserahkan ke Heavy, AbsorptionMarkersIndicator L471–477 dan L516–520. |
| Markers | [`Enable level confluence`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L83)<br>`EnableLevelConfluence` | `true` | `true` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Confluence tolerance (ticks)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L86)<br>`ConfluenceToleranceTicks` | `2` | `2` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`Out-of-zone display mode`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L89)<br>`OutOfZoneMode` | `2` Hide Out-of-Zone | `2` Hide Out-of-Zone | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Out-of-zone alpha`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L100)<br>`OutOfZoneAlpha` | `70` | `70` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Highlight first-touch A+`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L103)<br>`HighlightFirstTouchAPlus` | `true` | `true` | Sorotan emas mengikuti tier A+ saat sinyal belum failed. Lihat §3.3. |
| Markers | [`Track outcome bars (0 = off)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L106)<br>`TrackOutcomeBars` | `3` | `3` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Markers | [`Show failed absorption`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L109)<br>`ShowFailedAbsorption` | `true` | `true` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Markers | [`Alert on outcome`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L112)<br>`AlertOnOutcome` | `false` | `false` | Alert marker setelah close dan initial load. Alert outcome diserahkan ke Heavy, AbsorptionMarkersIndicator L471–477 dan L516–520. |
| Markers | [`[Crypto] Enable 24/7 Crypto Sessions`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L115)<br>`EnableCryptoSessions` | `true` | `true` | Tanggal UTC dalam satu kelompok sesi untuk seluruh hari, Session L23–25. |
| Markers | [`[Crypto] Enable Step-Normalized Bus Proximity`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L118)<br>`EnableStepProximity` | `true` | `true` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`[Crypto] Touch tolerance (steps)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L121)<br>`TouchToleranceSteps` | `1.5` | **`1`** | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`[Crypto] Require Armed Key Level (Bus Gate)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L124)<br>`RequireArmedKeyLevel` | `true` | `true` | Wajib InZone atau A+, AbsorptionMarkersIndicator L459–469 dan BusHistory L162–163. |
| Markers | [`[Crypto] Bus touch grace bars`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L127)<br>`BusTouchGraceBars` | `2` | **`1`** | Memori consumer inklusif pada bar sentuh ditambah g bar. CDX memangkas waktu tambahan separuh, BusHistory L142–159. |
| Markers | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L130)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Markers | [`[Crypto] Minimum bar Z`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L133)<br>`MinBarZ` | `1.5` | `1.5` | Dua tes untuk bar dan anchor. CDX melonggarkan keduanya di 30s sambil memperketat arah, AbsorptionEngine L17–23. |
| Markers | [`[Crypto] Enable Adaptive Dual-Gate (USD Notional)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L136)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Markers | [`[Crypto] Bar dust floor (USD)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L139)<br>`BarDustFloorUsd` | `0` | `0` | Kedua floor absolut nol. Median bar dan median anchor terpisah, AbsorptionEngine L9–23. |
| Markers | [`[Crypto] Zone dust floor (USD)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L142)<br>`ZoneDustFloorUsd` | `0` | `0` | Kedua floor absolut nol. Median bar dan median anchor terpisah, AbsorptionEngine L9–23. |
| Markers | [`[Crypto] Median multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L145)<br>`MedianMultiplier` | `1.5` | `1.5` | Dua tes untuk bar dan anchor. CDX melonggarkan keduanya di 30s sambil memperketat arah, AbsorptionEngine L17–23. |
| Markers | [`[Crypto] Enable Min Wick Ratio Filter`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L148)<br>`EnableMinWickRatio` | `true` | `true` | Wick sisi sinyal minimal 30% range aktual, CandleFootprint L45–50. |
| Markers | [`[Crypto] Minimum wick ratio`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L151)<br>`MinWickRatio` | `0.3` | `0.3` | Wick sisi sinyal minimal 30% range aktual, CandleFootprint L45–50. |

#### Heavy Absorption (Qbit port) [CryptoPerp] · 5M

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Heavy | [`Lookback period`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L36)<br>`Lookback` | `100` | **`24`** | Kapasitas antrean sampel sisi lama. RobustZ memakai antrean 512 baris terpisah, HeavyAbsorptionEngine L73–117. |
| Heavy | [`Threshold multiplier`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L39)<br>`Multiplier` | `2` | `2` | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Bull circle color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L42)<br>`BullColor` | `240,91,98,200` | `240,91,98,200` | Bull dipakai untuk ASK wick atas sehingga diatur merah, Bear untuk BID bawah hijau, HeavyAbsorption L239–244 dan L394. |
| Heavy | [`Bear circle color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L45)<br>`BearColor` | `41,206,137,200` | `41,206,137,200` | Bull dipakai untuk ASK wick atas sehingga diatur merah, Bear untuk BID bawah hijau, HeavyAbsorption L239–244 dan L394. |
| Heavy | [`Text color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L48)<br>`TextColor` | `255,255,255,255` | `255,255,255,255` | Teks volume putih dari SEED, HeavyAbsorption L398–410 dan L448–451. |
| Heavy | [`Enable volume filter`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L51)<br>`Filter` | `false` | `false` | Filter lama nonaktif. Dual juga melewatinya, HeavyAbsorptionEngine L302–305. |
| Heavy | [`Minimum volume`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L54)<br>`Minimum` | `150` | `150` | Filter lama nonaktif. Dual juga melewatinya, HeavyAbsorptionEngine L302–305. |
| Heavy | [`Alert at bar close`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L57)<br>`CloseAlert` | `true` | `true` | Alert ketika dot ditutup dan saat outcome terkonfirmasi atau gagal, HeavyAbsorption L287–318. |
| Heavy | [`Use session split (ON/CashOpen/RTH)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L60)<br>`UseSessionSplit` | `true` | `true` | CryptoBaseline memaksa satu pool walau split lama dicentang, HeavyAbsorptionEngine L9–11 dan L64–65. |
| Heavy | [`Threshold mode`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L63)<br>`ThresholdMode` | `0` Robust MAD | `0` Robust MAD | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Threshold percentile`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L74)<br>`ThresholdPercentile` | `95` | `95` | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Enable wick imbalance filter`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L77)<br>`EnableWickImbalanceFilter` | `true` | `true` | Sisi harus sesuai dan dominasi lolos setelah seleksi baris. CDX 30s meminta dominasi 30%, HeavyAbsorptionEngine L308–309 dan L334–359. |
| Heavy | [`Min wick dominance (%)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L80)<br>`MinWickDominancePercent` | `25` | `25` | Sisi harus sesuai dan dominasi lolos setelah seleksi baris. CDX 30s meminta dominasi 30%, HeavyAbsorptionEngine L308–309 dan L334–359. |
| Heavy | [`Min wick binomial Z-score`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L83)<br>`MinWickZScore` | `2` | `2` | Minimum binomial efektif 0 saat RobustZ aktif, HeavyAbsorptionEngine L308. |
| Heavy | [`Enable level confluence`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L86)<br>`EnableLevelConfluence` | `true` | `true` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Confluence tolerance (ticks)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L89)<br>`ConfluenceToleranceTicks` | `2` | `2` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`Out-of-zone display mode`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L92)<br>`OutOfZoneMode` | `2` Hide Out-of-Zone | `2` Hide Out-of-Zone | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Out-of-zone alpha`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L103)<br>`OutOfZoneAlpha` | `70` | `70` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Highlight first-touch A+`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L106)<br>`HighlightFirstTouchAPlus` | `true` | `true` | Sorotan emas mengikuti tier A+ saat sinyal belum failed. Lihat §3.3. |
| Heavy | [`Track outcome bars (0 = off)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L109)<br>`TrackOutcomeBars` | `3` | `3` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Heavy | [`Show failed absorption`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L112)<br>`ShowFailedAbsorption` | `true` | `true` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Heavy | [`Alert on outcome`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L115)<br>`AlertOnOutcome` | `true` | `true` | Alert ketika dot ditutup dan saat outcome terkonfirmasi atau gagal, HeavyAbsorption L287–318. |
| Heavy | [`[Crypto] Enable 24/7 Session Baseline`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L118)<br>`EnableCryptoBaseline` | `true` | `true` | CryptoBaseline memaksa satu pool walau split lama dicentang, HeavyAbsorptionEngine L9–11 dan L64–65. |
| Heavy | [`[Crypto] Enable Step-Normalized Bus Proximity`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L121)<br>`EnableStepProximity` | `true` | `true` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`[Crypto] Touch tolerance (steps)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L124)<br>`TouchToleranceSteps` | `1.5` | **`1`** | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`[Crypto] Require Armed A+ Confluence`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L127)<br>`RequireArmedAPlus` | `true` | `true` | Wajib HasAPlus sebelum dot diterima, HeavyAbsorptionEngine L89–95. |
| Heavy | [`[Crypto] Bus touch grace bars`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L130)<br>`BusTouchGraceBars` | `2` | **`1`** | Memori consumer inklusif pada bar sentuh ditambah g bar. CDX memangkas waktu tambahan separuh, BusHistory L142–159. |
| Heavy | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L133)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Heavy | [`[Crypto] Heavy Z threshold`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L136)<br>`HeavyZThreshold` | `2.75` | `2.75` | Setiap baris wick diuji terhadap maksimum batas z = 2,75 dan k = 2,50, HeavyAbsorptionEngine L276–291 dan §2. |
| Heavy | [`[Crypto] Enable Adaptive Dual-Gate (Whale USD Floor)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L139)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Heavy | [`[Crypto] Dust floor (USD)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L142)<br>`DustFloorUsd` | `0` | `0` | Revisi 0 menghapus floor USD absolut. Median dan Z tetap aktif, §2.1. |
| Heavy | [`[Crypto] Median multiplier`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L145)<br>`MedianMultiplier` | `2.5` | `2.5` | Setiap baris wick diuji terhadap maksimum batas z = 2,75 dan k = 2,50, HeavyAbsorptionEngine L276–291 dan §2. |

[Kembali ke matriks](#matriks)

<a id="t7"></a>
### 8.7 30s · Eksekusi

#### Imbalance Levels (Qbit port) [CryptoPerp] · 30s

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Imbalance | [`Min imbalance ratio (%)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L13)<br>`Ratio` | `450` | `450` | Dominan > 4,5 × lawan secara ketat. Nilai tepat 4,5 gagal, ImbalanceLevelsEngine L660–688. |
| Imbalance | [`Min stack range`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L16)<br>`Stack` | `3` | **`2`** | N diagonal memerlukan minimal N+1 bucket rapat. CDX 30s memakai dua dengan Z lebih tinggi, L716–743. |
| Imbalance | [`Min volume`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L19)<br>`MinVolume` | `0` | `0` | Jalur Dual melewati batas volume lama, L717. |
| Imbalance | [`Ignore zero values`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L22)<br>`IgnoreZeros` | `false` | `false` | Guard aktif menolak denominator nol walau IgnoreZeros mati, L684–688. |
| Imbalance | [`Touch alert`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L25)<br>`TouchAlert` | `false` | `false` | Menghindari alert intrabar saat sentuh. Pembentukan level tetap di bar tutup, ImbalanceLevels L196–218. |
| Imbalance | [`Min row Z-score (0 = legacy)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L28)<br>`MinRowZ` | `1.5` | **`2`** | Notional baris dominan diuji per diagonal. CDX 30s mengimbangi stack pendek, §5.1. |
| Imbalance | [`Max gap ticks`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L31)<br>`MaxGapTicks` | `0` | `0` | Dengan sync, hanya jarak satu bucket. MaxGapTicks lama tidak digunakan, ImbalanceLevelsEngine L666–678. |
| Imbalance | [`Scale opacity by strength`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L34)<br>`ScaleOpacityByStrength` | `true` | `true` | Kekuatan = 0,40 rasio + 0,35 volume relatif + 0,25 Z setelah normalisasi, L838–854. |
| Imbalance | [`Extreme Z-score threshold (0 = off)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L37)<br>`ExtremeZThreshold` | `3.5` | `3.5` | Hanya label EXT dan border aktif jika minimum Z stack > ambang, L799–810 dan ImbalanceLevels L445–452. |
| Imbalance | [`Show intrabar preview`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L40)<br>`ShowIntrabarPreview` | `false` | `false` | Tanpa kandidat sementara. Histori diterbitkan hanya saat tutup, ImbalanceLevels L215–218. |
| Imbalance | [`Require armed (anti-zombie)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L43)<br>`RequireArmed` | `true` | `true` | Perlu bar terpisah sepenuhnya dari zona sebelum armed, ImbalanceLevelsEngine L255–277 dan L818–830. |
| Imbalance | [`Bus touch grace bars`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L46)<br>`BusTouchGraceBars` | `4` | **`2`** | Produsen mempertahankan touched hingga selisih indeks > g. Jendela CDX lebih pendek, L243–250. |
| Imbalance | [`Max zone age bars (0 = unlimited)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L49)<br>`MaxAgeBars` | `240` | **`120`** | Expiry saat usia > batas, sentuh armed didahulukan. CDX membatasi 8 jam atau 1 jam, L281–308 dan L813–816. |
| Imbalance | [`Log stacks to CSV (shadow)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L52)<br>`LogStacksCsv` | `false` | `false` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`CSV folder (empty = default)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L55)<br>`CsvFolder` | `""` | `""` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`CSV outcome bars (MFE/MAE)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L58)<br>`CsvOutcomeBars` | `20` | `20` | Shadow dan CSV mati. Folder kosong memilih default, horizon riset tidak mengubah sinyal, ImbalanceCsvLogger L39–53. |
| Imbalance | [`[Crypto] Sync to Canonical Effective Step`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L61)<br>`SyncCanonicalStep` | `true` | `true` | Gunakan StepScope timeframe chart. Saat step belum terbit, StepReader memakai default lokal, BusHistory L118–129. |
| Imbalance | [`[Crypto] Max gap steps`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L64)<br>`MaxGapSteps` | `0` | `0` | Dengan sync, hanya jarak satu bucket. MaxGapTicks lama tidak digunakan, ImbalanceLevelsEngine L666–678. |
| Imbalance | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L67)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Imbalance | [`[Crypto] Enable Adaptive Dual-Gate (USD + Median)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L70)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Imbalance | [`[Crypto] Dust floor (USD)`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L73)<br>`DustFloorUsd` | `0` | `0` | Revisi 0 menghapus floor USD absolut. Median dan Z tetap aktif, §2.1. |
| Imbalance | [`[Crypto] Median multiplier`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L76)<br>`MedianMultiplier` | `1.5` | **`1.75`** | Notional baris dominan diuji per diagonal. CDX 30s mengimbangi stack pendek, §5.1. |
| Imbalance | [`[Crypto] Enable Zero-Denominator Guard`](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs#L79)<br>`EnableZeroGuard` | `true` | `true` | Guard aktif menolak denominator nol walau IgnoreZeros mati, L684–688. |

#### Absorption Markers [CryptoPerp] · 30s

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Markers | [`Bid color`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L14)<br>`BidColor` | `41,206,137,255` | `41,206,137,255` | Bid dekat low hijau dan Ask dekat high merah. Konsisten dengan seri SEED dan MarkerPainter L81–86. |
| Markers | [`Ask color`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L17)<br>`AskColor` | `240,91,98,255` | `240,91,98,255` | Bid dekat low hijau dan Ask dekat high merah. Konsisten dengan seri SEED dan MarkerPainter L81–86. |
| Markers | [`Marker length (px)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L20)<br>`MarkerLength` | `11` | `11` | Ukuran dasar piksel dari SEED. Diameter akhir dibatasi lebar bar, MarkerPainter L66–80 dan L201–227. |
| Markers | [`Medium marker \|delta\|`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L23)<br>`MediumDelta` | `250` | `250` | Ambang absolut cadangan saat threshold relatif belum positif, AbsorptionSettings L29–44. |
| Markers | [`Thick marker \|delta\|`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L26)<br>`ThickDelta` | `500` | `500` | Ambang absolut cadangan saat threshold relatif belum positif, AbsorptionSettings L29–44. |
| Markers | [`Show details on hover`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L29)<br>`ShowHover` | `true` | `true` | Detail saat hover. Diagnostik rutin mati untuk mengurangi teks, MarkerPainter L160–174. |
| Markers | [`Show baseline diagnostics`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L32)<br>`ShowDiagnostics` | `false` | `false` | Detail saat hover. Diagnostik rutin mati untuk mengurangi teks, MarkerPainter L160–174. |
| Markers | [`Bubble diameter (px)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L35)<br>`BubbleDiameter` | `15` | `15` | Ukuran dasar piksel dari SEED. Diameter akhir dibatasi lebar bar, MarkerPainter L66–80 dan L201–227. |
| Markers | [`Scale bubbles to session threshold`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L38)<br>`ScaleBubbleToThreshold` | `true` | `true` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Baseline sessions`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L41)<br>`BaselineSessions` | `14` | **`7`** | Sesi bersampel sebelumnya menentukan median range dan skala. CDX memakai satu pekan, AbsorptionEngine L51–71. |
| Markers | [`Minimum samples per side`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L44)<br>`MinimumSamples` | `60` | `60` | Dual melewati syarat jumlah minimum dan ambang persentil. P90 masih mengatur ukuran, AbsorptionEngine L94–101 dan L177–184. |
| Markers | [`Local delta percentile`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L47)<br>`DeltaPercentile` | `90` | `90` | Dual melewati syarat jumlah minimum dan ambang persentil. P90 masih mengatur ukuran, AbsorptionEngine L94–101 dan L177–184. |
| Markers | [`Maximum range (% of session median)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L50)<br>`MaximumRangePercent` | `75` | `75` | Grinding bila range ≤ 0,75 × median range, AbsorptionEngine L164. |
| Markers | [`Minimum local dominance (%)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L53)<br>`MinimumDominancePercent` | `25` | **`30`** | \|Δ band\| / V band. CDX 30s menuntut sisi dominan 65%, AbsorptionEngine L177–182. |
| Markers | [`Extreme band width (ticks)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L56)<br>`BandTicks` | `10` | **`6`** | Lebar dalam tick native, dibatasi separuh posisi range. CDX 30s mempersempit ekstrem, FootprintBuilder L27–33. |
| Markers | [`Allow wick-snapback absorption`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L59)<br>`AllowWickSnapback` | `true` | `true` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Max snapback body (% of median range)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L62)<br>`MaxSnapbackBodyPercent` | `45` | `45` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Min snapback close (%)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L65)<br>`MinSnapbackClosePercent` | `65` | `65` | Alternatif grinding. Body ≤ 45% median dan posisi close ≥ 65% atau ≤ 35%, AbsorptionEngine L165–174. |
| Markers | [`Use relative sizing`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L68)<br>`UseRelativeSizing` | `true` | `true` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Medium threshold multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L71)<br>`MediumThresholdMultiplier` | `1.5` | `1.5` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Thick threshold multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L74)<br>`ThickThresholdMultiplier` | `2.2` | `2.2` | Rasio \|Δ lokal\| terhadap persentil sisi memetakan ukuran, AbsorptionSettings L29–44 dan MarkerPainter L201–227. |
| Markers | [`Restrict to 30s/1m timeframes`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L77)<br>`RestrictToDefaultTimeframes` | `false` | `false` | False mengizinkan 5M dan 30s pada bar waktu intraday, AbsorptionMarkersIndicator L572–582. |
| Markers | [`Enable live alerts`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L80)<br>`EnableAlert` | `true` | `true` | Alert marker setelah close dan initial load. Alert outcome diserahkan ke Heavy, AbsorptionMarkersIndicator L471–477 dan L516–520. |
| Markers | [`Enable level confluence`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L83)<br>`EnableLevelConfluence` | `true` | `true` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Confluence tolerance (ticks)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L86)<br>`ConfluenceToleranceTicks` | `2` | `2` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`Out-of-zone display mode`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L89)<br>`OutOfZoneMode` | `2` Hide Out-of-Zone | `2` Hide Out-of-Zone | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Out-of-zone alpha`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L100)<br>`OutOfZoneAlpha` | `70` | `70` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Markers | [`Highlight first-touch A+`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L103)<br>`HighlightFirstTouchAPlus` | `true` | `true` | Sorotan emas mengikuti tier A+ saat sinyal belum failed. Lihat §3.3. |
| Markers | [`Track outcome bars (0 = off)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L106)<br>`TrackOutcomeBars` | `5` | `5` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Markers | [`Show failed absorption`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L109)<br>`ShowFailedAbsorption` | `true` | `true` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Markers | [`Alert on outcome`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L112)<br>`AlertOnOutcome` | `false` | `false` | Alert marker setelah close dan initial load. Alert outcome diserahkan ke Heavy, AbsorptionMarkersIndicator L471–477 dan L516–520. |
| Markers | [`[Crypto] Enable 24/7 Crypto Sessions`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L115)<br>`EnableCryptoSessions` | `true` | `true` | Tanggal UTC dalam satu kelompok sesi untuk seluruh hari, Session L23–25. |
| Markers | [`[Crypto] Enable Step-Normalized Bus Proximity`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L118)<br>`EnableStepProximity` | `true` | `true` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`[Crypto] Touch tolerance (steps)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L121)<br>`TouchToleranceSteps` | `1.5` | **`1`** | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Markers | [`[Crypto] Require Armed Key Level (Bus Gate)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L124)<br>`RequireArmedKeyLevel` | `true` | `true` | Wajib InZone atau A+, AbsorptionMarkersIndicator L459–469 dan BusHistory L162–163. |
| Markers | [`[Crypto] Bus touch grace bars`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L127)<br>`BusTouchGraceBars` | `4` | **`2`** | Memori consumer inklusif pada bar sentuh ditambah g bar. CDX memangkas waktu tambahan separuh, BusHistory L142–159. |
| Markers | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L130)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Markers | [`[Crypto] Minimum bar Z`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L133)<br>`MinBarZ` | `1.5` | **`1.25`** | Dua tes untuk bar dan anchor. CDX melonggarkan keduanya di 30s sambil memperketat arah, AbsorptionEngine L17–23. |
| Markers | [`[Crypto] Enable Adaptive Dual-Gate (USD Notional)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L136)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Markers | [`[Crypto] Bar dust floor (USD)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L139)<br>`BarDustFloorUsd` | `0` | `0` | Kedua floor absolut nol. Median bar dan median anchor terpisah, AbsorptionEngine L9–23. |
| Markers | [`[Crypto] Zone dust floor (USD)`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L142)<br>`ZoneDustFloorUsd` | `0` | `0` | Kedua floor absolut nol. Median bar dan median anchor terpisah, AbsorptionEngine L9–23. |
| Markers | [`[Crypto] Median multiplier`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L145)<br>`MedianMultiplier` | `1.5` | **`1.25`** | Dua tes untuk bar dan anchor. CDX melonggarkan keduanya di 30s sambil memperketat arah, AbsorptionEngine L17–23. |
| Markers | [`[Crypto] Enable Min Wick Ratio Filter`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L148)<br>`EnableMinWickRatio` | `true` | `true` | Wick sisi sinyal minimal 30% range aktual, CandleFootprint L45–50. |
| Markers | [`[Crypto] Minimum wick ratio`](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs#L151)<br>`MinWickRatio` | `0.3` | `0.3` | Wick sisi sinyal minimal 30% range aktual, CandleFootprint L45–50. |

#### Heavy Absorption (Qbit port) [CryptoPerp] · 30s

| Indikator | Parameter (nama exact di UI/kode) | Preset `GEM_` | Preset `CDX_` | Alasan Teknis & Rumus Kode v2 |
|---|---|---|---|---|
| Heavy | [`Lookback period`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L36)<br>`Lookback` | `100` | **`48`** | Kapasitas antrean sampel sisi lama. RobustZ memakai antrean 512 baris terpisah, HeavyAbsorptionEngine L73–117. |
| Heavy | [`Threshold multiplier`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L39)<br>`Multiplier` | `2` | `2` | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Bull circle color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L42)<br>`BullColor` | `240,91,98,200` | `240,91,98,200` | Bull dipakai untuk ASK wick atas sehingga diatur merah, Bear untuk BID bawah hijau, HeavyAbsorption L239–244 dan L394. |
| Heavy | [`Bear circle color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L45)<br>`BearColor` | `41,206,137,200` | `41,206,137,200` | Bull dipakai untuk ASK wick atas sehingga diatur merah, Bear untuk BID bawah hijau, HeavyAbsorption L239–244 dan L394. |
| Heavy | [`Text color`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L48)<br>`TextColor` | `255,255,255,255` | `255,255,255,255` | Teks volume putih dari SEED, HeavyAbsorption L398–410 dan L448–451. |
| Heavy | [`Enable volume filter`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L51)<br>`Filter` | `false` | `false` | Filter lama nonaktif. Dual juga melewatinya, HeavyAbsorptionEngine L302–305. |
| Heavy | [`Minimum volume`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L54)<br>`Minimum` | `150` | `150` | Filter lama nonaktif. Dual juga melewatinya, HeavyAbsorptionEngine L302–305. |
| Heavy | [`Alert at bar close`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L57)<br>`CloseAlert` | `true` | `true` | Alert ketika dot ditutup dan saat outcome terkonfirmasi atau gagal, HeavyAbsorption L287–318. |
| Heavy | [`Use session split (ON/CashOpen/RTH)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L60)<br>`UseSessionSplit` | `true` | `true` | CryptoBaseline memaksa satu pool walau split lama dicentang, HeavyAbsorptionEngine L9–11 dan L64–65. |
| Heavy | [`Threshold mode`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L63)<br>`ThresholdMode` | `0` Robust MAD | `0` Robust MAD | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Threshold percentile`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L74)<br>`ThresholdPercentile` | `95` | `95` | Robust MAD = 0. RobustZ membuat TryComputeThreshold dilewati, HeavyAbsorptionEngine L73–77 dan L145–211. |
| Heavy | [`Enable wick imbalance filter`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L77)<br>`EnableWickImbalanceFilter` | `true` | `true` | Sisi harus sesuai dan dominasi lolos setelah seleksi baris. CDX 30s meminta dominasi 30%, HeavyAbsorptionEngine L308–309 dan L334–359. |
| Heavy | [`Min wick dominance (%)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L80)<br>`MinWickDominancePercent` | `25` | **`30`** | Sisi harus sesuai dan dominasi lolos setelah seleksi baris. CDX 30s meminta dominasi 30%, HeavyAbsorptionEngine L308–309 dan L334–359. |
| Heavy | [`Min wick binomial Z-score`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L83)<br>`MinWickZScore` | `2` | `2` | Minimum binomial efektif 0 saat RobustZ aktif, HeavyAbsorptionEngine L308. |
| Heavy | [`Enable level confluence`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L86)<br>`EnableLevelConfluence` | `true` | `true` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Confluence tolerance (ticks)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L89)<br>`ConfluenceToleranceTicks` | `2` | `2` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`Out-of-zone display mode`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L92)<br>`OutOfZoneMode` | `2` Hide Out-of-Zone | `2` Hide Out-of-Zone | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Out-of-zone alpha`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L103)<br>`OutOfZoneAlpha` | `70` | `70` | Hide menyembunyikan OutOfZone. Alpha hanya untuk Dim. Gerbang armed menentukan penerimaan, §3.3. |
| Heavy | [`Highlight first-touch A+`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L106)<br>`HighlightFirstTouchAPlus` | `true` | `true` | Sorotan emas mengikuti tier A+ saat sinyal belum failed. Lihat §3.3. |
| Heavy | [`Track outcome bars (0 = off)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L109)<br>`TrackOutcomeBars` | `5` | `5` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Heavy | [`Show failed absorption`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L112)<br>`ShowFailedAbsorption` | `true` | `true` | 3 × 5 menit atau 5 × 30 detik. Perlihatkan juga kegagalan untuk audit, §5.3. |
| Heavy | [`Alert on outcome`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L115)<br>`AlertOnOutcome` | `true` | `true` | Alert ketika dot ditutup dan saat outcome terkonfirmasi atau gagal, HeavyAbsorption L287–318. |
| Heavy | [`[Crypto] Enable 24/7 Session Baseline`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L118)<br>`EnableCryptoBaseline` | `true` | `true` | CryptoBaseline memaksa satu pool walau split lama dicentang, HeavyAbsorptionEngine L9–11 dan L64–65. |
| Heavy | [`[Crypto] Enable Step-Normalized Bus Proximity`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L121)<br>`EnableStepProximity` | `true` | `true` | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`[Crypto] Touch tolerance (steps)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L124)<br>`TouchToleranceSteps` | `1.5` | **`1`** | Jarak = step lokal × toleransi. Ticks cadangan dilewati. CDX menekan perluasan interval, BusHistory L131–148. |
| Heavy | [`[Crypto] Require Armed A+ Confluence`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L127)<br>`RequireArmedAPlus` | `true` | `true` | Wajib HasAPlus sebelum dot diterima, HeavyAbsorptionEngine L89–95. |
| Heavy | [`[Crypto] Bus touch grace bars`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L130)<br>`BusTouchGraceBars` | `4` | **`2`** | Memori consumer inklusif pada bar sentuh ditambah g bar. CDX memangkas waktu tambahan separuh, BusHistory L142–159. |
| Heavy | [`[Crypto] Enable Linear MAD Robust Z-Score`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L133)<br>`EnableRobustZ` | `true` | `true` | Z linier terhadap notional. Ketika warm-up atau dispersi tetap nol, Z bernilai 0, CryptoMath L37–60. |
| Heavy | [`[Crypto] Heavy Z threshold`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L136)<br>`HeavyZThreshold` | `2.75` | `2.75` | Setiap baris wick diuji terhadap maksimum batas z = 2,75 dan k = 2,50, HeavyAbsorptionEngine L276–291 dan §2. |
| Heavy | [`[Crypto] Enable Adaptive Dual-Gate (Whale USD Floor)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L139)<br>`EnableDualGate` | `true` | `true` | Wajib lolos ambang median dan Z dengan acuan masing-masing, CryptoMath L88–95 dan §2.1. |
| Heavy | [`[Crypto] Dust floor (USD)`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L142)<br>`DustFloorUsd` | `0` | `0` | Revisi 0 menghapus floor USD absolut. Median dan Z tetap aktif, §2.1. |
| Heavy | [`[Crypto] Median multiplier`](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs#L145)<br>`MedianMultiplier` | `2.5` | `2.5` | Setiap baris wick diuji terhadap maksimum batas z = 2,75 dan k = 2,50, HeavyAbsorptionEngine L276–291 dan §2. |

[Kembali ke matriks](#matriks)

<a id="validasi"></a>
## 9. Bukti validasi dan batas audit

- **32/32** XML di folder lokal lolos parse ulang Python `xml.etree.ElementTree`. Perbandingan rekursif mencakup tag, atribut, urutan dan cabang. Setelah normalisasi hanya pada payload input yang diizinkan, pohon penuh sama dengan SEED. Pembentukan dilakukan dengan mengganti isi Value atau Color yang sudah ada. BOM UTF-8, CRLF, ScriptKey, grup host dan properti lain tetap mengikuti acuan. Pengujian ini membuktikan kesetaraan struktur dengan SEED, tanpa mengandalkan XSD eksternal.
- **207/207** deklarasi cocok dengan nama, tipe dan urutan SEED. Ada 738 baris perbandingan, 68 nilai berbeda, dan 1476 nilai XML terverifikasi meliputi 610 Boolean, 346 Integer, 264 Double, 130 Color, 64 String dan 62 SelectorLocalized. Nilai numerik dicek terhadap rentang, presisi dan inkremen deklarasi. Opsi dropdown dicek terhadap pasangan label/nilai dan enum C# terkait. Nilai platform di luar InputParameter dipertahankan secara identik.
- **0 placeholder baru.** String kosong yang sah untuk override kalender dan direktori CSV default berasal dari SEED. Validasi tambahan mencakup satu profil per XML Delta, satu HUD per chart penerbit HVN, kesamaan konfigurasi grid per chart, floor nol, Mode B, Hide Out-of-Zone dan Robust MAD.
- **7/7 SEED** sama hash sebelum dan sesudah. Dua SEED HVN 1H identik. Pilihan clone HVN adalah `HVN Profile 1H.xml` untuk seluruh slot supaya nilai host konsisten. `RTH.xml` memiliki perbedaan posisi indikator dan label volume sehingga disimpan sebagai pembanding. Tidak ada perubahan berkas C#, proyek, solusi, DLL atau Markdown masukan.
- **16/16 tes sintetis** pada padanan rumus Python memeriksa warm-up, dispersi nol, fallback MAD, floor, antrean 512, dua ambang relatif, prioritas step, dua kasus clamp band, rasio 450%, EXT, umur dan batas TopK. Uji penyalinan dalam memori menerima 32 tujuan baru, melewati 32 file identik dan berhenti sebelum menulis ketika mendeteksi konflik. Tidak ada build atau eksekusi tes C# yang menulis artefak.
- **Belum terverifikasi di host.** Hak tulis Windows, kecocokan build yang terpasang, pemuatan UI, latensi, warna di tema aktual, feed live dan hasil replay memerlukan lingkungan Quantower aktif. Semua rekomendasi CDX merupakan keputusan desain yang dapat diperiksa dengan prosedur §6.

### Sidik jari sumber SEED

| Jalur relatif terhadap Indicators | SHA-256 awal dan akhir |
|---|---|
| `Absorption Markers [CryptoPerp]/Absorption Markers.xml` | `5d6e3f21b91e1fde899257b0d62610d5472f6ce67fae0692babf2101182be44c` |
| `Delta Profile [CryptoPerp]/Delta Profile 1H.xml` | `24d3302204b2d40ed76d7b1822a8be1ec7f37046192724f2676f3c5cd8a9025e` |
| `HVN Profile (Qbit port) [CryptoPerp]/1H.xml` | `ac1e52400aa8235ff7081ad0d8d15e7f0214a497ccd50f81ca1ecd13a60ee8ea` |
| `HVN Profile (Qbit port) [CryptoPerp]/HVN Profile 1H.xml` | `ac1e52400aa8235ff7081ad0d8d15e7f0214a497ccd50f81ca1ecd13a60ee8ea` |
| `HVN Profile (Qbit port) [CryptoPerp]/RTH.xml` | `24195ed63b7f7683d39a268665868e41436bbbfb2925fecabd9faa6e35629bfd` |
| `Heavy Absorption (Qbit port) [CryptoPerp]/Heavy Absorption.xml` | `11f26cb67d5ec1b321ab8317701864a828d8caa7f89adecab249771574c2d3d9` |
| `Imbalance Levels (Qbit port) [CryptoPerp]/Imbalance.xml` | `d4270febd1e6d677a7090ba83999aa3489bae2df2ab38158cf98ed21d0fc25c7` |

SHA-256 manifest 32 XML lokal adalah `313ef5842e3c46aa33d5bd91390ff3a007f61d0ee8eacda68ad06e69c93b0072`. Blok pemasangan menghitungnya dari hash setiap file, dua spasi, jalur relatif POSIX dan LF dalam urutan jalur terurut.

### Indeks source v2

- `src/AbsorptionMarkers/AbsorptionMarkers` — [AbsorptionEngine.cs](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionEngine.cs), [AbsorptionMarkersIndicator.cs](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionMarkersIndicator.cs), [AbsorptionSettings.cs](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionSettings.cs), [AbsorptionSide.cs](src/AbsorptionMarkers/AbsorptionMarkers/AbsorptionSide.cs), [Baseline.cs](src/AbsorptionMarkers/AbsorptionMarkers/Baseline.cs), [CandleFootprint.cs](src/AbsorptionMarkers/AbsorptionMarkers/CandleFootprint.cs), [Distribution.cs](src/AbsorptionMarkers/AbsorptionMarkers/Distribution.cs), [FootprintBuilder.cs](src/AbsorptionMarkers/AbsorptionMarkers/FootprintBuilder.cs), [Marker.cs](src/AbsorptionMarkers/AbsorptionMarkers/Marker.cs), [MarkerFrame.cs](src/AbsorptionMarkers/AbsorptionMarkers/MarkerFrame.cs), [MarkerPainter.cs](src/AbsorptionMarkers/AbsorptionMarkers/MarkerPainter.cs), [OutOfZoneMode.cs](src/AbsorptionMarkers/AbsorptionMarkers/OutOfZoneMode.cs), [Session.cs](src/AbsorptionMarkers/AbsorptionMarkers/Session.cs), [SessionPeriod.cs](src/AbsorptionMarkers/AbsorptionMarkers/SessionPeriod.cs), [VolumeSides.cs](src/AbsorptionMarkers/AbsorptionMarkers/VolumeSides.cs)
- `src/DeltaProfile/DeltaProfile` — [AnchorMode.cs](src/DeltaProfile/DeltaProfile/AnchorMode.cs), [BarInput.cs](src/DeltaProfile/DeltaProfile/BarInput.cs), [BlockCalendar.cs](src/DeltaProfile/DeltaProfile/BlockCalendar.cs), [BlockResult.cs](src/DeltaProfile/DeltaProfile/BlockResult.cs), [BlockStatus.cs](src/DeltaProfile/DeltaProfile/BlockStatus.cs), [BlockType.cs](src/DeltaProfile/DeltaProfile/BlockType.cs), [BlockWindow.cs](src/DeltaProfile/DeltaProfile/BlockWindow.cs), [CashSessionSchedule.cs](src/DeltaProfile/DeltaProfile/CashSessionSchedule.cs), [CashSessionSettings.cs](src/DeltaProfile/DeltaProfile/CashSessionSettings.cs), [ChartFrame.cs](src/DeltaProfile/DeltaProfile/ChartFrame.cs), [ChartOptions.cs](src/DeltaProfile/DeltaProfile/ChartOptions.cs), [ChartRenderer.cs](src/DeltaProfile/DeltaProfile/ChartRenderer.cs), [ChartSeries.cs](src/DeltaProfile/DeltaProfile/ChartSeries.cs), [CsvOutput.cs](src/DeltaProfile/DeltaProfile/CsvOutput.cs), [DeltaProfileEngine.cs](src/DeltaProfile/DeltaProfile/DeltaProfileEngine.cs), [DeltaProfileIndicator.cs](src/DeltaProfile/DeltaProfile/DeltaProfileIndicator.cs), [DevelopingZone.cs](src/DeltaProfile/DeltaProfile/DevelopingZone.cs), [MonthlyCalendar.cs](src/DeltaProfile/DeltaProfile/MonthlyCalendar.cs), [Overlap.cs](src/DeltaProfile/DeltaProfile/Overlap.cs), [PriceLevel.cs](src/DeltaProfile/DeltaProfile/PriceLevel.cs), [ProfileResult.cs](src/DeltaProfile/DeltaProfile/ProfileResult.cs), [ProfileRow.cs](src/DeltaProfile/DeltaProfile/ProfileRow.cs), [ProfileSettings.cs](src/DeltaProfile/DeltaProfile/ProfileSettings.cs), [ProfileTimeline.cs](src/DeltaProfile/DeltaProfile/ProfileTimeline.cs), [ProfileZone.cs](src/DeltaProfile/DeltaProfile/ProfileZone.cs), [SelectionMode.cs](src/DeltaProfile/DeltaProfile/SelectionMode.cs), [SideVolume.cs](src/DeltaProfile/DeltaProfile/SideVolume.cs), [Touch.cs](src/DeltaProfile/DeltaProfile/Touch.cs), [TouchTracker.cs](src/DeltaProfile/DeltaProfile/TouchTracker.cs), [VolumeFloorType.cs](src/DeltaProfile/DeltaProfile/VolumeFloorType.cs), [WeeklyCalendar.cs](src/DeltaProfile/DeltaProfile/WeeklyCalendar.cs), [ZoneLabelRenderer.cs](src/DeltaProfile/DeltaProfile/ZoneLabelRenderer.cs)
- `src/QbitPort_HeavyAbsorption/OrderFlowPorts` — [HeavyAbsorption.cs](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorption.cs), [HeavyAbsorptionEngine.cs](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorptionEngine.cs), [HeavyAbsorptionTypes.cs](src/QbitPort_HeavyAbsorption/OrderFlowPorts/HeavyAbsorptionTypes.cs)
- `src/QbitPort_HvnProfile/OrderFlowPorts` — [HvnProfile.cs](src/QbitPort_HvnProfile/OrderFlowPorts/HvnProfile.cs), [QbitCalendar.cs](src/QbitPort_HvnProfile/OrderFlowPorts/QbitCalendar.cs)
- `src/QbitPort_ImbalanceLevels/OrderFlowPorts` — [ImbalanceCsvLogger.cs](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceCsvLogger.cs), [ImbalanceLevels.cs](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevels.cs), [ImbalanceLevelsEngine.cs](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevelsEngine.cs), [ImbalanceLevelsTypes.cs](src/QbitPort_ImbalanceLevels/OrderFlowPorts/ImbalanceLevelsTypes.cs)
- `src/Shared` — [BusHistory.cs](src/Shared/BusHistory.cs), [CanonicalEffectiveStep.cs](src/Shared/CanonicalEffectiveStep.cs), [CryptoMath.cs](src/Shared/CryptoMath.cs), [OrderFlowLevelBus.cs](src/Shared/OrderFlowLevelBus.cs)
