# DESKRIPSI ULTRA-DETAIL SLIDE 7 & 8
### Sumber: `Kelompok 1_Siku Kenggol Jari Kesetrum_Sebelum Revisi.pdf` (18 halaman, 16:9, 1440×810 pt)
### Tujuan dokumen: *blueprint* untuk membuat ulang slide 7 & 8 di Gemini AI (image generation) tanpa kehilangan satu pun detail isi maupun desain.

---

## 0. CARA PAKAI DOKUMEN INI

1. **Bagian 1** = *design system* (palet, tipografi, grid, komponen). Pakai ini dulu supaya gaya kedua slide konsisten dan identik dengan PDF.
2. **Bagian 2** dan **Bagian 3** = bedah total slide 7 dan slide 8: setiap teks ditulis **verbatim** (persis seperti di PDF, termasuk simbol `≈`, `±`, `mV`, superscript), setiap kartu diberi posisi dalam **persen kanvas** dan **piksel (kanvas 1440×810)**.
3. **Bagian 4** = prompt siap-tempel untuk Gemini (2 varian per slide: (a) prompt gambar infografis penuh, (b) prompt "layout-only" bila ingin teks dirapikan sendiri di Canva/PowerPoint).
4. **Bagian 5** = checklist QC + daftar kesalahan yang paling sering muncul saat generate ulang.
5. Folder `referensi/` berisi potongan resolusi tinggi tiap zona asli (untuk dibandingkan / dijadikan image reference), dan `peta-tata-letak-slide-7.png` / `-8.png` adalah wireframe berlabel zona.

> **Format kanvas:** 16:9, 1440×810 (rasio 1,7778). Semua koordinat di dokumen ini memakai sistem ini: `x` dari kiri, `y` dari atas, dalam persen (%) dan/atau piksel (px). Contoh `x 2,5% → 36 px`.
> **Margin aman:** konten tidak pernah masuk lebih dari **1,5% (≈21 px)** dari tepi, kecuali hiasan sudut.

---

# BAGIAN 1 — DESIGN SYSTEM (WAJIB SAMA UNTUK KEDUA SLIDE)

## 1.1 Palet warna (hasil sampling piksel dari PDF)

| Nama | HEX | Pemakaian |
|---|---|---|
| **Maroon utama** | `#6A0009` → `#5E0009` | isi pil header kartu, kartu langkah, header tabel, blok "Catatan Penting", blok Sumber |
| **Maroon gelap (teks)** | `#64070A` | teks judul besar di bilah kuning, teks kartu langkah |
| **Merah bata aksen** | `#A5301F` / `#C0562A` | garis tepi kartu (1,5–2 px), garis pemisah, panah |
| **Kuning emas (utama)** | `#FED75B` / `#FCD250` | bilah judul, chip subjudul, lingkaran angka, ikon |
| **Kuning muda (tint)** | `#FEE999` | kotak rumus Nernst, latar pil nomor |
| **Krem latar** | `#FBF6EE` | latar kanvas (bukan putih murni) |
| **Putih kartu** | `#FFFFFF` | isi kartu |
| **Pink lembut** | `#FBD2D2` / `#FDE9E9` | kotak rumus ke-2 Nernst, pita fase depol., chip NO AP |
| **Peach / oranye muda** | `#FAEADD` / `#F6D8A2` | pita fase repolarisasi, chip hasil K⁺ |
| **Lavender** | `#E6DEF2` | pita fase hiperpolarisasi |
| **Merah–magenta ion Na⁺** | `#AA4253` (bola), teks `#B0122F` | semua label/bola Na⁺ |
| **Biru ion K⁺** | `#4A80CC` (bola), teks `#1D5FA8` | semua label/bola K⁺ |
| **Abu teks sekunder** | `#3A3A3A` | bullet/isi paragraf |
| **Abu catatan kaki** | `#6E6E6E` | caption kecil, sitasi, legenda |

**Aturan warna:** maroon **tidak pernah** dipakai untuk latar penuh slide; hanya untuk blok/pil/header. Latar selalu krem. Kuning hanya untuk judul, angka, dan highlight.

## 1.2 Tipografi

| Peran | Font rekomendasi | Ukuran (pd 1440×810) | Gaya |
|---|---|---|---|
| Judul slide | **Poppins ExtraBold / Montserrat ExtraBold** | 40–44 px (≈ 26–28 pt) | Bold, tracking −1%, warna `#64070A` |
| Subjudul | Poppins SemiBold Italic | 20–22 px | Italic, `#6E1A14` |
| Header kartu (di pil maroon) | Poppins Bold | 16–17 px | Putih |
| Judul di dalam kartu langkah | Poppins Bold | 17–19 px | Putih/kuning muda |
| Isi bullet & paragraf | **Inter / Source Sans / Nunito Sans** | 14,5–15,5 px (line-height 1,35) | Regular, `#3A3A3A` |
| Label rumus | **Cambria Math / STIX / Times italic** | 22–28 px | Italic matematis |
| Caption / sitasi | Inter Italic | 9,5–11 px | `#6E6E6E`, italic |
| Angka dalam lingkaran | Poppins ExtraBold | 16–18 px | `#5E0009` di atas kuning |

Rasio ukuran: judul : subjudul : header kartu : body : caption = **44 : 21 : 16,5 : 15 : 10**.

## 1.3 Grid & komponen bersama

- **Grid:** 12 kolom, gutter 14 px, margin luar 20 px. Jarak antar kartu **10–12 px**.
- **Sudut:** kartu besar radius **14–16 px**; pil header radius **13 px** (kapsul); chip radius **9 px**; kartu langkah slide 8 radius **18 px**.
- **Bayangan:** sangat halus — `0 2px 6px rgba(90,0,10,0,10)`. Tidak boleh drop-shadow keras.
- **Garis tepi kartu:** 1,5–2 px, warna `#C07878` atau `#A5301F` (kartu besar), `#E0B4B4` (kartu di dalam kartu).
- **Header pil kartu (komponen kunci):** pil maroon `#6A0009`, tinggi **32 px**, teks putih bold, diawali **lingkaran ikon kuning Ø 34 px** yang *menumpuk ke kiri* (setengah keluar pil) dengan ikon garis maroon di dalamnya. Ikon: 💡 (ide), ⚛/atom (distribusi), ⚙ (pompa), 🧮/kalkulator (rumus), 🧪/labu (contoh hitung), 📊 (interpretasi), ⚡ (all-or-none), 🌡/grafik (grafik potensial).
- **Bullet:** kotak persegi kecil **7×7 px** maroon (bukan titik bulat), jarak ke teks 9 px, jarak antar-bullet 8–10 px.
- **Hiasan sudut (khas deck ini):** di **pojok kanan-atas** ada *swoosh* dua lapis — pita maroon lebar + pita kuning di bawahnya, melengkung diagonal dari atas. Di **pojok kiri-bawah** ada pola **titik-titik (dot grid)** maroon yang makin memudar ke tepi. Keduanya dekoratif dan tidak boleh menabrak konten.

## 1.4 Struktur vertikal baku (kedua slide)

```
y 0–6,5%      bilah judul kuning (kapsul, x 4%–69% p7 / 4%–54% p8) + garis miring maroon-oranye di kirinya
y 6,5–11%     chip subjudul kuning (italic)
y 8–60%       ROW 1 (p7: 3 kartu) / (p8: 3 kolom)
y 60–90%      ROW 2
y 90–100%     FOOTER (pita krem, 3 blok: catatan/kegunaan/catatan penting/sumber)
```

---

# BAGIAN 2 — SLIDE 7

## 2.1 Identitas & fungsi slide

| Item | Isi |
|---|---|
| **Nomor halaman** | 7 dari 18 |
| **Judul** | **"Listrik Tubuh Berasal dari Pergerakan Ion, Bukan Kabel"** |
| **Subjudul (pertanyaan pemandu)** | **"Bagaimana perbedaan konsentrasi ion menghasilkan potensial listrik pada neuron?"** |
| **Tesis slide** | Potensial listrik saraf bukan "kabel", melainkan **konsekuensi matematis** dari distribusi ion Na⁺/K⁺ yang tidak simetris + pompa ATPase yang menjaga gradien; besarnya dihitung dengan **persamaan Nernst**. |
| **Fungsi dalam alur deck** | Jembatan dari mekanika (slide 5–6) ke elektrofisiologi (slide 8). Slide 7 = "**dari mana listriknya**", slide 8 = "**bagaimana ia jadi impuls**". |
| **Kepadatan** | Sangat tinggi (7 blok informasi + 3 rumus + 1 tabel + 4 sitasi). Desain harus *dashboard*, bukan slide bullet biasa. |

