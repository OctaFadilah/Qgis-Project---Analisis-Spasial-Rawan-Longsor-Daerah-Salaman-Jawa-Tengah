# Qgis-Project---Analisis-Spasial-Rawan-Longsor-Daerah-Salaman-Jawa-Tengah

# Analisis Spasial Kerawanan Tanah Longsor di Kecamatan Salaman, Kabupaten Magelang

Pemetaan zonasi kerawanan tanah longsor berbasis Sistem Informasi Geografis (SIG) di wilayah Perbukitan Menoreh, Kecamatan Salaman, Kabupaten Magelang. Proyek ini mengintegrasikan parameter morfometri, geologi, hidrologi, dan tutupan lahan untuk mengidentifikasi zona kritis pergerakan tanah serta memvalidasinya dengan data kejadian longsor historis.

## Latar Belakang
Kecamatan Salaman terletak di zona perbukitan struktural Pegunungan Menoreh yang didominasi oleh batuan vulkanik lapuk serta memiliki kelerengan curam. Kombinasi litologi yang rentan pelapukan dan curah hujan tinggi menjadikan wilayah ini rawan mengalami tanah longsor, sehingga pemetaan spasial diperlukan untuk mendukung mitigasi bencana.

## Sumber Data & Spesifikasi Spasial
Seluruh pengolahan data spasial dilakukan menggunakan sistem koordinat proyeksi **WGS 84 / UTM Zone 49S (EPSG:32749)** dengan resolusi piksel acuan **~8,28 meter**:
* **Topografi & Morfometri:** DEMNAS (Badan Informasi Geospasial) untuk ekstraksi kemiringan lereng (*Slope*) dan *Topographic Wetness Index* (TWI).
* **Geologi / Litologi:** Peta Geologi Regional (Portal Geospasial ESDM) mencakup satuan Formasi Andesit Tua dan endapan permukaan.
* **Tutupan Lahan (Vegetasi):** Citra Satelit Sentinel-2 (Band B04 & B08) untuk perhitungan *Normalized Difference Vegetation Index* (NDVI).
* **Klimatologi:** Data satelit curah hujan CHIRPS.
* **Data Validasi:** Inventarisasi titik lokasi kejadian longsor historis di Kecamatan Salaman.

## Metodologi Pengolahan (QGIS & GRASS GIS)
1. **Pra-Pemrosesan Data:** Reproyeksi seluruh layer ke EPSG:32749, perbaikan geometri vektor (*Fix Geometries*), pemotongan area sesuai AOI (Area Of Interest), serta penyelarasan ukuran piksel raster (*Align Rasters*).
2. **Ekstraksi Parameter:**
   * Perhitungan kemiringan lereng (*Slope*) dari data DEMNAS.
   * Pemodelan kebasahan topografi (*TWI*) menggunakan modul GRASS `r.topidx`.
   * Perhitungan kerapatan vegetasi (*NDVI*) dari citra Sentinel-2.
3. **Skoring & Pembobotan (*Weighted Overlay*):** Reklasifikasi setiap parameter ke dalam skala kerawanan 1–5, kemudian digabungkan menggunakan kalkulasi raster terbobot (*Slope* 30%, Litologi 25%, NDVI 20%, Curah Hujan 15%, dan TWI 10%).
4. **Validasi Model:** *overlay* titik kejadian longsor historis terhadap peta zonasi hasil pemodelan untuk menguji tingkat kesesuaian model.

## Ringkasan Hasil
* **Zonasi Rawanan:** Wilayah dengan tingkat kerawanan tinggi hingga sangat tinggi terkonsentrasi pada lereng curam di bagian barat hingga selatan Kecamatan Salaman yang tersusun atas material pelapukan Formasi Andesit Tua dengan kerapatan vegetasi rendah.
* **Validasi Spasial:** Sebagian besar titik kejadian longsor historis berada tepat di dalam zona kerawanan tinggi dan sangat tinggi, menunjukkan bahwa kombinasi parameter morfometri dan litologi mampu merepresentasikan kondisi kerawanan lereng di lapangan dengan baik.

## Perangkat Lunak yang Digunakan
* **QGIS** (Pengolahan spasial, kalkulasi raster, dan layout kartografi)
