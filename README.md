# Evidence-Aware Crop Water Demand Estimation & Irrigation Scheduling in Arid Kachchh (IJIES)

This repository accompanies the manuscript **"Evidence-Aware Crop Water Demand Estimation and Simulation-Evaluated Irrigation Scheduling in Arid Kachchh Using Multi-Source Earth Observation and Machine Learning"**, prepared for submission to the *International Journal of Intelligent Engineering and Systems (IJIES)*.

It provides the harmonized 2021–2025 monthly dataset, implementation notebook, generated experimental tables, and standalone 300-DPI figures across the 10 agricultural taluks of Kachchh, Gujarat, India.

---

## Repository Structure

```text
kachchh-crop-water-demand-ijies/
├── README.md
├── requirements.txt
├── data/
│   ├── eo_features_kachchh_2021_2025.csv
│   └── master_water_demand_kachchh_2021_2025.csv
├── notebooks/
│   └── Objective5_Water_Demand_Kachchh_2021_2025.ipynb
└── results/
    ├── figures/
    │   ├── Fig1a_Kachchh_ET0_Map_Exact.png
    │   ├── Fig1b_ET0_vs_ETc_Monthly_Exact.png
    │   ├── Fig1c_Cloud_Coverage_Quality_Flags.png
    │   ├── Fig1d_Model_Benchmark_RMSE.png
    │   ├── Fig1e_Modality_Ablation.png
    │   ├── Fig_Water_Balance_Simulation.png
    │   └── Fig1f_TreeSHAP_Global_Importance.png
    └── tables/
        ├── table3_forecasting_benchmark_2025.csv
        ├── table4_modality_ablation_2025.csv
        └── table5_irrigation_simulation_2025.csv