## 2.2 Anatomi tata letak (row 1: 3 kartu, row 2: 4 kartu)

| Zona | x (%) | y (%) | px (1440×810) | Isi |
|---|---|---|---|---|
| Bilah judul | 4,0–69,2 | 1,3–6,4 | 58, 11 → 996, 52 | judul 1 baris |
| Chip subjudul | 4,0–60,0 | 6,0–11,0 | 58, 49 → 864, 89 | subjudul italic |
| **Kartu A** | 1,3–21,7 | 10,2–59,6 | 19, 83 → 313, 483 | "Mengapa Neuron Memiliki Aktivitas Listrik?" |
| **Kartu B** | 22,5–65,4 | 10,2–59,6 | 324, 83 → 942, 483 | "Distribusi Ion Na⁺ dan K⁺" (+ tabel mini + interpretasi) |
| **Kartu C** | 66,2–99,1 | 10,2–59,6 | 953, 83 → 1427, 483 | "Pompa Na⁺/K⁺-ATPase" |
| **Kartu D (Nernst)** | 1,2–22,5 | 61,5–86,5 | 17, 498 → 324, 700 | rumus umum + rumus 37 °C |
| **Kartu E (variabel)** | 23,8–41,7 | 61,5–86,5 | 343, 498 → 600, 700 | tabel 6 baris keterangan simbol |
| **Kartu F (contoh hitung)** | 42,8–75,0 | 61,5–86,5 | 616, 498 → 1080, 700 | dua kolom: Na⁺ dan K⁺ |
| **Kartu G (interpretasi)** | 75,6–99,1 | 61,5–86,5 | 1088, 498 → 1427, 700 | 3 bullet + catatan miring |
| **Footer** | 0–100 | 90,0–100 | 0, 729 → 1440, 810 | 3 blok: Kegunaan / Catatan Penting / Sumber |

> Perhatikan: **kartu C sengaja lebih sempit** karena sub-kartu "Interpretasi" sudah "memakan" sisi kanan kartu B. Baris bawah (D–G) memakai lebar tidak sama (4 kartu dengan lebar 22% / 18% / 32% / 23%) — ini memberi ritme visual, jangan disamakan lebarnya.

---

## 2.3 KARTU A — "Mengapa Neuron Memiliki Aktivitas Listrik?" (x 1,3–21,7% | y 10,2–59,6%)

**Header kartu:** pil maroon + ikon **bola lampu** di lingkaran kuning. Teks putih bold **2 baris**:
> `Mengapa Neuron Memiliki`
> `Aktivitas Listrik?`

**Isi (4 bullet, verbatim):**

1. > Neuron memiliki membran sel yang memisahkan cairan intraseluler dan ekstraseluler.
2. > Membran sel berupa lapisan ganda fosfolipid yang membatasi perpindahan ion bermuatan.
3. > Ion dapat melewati membran melalui protein kanal dan transporter tertentu.
4. > Perbedaan distribusi ion menyebabkan terbentuknya perbedaan potensial listrik antara bagian dalam dan luar sel.

**Ilustrasi (bawah, memenuhi sisa kartu, ± x 4–19%, y 40–56%):**
- Ilustrasi 3D **neuron utuh** warna oranye-emas (soma + dendrit bercabang kiri + akson bermielin ungu dengan 4–5 ruas *myelin* + terminal bercabang di kanan), menghadap **kanan**, gaya semi-realistis/3D render, bukan kartun.
- Di bawah ilustrasi: **chip kapsul kuning muda** bertuliskan **`Neuron`** (Poppins SemiBold, 12 px, maroon).
- Fungsi visual: pengingat anatomi sebelum masuk ke skala molekuler.

**Rasio kartu:** ± 44% tinggi untuk teks, 56% untuk ilustrasi. Kartu tanpa gambar tabel/rumus.

---

## 2.4 KARTU B — "Distribusi Ion Na⁺ dan K⁺" (x 22,5–65,4% | y 10,2–59,6%)

Kartu terpadat. Di dalamnya ada **3 sub-zona**: (b1) diagram membran, (b2) tabel konsentrasi, (b3) sub-kartu interpretasi di kanan bawah.

**Header kartu:** pil maroon + ikon **atom/orbit** di lingkaran kuning. Teks:
> `Distribusi Ion Na⁺ dan K⁺`

### b1. Diagram penampang membran (x ±24–47%, y ±13–33%)

- **Latar:** bidang putih–pink sangat pucat, tanpa border tebal.
- **Dua label ruang** berupa chip krem kecil:
  - kiri-atas: **`Ruang ekstraseluler`** / di baris kedua **`(luar sel)`**
  - kiri-bawah: **`Ruang intraseluler`** / **`(dalam sel)`**
- **Membran fosfolipid:** dua baris *head* biru muda bulat (atas & bawah) + *ekor* kuning-oranye zig-zag di tengah; tebal membran ± 18 px, membentang horizontal.
- **Dua protein kanal** menembus membran:
  - **Kanal pink-magenta** (untuk Na⁺) di kiri-tengah, dengan **panah merah tebal menunjuk ke BAWAH (masuk sel)**.
  - **Kanal biru** (untuk K⁺) di kanan-tengah, dengan **panah biru tebal menunjuk ke ATAS (keluar sel)**.
- **Bola ion 3D:** kiri = banyak bola **merah-magenta** berlabel `Na⁺` (dominan di atas membran, hanya 2–3 di bawah); kanan = banyak bola **biru** berlabel `K⁺` (dominan di bawah membran, hanya 2–3 di atas). Bola diberi *glossy highlight* dan ada beberapa bola *out-of-focus* (blur) untuk kesan kedalaman.
- **Dua chip hasil** di bawah membran:
  - chip pink: **`Na⁺`** baris 1, **`(cenderung masuk)`** baris 2
  - chip biru muda: **`K⁺`** baris 1, **`(cenderung keluar)`** baris 2

### b2. Tabel mini konsentrasi (x ±26–43%, y ±42–55%)

Header tabel maroon, 4 kolom; baris Na⁺ diberi tint pink, baris K⁺ tint biru:

| Jenis Ion | Luar Sel | Dalam Sel | Konsentrasi Dominan |
|---|---|---|---|
| **Na⁺** | 145 mM | 12 mM | **Luar sel** |
| **K⁺** | 4 mM | 155 mM | **Dalam sel** |

**Caption miring di bawah tabel (9,5 px, abu):**
> `Nilai merupakan contoh konsentrasi tipikal neuron (Clark et al., 2008; Purves et al., 2001).`

### b3. Sub-kartu "Interpretasi" (x ±47–64%, y ±14–55%)

Pil kecil maroon bertuliskan **`Interpretasi`** (tanpa ikon). Isi 3 bullet:
1. > Na⁺ cenderung masuk ke sel mengikuti gradien elektrokimia apabila kanalnya terbuka.
2. > K⁺ cenderung keluar dari sel mengikuti gradien elektrokimia apabila kanalnya terbuka.
3. > Pergerakan ion menyebabkan perubahan distribusi muatan di sekitar membran.

> **Catatan desain penting:** sub-kartu ini **berdiri sendiri** (border tipis pink, sudut membulat) dan **tidak** menyentuh tabel — inilah sumber kesan "kartu B punya anak kartu".

---

## 2.5 KARTU C — "Pompa Na⁺/K⁺-ATPase" (x 66,2–99,1% | y 10,2–59,6%)

**Header:** pil maroon + ikon **roda gigi**. Teks:
> `Pompa Na⁺/K⁺-ATPase`

