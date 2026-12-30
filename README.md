<p align="center"><img src="assets/banner.svg" alt="DoubleDose Guard: two different boxes, the same ingredient?" width="100%"></p>

<p align="center">
<a href="https://mariambasem.github.io/doubledose-guard/"><img src="https://img.shields.io/badge/Python-Streamlit-0F766E" alt="Python and Streamlit"></a>
<a href="https://ai.google.dev/"><img src="https://img.shields.io/badge/LLM-Gemini%20via%20LangChain-2563EB" alt="Gemini via LangChain"></a>
<a href="#-how-it-works"><img src="https://img.shields.io/badge/RAG-BM25-7C3AED" alt="RAG with BM25"></a>
<a href="#-features"><img src="https://img.shields.io/badge/Reports-Arabic%20%7C%20English-EA580C" alt="Arabic and English"></a>
<a href="#-results"><img src="https://img.shields.io/badge/Status-Prototype-64748B" alt="Prototype"></a>
</p>

<p align="center">
<a href="https://mariambasem.github.io/doubledose-guard/"><b>▶ Open the app</b></a> ·
<a href="#-demo">Demo</a> ·
<a href="#-how-it-works">How it works</a> ·
<a href="#-results">Results</a> ·
<a href="#%EF%B8%8F-installation">Run it</a>
</p>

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

<div dir="rtl">

عندك برد، فأخذت دواءً للبرد. ثم أخذت مسكناً للصداع. اسمان مختلفان، وعلبتان مختلفتان، لكن قد تكون المادة الفعالة واحدة. **DoubleDose Guard** يقرأ صور العلب وينبهك قبل أن يفوتك ذلك.

</div>

Two medicines can have different names and the **same active ingredient**. DoubleDose Guard reads photos of the boxes, asks you to confirm what it read, warns about repeats and writes a report from US drug labels, with sources you can open.

> [!IMPORTANT]
> This is not medical advice. No warning does not mean the medicines are safe. Ask a pharmacist. Use test data only.

---

# ✨ Features

| 1 · Read | 2 · Check | 3 · Understand |
| :---: | :---: | :---: |
| <img src="assets/shot1.jpg" alt="Ingredients read from box photos" width="260"> | <img src="assets/shot2.jpg" alt="Duplicate ingredient warning and Arabic report" width="260"> | <img src="assets/shot3.jpg" alt="Blurry photo is not read" width="260"> |
| Ingredients from box photos | Repeated-ingredient warning | Unclear photo: ask, don't guess |

* Arabic or English report with sources and pharmacist questions
* Voice reading and report download
* Health conditions in Arabic or English
* Light and dark mode

---

# 🧠 How it works

```mermaid
flowchart TD
    A[📷 Box photos] --> B{Clear enough?}
    B -- No --> R[Retake or type the ingredient]
    B -- Yes --> C[Gemini reads the label]
    C --> D[👤 User confirms the ingredients]
    R --> D
    D --> E[Code finds repeated ingredients]
    D --> F[openFDA drug labels]
    F --> G[BM25 picks relevant passages]
    G --> H[Gemini writes the report with sources]
    E --> I[⚠️ Warning]
    H --> J[📄 Read · Listen · Download]
```

**The key design choice:** the duplicate warning is made by plain code from ingredients the user confirmed. The AI report does not decide it.

| Stage | What this project uses |
| --- | --- |
| Label source | openFDA, up to 3 labels per ingredient, linked to DailyMed |
| Chunking | About 150 words, overlapping by 30 |
| Retrieval | BM25 keyword search, 5 passages per ingredient |
| Reading | Gemini with a Pydantic output schema |
| Report | Gemini, told to use only the retrieved passages and cite them |

The model is instructed to cite; the code does not verify each citation, so open **Sources** to check.

---

# 🛠️ Technologies Used

Python · Streamlit · LangChain · Google Gemini · rank-bm25 · Pydantic · Pillow · gTTS · openFDA · GitHub Pages and Actions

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

Observed during manual testing. These are examples, **not** a measured accuracy score.

| Test | What happened | Outcome |
| --- | --- | :---: |
| Two boxes containing paracetamol | Red warning: acetaminophen is in more than one box | ✅ |
| Strip with Arabic and English text (Dispercam) | Read as Piroxicam | ✅ |
| Blurry test label, after the fix | Box left empty, retake requested | ✅ |
| Front of a pack with no ingredient list | Box left empty | ✅ |
| Blurry test label, before the fix | Paracetamol read as Ibuprofen | ❌ Fixed |
| Dutch spelling "coffeïne" | Not recognised until an alias was added | ⚠️ Improved |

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

* Measure accuracy on a larger test set, including reading mistakes and missed warnings
* Ask a pharmacist to review reports
* Add vector search and compare it with BM25
* Save earlier medicines in a Family Medicine Cabinet

## ⚖️ Known limits

* US labels may not cover European or local products.
* The AI can misread a photo or make mistakes in the report.
* Photos, details and report text are sent to Google.

---

# 📚 About the Challenge

This project was developed as part of the [**Tips Hindawi**](https://www.tipshindawi.com/) **Challenge (November–December) 2026**.

[Tips Hindawi](https://www.tipshindawi.com/) is the internships department of [**Edrak for Ai**](https://edrak4ai.com/en), and the challenge encourages participants to build real-world projects, apply practical skills, and showcase their work through GitHub.

For more information about the challenge, training programs, and upcoming batches, visit the official [Tips Hindawi](https://www.tipshindawi.com/) website.

---

# 📄 License

This project is shared for educational and portfolio purposes.
