# 🧪 Chemical Data Explorer

This project explores experimental data from the **green synthesis of AgZnO–PCN using clove extract**, focusing on its **antibacterial performance** and **photocatalytic degradation efficiency**.

## 🌱 Project Overview
The goal of this project is to connect laboratory experimental results with computational insights using Python.  
We investigate how synthesis parameters and structural properties of AgZnO–PCN influence:
- Antibacterial efficiency against resistant bacteria.
- Photocatalytic degradation rate of methylene blue dye.

### Research Question
**How do synthesis parameters and structural properties of AgZnO–PCN affect antibacterial efficiency and dye degradation rate?**

---

## 📂 Project Structure

chemical-data-explorer/
├─ data/
│ ├─ raw/ → contains original datasets (e.g., agzno_pcn_data.csv)
│ └─ processed/ → cleaned and transformed data
├─ notebooks/ → Jupyter notebooks for analysis
│ └─ 01_EDA.ipynb
├─ src/ → Python scripts for data cleaning and visualization
│ └─ cleaning.py
├─ results/ → output plots, figures, and results
├─ README.md → project documentation
└─ requirements.txt → project dependencies


---

## 🔬 Technologies Used
- Python 3.14  
- pandas, numpy  
- matplotlib, seaborn, plotly  
- scikit-learn  

---

## 🚀 Getting Started

1. Clone this repository  
   ```bash
   git clone https://github.com/<your-username>/chemical-data-explorer.git
   cd chemical-data-explorer
conda create -n chemdata python=3.14 -y
conda activate chemdata
pip install -r requirements.txt
jupyter lab


📊 Dataset Description

The dataset (agzno_pcn_data.csv) summarizes experimental and analytical parameters from the green synthesis of AgZnO–PCN using clove extract.

Category	Example Columns	Description
Synthesis	Temperature_C, Precursor	Synthesis parameters
FTIR	Peak_3086_cm-1, Peak_1735_cm-1	Structural features
XRD	Phase_Quartz_%, Crystallite_Size_nm	Crystalline phase data
Morphology	Particle_Size_nm_mean, Shape	Morphological data
Antibacterial	Conc_50ug_mm, Highest_Inhibition_mm	Biological performance
Photocatalysis	Time_min, %_Dye_Removed	Photocatalytic efficiency
✨ Author

Adenuga Aminat Aderonke
Lecturer • Aspiring PhD in Materials Science & Engineering • Researcher in Nanomaterials


---

### 🧩 3.2 Fill in `requirements.txt`

Open `requirements.txt` and paste:



pandas
numpy
matplotlib
seaborn
plotly
scikit-learn
jupyterlab