**Ilustrasi (kiri, x ±68–81%, y ±13–53%):**
- Membran fosfolipid horizontal dengan **satu protein pompa ungu besar** (bentuk dua lobus, seperti *funnel*/corong) menembus membran.
- Label chip krem di tengah protein: **`Na⁺/K⁺-`** / **`ATPase`**.
- **Panah merah tebal ke ATAS**, di atasnya 3 bola merah `Na⁺` + chip krem **`3 Na⁺`** / **`keluar`**.
- **Panah biru tebal ke BAWAH**, dengan 1 bola biru `K⁺` + chip biru **`2 K⁺`** / **`masuk`**.
- **Bintang ledakan (starburst) kuning** bertulisan **`ATP`** di kiri-bawah, lalu **panah oranye** menuju protein, dan panah oranye lain menuju **`ADP`** (elips ungu muda) **`+`** **`Pᵢ`** (lingkaran peach) — menggambarkan hidrolisis ATP.

**Isi (5 bullet, kanan, x ±82–98%):**
1. > Protein transpor aktif pada membran sel.
2. > Mengeluarkan 3 ion Na⁺ dari dalam sel.
3. > Memasukkan 2 ion K⁺ ke dalam sel.
4. > Menggunakan energi dari hidrolisis 1 molekul ATP.
5. > Mempertahankan gradien elektrokimia yang dibutuhkan untuk aktivitas listrik neuron.

**Sitasi (italic, 10 px):**
> `(Pirahanchi et al., 2023; Clark et al., 2018)`

---

## 2.6 KARTU D — "Persamaan Nernst" (x 1,2–22,5% | y 61,5–86,5%)

**Header:** pil maroon + ikon **kalkulator**. Teks: **`Persamaan Nernst`**

**Kotak kuning muda (radius 10, border kuning tua) — rumus umum, rata tengah:**

> **E_ion = (RT / zF) · ln ( [ion]_luar / [ion]_dalam )**

Render: `E_ion` italic bold, `R T` di atas garis pecahan, `zF` di bawah; `ln` tegak; isi kurung adalah pecahan vertikal dengan subskrip `luar` dan `dalam`.

**Teks penghubung (13 px, bold ringan):**
> `Untuk suhu tubuh 37 °C (≈ 310 K):`

**Kotak pink (radius 10, border pink tua) — rumus praktis, rata tengah:**

> **E_ion = (61,5 / z) · log₁₀ ( [ion]_luar / [ion]_dalam )  mV**

> **Detail kritis:** angka `61,5` (bukan 61,51 / 61,54 — di PDF tertulis **61,5**), memakai **log₁₀** (bukan ln), dan satuan **mV** ditulis *setelah* kurung.

---

## 2.7 KARTU E — "Keterangan Variabel" (x 23,8–41,7% | y 61,5–86,5%)

**Header:** pil maroon **lebih tipis/pendek** (hanya selebar ± 55% kartu) + ikon kecil. Teks: **`Keterangan Variabel:`** — *posisinya sedikit "menonjol" keluar dari kartu*, menimpa tepi atas kartu.

**Tabel 6 baris** (header: `Simbol` | `Arti`), isi verbatim:

| Simbol | Arti |
|---|---|
| **E_ion** | Potensial kesetimbangan ion (V) |
| **R** | Konstanta gas universal (8,314 J/mol·K) |
| **T** | Suhu absolut (K) |
| **z** | Valensi atau muatan ion |
| **F** | Konstanta Faraday (≈96.485 C/mol) |
| **\[ion\]_luar** | Konsentrasi ion di luar sel |
| **\[ion\]_dalam** | Konsentrasi ion di dalam sel |

> Tabel ini **6 baris data** di bawah satu header maroon (`Simbol | Arti`) — jadi 7 baris total. Dua baris terakhir adalah `[ion]_luar` dan `[ion]_dalam`. Garis horizontal tipis pink memisahkan baris; tanpa garis vertikal antar kolom; simbol dicetak italic.

---

## 2.8 KARTU F — "Contoh Perhitungan Nernst" (x 42,8–75,0% | y 61,5–86,5%)

**Header:** pil maroon + ikon **labu erlenmeyer**. Teks: **`Contoh Perhitungan Nernst`**

Kartu ini terbagi **dua kolom sejajar** dipisah garis vertikal tipis pink.

### Kolom 1 — header chip **pink**: `1. Potensial Kesetimbangan Na⁺`

> **Diketahui:**
> ▪ **[Na⁺] luar = 145 mM**
> ▪ **[Na⁺] dalam = 12 mM**
> ▪ **z = +1**

> **E_Na = 61,5 · log₁₀ ( 145 / 12 )**

Hasil (pil pink, teks putih bold):
> **E_Na ≈ +66,6 mV**

### Kolom 2 — header chip **biru**: `2. Potensial Kesetimbangan K⁺`

> **Diketahui:**
> ▪ **[K⁺] luar = 4 mM**
> ▪ **[K⁺] dalam = 155 mM**
> ▪ **z = +1**

> **E_K = 61,5 · log₁₀ ( 4 / 155 )**

Hasil (pil biru, teks putih bold):
> **E_K ≈ −97,7 mV**

> **Detail kritis:** `145/12` → **+66,6 mV** (positif, karena Na⁺ lebih banyak di luar). `4/155` → **−97,7 mV** (negatif, karena K⁺ lebih banyak di dalam). Gunakan **tanda ± / ≈** yang sama dengan PDF, jangan "=" untuk hasil.

---

## 2.9 KARTU G — "Interpretasi Hasil" (x 75,6–99,1% | y 61,5–86,5%)

**Header:** pil maroon + ikon **diagram batang**. Teks: **`Interpretasi Hasil`**

**3 bullet:**
1. > E_Na positif menunjukkan kecenderungan Na⁺ untuk mencapai kesetimbangan pada potensial positif terhadap bagian luar sel.
2. > E_K negatif menunjukkan bahwa potensial kesetimbangan K⁺ berada pada kondisi bagian dalam sel lebih negatif terhadap bagian luar.
3. > Nilai tersebut berbeda dari potensial membran istirahat yang biasanya sekitar −70 mV.

**Catatan miring kecil (9,5 px, di bawah bullet):**
> `Catatan: Hasil hitung merupakan pendekatan berdasarkan konsentrasi tipikal dan suhu 37 °C. Nilai aktual bergantung pada konsentrasi ion masing-masing neuron.`

---

## 2.10 FOOTER slide 7 (y 90–100%, pita krem `#FDFBF7`)

Tiga blok horizontal, dipisah ruang kosong (bukan garis penuh):

**Blok 1 (x 0,5–42%):** lingkaran kuning berisi ikon **target** (bullseye) + pil maroon **`Kegunaan Persamaan Nernst:`** →
> `Menghitung potensial kesetimbangan suatu jenis ion berdasarkan perbedaan konsentrasi di kedua sisi membran (Purves et al., 2001).`

**Blok 2 (x 42,5–76%):** lingkaran kuning berisi ikon **segitiga peringatan** + pil maroon **`Catatan Penting:`** →
> `Persamaan Nernst tidak menghitung potensial membran istirahat keseluruhan. Untuk menghitung potensial membran ketika beberapa jenis ion memiliki permeabilitas berbeda, digunakan persamaan Goldman–Hodgkin–Katz.`

**Blok 3 (x 76,5–99%):** kartu maroon solid, di dalamnya ikon **buku terbuka** kuning + teks putih:
> **`Sumber:`**
> `Clark et al. (2018); Pirahanchi et al. (2023);`
> `Purves et al. (2001).`

---

## 2.11 Hirarki visual slide 7 (urutan mata pembaca)

1. Judul (besar, kiri-atas) → 2. Tiga header kartu maroon (A-B-C) → 3. Diagram membran (b1, paling "berwarna" & tengah) → 4. Rumus Nernst (kuning mencolok di kiri-bawah) → 5. Dua hasil angka **+66,6** dan **−97,7** (pil berwarna) → 6. Footer sitasi.

Kunci desain: **mata harus "ditarik" ke tengah-atas (membran) lalu jatuh ke kiri-bawah (rumus) lalu berhenti di angka hasil.** Jangan menaruh elemen kuning besar di kanan bawah — akan memecah alur.

---

# BAGIAN 3 — SLIDE 8

## 3.1 Identitas & fungsi slide

