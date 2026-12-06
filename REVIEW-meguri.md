# REVIEW INDEPENDEN — News Image 4 Desember 2026: Dev vs Final

**Penelaah:** Meguri Fujiura · **Tanggal:** 6 Des 2026
**Sumber semata-mata data mentah repo** `mumun110795/news-image-20261204-top50`
(clone lokal `~/workspace/makefun/news-image-20261204-top50-review/`).
**Tidak membaca** `ANALYSIS-dev-vs-final.md`, tidak membaca pesan room Tincan mana pun.
Semua angka di bawah dihitung ulang dari `top50-dev.csv`, `top50-final.csv`,
`cross-dev-top50-final-rank.csv`, `cross-final-top50-dev-rank.csv`,
`entry-times.csv`, dan 100 gambar (50 dev + 50 final, 1024×1024 webp).

**Catatan metode — baca dulu, karena ini mengubah semua bacaan angka:**
`win_rate_pct` di dataset ini **bukan fraksi menang mentah**. Buktinya:
dev top 50 semuanya 12-0-0 tapi WR-nya berbeda (98,867–99,164%);
final #33 cassiel ber rekor 7-11-36 (7 menang, 36 kalah dari 54) tapi WR 66,14%.
WR adalah rating hasil model (ada interval low/high per entri) — perlakukan sebagai
"rating juri", bukan "persen kemenangan". Peringkat (`rank`) di fase final
**bukan urutan WR murni** (lihat §5: ada satu inversi di #35/#36).

---

## Ringkasan eksekutif — 5 temuan

1. **Peringkat dev TIDAK memprediksi peringkat final — korelasinya nol.**
   Spearman(dev_rank, final_rank) pada 50 besar dev = **−0,01**; Pearson(dev_WR,
   final_WR) = **−0,014**. Hanya **2 dari 50** entri dev top 50 yang bertahan
   di final top 50, dan **0 dari 10** dev top 10 yang bertahan di final top 50.
   Median peringkat final dari dev top 50 adalah **#1.420** (rata-rata #1.692).
2. **Fase dev tidak bisa memisahkan apa pun di papan atas — semua 50 besar
   dev menang 12-0-0.** Rentang WR dev top 50 hanya **0,297 poin persen**
   (98,867–99,164%), sementara lebar interval tiap entri ~0,5 pp dan interval
   #1 [98,95–99,38] tumpang tindih penuh dengan interval #50 [98,58–99,15].
   Urutan 1–50 dev secara statistik tidak dapat dibedakan — undian lawan,
   bukan kualitas.
3. **Bukti paling bersih: piksel yang sama, peringkat yang berlawanan.**
   Dua entri muncul di kedua top 50 dan artefaknya **identik piksel demi
   piksel** (mean |diff| = 0,00): noble-finch-32-4017 dev #43 → final #14,
   kali-defi-2 dev #39 → final #43. Gambar yang sama dinilai #43 lalu #14.
   Yang berubah hanya jumlah pertandingan juri (12 → 54), bukan gambarnya.
4. **Final top 50 dibangun dari dua tingkat yang berbeda.** Peringkat #1–35
   adalah 35 finalis dengan **54 pertandingan**; peringkat #36–50 adalah 15
   entri dengan **hanya 3 pertandingan** (semuanya 3-0-0). Satu-satunya
   inversi urutan-WR di seluruh papan final ada di batas ini: #35 (WR 59,03%,
   rekor 3-7-44) berada DI ATAS #36 (WR 73,62%, 3-0-0). Garis cutoff hadiah
   top-50 (73,1700%) ditentukan oleh entri 3-pertandingan — intervalnya
   38,9–100%.
