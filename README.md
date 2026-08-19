# sawit-app-data-pengujian
Data pengujian sistem pakar pemupukan kelapa sawit berbasis sensor nirkabel
# Data Pengujian Sistem Pakar Pemupukan Kelapa Sawit

Data pendukung artikel **"Sistem Pakar Pemupukan Kelapa Sawit Berbasis Sensor Nirkabel: Basis Pengetahuan Terkelola dan *Certainty Factor*"**, dikirimkan ke JEPIN (Jurnal Edukasi dan Penelitian Informatika), Universitas Tanjungpura.

**Penulis:** Kharisma, Refid Ruhibnur, Rustiarni, Eka Wahyudi, M Ari Prayogo
**Afiliasi:** Program Studi Teknologi Informasi, Politeknik Negeri Ketapang
**Kontak:** kharismayuda@politap.ac.id

Repositori ini disediakan agar hasil pengujian pada artikel dapat ditelusuri dan dijalankan ulang secara mandiri oleh pihak ketiga.

---

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `kasus_uji_akurasi.csv` | 30 kasus uji akurasi — mendasari Tabel IV pada artikel |
| `skenario_blackbox.csv` | 45 skenario pengujian *blackbox* — mendasari Tabel V pada artikel |
| `data_pengujian_sawit_app.xlsx` | Kedua berkas di atas dalam satu buku kerja Excel, dilengkapi lembar rekap metrik berformula |

Berkas CSV dan XLSX memuat data yang sama. CSV disediakan agar dapat dipratinjau langsung di GitHub tanpa diunduh; XLSX disediakan agar lebih nyaman dibaca dan sudah memuat perhitungan ulang metrik.

---

## Ambang Kategorisasi Parameter

Seluruh keputusan sistem mengacu pada ambang berikut. Batas bawah setiap kelas bersifat inklusif, batas atasnya eksklusif, sehingga nilai yang jatuh tepat pada ambang selalu masuk ke kelas yang lebih tinggi.

| Parameter | Rendah / Masam | Sedang / Ideal | Tinggi / Alkalis |
|---|---|---|---|
| pH | &lt; 5,5 | 5,5 – 7,5 | &gt; 7,5 |
| EC (dS/m) | &lt; 1,0 | 1,0 – 3,0 | &gt; 3,0 |
| Nitrogen (mg/kg) | &lt; 50 | 50 – 120 | &gt; 120 |
| Fosfor (mg/kg) | &lt; 100 | 100 – 250 | &gt; 250 |
| Kalium (mg/kg) | &lt; 100 | 100 – 250 | &gt; 250 |

Ambang pH dan EC diselaraskan dengan kriteria Balai Penelitian Tanah. Penyesuaian dosis menurut fase umur tanaman mengacu pada Peraturan Menteri Pertanian No. 131/Permentan/OT.140/12/2013.

**Aturan dosis:** hara berstatus rendah memperoleh dosis 100%, sedang 75%, dan tinggi 50% dari dosis dasar. Sistem tidak pernah menganjurkan nol pupuk untuk N, P, maupun K karena tanaman menghasilkan terus mengangkut hara keluar lewat panen.

---

## Keterangan Kolom: `kasus_uji_akurasi.csv`

| Kolom | Keterangan |
|---|---|
| `no_kasus` | Nomor urut kasus uji, 1–30 |
| `pH` | Median pembacaan keasaman tanah |
| `EC_dS_m` | Median daya hantar listrik, satuan dS/m |
| `N_mg_kg`, `P_mg_kg`, `K_mg_kg` | Median kandungan nitrogen, fosfor, dan kalium |
| `suhu_C` | Suhu tanah, satuan derajat Celsius |
| `kelembapan_persen` | Kelembapan tanah, satuan persen |
| `umur_tahun` | Umur tanaman dalam tahun |
| `fase_umur` | Fase umur: TBM0, TBM, TM MUDA, TM DEWASA, atau TM LANJUT |
| `kategori_pH`, `kategori_N`, `kategori_P`, `kategori_K` | Kategori hasil penerapan ambang di atas |
| `CF_gabungan` | Nilai *certainty factor* gabungan, rentang 0–1 |
| `anjuran_sistem` | Rekomendasi yang dihasilkan mesin inferensi |
| `acuan_pakar` | Rekomendasi yang menurut pakar seharusnya benar |
| `cocok` | `Ya` bila anjuran sistem sama dengan acuan pakar, `Tidak` bila berbeda |
| `catatan` | Keterangan tambahan, diisi pada kasus perbatasan |

Seluruh nilai desimal ditulis dengan koma sesuai kaidah penulisan bahasa Indonesia.

