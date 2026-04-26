# 🦅 U-Scout: AI Transfer & Scouting Assistant

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Gemini AI](https://img.shields.io/badge/Gemini_2.5-8E75B2?logo=google&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Scikit_Learn-F7931E?logo=scikit-learn&logoColor=white)

**U-Scout** is a data-driven prototype built specifically for **FC Universitatea Cluj (U Cluj)**. It ingests massive amounts of raw match data to identify high-potential prospects, calculate 1-to-1 tactical matches using Machine Learning, and generate executive AI scouting reports.

🏆 *This project was developed during the **UHack Hackathon** organized by **Google Developer Group (GDG) UTCN** in collaboration with **FC Universitatea Cluj**.*

**Hackathon Theme:** *"Transfer and Scouting Assistant - An AI powered scouting tool that recommends players based on performance data, filters and growth potential."*

---

## ✨ Key Features

* **Triple-Engine Replacement Analysis:** Automatically recommends tactical replacements based on three distinct strategies:
    * **The Future Star:** Identifies top U21 prospects ranked by a custom Age/Performance decay algorithm.
    * **The Tactical Twin:** 1-to-1 player matching using Machine Learning (Pearson Correlation & Euclidean distances) to find players with the exact same tactical footprint.
    * **The Value Performer:** Pure statistical outliers based on positional averages and market value.
* **Interactive Spider Charts:** Visualizes player compatibility across role-specific tactical metrics.
* **Gemini AI Integration:** Generates ruthless, 3-sentence executive summaries balancing 'Growth Potential' against 'Market Value' to save the Sporting Director's time.
* **Advanced Database Filtering:** Granular search with custom UI segmented controls and real-time debounce typing.

---

## 🛠️ Tech Stack

* **Frontend:** Streamlit, Plotly (for interactive radar charts), Custom CSS
* **Backend:** Python, Pandas, NumPy
* **AI / LLM:** Google Generative AI (Gemini 2.5 Flash)
* **Machine Learning:** Scikit-learn, Custom mathematical modeling for similarity scoring

---

## 📁 Project Structure

```text
CodeInBlackWite/
│
├── Backend/
│   ├── data_processor.py      # Parses JSON/CSV data and calculates Growth Potential
│   └── models/                # Machine Learning Engine
│       ├── data_loader.py
│       ├── feature_engineering.py
│       ├── normalization.py
│       ├── similarity.py      # Calculates the "Tactical Twin" score
│       └── train.py           # ML Training script
│
├── Data/                      # Mock Data for testing
│   ├── players.csv            
│   ├── current_squad.csv 
│   └── Date - meciuri/        # JSON match files
│       ├── players.json
│       └── mock_match_player_stats.json
│
├── Frontend/
│   ├── main.py                # Main Streamlit application and routing
│   ├── tab_search.py          # Database filter and Gemini UI
│   └── tab_squad.py           # Triple-engine replacement and Radar Charts
│
└── requirements.txt
```

---

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/denisg203/uscout.git](https://github.com/denisg203/uscout.git)
cd u-scout
```

### 2. A Note on Data (Mock Data Included)
Because Wyscout and Transfermarkt data are proprietary, the original hundreds of JSON match files have been excluded from this repository. 

To ensure the app is fully runnable for demonstration purposes, **Mock Data** has been provided in the `Data/` folder. This includes a dummy `players.json`, a dummy match stats file with `>200` minutes played (to bypass the Growth Potential filter), and dummy CSVs. You can run the app immediately to see the UI and ML Engine function with these dummy profiles.

### 3. Create a Virtual Environment & Install Dependencies
```bash
python -m venv venv

# Activate on Windows (Command Prompt):
venv\Scripts\activate
# Activate on Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Activate on Mac/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 4. Set up your Gemini API Key
Get a free API key from [Google AI Studio](https://aistudio.google.com/).
* **On Windows (Command Prompt):** `set API_KEY=your_api_key_here`
* **On Windows (PowerShell):** `$env:API_KEY="your_api_key_here"`
* **On Mac/Linux:** `export API_KEY="your_api_key_here"`

### 5. Train the Machine Learning Engine
Before running the app for the first time, you must train the ML models to generate the pre-calculated tactical lookup tables based on the mock data.
```bash
python Backend/models/train.py
```

### 6. Run the Application
Make sure you are in the root folder of the project, then launch Streamlit:
```bash
streamlit run Frontend/main.py
```

---

## 🤝 Acknowledgments
* **GDG UTCN** for organizing an incredible hackathon environment.
* **FC Universitatea Cluj** for providing the problem statement, data, and real-world sporting context.