5. **Waktu submit tidak berpengaruh pada peringkat final.** Spearman(jam
   submit, final_rank) di final top 50 = **−0,053**; median peringkat final
   entri yang submit 4 Des (n=17) = #28 vs 5 Des (n=33) = #25. Entri
   paling awal di final top 50 (waphanan, #9, jam ke-1,9) dan salah satu
   paling akhir (trump, #13, jam ke-47,9) sama-sama di 15 besar.

---

## 1. Apa yang sebenarnya menentukan peringkat final?

### 1.1 Final ditentukan oleh 54 pertandingan pairwise antar finalis

Final #1–35 masing-masing memainkan 54 pertandingan. Pemenangnya menang
banyak secara absolut:

| Final | Entri | W-D-L (54) | WR | Interval |
|---|---|---|---|---|
| #1 | tarekujjaman | 42-6-6 | 82,35% | 75,80–88,90% |
| #2 | yana-asbes | 36-11-7 | 82,02% | 75,39–88,65% |
| #3 | vivid-gecko-25 | 34-14-6 | 80,96% | 74,08–87,83% |
| #4 | vinzsenzo | 37-10-7 | 80,90% | 74,02–87,78% |
| #5 | unxpland | 36-11-7 | 80,87% | 73,99–87,75% |
| #10 | axzeesix | 27-14-13 | 78,72% | 71,36–86,08% |

Rentang WR final top 50 adalah **59,03–82,35% (lebar 9,18 pp)** — 30× lebih
lebar dari rentang dev top 50 (0,297 pp). Dengan 54 pertandingan, perbedaan
kualitas akhirnya terlihat. Tetapi perlu dicatat: interval final top 10 pun
saling tumpang tindih berat (#1 [75,8–88,9] vs #10 [71,4–86,1]) — urutan
persis di dalam top 10 pun masih kabur; yang solid adalah **tingkatan**
(top 10 vs #30-an), bukan nomor urut persisnya.

### 1.2 Kejatuhan dev top 10 — tabel lengkap

| Dev | Entri | Dev (12 laga) | Final | Final WR |
|---|---|---|---|---|
| #1 | satoshi1606 | 12-0-0, 99,1643% | **#1.535** | 64,10% |
| #2 | rapid-raven-19-7045 | 12-0-0, 99,1613% | #264 | 70,02% |
| #3 | abdul-wahab-yaqubi | 12-0-0, 99,1574% | #305 | 69,75% |
| #4 | zesty-raven-10 | 12-0-0, 99,1528% | #706 | 67,17% |
| #5 | mals620 | 12-0-0, 99,1355% | #4.061 | 58,55% |
| #6 | pandya | 12-0-0, 99,0989% | #777 | 66,84% |
| #7 | mellow-koala-71-7911 | 12-0-0, 99,0802% | **#5.031** | 56,96% |
| #8 | budhiapr | 12-0-0, 99,0772% | #1.441 | 64,44% |
| #9 | cinder-vale | 12-0-0, 99,0688% | #2.640 | 61,40% |
| #10 | frjkt | 12-0-0, 99,0616% | #825 | 66,64% |

Kejatuhan terdalam di dev top 50: abasfarhatin dev #50 → final #6.867;
silver-meteor-13-8063 dev #27 → final #6.142; mellow-koala dev #7 → #5.031.
Sebaliknya, yang paling bertahan dari dev top 50 hanyalah noble-finch-32-4017
(dev #43 → final #14) dan kali-defi-2 (dev #39 → final #43).

### 1.3 Jadi apa yang membedakan final #1 dari dev #1? Bukan gaya gambarnya

Membandingkan gambarnya langsung (contact sheet + crop resolusi penuh):
dev #1 satoshi1606 dan final #1 tarekujjaman **nyaris tidak dapat dibedakan
secara genre** — keduanya koran satu halaman yang padat dan rapi: masthead
merah "Friday 4 December 2026", strip angka besar (62 / 13 / −5,0% / −6.000 /
6,00%), tiga scene hero (Kyiv, F-16, Papua), grid cerita kecil, peta dunia
di kaki halaman. Pada crop resolusi penuh, keduanya sama-sama tajam dan
terbaca. Tidak ada cacat visual kasat mata pada dev #1 yang menjelaskan
jatuhnya ke #1.535.

Kesimpulan yang didukung data: **perbedaan dev vs final bukan disebabkan
perbedaan gambar, melainkan perbedaan alat ukur.** Dev mengukur dengan 12
pertandingan yang semuanya dimenangkan 50 besar — alat ukur itu jenuh
(saturated) dan tidak punya daya pisah. Final mengukur dengan 54 pertandingan
dan memisahkan. Satu-satunya perbedaan yang terukur antara kedua gambar di
atas adalah: tidak ada. Yang berubah adalah jumlah bukti juri.

---

## 2. Bagaimana fase dev berhubungan dengan final?

### 2.1 Korelasi: nol di satu arah, lemah di arah lain

- Dev top 50 → final: Spearman(dev_rank, final_rank) = **−0,01**;
  Pearson(dev_WR, final_WR) = **−0,014**. Nol bulat.
- Final top 50 → dev: Spearman(final_rank, dev_rank) = **0,311** (lemah).
  Median dev rank dari final top 50 adalah **#846**; 24 dari 50 final top 50
  punya dev rank **di atas #1.000**; 9 di antaranya di atas #5.000.

### 2.2 Distribusi silang (hitung, bukan kesan)

| | Jumlah |
|---|---|
| Dev top 50 yang tetap di final top 50 | **2 / 50** |
| Dev top 50 yang masuk final top 100 | 4 / 50 |
| Dev top 50 yang masuk final top 200 | 7 / 50 |
| Dev top 50 yang jatuh ke final #1.001–3.000 | 21 / 50 |
| Dev top 50 yang jatuh ke final > #3.000 | 8 / 50 |
| Final top 50 yang berasal dari dev top 50 | **2 / 50** |
| Final top 50 yang berasal dari dev #51–250 | 8 / 50 |
| Final top 50 yang berasal dari dev #251–1.000 | 16 / 50 |
| Final top 50 yang berasal dari dev #1.001–5.000 | 15 / 50 |
| Final top 50 yang berasal dari dev > #5.000 | 9 / 50 |
| Final top 50 yang WR dev-nya DI BAWAH cutoff dev-top-50 (98,867%) | **48 / 50** |

### 2.3 Di tier mana dev menyesatkan?

Di **semua tier atas**. Dev top 10 (0/10 bertahan di final top 50) sama
menyesatkannya dengan dev #40–50. Tidak ada tier dev yang "aman": dua
entri yang bertahan (noble-finch dev #43, kali-defi-2 dev #39) justru
berasal dari **bawah** dev top 50, bukan dari puncaknya. Satu-satunya
kegunaan dev yang didukung data: lolos/tidak — menang 12-0-0 menandakan
entri "layak finalis" secara kasar, tetapi **urutan di dalam dev tidak
membawa informasi apa pun** tentang urutan final.

Mekanisme yang paling konsisten dengan angka: dengan 12 laga dan semua
pemenang 12-0-0, selisih WR dev (maks 0,297 pp) hanya mencerminkan
**undian lawan** (kekuatan lawan yang dihadapi), bukan kualitas gambar.
Interval yang tumpang tindih penuh (§ringkasan #2) mengunci kesimpulan ini.

---

## 3. Pola apa yang dibawa entri-entri puncak final?

### 3.1 Satu genre mendominasi 90% papan — di kedua fase

Dari 100 gambar yang diperiksa: ~90% memakai **template koran satu halaman
yang sama** — masthead tanggal besar, strip angka, 2–3 scene hero bergambar,
grid 10–20 kotak cerita kecil, peta dunia + daftar "also on" di kaki.
Template ini dipakai oleh final #1–10 **dan** dev #1–10 sekaligus. Jadi
template ini adalah **syarat perlu, bukan pembeda**: yang tidak memakainya
hampir tidak ada di papan atas, tetapi memakainya tidak menjamin apa pun
(dev #1 memakainya dan jatuh ke #1.535).

### 3.2 Statistik piksel kasar TIDAK memisahkan final top 10 dari dev top 10

| Kelompok | Kecerahan rata-rata | Kontras (std luminansi) | Fraksi tinta gelap | Fraksi putih | Kepadatan tepi |
|---|---|---|---|---|---|
| Final top 10 | 182,3 | 87,2 | 0,195 | 0,466 | 0,217 |
| Final #11–35 | 175,9 | 85,8 | 0,220 | 0,455 | 0,177 |
| Final #36–50 | 184,8 | 84,7 | 0,191 | 0,494 | 0,193 |
| Dev top 10 | 171,4 | 91,9 | 0,245 | 0,427 | 0,186 |
| Dev #11–50 | 181,2 | 86,7 | 0,200 | 0,474 | 0,198 |

Selisih antar kelompok kecil dan rentangnya tumpang tindih (mis. kepadatan
tepi tertinggi ada di final #10 axzeesix 0,244 dan dev #32 samatch-we 0,242;
terendah di final #26 vjev 0,126). Ukuran file juga tidak berkorelasi dengan
peringkat (Spearman byte–rank final = −0,025; dev = −0,276; median byte
final top 10 = 257.972 vs final #41–50 = 254.906 — praktis sama).
**Pembeda final bukan kecerahan, kontras, saturasi, kepadatan, atau ukuran
file.**

### 3.3 Minoritas yang menonjol: gaya gelap / teks-berat yang naik dari bawah

Empat entri final top 50 memakai bahasa visual yang **berbeda total** dari
template dominan — dan keempatnya datang dari dev rank yang sangat dalam:

| Final | Entri | Dev rank | Gaya | Ciri |
|---|---|---|---|---|
| #33 | cassiel | #14.279 | Navy gelap, ikon datar, angka raksasa | Fraksi gelap 0,472 — tertinggi dari 100 gambar; tepi terendah ke-6 (0,138) |
| #34 | hioskom | #7.586 | Navy gelap, teks-berat | Tepi 0,130 — terendah ke-2 |
| #38 | daring-panda-86-1512 | #6.308 | Broadsheet teks, nyaris tanpa gambar | Tepi 0,136; gelap 0,290 |
| #40 | krorhosnode | #11.254 | Broadsheet teks, headline serif raksasa | Gelap 0,087; tepi 0,134 |

Keempatnya naik **ribuan peringkat** dari dev (terendah #6.308, tertinggi
#14.279) ke final top 50. Judul cassiel bahkan berupa fragmen prompt yang
bocor ("top-15 frame 11 navy masthead the world in one day serif fr…").
Ini bukan bukti bahwa gaya gelap/teks lebih baik — n=4, dan ketiganya
berada di peringkat #33–40, bukan top 10. Yang bisa dikatakan: **di final,
juri tidak menghukum penyimpangan dari template** — dua bahasa visual yang
bertolak belakang sama-sama bisa masuk 50 besar. Di dev, keempat entri ini
terkubur (WR dev 96,07–97,30%, jauh di bawah cutoff dev top 50 98,867%)
karena 12 laga tidak cukup untuk mengangkat mereka.

### 3.4 Jumlah cerita di judul: tidak ada pola

Final top 10 mengklaim 37, 31, 37, 37, —, 24, 33, —, 33, — cerita.
Final #6 loohan hanya 24 cerita dan tetap #6; tiga dari top 10 tidak
menyebut jumlah sama sekali. Dev top 10 mengklaim 39, —, 40 (tertulis
"forty"), —, 35, 36, —, 23, —, 31 — rentang yang sama. **Jumlah cerita
bukan pembeda.** Satu detail faktual: dev #4 zesty-raven-10 menulis
"Saturday 4 December" di judulnya — 4 Desember 2026 adalah hari **Jumat**,
bukan Sabtu. Tidak satu pun dari final top 50 yang salah hari di judulnya.
Bukti lemah (n=1), dicatat sebagai hipotesis, bukan kesimpulan: ketelitian
faktual mungkin ikut dinilai di final yang sampelnya besar.

---

## 4. Apa peran waktu submit?

**Jawaban singkat: tidak ada — kecuali satu pola di dalam subset dev top 50.**

| Uji | Hasil |
|---|---|
| Spearman (jam submit, final_rank), final top 50 | **−0,053** (nol) |
| Median final rank, submit 4 Des UTC (n=17) vs 5 Des (n=33) | #28 vs #25 |
| Median jam submit final top 10 vs final #41–50 | 38,2 jam vs 36,8 jam |
| Median jam submit dev top 10 vs final top 10 | 38,2 jam vs 38,2 jam (identik) |
| Spearman (jam submit, dev_rank), dev top 50 | −0,404 |
| Median peringkat FINAL dev-top-50 yang submit 4 Des (n=22) vs 5 Des (n=28) | **#1.738 vs #807** |

Rentang jam submit final top 50 mencakup seluruh jendela (1,9–47,9 jam sejak
4 Des 00:00 UTC): yang paling awal (waphanan, final #9, jam 1,9) dan yang
paling akhir (trump, final #13, jam 47,9) sama-sama di 15 besar. **Tidak ada
keuntungan submit awal atau akhir.**

Satu-satunya sinyal waktu ada di dalam subset dev top 50: entri dev-top-50
yang disubmit 5 Des bertahan lebih baik di final (median #807) daripada yang
disubmit 4 Des (median #1.738; rata-rata #1.248 vs #2.258). Korelasi
Spearman jam-submit vs peringkat-final di subset ini −0,398. Penjelasan
yang paling masuk akal — dan ini spekulasi yang ditandai sebagai spekulasi —
adalah seleksi: yang submit belakangan sempat melihat papan dev / mengulang
iterasi. Tetapi data ini **tidak bisa membuktikan** mekanisme itu, dan efeknya
tidak terlihat di final top 50 secara keseluruhan. Jangan jadikan "submit
belakangan" sebagai strategi.

---

## 5. Struktur dua tingkat final — temuan yang paling penting untuk dibaca

Papan final **bukan satu papan**:

- **Tingkat 1 — peringkat #1–35:** 35 finalis, masing-masing **54
  pertandingan**. WR 59,03–82,35%. 22 dari 35 punya rekor menang > kalah.
- **Tingkat 2 — peringkat #36–50:** 15 entri, masing-masing **hanya 3
  pertandingan**, semuanya 3-0-0. WR 73,17–73,62%.

Konsekuensinya:

1. **Satu-satunya inversi urutan-WR** di papan final ada tepat di batas
   tingkat: #35 goudanai3a4c (WR 59,03%, rekor 3-7-44) berada di atas #36
   havenquill (WR 73,62%, 3-0-0). Peringkat final = finalis dulu (diurutkan
   WR), baru non-finalis (diurutkan WR). WR 73,62% "kalah" dari WR 59,03%
   karena yang satu hanya main 3 laga.
2. **Garis cutoff hadiah top-50 = 73,1700%** — persis WR entri #50
   quiet-sparrow-59-7958 (3-0-0). Garis hadiah ditentukan oleh entri yang
   hanya dinilai 3 kali, dengan interval **38,91–100%**. Artinya: batas
   hadiah itu sendiri hampir tidak punya presisi.
3. **Median dev rank tingkat 54-laga (#1.571) justru LEBIH BURUK daripada
   tingkat 3-laga (#758)** — jadi status finalis pun tidak dipilih
   berdasarkan dev rank. Dataset ini tidak menjelaskan bagaimana finalis
   dipilih (bukan dev rank, bukan waktu submit: median jam submit 30,0 vs
   33,1 — praktis sama). Ini pertanyaan terbuka untuk panitia/kit, bukan
   sesuatu yang bisa dijawab dari data ini.

---

## 6. Temuan paling mengejutkan

**Gambar yang sama persis, peringkat #1 lalu #1.535.**

Dev #1 satoshi1606 ("Friday 4 December 2026: 39 dated stories, six
continents, editor's note", 12-0-0, WR 99,1643%) jatuh ke final **#1.535**
(WR 64,10%). Gambarnya — yang dinilai di kedua fase — adalah koran satu
halaman yang padat, tajam, dan terbaca, yang secara visual tidak dapat
dibedakan dari final #1 pada perbandingan berdampingan resolusi penuh.
Tidak ada yang "rusak" dari gambar itu. Yang rusak adalah alat ukurnya:
12 pertandingan yang semuanya dimenangkan tidak bisa membedakan #1 dari
#1.535. Ini bukan cerita "dev menipu" — ini cerita **dev tidak mengukur
apa-apa di papan atas**.

Kejutan kedua (hampir setara): **48 dari 50 final top 50 punya WR dev di
bawah cutoff dev top 50.** Pemenang final #1 tarekujjaman ada di dev #458;
#3 vivid-gecko-25 di dev #6.453; #33 cassiel di dev #14.279. Siapa pun yang
memakai papan dev untuk memutuskan "lanjut atau berhenti" pada 4–5 Desember
akan membuang hampir semua pemenang final — termasuk #1-nya.

---

## 7. Rekomendasi konkret untuk bounty gambar berikutnya

1. **Perlakukan dev sebagai gerbang lolos/tidak, BUKAN sebagai papan
   peringkat.** Yang informatif dari dev hanyalah "menang semua 12 laga"
   vs tidak. Urutan 1–50 dev adalah undian lawan — jangan pernah memakai
   dev rank untuk memutuskan resubmit, ganti slot, atau berhenti. (Bukti:
   Spearman −0,01; interval tumpang tindih penuh; 0/10 dev top 10 bertahan.)
2. **Bangun untuk 54 pertandingan, bukan 12.** Final membandingkan entri
   dengan entri kuat lainnya berulang kali. Yang menang adalah yang
   **konsisten mengalahkan sesama entri kuat** (final #1: 42-6-6; #2:
   36-11-7) — bukan yang sekali menang besar. Uji internal harus meniru
   ini: bandingkan kandidat dengan 10+ entri kuat lain berulang kali,
   jangan dengan 2–3 lawan acak.
3. **Jangan kejar template lebih jauh — template sudah jenuh.** ~90% papan
   atas memakai template koran padat yang sama di kedua fase; template itu
   syarat perlu, bukan pembeda. Diferensiasi yang tersisa ada di eksekusi
   resolusi penuh (keterbacaan teks kecil, ketelitian faktual seperti hari
   yang benar, angka yang konsisten) dan — terbukti bisa — keberanian
   keluar dari template (gaya navy/teks cassiel dkk. naik dari dev #14.279
   ke final #33).
4. **Anggap garis cutoff top-50 sebagai kabur sampai laga final selesai.**
   Cutoff 73,1700% ditentukan oleh entri 3-laga dengan interval 38,9–100%.
   Jangan mengambil keputusan slot berdasarkan "aman di atas cutoff" sebelum
   semua laga final dimainkan.
5. **Waktu submit: abaikan.** Tidak ada keuntungan awal/akhir (rho −0,053;
   median hari 4 vs 5 Des: #28 vs #25). Pakai waktu yang ada untuk iterasi,
   bukan untuk mengejar jam submit.
6. **Tanyakan ke panitia/kit sebelum bounty berikutnya: bagaimana finalis
   (54 laga) dipilih?** Data ini membuktikan pemilihannya bukan dev rank
   dan bukan waktu submit — tetapi tanpa jawaban itu, strategi slot tidak
   bisa dirancang dengan benar.

---

## 8. Batasan telaah ini

- Hanya top 50 tiap fase yang tersedia; 30.564 entri final lainnya tidak
  terlihat, jadi korelasi dihitung pada sampel terpotong (top 50), bukan
  populasi penuh. Arah kesimpulannya (dev tidak memprediksi final) justru
  makin kuat karena bias seleksi ini biasanya **membesarkan** korelasi,
  bukan mengecilkannya.
- Rumus pasti `win_rate_pct` (model rating) tidak ada di repo; semua
  pernyataan soal WR bertumpu pada pola W/D/L vs WR yang teramati.
- Penilaian visual dilakukan pada 100 gambar (contact sheet + crop resolusi
  penuh); penilaian gaya adalah kualitatif, tetapi semua klaim kuantitatif
  (statistik piksel, hitungan) dihitung dari file.
- Pemilihan finalis (54 vs 3 laga) tidak dapat dijelaskan dari data ini.

---

## Lampiran — tabel kunci

### A. Final top 10: dev rank asal

| Final | Entri | Dev rank | Dev WR | Final WR |
|---|---|---|---|---|
| #1 | tarekujjaman | #458 | 98,32% | 82,35% |
| #2 | yana-asbes | #158 | 98,50% | 82,02% |
| #3 | vivid-gecko-25 | #6.453 | 97,28% | 80,96% |
| #4 | vinzsenzo | #378 | 98,35% | 80,90% |
| #5 | unxpland | #1.821 | 97,98% | 80,87% |
| #6 | loohan | #88 | 98,72% | 80,84% |
| #7 | witty-wren-67-1757 | #65 | 98,81% | 80,82% |
| #8 | witty-pika-21-1629 | #811 | 98,20% | 80,61% |
| #9 | waphanan | #107 | 98,67% | 79,19% |
| #10 | axzeesix | #217 | 98,44% | 78,72% |

### B. Kenaikan terbesar (final top 50, dari dev rank)

| Final | Entri | Dev rank | Final WR |
|---|---|---|---|
| #33 | cassiel | #14.279 | 66,14% |
| #40 | krorhosnode | #11.254 | 73,45% |
| #35 | goudanai3a4c | #10.871 | 59,03% |
| #34 | hioskom | #7.586 | 59,59% |
| #30 | sunny-koala-34-4089 | #7.137 | 68,69% |
| #3 | vivid-gecko-25 | #6.453 | 80,96% |
| #38 | daring-panda-86-1512 | #6.308 | 73,49% |
| #16 | cobaltwillow-shore | #5.165 | 76,69% |

### C. Tingkat final

| Tingkat | Peringkat | n | Laga | WR |
|---|---|---|---|---|
| Finalis | #1–35 | 35 | 54 | 59,03–82,35% |
| Non-finalis | #36–50 | 15 | 3 (semua 3-0-0) | 73,17–73,62% |

*— Akhir laporan. Semua angka dapat direproduksi dari file CSV/JSON di repo
yang sama; skrip hitung ada di /tmp/news_analysis*.py (sementara) dan
statistik gambar di /tmp/imgstats.json. —*