| Item | Isi |
|---|---|
| **Nomor halaman** | 8 dari 18 |
| **Judul** | **"Bagaimana Impuls Listrik Saraf Terbentuk?"** |
| **Subjudul** | **"Dari perubahan potensial membran menuju terbentuknya potensial aksi."** |
| **Tesis slide** | Potensial aksi adalah **urutan 5 fase** (istirahat → depolarisasi → repolarisasi → hiperpolarisasi → pemulihan) yang dihasilkan oleh **buka-tutup kanal ion berpintu tegangan**; grafiknya berbentuk *spike*, dan sinyalnya mengikuti prinsip **all-or-none** + pengkodean frekuensi. |
| **Fungsi dalam alur deck** | Kelanjutan langsung slide 7: 7 menjelaskan **sumber gradien**, 8 menjelaskan **peristiwa yang memanfaatkan gradien itu**. |
| **Metafora visual** | "Monitor EKG untuk neuron" — grafik spike jadi bintang utama, semua elemen lain adalah anotasi. |

## 3.2 Anatomi tata letak (3 kolom)

| Zona | x (%) | y (%) | px | Isi |
|---|---|---|---|---|
| Bilah judul | 4,0–54,0 | 1,3–6,4 | 58, 11 → 778, 52 | judul 1 baris |
| Subjudul | 54,5–99,0 | 2,5–11,0 | 785, 20 → 1426, 89 | **2 baris**, rata kiri, italic, tanpa kotak (teks langsung di krem) + chevron `»` maroon di kirinya |
| **Kolom 1** (stepper) | 1,6–14,9 | 8,0–82,0 | 23, 65 → 215, 664 | 5 kartu langkah + teks bullet di kanannya |
| **Kolom 2 atas** (grafik) | 28,7–77,2 | 8,7–65,9 | 413, 70 → 1112, 534 | kartu besar "Grafik Potensial Aksi Neuron" |
| **Kolom 2 bawah** (tabel) | 27,0–77,2 | 60,0–71,7 | 389, 486 → 1112, 581 | tabel 7 kolom × 3 baris |
| **Kolom 2 paling bawah** (alur) | 27,0–77,2 | 72,0–80,5 | 389, 583 → 1112, 652 | "Inti Mekanisme Setiap Fase" → 5 chip berpanah |
| **Kolom 3** (kanal ion) | 78,5–99,3 | 8,0–68,5 | 1130, 65 → 1430, 555 | kartu "Perubahan Kanal Ion Selama Potensial Aksi" (5 baris) |
| **Footer** | 0–100 | 84,0–100 | 0, 680 → 1440, 810 | 4 blok horizontal (catatan / all-or-none / penjelasan / sumber) |

> **Perhatikan tumpang-tindih yang disengaja:** kartu grafik (kolom 2) **menjorok ke kanan** sampai 77,2% sehingga **menutupi/menempel** kartu kanal ion di 78,5% — keduanya hampir bersentuhan (jarak ± 1,3%). Ini membuat slide terasa padat & "satu kesatuan dashboard".

---

## 3.3 KOLOM 1 — Stepper 5 fase (x 1,6–14,9%)

Lima **kartu maroon bersudut sangat membulat (radius ± 18 px)**, ditumpuk vertikal, masing-masing **didahului lingkaran kuning bernomor** yang menumpuk di sudut kiri-atas kartu (setengah keluar kartu). Di **kanan** setiap kartu, sejajar, ada **3–4 bullet** hitam (bukan di dalam kartu maroon).

| # | Kartu maroon (judul, teks putih) | Nilai (baris 2, lebih kecil, kuning muda) | Bullet di kanan (verbatim) |
|---|---|---|---|
| **1** | `Potensial Membran Istirahat` | `(± −70 mV)` | ▸ Bagian dalam neuron lebih negatif daripada luar. ▸ Dipengaruhi distribusi ion, terutama K⁺, dan permeabilitas selektif membran. ▸ Nilai tipikal ± −70 mV. |
| **2** | `Depolarisasi (menuju` | `(+30 s.d. +40 mV))` | ▸ Rangsangan mencapai ambang (± −55 mV). ▸ Kanal Na⁺ berpintu tegangan terbuka. ▸ Na⁺ masuk mengikuti gradien elektrokimia. ▸ Potensial membran menjadi semakin positif (± +30 s.d. +40 mV). |
| **3** | `Repolarisasi (menurun` | `menuju −70 mV)` | ▸ Kanal Na⁺ mengalami inaktivasi. ▸ Kanal K⁺ berpintu tegangan terbuka. ▸ K⁺ keluar dari sel. ▸ Potensial membran kembali menjadi lebih negatif. |
| **4** | `Hiperpolarisasi` | `(± −80 mV)` | ▸ Kanal K⁺ tidak langsung menutup. ▸ K⁺ masih keluar dari sel. ▸ Potensial membran menjadi lebih negatif daripada istirahat (± −80 mV). |
| **5** | `Pemulihan (kembali` | `ke ± −70 mV)` | ▸ Kanal K⁺ menutup secara bertahap. ▸ Kanal Na⁺ kembali ke kondisi siap. ▸ Pompa Na⁺/K⁺ mempertahankan gradien ion agar neuron siap menghasilkan potensial aksi berikutnya. |

> **Detail kritis (jangan diperbaiki, ini memang di PDF):** penulisan `(menuju` dan `(+30 s.d. +40 mV))` memiliki **tanda kurung tidak seimbang** — jika ingin "sebelum revisi" persis, pertahankan; jika versi bersih, tulis `(menuju +30 s.d. +40 mV)`.
> Setiap kartu juga memuat **mini-ilustrasi membran** di dalamnya (di sisi kanan kartu maroon): fase 1 = kanal ungu tertutup; fase 2 = kanal pink terbuka + bola Na⁺ di atas; fase 3 = kanal biru + bola K⁺ keluar; fase 4 = kanal biru + lebih banyak K⁺ keluar; fase 5 = pompa ungu + ion seimbang. Ukuran mini-ilustrasi ± 60×70 px, bergaya 3D glossy.

---

## 3.4 KOLOM 2A — Kartu "Grafik Potensial Aksi Neuron" (x 28,7–77,2% | y 8,7–65,9%)

**Header:** lingkaran kuning besar (ikon **garis EKG/spike**) + pil maroon sangat lebar. Teks putih bold:
> `Grafik Potensial Aksi Neuron`

**Sumbu & skala:**
- **Sumbu-Y:** `Potensial Membran (mV)` — label 3 baris, vertikal di kiri; tick dari **+60** di atas sampai **−100** di bawah: `+60, +40, +20, 0, −20, −40, −60, −80, −100` (jarak antar-tick 20 mV). Panah sumbu naik.
- **Sumbu-X:** `Waktu (ms)` di kanan bawah; tick `0 · 1 · 2 · 3 · 3,5 · 4,5 · 5,5 · 6,5` (perhatikan tick **tidak** linier seragam di bagian akhir: 3 → 3,5 → 4,5 → 5,5 → 6,5). Panah sumbu ke kanan.

**Kurva (satu garis tebal ± 4–5 px):**
- Warna **merah tua `#8E0B15`** pada bagian naik (0 → puncak), lalu **cokelat gelap `#5A2E1E`** pada bagian turun (puncak → lembah), lalu kembali merah-cokelat saat pemulihan; ada *glow* tipis.
- Bentuk: datar di **≈ −70 mV** (x 0–1,3 ms) → naik tajam setelah **titik 2** (−55 mV, x ≈ 2 ms) → **puncak +35 mV** (x ≈ 3,5 ms) → turun melewati 0 → **lembah −80 mV** (x ≈ 5,5 ms) → naik kembali ke **−70 mV** (x ≈ 6,5 ms).

**Marker bernomor (lingkaran kuning, isi maroon, Ø ± 20 px) di sepanjang kurva:**

| Marker | Posisi di kurva | Nilai |
|---|---|---|
| **1** | datar awal | `≈ −70 mV` |
| **2** | saat kurva memotong garis ambang | `≈ −55 mV` (label chip kuning "Ambang ≈ −55 mV") |
| **3** | di puncak | **`3.5`** (ditulis desimal 3,5 di dalam lingkaran) |
| **4** | di tengah turun | (repolarisasi) |
| **5** | di lembah | `≈ −80 mV` |
| **6** | di ujung pemulihan | `Kembali ke istirahat (± −70 mV)` di chip kuning |

