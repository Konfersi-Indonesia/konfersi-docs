---
title: Dari proyek ke laporan
description: Satu alur Renewable Tools, dari membuat proyek sampai mengunduh laporan, dan posisi setiap kajian di dalamnya.
tags: [renewable, getting-started, workflow, site-map, project-details, pltb, plts, report]
related: [using-konfersi/renewable-tools, using-konfersi/renewable-tools/shadow-flicker, using-konfersi/renewable-tools/glint-glare, using-konfersi/renewable-tools/visual-impact, using-konfersi/renewable-tools/turbine-noise, using-konfersi/renewable-tools/collision-risk]
status: published
updated: 2026-12-20
---

Setiap kajian Renewable Tools mengikuti alur yang sama. Proyek disiapkan sekali. Setelah itu semua kajian membaca detail proyek dan tata letak tapak yang sama, sehingga semua laporannya menggambarkan proyek yang sama.

| Langkah | Di mana | Yang dikerjakan |
|---|---|---|
| 1. Buat proyek | Console | Pilih PLTB atau PLTS dan paket untuk kajian Anda |
| 2. Periksa Detail Proyek | Console dan Lab | Klien, lokasi, negara, dan model turbin |
| 3. Petakan tapak | Lab, Peta Tapak | Gambar atau unggah tapak serta turbin atau area PV |
| 4. Pilih kajian | Lab, kartu alat | Buka kajian yang termasuk paket |
| 5. Isi masukan dan periksa data | Lab, halaman kajian | Lengkapi setiap masukan sampai kotak run kosong |
| 6. Jalankan | Lab, halaman kajian | Tekan **Jalankan analisis** dan pantau progresnya |
| 7. Baca hasil | Lab, halaman kajian | Ringkasan, kriteria per reseptor, peta, dan plot |
| 8. Unduh laporan | Lab, halaman kajian | PDF atau Word, dalam Bahasa Indonesia atau Inggris |

Beranda Lab proyek Renewable Tools menampilkan langkah yang sama sebagai panduan. Klik satu langkah untuk membuka halamannya.

## 1. Buat proyek

Buat proyek di Console dan pilih jenisnya. Jenis proyek menentukan kajian yang bisa dijalankan:

| Kajian | PLTB | PLTS |
|---|---|---|
| [Shadow Flicker](shadow-flicker.md) | Ya | Tidak |
| [Glint & Glare](glint-glare.md) | Tidak | Ya |
| [Visual Impact](visual-impact.md) | Ya | Ya |
| [Kebisingan Turbin](turbine-noise.md) | Ya | Tidak |
| [Risiko Tabrakan](collision-risk.md) | Ya | Tidak |

Kajian hanya bisa dijalankan bila paket proyek, atau paket tahunan Anda, mencakupnya. Setiap run memakai satu run kajian itu. Di beranda Lab, setiap kartu alat menunjukkan sisa run. Kajian yang tidak termasuk paket menampilkan **Tidak termasuk paket · beli di Console**.

**Ukuran run.** Setiap paket berjalan di kelas ukuran **Standar**. Halaman proyek di Console mencantumkan batas setiap kajian: jumlah turbin, reseptor, sel grid peta, dan lainnya. Langganan Professional dan Founding Member berjalan di kelas **Besar**. Proyek berpaket bisa membeli upgrade Besar untuk satu kajian. Run yang lebih besar dari kelas Besar adalah kajian khusus: hubungi sales. Lab memeriksa ukuran sebelum run dimulai dan menyebut kelas yang dibutuhkan.

## 2. Periksa Detail Proyek

Nama dan logo klien, deskripsi proyek, nama tempat, provinsi, dan **negara** masuk ke sampul dan pendahuluan setiap laporan. Periksa sekali di halaman proyek di Console.

- **Negara:** menentukan aturan nasional yang diperiksa laporan. Tanpa negara, Kebisingan Turbin hanya membandingkan dengan pedoman internasional.
- **Model turbin** (PLTB): pilih di **Detail Proyek** di Lab, dari katalog turbin atau dari lembar data pabrikan. Tinggi hub dan diameter rotor dibutuhkan semua kajian PLTB. Shadow Flicker bisa juga membutuhkan lebar bilah, dan Kebisingan Turbin memakai daya bunyi. Model diisi sekali dan dibaca oleh setiap kajian.

