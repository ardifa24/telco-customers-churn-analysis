# Telco Customer Churn Analysis: Retention Priorities
 
Analisis end-to-end **7.043 pelanggan Telco** (data cleaning, feature engineering, pivot analysis, dan dashboard Excel) untuk menjawab pertanyaan tim Marketing: **faktor apa yang paling berkaitan dengan churn dan paling besar dampak pendapatannya**, sebagai dasar prioritas program retensi.

![Dashboard](Telco-Customers-Churn-Dashboard.png)
 
---
 
## Business Question
 
**Main question**
> Faktor apa yang paling berkaitan dengan churn dan paling besar dampak pendapatannya, sehingga menjadi prioritas program retensi Marketing?
 
**Sub-questions**
1. Berapa churn rate keseluruhan dan pendapatan berisiko per bulan?
2. Faktor mana (kontrak, metode bayar, layanan internet) yang churn rate-nya paling berbeda dan menyumbang pendapatan berisiko terbesar?
3. Pada fase tenure mana pelanggan paling sering pergi, sehingga kapan intervensi dijalankan?
4. Apakah jumlah layanan tambahan (add-on) berkaitan dengan churn yang lebih rendah, dan tindakan retensi apa yang cocok untuk tiap faktor prioritas?
---
 
## Dataset
 
- **Sumber:** [Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Ukuran:** 7.043 pelanggan, 21 kolom
- **Kolom utama:** `tenure`, `Contract`, `InternetService`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`, `Churn`, serta layanan tambahan (`OnlineSecurity`, `TechSupport`, dll.)
### Feature Engineering
 
| Kolom baru | Isi |
|---|---|
| `ChurnFlag` | 1 jika pelanggan churn, 0 jika tidak |
| `TenureGroup` | Kelompok masa berlangganan: 0-12, 13-24, 25-48, 49+ bulan |
| `AddOn_Count` | Jumlah layanan tambahan yang dipakai (0-6) |
| `Revenue_at_Risk` | `ChurnFlag × MonthlyCharges` (tagihan bulanan pelanggan yang churn) |
 
---
 
## Key Insights

![Pivot Table Analysis](Telco-Customers-Churn-Analysis-With-Pivot-Table.png)
 
| Temuan | Angka |
|---|---|
| Churn rate keseluruhan | **26,5%** (1.869 dari 7.043 pelanggan) |
| Pendapatan berisiko | **$139,1 ribu/bulan**, setara **30,5%** dari total pendapatan bulanan ($456,1 ribu) |
 
### Faktor Risiko Utama
 
| Faktor | Kelompok berisiko | Churn rate | Pendapatan berisiko | % dari total |
|---|---|---|---|---|
| Kontrak | Month-to-month | 42,7% | $120.847 | **86,9%** |
| Layanan internet | Fiber optic | 41,9% | $114.300 | **82,2%** |
| Metode bayar | Electronic check | 45,3% | $84.289 | **60,6%** |
| Tenure | 0-12 bulan | 47,4% | $68.954 | **49,6%** |
 
> Persentase saling tumpang tindih (pelanggan yang sama muncul di beberapa faktor), sehingga **tidak dapat dijumlahkan**.
 
### Ringkasan
 
- **Kontrak bulanan adalah prioritas utama.** Churn rate sekitar **15x** lebih tinggi dibanding kontrak 2 tahun (2,8%), dan menyumbang 86,9% pendapatan berisiko.
- **Fiber optic dan electronic check menyusul.** Fiber churn 41,9% vs DSL 19,0%. Electronic check dipakai 34% pelanggan tetapi menyumbang 60,6% pendapatan berisiko.
- **Bukan sekadar efek kontrak.** Setelah dipisah per jenis kontrak, fiber tetap lebih berisiko daripada DSL di semua kontrak (misalnya 54,6% vs 32,2% pada kontrak bulanan). Electronic check juga tertinggi di setiap jenis kontrak.
- **Risiko memuncak di 12 bulan pertama.** Churn 47,4% vs 9,5% pada pelanggan 49+ bulan.
- **Add-on berkaitan dengan churn lebih rendah.** Pada pelanggan internet, churn turun dari 52,2% (0 add-on) ke 5,3% (6 add-on). Hubungan ini bersifat korelasi.
---
 
## Workbook Structure
 
| Sheet | Isi |
|---|---|
| `Dashboard` | KPI card, chart faktor risiko, dan kotak insight & rekomendasi |
| `dashboard-data` | Tabel pendukung chart (berbasis rumus) |
| `pivot-analysis` | Pivot per faktor dan cross-tab sebagai bukti pendukung |
| `rekomendasi` | Ranking faktor risiko dan tindakan retensi |
| `clean-churn-data` | Data bersih (Excel Table `tblClean`) |
| `business-questions` | Pertanyaan bisnis dan hipotesis |
 
---
 
## Tools & Techniques
 
- **Microsoft Excel:** PivotTable, PivotChart, Excel Table (structured reference)
- **Formula:** `COUNTIFS`, `SUMIFS`, `AVERAGEIFS`
- **Visualisasi:** combo chart, pie chart, conditional formatting
- **Konsep analisis:** churn rate, revenue at risk, kontribusi terhadap total, analisis cross-tab untuk mengecek efek faktor
---
 
## Limitations
 
- Data bersifat **snapshot dan korelasional**: hasil menunjukkan di mana churn terkonsentrasi, **bukan penyebabnya**.
- **Biaya kampanye** (diskon, insentif, bundling) tidak tersedia di dataset.
- Tidak ada data alasan berhenti, keluhan, atau harga kompetitor.
- Hubungan add-on dengan churn dapat dipengaruhi faktor lain (misalnya pelanggan lama dengan kontrak panjang cenderung memakai lebih banyak add-on).
- Tindakan retensi yang disarankan adalah **hipotesis** yang perlu divalidasi lewat A/B test.
---
 
## Repository Structure
 
```
├── README.md
├── porto-da.xlsx          # Workbook utama (dashboard, pivot, data)
└── images/
    └── dashboard.png      # Screenshot dashboard
```
 
## How to Use
 
1. Unduh `porto-da.xlsx` dari repository ini.
2. Buka di Microsoft Excel (disarankan Microsoft 365).
3. Mulai dari sheet `Dashboard`, lalu telusuri `pivot-analysis` untuk melihat bukti di balik setiap insight.
---
 
## Author
 
**[Nama Anda]**
[LinkedIn](https://linkedin.com/in/username) | [Email](mailto:email@example.com)
 
