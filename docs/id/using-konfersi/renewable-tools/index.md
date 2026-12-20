---
title: Renewable Tools
description: Lima kajian untuk proyek PLTB dan PLTS, alur dari proyek sampai laporan, ambangnya, dan cara menilai kepatuhannya.
tags: [renewable, pltb, plts, wind, solar, glint, glare, shadow-flicker, visual-impact, noise, collision-risk, birds, compliance]
related: [using-konfersi/renewable-tools/getting-started, using-konfersi/renewable-tools/glint-glare, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Renewable Tools mencakup lima kajian untuk PLTB dan PLTS, dijalankan di Konfersi Lab pada satu proyek bersama.

| Kajian | Yang dikaji | Berlaku untuk |
|---|---|---|
| [Glint & Glare](glint-glare.md) | Pantulan modul PV: durasi dan bahaya bagi mata | PLTS |
| [Shadow Flicker](shadow-flicker.md) | Bayangan rotor yang berkedip di rumah | PLTB |
| [Visual Impact](visual-impact.md) | Keterlihatan dan seberapa menonjol | PLTB dan PLTS |
| [Kebisingan Turbin](turbine-noise.md) | Tingkat bunyi turbin di reseptor | PLTB |
| [Risiko Tabrakan](collision-risk.md) | Tabrakan burung dengan rotor, dari survei Anda sendiri | PLTB |

## Satu alur untuk semua kajian

Setiap kajian mengikuti alur yang sama: buat proyek di Console, periksa Detail Proyek, petakan tapak di Peta Tapak, buka satu kajian, isi masukannya sampai kotak run kosong, jalankan, baca hasilnya, lalu unduh laporan. Semua kajian memakai detail proyek dan tata letak tapak yang sama, sehingga laporannya menggambarkan proyek yang sama.

Mulailah dari [Dari proyek ke laporan](getting-started.md).

## Ringkasan ambang

| Kajian | Standar | Ambang | Peran |
|---|---|---|---|
| Glint & Glare | FAA (2013) | Menara ATC: tanpa silau. Jalur pendaratan: hanya hijau | Penyaringan |
| Glint & Glare | Pager Power (2022) | Rumah: rendah jika ≤ 3 bulan/tahun dan ≤ 60 menit/hari | Penyaringan |
| Glint & Glare | NSW Large-Scale Solar | Silau kuning: tinggi > 30 menit/hari atau 30 jam/tahun | Penyaringan |
| Glint & Glare | UU 1/2009, CASR 139; CAST (2023) | Di dalam KKOP: persetujuan bandara. ≤ 5 km: kajian aviasi | Penyaringan |
| Shadow Flicker | IFC Wind EHS (2015), LAI (2020) | Kondisi terburuk ≤ 30 jam/tahun dan ≤ 30 menit/hari; matahari < 3° diabaikan | Batas |
| Shadow Flicker | LAI (2020) | Realistis 8 jam/tahun (setelan penghenti, bukan batas) | Konteks |
| Shadow Flicker | Belanda; Denmark; Irlandia (2006) | ≤ 17 hari/tahun > 20 menit; realistis ≤ 10 jam/tahun; ≤ 30 jam/tahun atau 30 menit/hari dalam 500 m | Batas, jika berlaku |
| Visual Impact | NatureScot (2017) | Radius 15 km (ujung ≤ 50 m) sampai 45 km (ujung > 150 m) | Metode |
| Visual Impact | MoE Jepang (2013); NSW (2024) | Penanda sudut vertikal 0,5°, 1°, 2°, 9°; magnitudo 1–7 sel sangat rendah … > 37 sangat tinggi | Penyaringan |
| Visual Impact | LITGN-2024-01 (GLVIA3) | Signifikansi adalah penilaian profesional | Penilai |
| Kebisingan Turbin | IFC Wind EHS (2015) | 35 dB LA90 dalam 2 km | Penyaringan |
| Kebisingan Turbin | IFC General EHS (2007) | Permukiman 55 / 45 dB(A) siang / malam; atau ≤ 3 dB di atas latar | Batas |
| Kebisingan Turbin | KepMenLH 48/1996 | 55 dB(A) untuk perumahan (LSM), toleransi +3 dB(A) | Batas |
| Kebisingan Turbin | Negara ASEAN lain | Aturan nasional negara proyek; IFC bila belum ada yang terverifikasi | Batas atau saran |
| Kebisingan Turbin | WHO (2018); UK DESNZ (2026) | 45 dB Lden; 43 dB LA90 malam | Konteks |
| Risiko Tabrakan | Band (2024), NatureScot RR909 | Tidak ada batas tabrakan; hasil pada penghindaran 95%, 98%, 99%, dan 99,5% | Metode |
| Risiko Tabrakan | NatureScot (2025) | Upaya survei: 36 jam per musim per bagian area; 72 jam setahun per titik pantau | Anjuran upaya survei |

## Cara menilai kepatuhan

- **Penyaringan:** di bawah ambang, tidak perlu kajian lanjutan; di atasnya, perlu kajian rinci atau tinjauan ahli, bukan pelanggaran.
- **Batas:** memenuhi atau melampaui, beserta selisihnya. Tidak dapat ditentukan atau di luar cakupan jika aturan menjangkau melebihi perhitungan.
- **Konteks:** hanya pembanding, bukan lolos atau gagal.
- **Penilai:** penilaian profesional yang didukung fakta hasil hitung.
- **Metode dan anjuran upaya survei:** cara hitung dan banyaknya survei yang dianjurkan; tanpa lolos atau gagal.

Indonesia belum punya kriteria numerik silau, kedipan bayangan, visual, atau tabrakan burung; pemberi pinjaman biasanya memakai IFC. Untuk kebisingan, IFC PS3 memakai yang lebih ketat antara nilai Indonesia dan IFC.

## Keterbatasan

- Hasil tingkat penyaringan; mutunya bergantung pada masukan.
- Tanah terbuka kecuali penghalang disertakan, jadi hasil cenderung ke kondisi terburuk.
- Bukan kajian bersertifikat: minta konsultan meninjaunya sebelum dipakai untuk AMDAL, ESIA, atau pemberi pinjaman.

<scalar-callout type="warning">Baca [penafian AI & metocean](../../legal/ai-and-metocean-disclaimer.md).</scalar-callout>
