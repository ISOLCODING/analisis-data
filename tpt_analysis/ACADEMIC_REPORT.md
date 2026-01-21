# Laporan Analisis Akademik: Dinamika Pengangguran DKI Jakarta vs Jawa Barat (2023-2025)

## Abstrak
Laporan ini menyajikan analisis komparatif Tingkat Pengangguran Terbuka (TPT) antara Provinsi DKI Jakarta dan Jawa Barat selama periode pemulihan ekonomi pasca-pandemi (2023-2025). Menggunakan data resmi Badan Pusat Statistik (BPS), studi ini menerapkan metode klasifikasi statistik sederhana untuk memetakan kondisi ketenagakerjaan regional. Hasil menunjukkan tren penurunan pengangguran yang konsisten di kedua provinsi, meskipun Jawa Barat secara struktural mempertahankan tingkat pengangguran yang lebih tinggi ("Moderate Unemployment") dibandingkan DKI Jakarta ("Low Unemployment").

## 1. Pendahuluan
### 1.1 Latar Belakang
Pasar tenaga kerja di Indonesia, khususnya di wilayah aglomerasi ekonomi utama seperti DKI Jakarta dan Jawa Barat, merupakan indikator vital kesehatan ekonomi nasional. Memahami disparitas pengangguran antar wilayah ini penting untuk formulasi kebijakan daerah.

### 1.2 Metodologi
*   **Sumber Data**: BPS Web API (Variabel ID 543: TPT Menurut Provinsi).
*   **Unit Analisis**: Provinsi (DKI Jakarta vs Jawa Barat).
*   **Periode**: 2023–2025 (Estimasi Tahunan).
*   **Pendekatan**: Analisis Deskriptif Kuantitatif & Klasifikasi Rule-Based (Mean-Variance).

## 2. Hasil Analisis Data

### 2.1 Statistik Deskriptif (TPT Tahunan)
Berikut adalah ringkasan rata-rata TPT tahunan berdasarkan agregasi data semesteran (Februari & Agustus):

| Tahun | DKI Jakarta | Jawa Barat | Rata-rata Regional | Selisih (Gap) |
| :--- | :--- | :--- | :--- | :--- |
| 2023 | **7.05%** | **7.67%** | 7.36% | +0.61% (Jabar > DKI) |
| 2024 | **6.12%** | **6.83%** | 6.47% | +0.71% (Jabar > DKI) |
| 2025 | **6.12%** | **6.75%** | 6.44% | +0.64% (Jabar > DKI) |

### 2.2 Visualisasi Data
Analisis didukung oleh representasi visual berikut:
1.  **Tren Waktu (`Fig1_Trend_Analysis.png`)**: Menunjukkan trajektori penurunan yang landai dan sinkron antara kedua provinsi.
2.  **Intensitas Wilayah (`Fig2_Heatmap_Intensity.png`)**: Menyoroti konsistensi Jawa Barat sebagai wilayah dengan intensitas pengangguran lebih tinggi.
3.  **Perbandingan Klasifikasi (`Fig3_Bar_Comparison.png`)**: Memvisualisasikan gap persisten setiap tahunnya.

## 3. Interpretasi & Diskusi Hasil

### 3.1 Analisis Tren (Trend Analysis)
Kedua provinsi menunjukkan tren **positif** (penurunan TPT) dari tahun 2023 hingga 2025.
*   Penurunan ini mengindikasikan efektivitas pemulihan ekonomi makro dan penyerapan tenaga kerja yang membaik setelah guncangan pandemi.
*   Korelasi tren yang kuat menunjukkan bahwa faktor makroekonomi nasional mempengaruhi kedua wilayah ini secara simultan.

### 3.2 Analisis Komparatif (Comparative Analysis)
Terdapat perbedaan struktural yang persisten:
*   **Jawa Barat** secara konsisten mencatat TPT lebih tinggi (selisih rata-rata ~0.65%). Hal ini kemungkinan disebabkan oleh:
    *   Basis populasi yang jauh lebih besar.
    *   Struktur industri manufaktur (misal: di Bekasi, Karawang) yang rentan terhadap fluktuasi global dibandingkan sektor jasa di Jakarta.
    *   Arus migrasi masuk pencari kerja yang tinggi ke kantong-kantong industri Jawa Barat.
*   **DKI Jakarta**, sebagai pusat ekonomi berbasis jasa, menunjukkan daya lenting (resiliensi) penyerapan tenaga kerja yang relatif lebih baik.

### 3.3 Klasifikasi Kondisi
Berdasarkan aturan klasifikasi relatif menggunakan *Region Mean*:
*   **DKI Jakarta** masuk dalam kategori **"Better Performing" (Low)**.
*   **Jawa Barat** masuk dalam kategori **"Underperforming" (High/Moderate)** relatif terhadap tetangganya.

## 4. Kesimpulan Akademik
Studi ini menyimpulkan bahwa meskipun disparitas pengangguran antara DKI Jakarta dan Jawa Barat bersifat persisten, keduanya berada dalam jalur perbaikan (recovery path). Kebijakan ketenagakerjaan di Jawa Barat perlu difokuskan pada mitigasi risiko volatilitas sektor manufaktur, sementara DKI Jakarta perlu menjaga momentum pertumbuhan sektor jasa.

---
*Laporan ini dihasilkan secara otomatis oleh Pipeline Analisis Python.*
