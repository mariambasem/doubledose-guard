# 🚀 [Tips Hindawi](https://www.tipshindawi.com/) Challenge (November–December) 2026

> 🏆 This repository is my official submission for the [ **Tips Hindawi** ](https://www.tipshindawi.com/) **Challenge (November–December) 2026**.

## 👤 Participant

| Field | Value |
| --- | --- |
| Full Name | Mariam Basem |
| ID | 430 |
| Project Name | DoubleDose Guard |
| GitHub Username | [mariambasem](https://github.com/mariambasem) |
| Challenge Batch | November–December 2026 |
| Training Program | Large Language Models (LLMs) Program |
| Organization | [**Edrak for Ai**](https://edrak4ai.com/en) |

---

# 📖 Project Overview

DoubleDose Guard is a prototype that reads photos of medicine boxes and warns when two boxes contain the same active ingredient, such as paracetamol (acetaminophen) under two brand names. It also searches US drug labels and writes a report with sources in Arabic or English.

> This is not medical advice. No warning does not mean the medicines are safe. Ask a pharmacist. Use test data only.

---

# ✨ Features

* Reads ingredients from box photos, with a check for blurry images
* The user confirms the ingredients before checking
* Warns about a repeated active ingredient
* Report with warnings, safety advice, pharmacist questions and sources
* Arabic and English, voice reading and report download
* Light and dark mode

---

# 🛠️ Technologies Used

* Python and Streamlit
* Google Gemini through LangChain
* RAG with BM25 keyword search (rank-bm25)
* openFDA drug label data, with DailyMed links
* Pillow, Pydantic, gTTS

---

# ⚙️ Installation

```bash
git clone https://github.com/mariambasem/doubledose-guard.git
cd doubledose-guard
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` with your own key (never upload this file):

```toml
GOOGLE_API_KEY = "your-key-here"
```

Then run:

```bash
streamlit run app.py
```

---

# 🚀 Usage

1. Choose the report language and enter your details.
2. Upload clear photos that show the active ingredients.
3. Click **Read the boxes**.
4. Compare the ingredients with the real boxes and tick the confirmation.
5. Click **Check**, then read, listen to or download the report.

---

# 📸 Demo

**[Open the app](https://mariambasem.github.io/doubledose-guard/)**

### 🎬 App demo (screen recording)

https://github.com/user-attachments/assets/dd1be9a7-a5fe-4a9e-91c8-3822233d4345

### 🎞️ Arabic explainer video (AI-generated pictures)

https://github.com/user-attachments/assets/28488aea-6686-4561-a5d6-1eeb30af190a

---

# 📈 Results

* A working prototype deployed online.
* A real problem was found during testing and addressed, as described below.

## 🔍 Case: blurry medicine image

**The problem:** a blurry test label that said Paracetamol was read by the app as Ibuprofen. The AI guessed, which is dangerous for a medicine app.

**The solution:**

1. The app checks the photo for blur before sending it to the AI.
2. The AI must also report whether the ingredient text is readable.
3. If the photo is rejected, the ingredient box stays empty and the app shows: *"Could not read this box. Retake the photo or type the ingredients."*
4. The **Check** button stays disabled until every box has an ingredient.

**What the user should do:** upload a new, clear photo that shows the active ingredient, or type it exactly as written on the box.

These checks cannot catch every unclear photo, so users must always compare the ingredients with the real box.

**بالعربية:** إذا كانت صورة الدواء غير واضحة، يطلب التطبيق من المستخدم رفع صورة جديدة واضحة أو كتابة المادة الفعالة كما هي على العلبة.

---

# 🔮 Future Improvements

* Test with more cases and ask a pharmacist to review reports
* Add vector search and compare it with keyword search
* Save earlier medicines in a Family Medicine Cabinet

---

# 📚 About the Challenge

This project was developed as part of the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (November–December) 2026**.

[Tips Hindawi](https://www.tipshindawi.com/) is the internships department of [**Edrak for Ai**](https://edrak4ai.com/en), and the challenge encourages participants to build real-world projects, apply practical skills, and showcase their work through GitHub.

For more information about the challenge, training programs, and upcoming batches, visit the official [Tips Hindawi](https://www.tipshindawi.com/) website.

---

# 📄 License

This project is shared for educational and portfolio purposes.
