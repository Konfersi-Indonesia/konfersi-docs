---
title: Kebisingan Turbin
description: Tingkat suara turbin angin di reseptor dengan ISO 9613-2 di atas medan, untuk berbagai kecepatan angin, dibandingkan dengan kriteria IFC, Indonesia, dan negara ASEAN lain.
tags: [renewable, pltb, wind, noise, iso-9613-2, ifc, kepmenlh-48-1996, asean, la90, background, compliance]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Kebisingan Turbin (Turbine Noise) memperkirakan tingkat suara turbin di setiap reseptor (rumah, sekolah, rumah sakit, tempat ibadah, dan lainnya) untuk kecepatan angin 3 sampai 12 m/s, menggambar peta kebisingan, dan membandingkan setiap reseptor dengan kriteria untuk jenisnya dan negara proyek.

## Yang dibutuhkan

- **Turbin** dari Peta Tapak (**Pakai turbin dari tapak PLTB**), dengan tinggi hub dan diameter rotor dari Detail Proyek.
- **Daya bunyi (LwA)** dari lembar data pabrikan (IEC 61400-11): satu angka, atau kurva menurut kecepatan angin. Katalog turbin mengisinya bila ada sumber terbitan yang menyebutnya. Tanpa data ini, dipakai 106 dB(A) dan hasilnya menyebutkannya.
- **Spektrum oktaf** dari pabrikan, bila ada. Tanpa spektrum, dipakai bentuk umum dan hasilnya menyebutkannya.
- **Reseptor dan jenisnya:** perumahan, sekolah, rumah sakit, tempat ibadah, fasilitas umum, ruang terbuka hijau, perkantoran dan perdagangan, perdagangan dan jasa, industri. Setiap jenis punya batasnya sendiri.
- **Negara** di Detail Proyek. Tanpa negara, hanya pedoman internasional yang dibandingkan.
- **Latar terukur** (opsional): sampel LA90 beserta kecepatan anginnya, diimpor dari berkas CSV.
- **Tanah keras dan air** (opsional): area yang Anda gambar, misalnya danau atau tanah berlapis keras.

## Langkah di Lab