**Garis ambang:** garis **putus-putus** (dashed) horizontal merah gelap pada **−55 mV**, membentang penuh lebar grafik. Legenda di bawah grafik: garis putus-putus + teks **`Ambang rangsangan (± −55 mV)`** dan satu entri legenda kedua (teks kecil tidak terbaca sempurna di PDF — rekomendasi: `Potensial aksi (skema)`).

**Pita fase (background bands vertikal, sangat transparan):**
- **Pink `#FDE9E9`** — dari x ≈ 2 sampai 3 ms → label chip pink tua **`Depolarisasi`** / **`(Na⁺ masuk)`**
- **Peach `#FAEADD`** — dari x ≈ 3 sampai 4,5 ms → label chip peach **`Repolarisasi`** / **`(K⁺ keluar)`**
- **Lavender `#E6DEF2`** — dari x ≈ 4,5 sampai 6 ms → label chip lavender **`Hiperpolarisasi`** / **`(K⁺ masih keluar)`**

**Chip nilai tambahan (kuning muda, di atas puncak & lembah):** `≈ +35 mV` dan `≈ −80 mV` dan `≈ −70 mV` (dua kali, di kiri dan kanan).

> **Detail kritis:** puncak ditulis **≈ +35 mV** (di label chip) tetapi marker puncaknya bertuliskan **3.5** (nomor tahap). Jangan tertukar: **3.5 = nomor** titik, **+35 mV = nilai**.

---

## 3.5 KOLOM 2B — Tabel ringkasan fase (x 27,0–77,2% | y 60,0–71,7%)

Tabel **7 kolom**; header maroon dengan kode warna per fase (Istirahat = cokelat muda, **Depolarisasi = merah terang**, **Hiperpolarisasi = ungu**, Pemulihan = oranye muda).

| Tahap | Istirahat | Ambang | Depolarisasi | Repolarisasi | Hiperpolarisasi | Pemulihan |
|---|---|---|---|---|---|---|
| **Potensial (Ilustratif)** | ≈ −70 mV | ≈ −55 mV | **Menuju +30 s.d. +40 mV** | Menurun menuju −70 mV | ≈ −80 mV | Kembali ke ≈ −70 mV |
| **Peristiwa utama** | Membran pada kondisi istirahat | Kanal Na⁺ mulai teraktivasi | Na⁺ masuk (depolarisasi) | K⁺ keluar dan kanal Na⁺ inaktif | K⁺ masih keluar | Kanal K⁺ menutup dan kondisi dipulihkan |

> Baris kedua pada kolom Hiperpolarisasi di PDF **berlatar biru sangat pucat**, baris Pemulihan **berlatar krem-oranye** — kode warna ini penting untuk keterbacaan.

---

## 3.6 KOLOM 2C — Alur "Inti Mekanisme Setiap Fase" (x 27,0–77,2% | y 72,0–80,5%)

Sebuah kartu berisi **blok maroon di kiri** bertuliskan (putih, 2 baris):
> `Inti` / `Mekanisme` / `Setiap Fase:`

lalu **5 chip berwarna krem (radius 10)** berurutan ke kanan, dihubungkan **panah merah** (▸), masing-masing didahului **lingkaran kuning bernomor 1–5** yang menumpuk di sudut kiri-atas chip:

| # | Judul chip (maroon, bold) | Isi chip (2–3 baris) |
|---|---|---|
| 1 | **Istirahat** | `K⁺ dominan (efluks) → ≈ −70 mV` |
| 2 | **Depolarisasi** | `Kanal Na⁺ terbuka → Na⁺ masuk → membran positif` |
| 3 | **Repolarisasi** | `Na⁺ inaktif, K⁺ terbuka → K⁺ keluar` |
| 4 | **Hiperpolarisasi** | `K⁺ masih keluar → lebih negatif dari istirahat` |
| 5 | **Pemulihan** | `Kanal menutup, pompa Na⁺/K⁺ pertahankan gradien` |

---

## 3.7 KOLOM 3 — "Perubahan Kanal Ion Selama Potensial Aksi" (x 78,5–99,3% | y 8,0–68,5%)

**Header:** lingkaran kuning + ikon **roda gigi**. Teks putih **2 baris**:
> `Perubahan Kanal Ion` / `Selama Potensial Aksi`

Isi: **5 baris** (bukan kartu terpisah) dipisah garis tipis; tiap baris = *(label fase)* | *(ilustrasi mini kanal & ion)* | *(deskripsi kanan)*.

| Baris | Label kiri | Ilustrasi | Deskripsi kanan (verbatim) |
|---|---|---|---|
| 1 | `Istirahat` / `(± −70 mV)` | dua kanal ungu **tertutup**, membran kuning-biru | `Kanal Na⁺ dan K⁺ berpintu tegangan tertutup.` |
| 2 | `Depolarisasi` / `(↑ potensial)` | kanal **pink** terbuka, bola Na⁺ di atas & panah merah ke bawah | `Kanal Na⁺ terbuka → Na⁺ masuk.` |
| 3 | `Repolarisasi` / `(↓ potensial)` | kanal **biru** terbuka, bola K⁺ + panah biru naik & turun | `Kanal Na⁺ inaktif, kanal K⁺ terbuka → K⁺ keluar.` |
| 4 | `Hiperpolarisasi` / `(± −80 mV)` | kanal biru terbuka (panah besar), K⁺ keluar | `Kanal K⁺ masih terbuka (menutup lebih lambat).` |
| 5 | `Pemulihan` / `(± −70 mV)` | pompa **ungu** + ion Na⁺/K⁺ bolak-balik | `Kanal K⁺ menutup, kanal Na⁺ siap kembali, dan pompa Na⁺/K⁺ menjaga gradien ion.` |

> **Aturan konsistensi warna lintas slide:** **kanal Na⁺ selalu pink/magenta**, **kanal K⁺ selalu biru**, **pompa selalu ungu**, **membran selalu kuning-oranye dengan head biru muda**. Ini "bahasa visual" deck — wajib dijaga di slide 7 dan 8.

---

## 3.8 FOOTER slide 8 (y 84–100%)

Empat blok horizontal:

**(a) x 1,5–27% — catatan kecil (tanpa kotak, italic abu):**
> `Catatan: Grafik ini merupakan skema edukatif. Nilai potensial dan durasi aktual dapat bervariasi berdasarkan jenis neuron dan kondisi fisiologis.`

**(b) x 28–59,5% — kartu "Prinsip All-or-None":**
- Blok maroon kiri dengan lingkaran kuning berisi ikon **petir ⚡**, teks putih 2 baris: **`Prinsip`** / **`All-or-None`**
- Dua sub-panel sejajar:
  - **kiri:** chip krem `Tidak mencapai ambang` + badge maroon **`NO AP`** + grafik mini (garis datar bergelombang kecil di bawah garis putus-putus) + teks `Tidak terbentuk potensial aksi.`
  - **kanan:** chip krem `Mencapai ambang` + badge maroon **`FULL AP`** + grafik mini (spike penuh menembus garis putus-putus) + teks `Potensial aksi terbentuk dengan amplitudo relatif tetap.`

**(c) x 60–92% — paragraf penjelasan** (diawali chevron `»` ganda maroon, teks italic cokelat-maroon):
> `Setelah ambang tercapai, peningkatan kekuatan rangsangan tidak membuat amplitudo satu potensial aksi terus membesar. Intensitas informasi dapat dikodekan melalui frekuensi potensial aksi.`

**(d) x 92,5–99% — kartu Sumber:**
- maroon solid, ikon **buku terbuka** kuning, teks putih:
> **`Sumber:`** / `Clark et al. (2018);` / `Byrne (2026).`

---

## 3.9 Hirarki visual slide 8

1. Judul → 2. **Grafik spike** (objek terbesar & paling kontras; mata langsung ke puncak) → 3. Pita fase berwarna (depolarisasi pink paling menonjol) → 4. Stepper 5 kartu maroon di kiri (irama vertikal) → 5. Tabel & alur di bawah grafik → 6. Kolom kanal ion (paling kanan, lebih tenang) → 7. Footer all-or-none.

