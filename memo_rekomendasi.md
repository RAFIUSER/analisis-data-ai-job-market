# Memo Rekomendasi Karier AI untuk Mahasiswa IT Fresh Graduate

## Konteks
Memo ini merangkum analisis pasar kerja AI global 2024–2025 dari basis data `project_062440833252.db` (41.257 baris bersih, 74 negara) dan `dashboard_062440833252.html` bagi mahasiswa IT *fresh graduate* yang membidik karier pengembangan AI.

## Tiga Temuan Utama
1. **Dominasi geografis (Panel P1a–P1c):** Amerika Serikat menyerap 34.975 baris (84,8%; rata-rata gaji $160.629 USD), dan lima negara teratas (AS, Kanada, Inggris, Australia, Jerman) menguasai 95,6% (39.459 baris). Indonesia hanya tercatat 1 baris (0,002%) pada 2025. Sepuluh negara teratas mengalami penurunan YoY 2024–2025 sebesar -17,5% hingga -53,5% (AS: -51,7%, dari 23.583 ke 11.392 baris).
2. **Hambatan masuk level *entry* (Panel P2a–P2b):** Di lima negara teratas (n=39.459), *Data Scientist* mencapai 76,3% (30.118 baris), diikuti *Data Engineer* (11,9%), *ML Engineer* (9,5%), dan *AI/LLM Specialist* (2,3%), dengan Jerman tertinggi pada *AI/LLM Specialist* (10,9%). Kebutuhan didominasi *Senior* (51,7%) dan *Mid* (33,4%); *Entry* hanya 11,6% (4.578 baris) dan puncaknya *ML Engineer – Senior* (59,3%).
3. **Industri non-IT dan skala perusahaan (Panel P3a–P3c):** Pada subset industri 2025 (n=558), *Consulting* (56 baris; rata-rata $197.518 USD), *Automotive* (55), dan *Healthcare* (50) melampaui *Technology* (35). Skala *Large* (40,1%) dan *Small* (39,2%) mencakup 79,4% lowongan Sumber 2.

## Tiga Rekomendasi Konkret
1. **Masuk lewat *Data Scientist*:** Panel P2b menunjukkan 86,5% posisi *Entry* (3.958 dari 4.578 baris; porsi 13,1%) berada di *Data Scientist*, melampaui *ML Engineer* (283), *Data Engineer* (266), dan *AI/LLM Specialist* (71). Perkuat Python, SQL, evaluasi model, dan *deployment* dasar sebelum spesialisasi LLM/MLOps.
2. **Sasar sektor non-IT berskala *Small* dan *Large*:** Merujuk Panel P3a–P3b, lamar ke *Consulting* (56), *Automotive* (55), dan *Healthcare* (50)—baik lewat program *trainee* korporasi *Large* (40,1%) maupun *startup* *Small* (39,2%).
3. **Bangun kesiapan *remote*/global:** Karena AS menguasai 84,8% dan Jerman memimpin porsi *AI/LLM Specialist* (10,9%) di Panel P1a–P2a, siapkan portofolio GitHub dan dokumentasi berbahasa Inggris.

## Keterbatasan Data
Data 2025 bersifat *snapshot* parsial sehingga penurunan YoY (P1c) belum mencerminkan setahun penuh. Kolom industri hanya ada di Sumber 2 (558 baris; 1,4%) dengan bias skala tajam terhadap Sumber 1 (P3c: *Medium* 98,1% vs 20,6%). Cakupan berat ke negara Barat (3 kode tanpa ISO-3 absen di P1a), kata kunci `dim_peran` berpotensi memperbesar kategori *default* *Data Scientist*, dan 6.880 baris ditolak saat ETL (termasuk 876 baris 2026).