1. Petakan turbin di [Peta Tapak](getting-started.md#3-petakan-tapak-di-peta-tapak) dan isi daya bunyi turbin di Detail Proyek.
2. Buka **Kebisingan Turbin**. Tambahkan turbin serta reseptor beserta jenisnya.
3. Opsional: impor latar terukur, lalu gambar area tanah keras dan air.
4. Di **Pengaturan propagasi**, pilih **Perhitungan**: **Lengkap (ISO 9613-2 di atas medan)** untuk kajian, atau **Cek cepat (tanah datar, saringan awal)**. Di **Kriteria**, semua kriteria menyala secara bawaan.
5. Tekan **Jalankan analisis** setelah kotak run kosong.
6. Baca ringkasan, **Kriteria per reseptor**, dan **Peta kebisingan**.
7. Unduh laporan (PDF atau Word, Indonesia atau Inggris). Cek cepat tidak punya laporan.

## Kriteria

| Standar | Ambang | Peran |
|---|---|---|
| IFC Wind EHS (2015) | 35 dB LA90 di reseptor dalam 2 km; di atasnya, pemodelan rinci dan mungkin pengukuran latar | Penyaringan |
| IFC General EHS (2007), Tabel 1.7.1 | LAeq,1jam: permukiman, institusi, pendidikan 55 siang / 45 malam dB(A); industri, komersial 70 / 70 | Batas |
| IFC General EHS (2007) | Paling banyak 3 dB di atas latar terukur, per kecepatan angin | Batas, dengan data latar |
| Indonesia: KepMenLH 48/1996 | Menurut kawasan: perumahan, sekolah, rumah sakit, tempat ibadah 55; fasilitas umum 60; ruang terbuka hijau 50; perkantoran dan perdagangan 65; perdagangan dan jasa 70; industri 70 dB(A); LSM dengan toleransi +3 dB(A) | Batas |
| Thailand: ERC tentang lokasi PLTB (2015) | Paling banyak 10 dB(A) di atas latar; tanpa latar terukur, "tidak dinilai" | Batas, dengan data latar |
| Negara ASEAN lain | Aturan nasional negara proyek (lihat di bawah) | Batas atau saran |
| WHO (2018) | 45 dB Lden (bersyarat) | Konteks |
| UK DESNZ (2026) | 43 dB LA90 malam | Konteks |

Aturan nasional per negara: Indonesia, Thailand, Singapura, dan Kamboja dari naskah resmi; Myanmar, Filipina, dan Brunei sebagai saran, bukan batas mengikat; Vietnam, Malaysia, Laos, dan Timor-Leste memakai IFC karena aturan nasionalnya belum dapat diverifikasi. Setiap hasil menyebut status sumbernya.

Konversi untuk sumber yang tetap: LA90 = LAeq − 2 dB; LSM = LAeq (rumus resminya tanpa pembobotan malam, dan turbin berbunyi sama siang dan malam); Lden = LAeq + 6,4 dB.

## Metode

1. **Sumber:** LwA pabrikan ditambah margin ketidakpastian (bawaan 2 dB, 0 sampai 5) dan penalti nada 5 dB bila pabrikan menyatakan ada nada. Sumber di ketinggian hub.
2. **Kecepatan angin:** tingkat suara pada kecepatan angin 3 sampai 12 m/s di ketinggian 10 m. Kecepatan di hub mengikuti profil log IEC 61400-11, dan kurva daya bunyi dibaca pada kecepatan itu. Nilai yang dibandingkan dengan kriteria adalah yang tertinggi dari semua kecepatan angin.
3. **Perambatan (Lengkap):** ISO 9613-2, pita oktaf 63 Hz sampai 8 kHz: Lp = Lw − Adiv − Aatm − Agr, dengan Adiv = 20 lg d + 11. Udara 10 °C dan kelembapan 70%. Faktor tanah G = 0,5, G = 0 di atas air dan tanah keras yang Anda gambar. Penerima di 4 m. Setiap reseptor dianggap di arah angin dari setiap turbin sekaligus.
4. **Medan** (praktik baik IOA, 2013): +3 dB melintasi lembah (+1,5 dB di atas tanah keras atau air); −2 dB bila medan menutupi ujung bilah.
5. **Latar:** dengan data ukur, suara turbin dan latar dijumlah secara energi, dan kenaikan di atas latar diperiksa per kecepatan angin. Satu kelas kecepatan angin butuh paling sedikit 5 sampel.
6. **Uji kepekaan:** reseptor dihitung ulang dengan tanah keras di semua lintasan, ditampilkan di samping hasil dan tidak dipakai untuk kriteria.
7. **Cek cepat:** LA = LwA − 8 − 20 lg r − 0,005 r di tanah datar (pedoman Swedia, NZS 6808:1998), sampai 1 km. Tanpa medan, tanpa peta, dan tanpa laporan.

**Data masukan:** medan: DEMNAS, Copernicus GLO-30 di luar cakupannya.

## Yang didapat

- Per reseptor: LAeq turbin, turbin terdekat dan paling bising, serta setiap kriteria (lolos, terlampaui, atau tidak dicek).
- Tingkat suara per kecepatan angin dan, bila ada latar, suara gabungan dan kenaikan di atas latar.
- Kriteria nasional negara proyek, beserta status sumbernya.
- Peta kebisingan dengan garis 35, 40, 45, 50, dan 55 dB(A).
- Laporan PDF atau Word, dan berkas hasil: peta GeoTIFF, gambar peta, dan tabel reseptor (CSV).

## Keterbatasan

- Penyaringan dan perkiraan tahap perencanaan, bukan kajian bersertifikat atau pengukuran kepatuhan.
- Tidak menghitung suara frekuensi rendah, infrasonik, atau *amplitude modulation*; tidak juga suara konstruksi atau di dalam ruangan.
- Nada hanya sebagaimana dinyatakan pabrikan.
- ISO 9613-2 menyebut ketelitian sekitar ±3 dB sampai 1 km; tidak ada angka untuk jarak lebih jauh atau sumber setinggi hub.
- Tanpa data pabrikan, hasil bertumpu pada asumsi.
- Tanpa latar terukur, aturan kenaikan latar (IFC +3 dB, Thailand +10 dB(A)) tidak dapat dinilai.
- Satu faktor tanah di luar area yang Anda gambar.

## Rujukan

- ISO 9613-2:1996; [ISO 9613-2:2024](https://www.iso.org/standard/78768.html).
- IOA (2013). Good Practice Guide to ETSU-R-97; [pernyataan IOA, Des 2024](https://www.ioa.org.uk/sites/default/files/IOA%20Statement%20-%20Wind%20Farm%20Noise%20Assessment%20Dec%202024.pdf).
- IFC/WBG (2007). [General EHS Guidelines](https://www.ifc.org/content/dam/ifc/doc/2023/ifc-general-ehs-guidelines.pdf).
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- [KepMenLH No. 48/1996](https://id.wikisource.org/wiki/Keputusan_Menteri_Negara_Lingkungan_Hidup_Republik_Indonesia_Nomor_48_Tahun_1996).
- Komisi Regulator Energi Thailand (2015). [Pengumuman tentang lokasi PLTB](https://ratchakitcha.soc.go.th/documents/2044284.pdf).
- WHO Europe (2018). [Environmental Noise Guidelines](https://www.who.int/publications/i/item/9789289053563).
- DESNZ (2026). [Assessment and Rating of Wind Turbine Noise](https://assets.publishing.service.gov.uk/media/6a32b670e590e5e061c9a16b/wind-turbine-noise-guidance.pdf).
- IEC 61400-11.
- NZS 6808:1998.

<scalar-callout type="warning">Baca [penafian AI & metocean](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
