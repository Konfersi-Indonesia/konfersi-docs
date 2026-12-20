---
title: Risiko Tabrakan
description: Risiko tabrakan burung dengan turbin angin dari survei titik pantau Anda sendiri, dengan model Band (2024), cek upaya survei, dan batasan metodenya.
tags: [renewable, pltb, wind, collision-risk, crm, birds, bats, band-2024, naturescot, ifc, biodiversity]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/turbine-noise]
status: published
updated: 2026-12-20
---

Risiko Tabrakan (Collision Risk) memperkirakan berapa ekor burung tiap spesies yang bisa menabrak rotor turbin di PLTB, per bulan dan per tahun, dari survei titik pantau Anda sendiri. Kelelawar bisa ditambahkan, dengan batasan (lihat [Batasan](#batasan)).

Konfersi tidak menyediakan data burung. Perkiraannya hanya sebaik survei yang Anda unggah.

## Yang dibutuhkan

- **Survei titik pantau:** pengamat di titik tetap mencatat setiap penerbangan: spesies, jumlah burung, ketinggian, dan lama terbang. Isi templat modul (buku kerja .xlsx, berbahasa Indonesia atau Inggris). Templat mengikuti metode survei titik pantau NatureScot (2025) dan model tabrakan Band (2024).
- **Garis terbang** (opsional): jalur terbang yang digambar, dalam GeoJSON, KML, atau shapefile dalam zip.
- **Turbin:** posisi, tinggi hub, dan diameter rotor dari Peta Tapak dan Detail Proyek. Dari data pabrikan: jumlah bilah, kecepatan putar rata-rata, lebar bilah maksimum, sudut pitch, dan porsi waktu turbin beroperasi.
- **Spesies:** pilih dari katalog spesies (burung dan kelelawar dengan panjang tubuh, rentang sayap, kecepatan dan cara terbang, setiap nilai dengan sumber terbitannya), tambahkan spesies dari berkas survei, atau tambahkan spesies di luar katalog dengan nilai Anda sendiri.
- **Medan:** DEMNAS bila mencakup tapak, Copernicus GLO-30 di luar itu, untuk menentukan area yang terlihat dari setiap titik pantau.

## Langkah di Lab

1. Pastikan turbin sudah ada di [Peta Tapak](getting-started.md#3-petakan-tapak-di-peta-tapak), dan tinggi hub serta diameter rotor sudah diisi di Detail Proyek.
2. Buka **Risiko Tabrakan**. Di **Data survei**, unduh **Templat (Indonesia)** atau **Templat (Inggris)** lalu isi.
3. Pilih berkas survei, tambahkan garis terbang bila ada, isi zona waktu survei, lalu **Periksa dan simpan**. Pesan bertanda **E** wajib diperbaiki di berkas. **W**, **N**, dan **I** tidak menghalangi run.
4. Di **Model turbin**, isi bilah, kecepatan putar, lebar bilah, pitch, dan waktu operasi.
5. Di **Spesies**, tambahkan spesies. Untuk **Bulan tanpa survei**, pilih per spesies: biarkan kosong, nol dengan alasan, salin dari bulan lain, atau rata-rata musim.
6. Tekan **Cek upaya survei**. Cek ini membandingkan jam pengamatan Anda dengan pedoman dan tidak memakai run tabrakan.
7. Tekan **Jalankan risiko tabrakan**. Satu run memakai satu run Risiko Tabrakan proyek.
8. Baca ringkasan, figur, serta metode dan data yang dipakai, lalu unduh laporan (PDF atau Word, Indonesia atau Inggris).

## Metode

Model Band (2024), NatureScot Research Report 909, tahap A sampai F:

1. **Kepadatan terbang per bulan:** detik-burung yang terlihat dibagi lama pengamatan dan luas area yang terlihat. Bulan tanpa pengamatan tetap kosong, kecuali Anda memilih cara mengisinya.
2. **Lintasan melalui rotor:** dari kepadatan, porsi penerbangan di ketinggian rotor, luas sapuan rotor, dan kecepatan terbang.
3. **Peluang tabrakan per lintasan:** dari ukuran dan kecepatan burung serta putaran, pitch, dan lebar bilah rotor.
4. **Waktu operasi** turbin, dan koreksi untuk ladang angin besar.
5. **Penghindaran:** hasil selalu diberikan pada penghindaran 95%, 98%, 99%, dan 99,5%. Tingkat khusus spesies hanya dipakai bila Anda mengisinya beserta sumbernya.

**Cakupan survei:** area survei adalah garis luar turbin ditambah 500 m, dalam sel 100 m. Sel dihitung terlihat bila udara setinggi titik terendah rotor di atasnya terlihat dari titik pantau, dalam jarak 2 km.

**Rentang:** setiap hasil memuat ±20% dari model itu sendiri, ditambah variasi antarsurvei bila datanya cukup.

## Kriteria

| Sumber | Yang diatur | Peran |
|---|---|---|
| Band (2024), NatureScot Research Report 909 | Cara hitung. Tanpa bukti khusus spesies, hasil pada penghindaran 95%, 98%, 99%, dan 99,5% | Metode |
| NatureScot (2025), metode survei burung yang dianjurkan | Paling sedikit 36 jam per musim untuk setiap bagian area ladang angin; 72 jam setahun per titik pantau | Anjuran upaya survei |
| IFC Wind EHS (2015) | Model risiko tabrakan bisa sesuai, dinilai per proyek; pencarian bangkai selama 1 sampai 3 tahun setelah beroperasi umumnya diharapkan | Konteks |
| IFC Performance Standard 6 (2012) | Kapan tapak menjadi habitat kritis, misalnya untuk spesies Kritis atau Genting atau konsentrasi burung migran yang signifikan secara global | Konteks |

Tidak ada satu pun yang menetapkan jumlah tabrakan yang boleh. Konfersi belum menemukan ambang tabrakan nasional di negara ASEAN; laporan menyebutkannya apa adanya.

## Yang didapat

- Perkiraan tabrakan per spesies pada setiap tingkat penghindaran, dengan batas bawah dan atas, per bulan dan per tahun.
- Pembagian per turbin yang indikatif, untuk melihat turbin mana yang perlu dicek lebih dulu.
- Jam pengamatan per titik pantau dan musim dibanding pedoman.
- Figur yang bisa diunduh dan daftar pesan pemeriksaan data (CSV).
- **Laporan Kajian Risiko Tabrakan Burung** (atau **Burung dan Kelelawar** bila ada kelelawar), dalam PDF dan Word, Indonesia atau Inggris: peta tapak dan medan, spesies dan parameternya beserta sumber, upaya survei, hasil, perbandingan regulasi nasional, asumsi, dan peringatan.

## Batasan

- Tingkat penyaringan, bukan kajian bersertifikat. Tidak menggantikan penilaian ahli burung.
- Tidak menilai dampak pada populasi, burung yang tertarik atau terusir oleh turbin, atau burung migran yang hanya melintas.
- Kelelawar hanya dihitung dari geometri, tanpa nilai bawaan. Perlu kajian kelelawar terpisah.
- Pandangan dari titik pantau tidak memperhitungkan pohon dan bangunan, kecuali ada di model medan.
- Katalog tidak memuat aktivitas malam, tingkat penghindaran, atau lebar bilah: Anda yang mengisinya. Profil bilah memakai profil generik, dicatat di asumsi.
- Bila bulan tanpa survei dibiarkan kosong, totalnya tidak disebut total tahunan.
- Rentang tidak memuat ketidakpastian aktivitas malam, ketinggian terbang, waktu operasi, dan bulan yang diisi.
- Pembagian per turbin hanya indikatif.

## Rujukan

- Band, W. (2024). NatureScot Research Report 909.
- NatureScot (Maret 2025). Recommended bird survey methods to inform impact assessment of onshore windfarms.
- IFC/WBG (2015). [EHS Guidelines for Wind Energy](https://www.ifc.org/content/dam/ifc/doc/2010/2015-wind-energy-ehs-guidelines-en.pdf).
- IFC (2012). Performance Standard 6: Biodiversity Conservation and Sustainable Management of Living Natural Resources.
- Unduhan data kejadian GBIF.org, [doi 10.15468/dl.wn5usf](https://doi.org/10.15468/dl.wn5usf) (negara tempat spesies tercatat di katalog).

<scalar-callout type="warning">Baca [penafian AI & metocean](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
