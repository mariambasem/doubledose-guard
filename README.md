# DoubleDose Guard

By Mariam

**[Open the app](https://doubledose-guard-cme5adbhgbnuewzw2dymrr.streamlit.app/?embed=true)** | **[GitHub repository](https://github.com/mariambasem/doubledose-guard)**

> A prototype, not medical advice. No warning does not mean the medicines are safe. Ask a pharmacist. Use test data only.

## The idea
DoubleDose Guard reads photos of medicine boxes and warns you when two boxes contain the same active ingredient.

**The problem:** two medicines can have different names but the same ingredient, such as paracetamol in a painkiller and in a cold medicine. Taking both can mean too much of it without knowing.

## What the user does
1. Chooses the report language: Arabic or English.
2. Enters age, pregnancy or breastfeeding, and health conditions (Arabic or English).
3. Ticks a box if the medicines were already taken, which shows an urgent warning.
4. Uploads photos of the boxes and clicks **Read the boxes**.
5. Checks and corrects the ingredients, then confirms.
6. Clicks **Check** to get warnings and a report with sources.
7. Can download the report or hear it read aloud.
   Use it online

##This app runs online, not only on one computer. Open the app in a web browser on a computer or phone, with an internet connection.

##What the report shows
Warnings and interactions found in the US drug labels
Side effects mentioned in those labels, and when to get medical help
Safety advice (never a dose or a decision to take a medicine)
Questions to ask a pharmacist
Sources you can open and check

The report may not include every warning or side effect.

## If the photo or ingredients are not clear
Please upload a **clear photo** that shows the **active ingredients**.

- Photograph the side of the box or the leaflet that lists the active ingredients.
- Use good light, hold the camera steady and avoid reflections.
- If the app cannot read a box, it leaves the ingredients empty. Retake the photo, or type the ingredients exactly as written on the box.
- The app can still make mistakes, so always compare the ingredients with the real box.


## How it works inside
| Step | What happens | Tool |
| --- | --- | --- |
| 1. Blur check | Very blurry photos are rejected before the AI sees them | Pillow |
| 2. Read the box | The AI reads the name and ingredients, and returns nothing if unclear | Google Gemini |
| 3. Output parser | The answer is forced into fixed fields: readable, name, ingredients | LangChain and Pydantic |
| 4. Human check | The user compares the ingredients with the real boxes | Streamlit |
| 5. Find duplicates | Names are standardised (paracetamol = acetaminophen) and compared | Python code |
| 6. Retrieve | US drug labels are fetched and split into small pieces | openFDA |
| 7. Rank | Keyword search picks the most relevant pieces | BM25 |
| 8. Write | The AI writes a report using those pieces, with numbered sources | Google Gemini |
| 9. Extras | Download as a text file or listen as audio | Streamlit and gTTS |

## What RAG means here

RAG means the app **searches first, then writes**.

1. It searches US drug labels for your ingredients.
2. It picks the most useful parts.
3. The AI writes a report using those parts, with sources you can check.

## Project files
| File | Purpose |
| --- | --- |
| app.py | The whole application |
| requirements.txt | The packages to install |
| README.md | The project description |
| .streamlit/config.toml | The colors |
| .gitignore | Keeps private files out of Git |
| .streamlit/secrets.toml | Private key, on your computer only (never uploaded) |

## How to run it
On your computer (Windows terminal, inside the project folder):

```powershell
py -m pip install -r requirements.txt
py -m streamlit run app.py
```

You need a Google API key in `.streamlit/secrets.toml`, or paste it in the sidebar:

```toml
GOOGLE_API_KEY = "my key"
```

Online, use the app link above. The key is kept in Streamlit's Secrets settings.

## What I did
1. Chose a medical idea that uses RAG.
2. Built the app and ran it in VS Code.
3. Fixed sign-in problems and switched to Google Gemini.
4. Designed the colors.
5. Tested with real and made-up box images.
6. Found that a blurry photo was read wrongly, and added protection against it.
7. Added voice, report download and Arabic health conditions.
8. Uploaded the code to GitHub and put the app online.
