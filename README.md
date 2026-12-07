<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:84cc16,50:16a34a,100:052e16&height=210&section=header&text=AP%20Groundnut%20AI&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Precision%20Agriculture%20%7C%20Gemini%201.5%20Flash%20Vision%20AI%20%7C%20Telugu%20-%20English&descAlignY=60&descSize=16" width="100%" alt="AP Groundnut AI Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Cloud-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini_1.5_Flash-Vision_AI-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/Plotly-Interactive_Charts-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" />
</p>

A bilingual (**Telugu + English**) precision agriculture decision-support web application built for **Andhra Pradesh groundnut farmers** (ఆంధ్రప్రదేశ్ వేరుశనగ సాగు మరియు AI యాజమాన్య నిపుణుడు). It combines localized agronomic guidelines, interactive crop lifecycle tracking, market rate estimation, and **Google Gemini 1.5 Flash Vision AI** for real-time leaf pest and disease diagnosis.

🔗 **Live App:** [Launch AP Groundnut AI on Streamlit](https://groundnutexpertapgit-5varawdxau3ixhcue8t7jv.streamlit.app)

---

## 🌟 Key Features

### 1. 🌱 AP Groundnut Varieties Guide (ఆంధ్రప్రదేశ్ వేరుశనగ రకాలు)
* Comprehensive agronomic profiles for high-performing regional varieties (including **Kadiri-6 / K-6**, **TAG-24**, and more).
* Displays crop duration, Kharif & Rabi yield benchmarks, oil & shelling percentages, seed rate, spacing, suitable soil types, and disease resistance.
* Includes a **Deep Agronomy Profile** covering pedigree, plant architecture, harvest index, kernel specs, weed timing, and dormancy alerts.

### 2. 📅 Full Crop Lifecycle & Management (పూర్తి పంట జీవిత చక్రం)
* Interactive **Plotly Gantt timeline** mapping all 8 growth stages from Land Preparation (0 DAS) to Harvesting & Post-Harvest Management (105+ DAS).
* Stage-wise expandable cards providing side-by-side **Organic (సేంద్రియ)**, **Chemical & Nutrient (రసాయన & పోషక)**, and **Water & Weed (నీటి & కలుపు)** management practices.

### 3. ⏱️ Smart DAS Advisor (విత్తిన రోజుల ఆధారంగా పనులు)
* Tracks crop progress using either **Days After Sowing (DAS)** directly or a **Sowing Date** picker.
* Highlights the active growth stage, completion percentage, days remaining to harvest, and automated **Critical Alerts** (such as the Gypsum application window of 200 kg/acre).

### 4. 📸 AI Pest & Disease Photo Diagnosis (తెగుళ్లు & పురుగుల ఫోటో పరీక్ష)
* Powered by **Gemini 1.5 Flash Vision AI** to inspect uploaded leaf and stem photos (`JPG`/`PNG`).
* Covers major groundnut pests and diseases including **Tobacco Caterpillar**, **Red Hairy Caterpillar**, **Groundnut Leaf Miner**, **Gram Pod Borer**, **Thrips**, **Aphids**, and **Collar Rot**.
* Provides symptom verification along with actionable organic and chemical control dosages.

### 5. 💰 AP Mandi Rates & Income Estimator (మార్కెట్ ధర & ఆదాయం)
* Tracks regional **Andhra Pradesh Mandi prices** alongside the **Government MSP** for groundnut.
* Calculates quality-adjusted rates to help farmers estimate expected revenue before selling.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & Hosting** | Streamlit, Custom HTML/CSS, Streamlit Community Cloud |
| **AI & Computer Vision** | Google Generative AI (`gemini-1.5-flash`), Pillow (`PIL`), OpenCV (`opencv-python-headless`) |
| **Data & Visualization** | Python, Pandas, Plotly Express |
| **Version Control** | Git & GitHub (CI/CD auto-deploy to Streamlit Cloud) |

---

## 📂 Project Structure

```text
Groundnut_Expert_AP/
├── app.py                # Main Streamlit UI, navigation, Plotly charts, and user workflows
├── knowledge_base.py     # AP varieties database, lifecycle stages, pest/disease KB, Mandi rates & Gemini AI integration
├── requirements.txt      # Python dependencies for Streamlit Cloud deployment
└── README.md             # Project documentation
```

---

## 🚀 Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/singamalaomsai/Groundnut_Expert_AP.git](https://github.com/singamalaomsai/Groundnut_Expert_AP.git)
cd Groundnut_Expert_AP
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure your Gemini API Key
Create a `.streamlit/secrets.toml` file in the root directory and add your Google AI Studio API key:
```toml
GEMINI_API_KEY = "your_gemini_api_key_here"
```

### 4. Launch the application
```bash
streamlit run app.py
```

---

## ☁️ Deployment Notes
This application is continuously deployed on **Streamlit Community Cloud** from the `main` branch. The `GEMINI_API_KEY` is managed securely via **Streamlit Secrets** and is never hardcoded in the repository.

---

## 👨‍💻 Author

**Singamala OmSai**  
B.Sc. (Hons.) Agriculture | AI & Data Science Enthusiast  
* GitHub: [@singamalaomsai](https://github.com/singamalaomsai)
*