---

## Keterangan Kolom: `skenario_blackbox.csv`

| Kolom | Keterangan |
|---|---|
| `kode` | Kode skenario, berformat huruf kelompok dan nomor urut |
| `kelompok_fungsi` | Salah satu dari enam kelompok fungsi yang diuji |
| `skenario` | Nama singkat skenario |
| `prosedur` | Langkah yang dijalankan penguji |
| `hasil_diharapkan` | Keluaran yang seharusnya muncul |
| `hasil_aktual` | Keluaran yang benar-benar muncul saat pengujian |
| `metode_uji` | `Otomatis` bila dieksekusi lewat skrip, `Manual` bila menuntut verifikasi manusia |
| `status` | Kesimpulan skenario |

Tujuh skenario berstatus `Manual` menyangkut hal yang tidak dapat diotomatiskan: kondisi fisik *broker* MQTT, keamanan TLS, tata letak visual, dan alur surel.

---

## Ringkasan Hasil

**Pengujian akurasi** — 30 kasus uji, 27 di antaranya sesuai penilaian pakar, sehingga akurasi keseluruhan 90,00%. Rata-rata *macro precision* dan *macro recall* keduanya 0,92.

| Jenis anjuran | TP | FP | FN | TN | *Precision* | *Recall* |
|---|---|---|---|---|---|---|
| Urea | 9 | 1 | 1 | 19 | 0,90 | 0,90 |
| SP-36 | 7 | 1 | 0 | 22 | 0,88 | 1,00 |
| KCl | 8 | 0 | 1 | 21 | 1,00 | 0,89 |
| Dolomit / pengapuran | 5 | 1 | 1 | 23 | 0,83 | 0,83 |
| Tunda pemupukan | 4 | 0 | 0 | 26 | 1,00 | 1,00 |
| **Rata-rata (macro)** | | | | | **0,92** | **0,92** |

Label pada tabel di atas merujuk pada anjuran berdosis penuh, yaitu pupuk untuk hara yang berstatus rendah. Pupuk yang dianjurkan pada dosis 75% atau 50% tidak diperhitungkan sebagai kasus positif.

Ketiga kasus yang meleset — nomor 12, 19, dan 27 — seluruhnya merupakan kasus perbatasan, yaitu ketika nilai median suatu parameter jatuh sangat dekat dengan ambang antar kategori. Arah simpangannya selalu menuju kategori tetangga, sehingga jenis pupuk yang dianjurkan tetap sama dan perbedaan hanya muncul pada satu tingkat dosis.

**Pengujian blackbox** — 45 skenario dalam enam kelompok fungsi. Sebanyak 38 skenario diuji secara otomatis dan seluruhnya berstatus sesuai, sedangkan 7 skenario sisanya diverifikasi secara manual dan juga seluruhnya berstatus sesuai.

| Kelompok fungsi | Jml | Otomatis | Sesuai | Manual |
|---|---|---|---|---|
| A. Penerimaan data sensor (MQTT) & validasi | 9 | 7 | 7 | 2 |
| B. Mesin inferensi (FC & CF) | 11 | 11 | 11 | 0 |
| C. Antarmuka & tampilan | 9 | 6 | 6 | 3 |
| D. Administrasi & basis pengetahuan | 9 | 9 | 9 | 0 |
| E. Notifikasi | 4 | 2 | 2 | 2 |
| F. Pengujian akurasi | 3 | 3 | 3 | 0 |
| **Total** | **45** | **38** | **38** | **7** |

---

## Cara Memeriksa Ulang

Lembar **Rekap Metrik** pada berkas XLSX menghitung ulang seluruh angka di atas menggunakan formula yang merujuk langsung ke data mentah, bukan angka yang diketik manual. Mengubah satu baris data akan langsung mengubah metriknya, sehingga kesesuaian antara data dan artikel dapat diperiksa tanpa perkakas tambahan.

---

## Cara Mengutip

> Kharisma, R. Ruhibnur, Rustiarni, E. Wahyudi, dan M. A. Prayogo, "Data pengujian sistem pakar pemupukan kelapa sawit berbasis sensor nirkabel: kasus uji akurasi dan skenario blackbox," *Repositori penelitian*, 2026.

---

## Lisensi

Data dalam repositori ini dilisensikan di bawah [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.id). Anda bebas menyalin, menyebarluaskan, dan mengolahnya untuk keperluan apa pun, termasuk komersial, selama mencantumkan sumbernya.

---

## Ucapan Terima Kasih

Penelitian ini didanai melalui skema Penelitian Dosen Pemula (PDP) Kementerian Pendidikan Tinggi, Sains, dan Teknologi.