Katalog turbin mencantumkan daya dan diameter rotor setiap model. Nilai lain hanya diisi bila ada sumber terbitan yang menyebutnya, dan dasar setiap nilai ditampilkan. Tidak ada yang ditaksir: kolom kosong tetap kosong sampai Anda mengisinya.

## 3. Petakan tapak di Peta Tapak

Buka proyek di Konfersi Lab, lalu buka **Peta Tapak**.

1. Gambar tapak di peta (ikon pensil), atau unggah berkasnya: KML, KMZ, SHP dalam zip, atau GeoJSON. PLTB memakai satu titik per turbin. PLTS memakai poligon area PV.
2. Periksa peta. Turbin, reseptor, titik pandang, dan reseptor jalan atau rel tampil dengan nama dan legenda.
3. Baca **Data perlu dilengkapi**. Catatan ini menyebut setiap turbin yang masih kurang data untuk suatu kajian. **Isi di Detail Proyek** membuka kolomnya.
4. Nyalakan **Tampilan 3D** untuk melihat turbin di atas medan nyata. Medannya sama dengan yang dipakai kajian: DEMNAS bila mencakup tapak, Copernicus GLO-30 di luar itu.

Peta Tapak tidak menghitung dampak dan tidak punya laporan sendiri. Semua kajian memakai tata letaknya, jadi turbin yang dipindah di sini ikut pindah di semua kajian.

## 4. Pilih kajian

Kembali ke beranda Lab, buka satu kartu alat. Setiap kajian terbuka sebagai halaman sendiri: masukan di kiri, peta di tengah, hasil di kanan.

## 5. Isi masukan dan periksa data

Setiap masukan membuka formulirnya di bawah peta. Sebagian besar kajian mulai dari turbin Peta Tapak (**Pakai turbin dari tapak PLTB**) lalu menambah masukannya sendiri:

| Kajian | Masukan yang ditambahkan |
|---|---|
| Shadow Flicker | Reseptor (atau **Cari bangunan**), data elevasi, standar, tahun kajian, grid peta |
| Glint & Glare | Area PV dan modulnya, reseptor (rumah, jalan, rel, menara ATC, jalur pendekatan) |
| Visual Impact | Titik pandang, penghalang (opsional), foto lapangan Anda untuk fotomontase |
| Kebisingan Turbin | Reseptor dan jenisnya, suara latar terukur (CSV, opsional), area tanah keras atau air (opsional) |
| Risiko Tabrakan | Survei titik pantau Anda (dari templat), bilah dan putaran model turbin, spesies |

**Kotak run** di bawah masukan menunjukkan apa yang masih menghalangi run. Bila kosong, kajian siap. Sebagian kajian menampilkan pemeriksaan pengaturan, misalnya ukuran grid Shadow Flicker dan perkiraan lama run-nya.

## 6. Jalankan analisis

Tekan **Jalankan analisis**. Kotak run menunjukkan progres dan, setelah run berjalan, perkiraan sisa waktunya.

Kebisingan Turbin punya mode **Cek cepat**, dan Shadow Flicker punya mode **Pratinjau**. Pakai keduanya untuk membandingkan pilihan di awal. Keduanya tidak punya laporan. Risiko Tabrakan punya langkah **Cek upaya survei** yang dijalankan sebelum run tabrakan dan tidak memakai run tabrakan.

## 7. Baca hasil

Hasil tampil di samping masukan yang menghasilkannya: ringkasan, kriteria per reseptor, peta, dan plot. Saat hasil terbuka, **Tampilkan hasil analisis di peta** menggambarnya di peta kajian.

Baca setiap putusan menurut perannya: nilai penyaringan, batas, atau konteks saja. Lihat [Cara menilai kepatuhan](index.md#cara-menilai-kepatuhan).

## 8. Unduh laporan

Di hasil kajian, pilih **Bahasa laporan** (Indonesia atau Inggris), lalu **Unduh PDF** atau **Unduh Word**. Laporan memakai Detail Proyek, peta tapak, serta masukan, asumsi, dan batasan kajian itu sendiri. Hasil kajian juga menyediakan berkas hasilnya, seperti tabel CSV dan peta GeoTIFF.

Untuk mengubah sesuatu, ubah masukannya lalu jalankan kajian lagi.

<scalar-callout type="info">Hasilnya tingkat penyaringan. Minta konsultan yang kompeten meninjaunya sebelum dipakai untuk AMDAL, ESIA, atau pengajuan ke pemberi pinjaman.</scalar-callout>
