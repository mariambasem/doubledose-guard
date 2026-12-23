# DoubleDose Guard

Finds repeated active ingredients across medicine boxes, from photos.

## How it works
1. Google Gemini reads each box photo.
2. The user checks and corrects the ingredients.
3. Plain Python code finds ingredients that appear in more than one box.
4. RAG: openFDA drug labels are searched with BM25 keyword search.
5. Gemini writes a report in Arabic or English with sources.
6. The report can be downloaded or read aloud (gTTS).

## Run it (Windows)
    py -m pip install -r requirements.txt
    py -m streamlit run app.py

Get a key at https://aistudio.google.com/apikey and either paste it into the sidebar,
or save it in `.streamlit/secrets.toml` (never commit this file):

    GOOGLE_API_KEY = "your-key-here"

## Limits
- A prototype, not medical advice. Ask a pharmacist.
- No warning found does not mean the medicines are safe.
- Labels are from the US and may differ from local products.
- AI can misread photos or make mistakes in reports.
- Photos, details and report text are sent to Google. Use test data only.