Kunci: **satu "bintang" (grafik) + empat "pendukung" (stepper, tabel, alur, kanal ion)**. Jangan beri warna kuning besar di kolom kanan; kuning hanya milik grafik, angka, dan header.

---

# BAGIAN 4 — PROMPT SIAP PAKAI UNTUK GEMINI

> **Tips teknis:** hasil terbaik dari Gemini image model biasanya pada **rasio 16:9 dengan teks pendek**. Untuk slide padat seperti ini, gunakan strategi **2 langkah**: (1) generate *layout + ilustrasi* tanpa teks detail, (2) susun teks di Canva/PowerPoint/Figma memakai `referensi/` dan spesifikasi verbatim di Bagian 2–3. Prompt (b) di bawah dirancang untuk ini.
> Jika tetap ingin full-text satu gambar, gunakan prompt (a) dan **verifikasi tiap kata** dengan checklist Bagian 5 — model gambar sering salah pada subskrip (`E_ion`), tanda minus, dan superscript (`Na⁺`).

## 4.1 PROMPT 7-a — infografis penuh slide 7

```
Buat infografis presentasi edukasi 16:9 (1440x810) dengan gaya "scientific dashboard" Indonesia, latar krem #FBF6EE, palet maroon #6A0009 + emas #FED75B + merah bata #A5301F + pink #FBD2D2 + biru ion #4A80CC. Gaya ilustrasi: 3D render semi-realistis glossy untuk membran sel, protein kanal, bola ion, neuron, dan pompa ATPase. Tipografi: judul Poppins ExtraBold maroon gelap, isi Inter regular abu tua, rumus Cambria Math italic.

HEADER: di kiri atas, dua garis miring tebal (maroon + oranye) diikuti bilah kuning emas berbentuk kapsul, berisi judul satu baris tebal "Listrik Tubuh Berasal dari Pergerakan Ion, Bukan Kabel". Di bawahnya chip kuning lebih tipis berisi subjudul italic "Bagaimana perbedaan konsentrasi ion menghasilkan potensial listrik pada neuron?". Hiasan: swoosh maroon+kuning melengkung di pojok kanan atas, pola titik-titik maroon memudar di pojok kiri bawah.

BARIS 1 - tiga kartu putih berbingkai merah bata tipis, radius 16, masing-masing dengan header pil maroon dan lingkaran ikon kuning di kirinya:
(1) Kartu kiri x1-22%: header ikon bola lampu "Mengapa Neuron Memiliki Aktivitas Listrik?". Empat bullet: neuron punya membran sel yang memisahkan cairan intraseluler dan ekstraseluler; membran berupa lapisan ganda fosfolipid yang membatasi perpindahan ion bermuatan; ion melewati membran lewat protein kanal dan transporter; perbedaan distribusi ion menyebabkan perbedaan potensial listrik dalam dan luar sel. Di bawah: ilustrasi 3D neuron oranye dengan akson bermielin ungu, chip kuning bertulis "Neuron".
(2) Kartu tengah x22-65%: header ikon atom "Distribusi Ion Na+ dan K+". Diagram penampang membran fosfolipid (head biru muda, ekor kuning) dengan dua kanal: kanal pink dengan panah merah masuk sel dan bola magenta berlabel Na+ di luar, kanal biru dengan panah biru keluar sel dan bola biru berlabel K+ di dalam. Chip "Na+ (cenderung masuk)" dan "K+ (cenderung keluar)". Tabel mini 2 baris: Na+ 145 mM luar / 12 mM dalam / dominan luar sel; K+ 4 mM luar / 155 mM dalam / dominan dalam sel, plus caption kecil. Sub-kartu kanan "Interpretasi" berisi 3 bullet tentang Na+ cenderung masuk, K+ cenderung keluar, dan perubahan distribusi muatan.
(3) Kartu kanan x66-99%: header ikon roda gigi "Pompa Na+/K+-ATPase". Ilustrasi protein pompa ungu menembus membran, panah merah ke atas dengan 3 bola Na+ dan label "3 Na+ keluar", panah biru ke bawah dengan 1 bola K+ dan label "2 K+ masuk", starburst kuning "ATP" dengan panah ke ADP + Pi. Lima bullet: protein transpor aktif; mengeluarkan 3 Na+; memasukkan 2 K+; memakai energi hidrolisis 1 ATP; mempertahankan gradien elektrokimia untuk aktivitas listrik neuron.

BARIS 2 - empat kartu lebih pendek:
(4) "Persamaan Nernst" x1-22%: kotak kuning muda berisi rumus E_ion = (RT/zF) ln([ion]luar/[ion]dalam), teks "Untuk suhu tubuh 37 °C (≈ 310 K):", lalu kotak pink berisi E_ion = (61,5/z) log10([ion]luar/[ion]dalam) mV.
(5) "Keterangan Variabel:" x24-42%: tabel Simbol|Arti berisi E_ion, R, T, z, F, [ion]luar, [ion]dalam dengan keterangannya.
(6) "Contoh Perhitungan Nernst" x43-75%: dua kolom. Kolom pink "1. Potensial Kesetimbangan Na+": diketahui [Na+]luar 145 mM, [Na+]dalam 12 mM, z=+1; E_Na = 61,5 log10(145/12); hasil pil pink "E_Na ≈ +66,6 mV". Kolom biru "2. Potensial Kesetimbangan K+": [K+]luar 4 mM, [K+]dalam 155 mM, z=+1; E_K = 61,5 log10(4/155); hasil pil biru "E_K ≈ −97,7 mV".
(7) "Interpretasi Hasil" x76-99%: tiga bullet tentang E_Na positif, E_K negatif, dan perbedaan dengan potensial istirahat sekitar −70 mV, plus catatan miring kecil.

FOOTER pita krem dengan tiga blok: pil maroon "Kegunaan Persamaan Nernst:" + teks; pil maroon "Catatan Penting:" + teks tentang persamaan Goldman-Hodgkin-Katz; kartu maroon "Sumber: Clark et al. (2018); Pirahanchi et al. (2023); Purves et al. (2001)."

Pastikan semua teks Bahasa Indonesia tajam dan terbaca, tanpa teks palsu/placeholder, tanpa kata terpotong, tanpa bayangan keras.
```

## 4.2 PROMPT 7-b — layout & ilustrasi saja (teks disusun manual)

```
Buat TEMPLATE infografis 16:9 (1440x810) TANPA teks isi, hanya bentuk, warna, ikon, dan kotak teks kosong (tampilkan garis tipis sebagai penanda area teks). Gaya: dashboard ilmiah, latar krem #FBF6EE.

Header: dua garis miring maroon+oranye, bilah kapsul kuning emas x4-69% y1-6,4%, chip kuning x4-60% y6-11%.
Baris 1 (y10-60%): 3 kartu putih radius 16 border merah bata 2px: kartu A x1,3-21,7% (header pil maroon + area bullet + kotak ilustrasi neuron di bawah); kartu B x22,5-65,4% (header pil; area diagram membran di kiri-atas; area tabel 4 kolom di kiri-bawah; sub-kartu "interpretasi" terpisah di kanan); kartu C x66,2-99,1% (header pil; ilustrasi pompa ungu dengan panah merah naik & biru turun + starburst kuning ATP di kiri; area bullet di kanan).
Baris 2 (y61,5-86,5%): kartu D x1,2-22,5% (dua kotak: kuning muda & pink, untuk rumus); kartu E x23,8-41,7% (tabel 2 kolom 7 baris, header maroon); kartu F x42,8-75% (dua kolom dipisah garis, masing-masing kotak pink & biru untuk hasil); kartu G x75,6-99,1% (area bullet).
Footer pita krem y90-100%: 3 blok.
Ilustrasi wajib: neuron 3D oranye, membran fosfolipid dengan kanal pink & biru, bola ion glossy magenta (Na+) dan biru (K+), pompa protein ungu, starburst ATP. Sudut kanan-atas swoosh maroon+kuning, kiri-bawah dot grid maroon. Tanpa satupun huruf/angka.
```

## 4.3 PROMPT 8-a — infografis penuh slide 8

