# Regional Clustering of Violence Against Women in West Sumatra (K-Medoids)

Regional clustering analysis of **19 regencies/cities in West Sumatra (2022)** based on proportions of seven types of violence against women aged 18+ using **K-Medoids clustering** and the **Elbow method** in **R** (DP3AP2KB & BPS West Sumatra data).

## Project Overview
- **Objective:** Group regencies/cities in West Sumatra by violence proportion profiles and identify cluster characteristics to support targeted regional handling and policy planning.
- **Data & Variables:** Secondary data across 19 regencies/cities in West Sumatra (2022) covering 7 proportion variables: physical violence, psychological violence, sexual violence, exploitation, trafficking, neglect, and other violence.
- **Tools:** R Studio (PAM / K-Medoids, Elbow method) and descriptive/exploratory data analysis.

## Methodology & Key Findings
1. **Exploratory & Outlier Check:** Boxplot inspection showed outliers across variables, motivating **K-Medoids** over K-Means due to stronger robustness against outliers.
2. **Optimal Cluster Selection:** The **Elbow method** indicated **$k = 3$** clusters as the optimal grouping.
3. **Cluster Characteristics:**
   - **Cluster 1 (Moderate overall, 7 regions):** Dharmasraya Regency, Padang Panjang City, Pariaman City, Payakumbuh City, Solok City, Pasaman Barat Regency, and Solok Regency — higher averages in physical violence, exploitation, trafficking, and neglect.
   - **Cluster 2 (High overall, 1 region):** Bukittinggi City — highest averages in psychological violence, sexual violence, and other violence.
   - **Cluster 3 (Low overall, 11 regions):** Agam Regency, Padang City, Sawahlunto City, Lima Puluh Kota Regency, Kepulauan Mentawai Regency, Padang Pariaman Regency, Pasaman Regency, Pesisir Selatan Regency, Sijunjung Regency, Solok Selatan Regency, and Tanah Datar Regency — lowest averages across variables except other violence.

## Repository Contents
- `TA_D3_K_Medoids_Clustering_Viona_Salsabila.pdf` — Diploma III (D3) final project report in Statistics, Universitas Negeri Padang.
