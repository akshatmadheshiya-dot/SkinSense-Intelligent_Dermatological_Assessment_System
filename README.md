# SkinSense — Intelligent Dermatological Assessment System

**SkinSense** is a full-stack, AI-powered dermatological assessment web application that combines computer vision for skin disease classification, a fuzzy logic inference engine for symptom severity triaging, a dynamic conversational assistant, and persistent assessment logging and analytics.

---

## 🌟 Key Features

1. **Supplied Keras Skin Category Models (`MobileNetV2`)**
   - DermNet model with 23 broad categories and Dataset2 model with 9 lesion categories, using their original label files.
   - Automated image quality, contrast, and resolution validation.
   - Original embedded normalization, explicit uncertainty rejection, and a separately trained three-way research input-screening head.
   - Results distinguish possible condition categories, healthy-looking skin, unsuitable images, and inconclusive cases. Healthy-looking does not establish disease-free skin.
   - See [MODEL_VALIDATION.md](MODEL_VALIDATION.md) for measured results, limitations, and reproducible commands.

2. **Fuzzy Logic Symptom Severity Engine (`scikit-fuzzy`)**
   - Multivariable fuzzy inference mapping 6 symptom vectors (Itching, Pain, Redness, Duration, Fever, Burning) to a continuous 0–100 severity scale.
   - Defuzzified severity categories (*Mild*, *Moderate*, *High / Severe*) with detailed rule activation breakdown.

3. **Clinical Decision Chain Visualization**
   - **Step 1**: PyTorch Image Classification & Quality Validation.
   - **Step 2**: Patient Symptom Vector Extraction.
   - **Step 3**: Fuzzy Logic Severity Calculation.
   - **Step 4**: Clinical Summary Synthesis & Top 3 Condition Probabilities.

4. **Dialogflow / AI Conversational Assistant**
   - Natural language skin health assistant.
   - Retrieves and explains saved assessments via Assessment ID (`#ASS-XXXXXX`).
   - Direct image attachment analysis support within the chat.

5. **History Log & Model Analytics Dashboard**
   - Persistent SQLite assessment records with search and class filtering.
   - Disease-classification accuracy is not yet established for the supplied models. Legacy benchmark values are not displayed as evidence for them.

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, Vanilla CSS3 (Dark Navy Glassmorphism Theme), JavaScript (ES6+), Bootstrap 5, Chart.js.
- **Backend**: Python 3.12+, Flask 3.0, Flask-CORS, REST API.
- **Machine Learning**: Keras 3 with the PyTorch backend, MobileNetV2, scikit-learn research screening head.
- **Fuzzy Logic**: `scikit-fuzzy`, NumPy, SciPy.
- **Database**: SQLite 3.
- **Conversational AI**: Google Gemini API (`google-genai`) / Domain NLP fallback engine.

---

## 🚀 Execution Instructions

### Prerequisites
- Python 3.10 or higher installed.

### 1. Setup Virtual Environment (Windows PowerShell)

```powershell
# Navigate to project root
cd "d:\Downloads\SkinSense — Intelligent Dermatological Assessment System"

# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1
```

*(Linux/macOS equivalent)*
```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 2. Install Dependencies

```powershell
pip install -r requirements.txt
```

---

### 3. Supplied Models and Research Screening

```powershell
# The supplied models and trained research screening head are in models/supplied.
# To reproduce the research screening pilot (downloads about 262 MB):
python training/download_research_data.py
python training/train_triage.py
python training/evaluate_screening.py
```

---

### 4. Run Automated Test Suite

```powershell
python -m pytest tests/test_screening.py tests/test_fuzzy.py tests/test_medical_guidance_engine.py
```

---

### 5. Start the Flask Backend Server

For a background server on Windows that stays running when the launching terminal or session closes:

```powershell
.\start.ps1
```

To run in the foreground and view server output instead:

```powershell
python app.py
```

Access the application in your browser at:
`http://127.0.0.1:5000`

---

## 📡 REST API Endpoints

- `GET /api/health` — Returns system health status and active CNN & Fuzzy engine availability.
- `POST /api/predict` — Accepts image file + symptom inputs; returns complete 4-step assessment.
- `POST /api/assess-symptoms` — Evaluates standalone symptom vector using Fuzzy Severity Engine.
- `POST /api/chat` — Processes user prompt or attached image; returns dynamic conversational response.
- `GET /api/history` — Retrieves saved assessments with search and class filtering.
- `GET /api/history/<assessment_id>` — Retrieves single assessment record.
- `DELETE /api/history/<assessment_id>` — Deletes an assessment record.
- `GET /api/analytics` — Returns model benchmark metrics and live prediction stats.

---

## ⚠️ Medical Safety Disclaimer

SkinSense is an educational prototype and decision-support demonstration system. AI predictions and fuzzy severity scores are preliminary statistical estimates and **do not constitute a confirmed clinical diagnosis or medical prescription**. Always consult a certified dermatologist or healthcare professional for clinical evaluation.