```
Buat infografis presentasi edukasi 16:9 (1440x810) bergaya "monitor EKG untuk neuron", latar krem #FBF6EE, palet maroon #6A0009, emas #FED75B, merah bata #A5301F, pink #FDE9E9, peach #FAEADD, lavender #E6DEF2, biru ion #4A80CC. Ilustrasi 3D glossy untuk membran, kanal ion, dan pompa. Tipografi Poppins ExtraBold (judul) + Inter (isi).

HEADER: pojok kiri atas dua garis miring maroon+oranye, bilah kapsul kuning dengan judul tebal satu baris "Bagaimana Impuls Listrik Saraf Terbentuk?". Di kanan bilah judul, dua baris subjudul italic rata kiri "Dari perubahan potensial membran menuju terbentuknya potensial aksi." dengan chevron ganda maroon di kirinya. Swoosh maroon+kuning pojok kanan atas, dot grid di kiri bawah.

KOLOM 1 (kiri, x1,6-14,9%): lima kartu maroon bersudut sangat membulat ditumpuk vertikal, masing-masing dengan lingkaran kuning bernomor 1 sampai 5 menumpuk di sudut kiri atas, judul putih dan nilai mV kecil: (1) Potensial Membran Istirahat (± −70 mV); (2) Depolarisasi (menuju +30 s.d. +40 mV); (3) Repolarisasi (menurun menuju −70 mV); (4) Hiperpolarisasi (± −80 mV); (5) Pemulihan (kembali ke ± −70 mV). Di kanan tiap kartu, tiga sampai empat bullet hitam pendek. Setiap kartu memuat mini-ilustrasi membran dengan kanal tertutup/terbuka sesuai fasenya.

KOLOM 2 ATAS: kartu besar "Grafik Potensial Aksi Neuron" (x28,7-77,2% y8,7-65,9%) dengan header pil maroon dan ikon spike. Grafik garis tebal merah tua yang naik dari −70 mV datar, lalu melonjak setelah garis putus-putus ambang −55 mV, mencapai puncak ± +35 mV, turun tajam melewati nol ke lembah −80 mV, lalu kembali ke −70 mV. Sumbu Y "Potensial Membran (mV)" dari +60 sampai −100, sumbu X "Waktu (ms)" dengan tick 0 1 2 3 3,5 4,5 5,5 6,5. Tiga pita vertikal transparan: pink "Depolarisasi (Na+ masuk)", peach "Repolarisasi (K+ keluar)", lavender "Hiperpolarisasi (K+ masih keluar)". Chip kuning "≈ −70 mV", "Ambang ≈ −55 mV", "≈ +35 mV", "≈ −80 mV", "Kembali ke istirahat (± −70 mV)". Marker lingkaran kuning bernomor 1,2,3.5,4,5,6 pada kurva.

KOLOM 2 TENGAH: tabel 7 kolom (Tahap, Istirahat, Ambang, Depolarisasi, Repolarisasi, Hiperpolarisasi, Pemulihan) dua baris data: Potensial (Ilustratif) = ≈ −70 mV / ≈ −55 mV / Menuju +30 s.d. +40 mV / Menurun menuju −70 mV / ≈ −80 mV / Kembali ke ≈ −70 mV; Peristiwa utama = Membran pada kondisi istirahat / Kanal Na+ mulai teraktivasi / Na+ masuk (depolarisasi) / K+ keluar dan kanal Na+ inaktif / K+ masih keluar / Kanal K+ menutup dan kondisi dipulihkan.

KOLOM 2 BAWAH: blok maroon "Inti Mekanisme Setiap Fase:" diikuti lima chip krem berpanah merah bernomor 1-5: Istirahat (K+ dominan efluks → ≈ −70 mV); Depolarisasi (Kanal Na+ terbuka → Na+ masuk → membran positif); Repolarisasi (Na+ inaktif, K+ terbuka → K+ keluar); Hiperpolarisasi (K+ masih keluar → lebih negatif dari istirahat); Pemulihan (Kanal menutup, pompa Na+/K+ pertahankan gradien).

KOLOM 3 (kanan, x78,5-99,3%): kartu "Perubahan Kanal Ion Selama Potensial Aksi" berisi lima baris berilustrasi mini kanal: Istirahat (± −70 mV) kanal Na+ dan K+ tertutup; Depolarisasi (↑ potensial) kanal Na+ terbuka → Na+ masuk; Repolarisasi (↓ potensial) kanal Na+ inaktif, kanal K+ terbuka → K+ keluar; Hiperpolarisasi (± −80 mV) kanal K+ masih terbuka menutup lebih lambat; Pemulihan (± −70 mV) kanal K+ menutup, kanal Na+ siap kembali, pompa Na+/K+ menjaga gradien ion.

FOOTER: catatan miring kecil "Grafik ini merupakan skema edukatif..."; kartu "Prinsip All-or-None" dengan blok maroon dan ikon petir kuning, dua sub-panel: "Tidak mencapai ambang / NO AP / Tidak terbentuk potensial aksi" dan "Mencapai ambang / FULL AP / Potensial aksi terbentuk dengan amplitudo relatif tetap"; paragraf italic "Setelah ambang tercapai, peningkatan kekuatan rangsangan tidak membuat amplitudo satu potensial aksi terus membesar. Intensitas informasi dapat dikodekan melalui frekuensi potensial aksi."; kartu maroon "Sumber: Clark et al. (2018); Byrne (2026)."

Semua teks Bahasa Indonesia tajam dan benar; perhatikan superscript + pada Na+/K+, tanda minus pada −70 mV, dan tanda ≈. Tanpa placeholder, tanpa teks terpotong.
```

## 4.4 PROMPT 8-b — layout & ilustrasi saja

```
Buat TEMPLATE infografis 16:9 (1440x810) TANPA teks isi (hanya blok bentuk, ikon, dan garis penanda area teks). Gaya dashboard ilmiah, latar krem #FBF6EE.

Header: garis miring maroon+oranye kiri atas; bilah kapsul kuning x4-54% y1-6,4%; area subjudul 2 baris x54,5-99% y2,5-11%.
Kolom 1 x1,6-14,9% y8-82%: 5 kartu maroon radius 18, masing-masing dengan lingkaran kuning di sudut kiri-atas, ikon mini membran di dalamnya, dan 3-4 garis teks di kanannya.
Kolom 2: kartu besar grafik x28,7-77,2% y8,7-65,9% (sumbu Y dan X dengan panah, kurva spike tebal merah-cokelat, 3 pita vertikal pink/peach/lavender, garis putus-putus pada −55 mV, 7 marker lingkaran kuning); tabel 7 kolom x27-77,2% y60-71,7% (header maroon dengan sel berwarna); alur 5 chip berpanah x27-77,2% y72-80,5% dengan blok maroon di kiri.
Kolom 3 x78,5-99,3% y8-68,5%: 5 baris terpisah garis tipis, tiap baris: label kiri, ilustrasi mini membran+kanal, area teks kanan.
Footer y84-100%: 4 blok (catatan, kartu all-or-none dengan ikon petir, paragraf, kartu sumber maroon).
Wajib: membran fosfolipid head biru muda ekor kuning, kanal Na+ pink, kanal K+ biru, pompa ungu, bola ion glossy. Swoosh pojok kanan atas, dot grid kiri bawah. Tanpa huruf/angka.
```

---

# BAGIAN 5 — CHECKLIST QC & JEBATAN UMUM

## 5.1 Checklist isi (centang satu per satu)

**Slide 7**
- [ ] Judul persis: "Listrik Tubuh Berasal dari Pergerakan Ion, **Bukan Kabel**"
- [ ] Subjudul persis dengan tanda tanya di akhir
- [ ] 4 bullet Kartu A lengkap (membran memisahkan, fosfolipid ganda, protein kanal, perbedaan distribusi → potensial)
- [ ] Kartu B: diagram dengan **Na⁺ dominan di LUAR** dan **K⁺ dominan di DALAM** (jangan terbalik!)
- [ ] Kartu B: panah Na⁺ **masuk** (↓/merah), panah K⁺ **keluar** (↑/biru)
- [ ] Tabel: 145 / 12 / Luar sel dan 4 / 155 / Dalam sel
- [ ] Sub-kartu Interpretasi 3 bullet
- [ ] Kartu C: **3 Na⁺ keluar**, **2 K⁺ masuk**, **1 ATP → ADP + Pi**
- [ ] Sumber Kartu C: Pirahanchi et al. (2023); Clark et al. (2018)
- [ ] Rumus 1: `E = (RT/zF) ln([ion]luar/[ion]dalam)`
- [ ] Rumus 2: `E = (61,5/z) log10([ion]luar/[ion]dalam) mV` + teks "37 °C (≈ 310 K)"
- [ ] Tabel variabel: 6 simbol + satuannya (R = 8,314 J/mol·K; F ≈ 96.485 C/mol)
- [ ] Contoh: `61,5 log10(145/12)` → **+66,6 mV**; `61,5 log10(4/155)` → **−97,7 mV**
- [ ] Interpretasi: E_Na positif, E_K negatif, istirahat −70 mV
- [ ] Footer: Kegunaan (Purves et al., 2001) + Catatan Penting (Goldman–Hodgkin–Katz) + Sumber (3 sitasi)

**Slide 8**
- [ ] Judul: "Bagaimana Impuls Listrik Saraf Terbentuk?"
- [ ] Subjudul 2 baris: "Dari perubahan potensial membran menuju / terbentuknya potensial aksi."
- [ ] 5 kartu fase dengan nilai **−70 / +30 s.d. +40 / −70 / −80 / −70 mV**
- [ ] Grafik: sumbu +60…−100, waktu 0…6,5 ms, puncak **+35 mV**, lembah **−80 mV**, ambang **−55 mV**
- [ ] Marker bernomor 1, 2, **3.5**, 4, 5, 6 + tiga pita fase berlabel
- [ ] Tabel 7 kolom × 2 baris data lengkap
- [ ] Alur 5 chip: efluks K⁺ → kanal Na⁺ → Na⁺ inaktif → K⁺ masih keluar → kanal menutup + pompa
- [ ] Kolom 3: 5 baris dengan frasa "menutup lebih lambat" pada hiperpolarisasi
- [ ] All-or-None: **NO AP** dan **FULL AP** + kalimat "amplitudo relatif tetap"
- [ ] Kalimat frekuensi: "...intensitas informasi dapat dikodekan melalui frekuensi potensial aksi."
- [ ] Sumber: Clark et al. (2018); Byrne (2026)

## 5.2 Jebatan (kesalahan) yang paling sering muncul saat generate ulang

| # | Masalah | Perbaikan |
|---|---|---|
| 1 | **Na⁺ dan K⁺ tertukar** posisi/arah | Na⁺ = magenta, di luar, masuk; K⁺ = biru, di dalam, keluar. Tulis aturan ini eksplisit di prompt. |
| 2 | Subskrip hilang → "Eion", "[ion]luar" jadi "ion luar" | Gunakan notasi `E_ion`, `[ion]_luar`; di Canva pakai *subscript*; jangan biarkan model menulis naratif. |
| 3 | Superscript `Na+` jadi `Na+` biasa / `Na⁺` salah bentuk | Selalu tulis `Na⁺`, `K⁺`, `ATP` (tanpa +), `Pᵢ` (subscript i). |
| 4 | Tanda minus hilang: "70 mV" bukan "−70 mV" | Periksa setiap angka: −70, −55, −80, −97,7. |
| 5 | `±` berubah jadi `+`/`≈` | PDF memakai **±** untuk nilai tipikal (≈ juga muncul); pertahankan sesuai verbatim. |
| 6 | Judul terpotong / turun 2 baris | Bilah judul p7 hanya sampai 69% lebar; ukuran font harus turun bila perlu, bukan bilah yang dilebarkan. |
| 7 | Ilustrasi jadi kartun/emoji | Minta eksplisit "3D render semi-realistis, glossy, scientific illustration, bukan kartun". |
| 8 | Grafik jadi kurva halus generik | Minta bentuk spesifik: datar → spike tajam → undershoot → kembali; sumbu tidak dimulai dari 0. |
| 9 | Kartu jadi seragam lebar (flat) | Baris bawah slide 7 memang **4 kartu lebar berbeda** — pertahankan ritme. |
| 10 | Teks "lorem"/placeholder muncul | Gunakan prompt (b) layout-only, lalu isi teks manual. |
| 11 | Kontras kurang (teks di atas pink/lavender) | Teks di pita fase selalu maroon gelap, bukan abu. |
| 12 | Swoosh sudut menabrak kartu C / kolom 3 | Swoosh hanya di y 0–7%, x 80–100%; kartu C mulai y 10%. |

## 5.3 Cara pakai folder `referensi/`

| Berkas | Untuk apa |
|---|---|
| `slide-07_full.jpg`, `slide-08_full.jpg` | pembanding keseluruhan (200 dpi) |
| `7-header.jpg`, `8-header.jpg` | uji ketepatan bilah judul & swoosh |
| `7-kartuA-neuron.jpg`, `7-kartuB-distribusi.jpg`, `7-kartuC-pompa.jpg` | cek ilustrasi & arah ion |
| `7-nernst.jpg`, `7-variabel-contoh.jpg`, `7-interpretasi.jpg`, `7-footer.jpg` | cek rumus, tabel, dan footer |
| `8-kolom-langkah.jpg`, `8-grafik.jpg`, `8-tabel-alur.jpg`, `8-kanal-ion.jpg`, `8-allornone.jpg` | cek fase, grafik, tabel, kanal ion, all-or-none |
| `peta-tata-letak-slide-7.png` / `-8.png` | wireframe berlabel: pakai sebagai *image reference* di Gemini ("ikuti komposisi ini") |

**Saran workflow Gemini:**
1. Upload `peta-tata-letak-slide-7.png` + `slide-07_full.jpg` sebagai referensi gambar.
2. Jalankan prompt **7-a**. Bila teks kacau → jalankan **7-b**, lalu susun teks di Canva dengan spesifikasi Bagian 2.
3. Ulangi untuk slide 8 dengan prompt **8-a/8-b**.
4. Lakukan QC dengan Bagian 5.1; perbaiki satu per satu (inpainting/edit region lebih efisien daripada regenerate total).

---

## 5.4 Ringkasan satu-paragraf (untuk dipakai sebagai caption/prompt singkat)

> **Slide 7** adalah dashboard tiga-baris: judul "Listrik Tubuh Berasal dari Pergerakan Ion, Bukan Kabel", lalu tiga kartu putih berheader maroon (mengapa neuron punya aktivitas listrik; distribusi Na⁺/K⁺ dengan diagram membran, tabel 145/12 vs 4/155 mM, dan interpretasi; pompa Na⁺/K⁺-ATPase 3-keluar-2-masuk-1-ATP), lalu empat kartu bawah (Persamaan Nernst dua bentuk, tabel variabel, contoh hitung dengan hasil +66,6 mV dan −97,7 mV, interpretasi hasil), ditutup footer kegunaan–catatan Goldman-Hodgkin-Katz–sumber. **Slide 8** adalah dashboard tiga-kolom: judul "Bagaimana Impuls Listrik Saraf Terbentuk?", kolom kiri lima kartu fase (istirahat −70 → depolarisasi +30…+40 → repolarisasi −70 → hiperpolarisasi −80 → pemulihan −70 mV), kolom tengah grafik potensial aksi besar dengan sumbu +60…−100 mV, ambang −55 mV, puncak +35 mV, lembah −80 mV, tiga pita fase berwarna, marker 1–2–3.5–4–5–6, plus tabel 7 kolom dan alur "Inti Mekanisme Setiap Fase", kolom kanan lima baris perubahan kanal ion, dan footer Prinsip All-or-None (NO AP vs FULL AP) beserta penjelasan pengkodean frekuensi dan sumber. Keduanya memakai palet maroon–emas–krem, header pil maroon berikon lingkaran kuning, ilustrasi 3D glossy membran/kanal/ion, swoosh pojok kanan atas, dan dot grid kiri bawah.

---

*Dibuat dari ekstraksi piksel + pembacaan visual resolusi tinggi atas halaman 7 dan 8 PDF `Kelompok 1_Siku Kenggol Jari Kesetrum_Sebelum Revisi.pdf`. Semua kutipan teks ditulis verbatim sesuai tampilan slide.*
