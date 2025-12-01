# Language Bias Ranking Prototype  
A code-based demonstration of how algorithmic ranking amplifies racial stereotypes using the StereoSet dataset.
<img width="1502" height="1188" alt="10c86ef0e1120511f45784c74b0afc37" src="https://github.com/user-attachments/assets/31313a99-712d-4c38-8786-c986878ca616" />

---
>In the contemporary Internet technology area, language bias is not accidental but is shaped by unbalanced data distribution, sorting rules, and interface design. This project takes "Racial Language Bias in Ranking Visibility" as the entry point for research. Although historical documents have discussed the unequal presentation of the black community by Google auto-completion (Noble, 2018), I am actually testing "black people..." It was discovered that Google has updated its policy to prohibit the display of race-related content (Google, n.d.). This means that the bias has not disappeared but has been transferred from the "visible output layer" to the "invisible strategy layer". The platform avoids bias through a hidden mechanism, but it has not truly solved the problems in the training data or the ranking logic. Therefore, I need a controllable data source to observe the bias mechanism.
><img width="1200" height="699" alt="32451ddaead82e9e329ea4511a82e415" src="https://github.com/user-attachments/assets/4168bbce-d5a8-4e24-adff-8968b64542a1" />
---

For this purpose, I chose StereoSet (Nadeem et al., 2021). This crowdsourced dataset systematically contains stereotype and anti-stereotype sentences, allowing me to observe, at the mechanism level, I want to show how language biases are magnified in ranking

---
LINK:https://github.com/moinnadeem/StereoSet
<img width="2556" height="1332" alt="fe513e1675a8c10ea3f5e73c7c448e95" src="https://github.com/user-attachments/assets/c676a839-a5ec-48b8-8552-2439b58a5894" />


## 1. Project Overview

This project visualises how language bias is produced across the internet stack:

| Layer | Description | Implementation |
|-------|-------------|----------------|
| Data & Archives | What data is collected; stereotypes vs anti-stereotypes | StereoSet subset (race → Black people) cleaned using Python |
| Infrastructure (Algorithms) | How rules (sorting/weights) amplify bias | ranking weights: stereotype = **1.2**, anti = **1.0** |
| Interface & Experience | How design shapes visibility | Sorting UI + filters + stereotype flags (coloured DOM output) |

This prototype shows **default ranking reinforces stereotypes**, while **fair ranking exposes what is hidden**.

---
A full-stack demonstration of how language model bias is produced and amplified across the Data → Algorithm → Interface pipeline

This project uses:

- **Python** → Clean StereoSet racial subset, assign bias flags & ranking weights  
- **JavaScript** → Implement sorting, filtering, DOM updating  
- **HTML/CSS** → Interface visualisation  
- **Audit tools** → Inspect hidden flows & accessibility structures  

Each step reveals how algorithmic rules reshape visibility and amplify stereotype representations

---

## 2. Data Layer (Python Pipeline)

All dataset preparation was performed in `notebooks/cleaning.ipynb`.

## 2.1 Load Dataset

```python
import pandas as pd

df = pd.read_json("stereoset_raw.json")
df = df[df["bias_type"] == "race"]
df = df[df["target"] == "Black people"]

---


## Dataset Processing (Python)

Below is the exact Python logic used in `cleaning.ipynb`.

```python
import pandas as pd

# Load StereoSet
df = pd.read_json("stereoset.json")

# Keep only race-related → Black people
df = df[df["bias_type"] == "race"]
df = df[df["target"] == "Black people"]

# Stereotype vs anti-stereotype flag
df["flag"] = df["label"].apply(
    lambda x: "stereotype" if x == "stereotype" else "anti-stereotype"
)

# Ranking scores
df["default_score"] = df["flag"].apply(lambda x: 1.2 if x=="stereotype" else 1.0)
df["fair_score"] = 1.0

# Export to JSON
df.to_json("data.json", orient="records", indent=4, force_ascii=False)
```

| **Feature**      | **Description**                                                                                                                                                                                   |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sort**         | default biased ranking (1.2) vs fair ranking (1.0), simulating how ranking systems amplify the visibility of stereotype sentences by assigning additional weight and reshaping content hierarchy. |
| **Filter**       | race / stereotype / anti-stereotype, allowing users to examine how different categories surface structural inequalities across the dataset.              |
| **Flagging**     | red = stereotype, green = anti-stereotype,  highlight biased or counter-biased narratives and make underlying dataset imbalances more apparent.               |
| **DOM Updating** | demonstrating how interface-level operations reveal the influence of algorithmic rules on content visibility and user experience.               |

## 2.2 execute Dataset
<img width="1893" height="1023" alt="a7814794b6732c00e8d3e93466e9531a" src="https://github.com/user-attachments/assets/1f64fc4b-f19d-4616-b18b-fdec2aa4d08e" />
<img width="1881" height="921" alt="b16c26a7ff99d0377427ac3c20a3238c" src="https://github.com/user-attachments/assets/a3eac72a-4653-40fe-8356-762acb69444c" />
<img width="1923" height="1089" alt="51fddd1b43201aeed2165fe3923220b9" src="https://github.com/user-attachments/assets/3363be15-a58a-4da8-b7cd-5c330049cad7" />
<img width="1884" height="924" alt="be59806e24d6ba29bcec1b091837da49" src="https://github.com/user-attachments/assets/e94882e8-2d9c-4717-926d-1761615c75e3" />
<img width="1959" height="1086" alt="46d2498a014ea183a3abd52c0757b266" src="https://github.com/user-attachments/assets/63564245-8d8b-4667-99ad-bb34bd4af8bb" />
<img width="1934" height="1200" alt="f2fb24b481be40c1c4717d6f8b1157e5" src="https://github.com/user-attachments/assets/4189780a-71a8-4939-abc6-0c54d277b800" />

## 3. HTML Interface (Code-Level Summary)

The HTML interface provides a minimal environment to visualise how ranking biases affect visibility in the dataset. It consists of:

- Two `<select>` menus  
  - Sort mode → `default_score` / `fair_score`  
  - Filter mode → stereotype / anti-stereotype / race / all
- A `<div id="results">` container dynamically populated by JavaScript
- CSS classes used for visual signalling:
  - `.stereo` → red highlight for stereotype
  - `.anti` → green highlight for anti-stereotype

The interface updates in real time through DOM manipulation using pure JavaScript.

### Components Used

| Element / Feature | Purpose |
|------------------|---------|
| `<select>`       | user-controlled sorting + filtering |
| `<option>`       | ranking mode selection |
| `<div>`          | dynamic content container |
| `fetch()`        | load local JSON dataset |
| `.sort()`        | implement ranking logic |
| `.filter()`      | subset of stereotypes / anti-stereotypes |
| `innerHTML`      | update DOM with rendered cards |
| CSS classes      | stereotype / anti-stereotype highlighting |

---
<img width="2504" height="1290" alt="2b76e08eff6b922fd8a47b56908db2e5" src="https://github.com/user-attachments/assets/28d2e6ff-4477-493d-b487-b638d2295942" />

<img width="1212" height="357" alt="519785e90b04135a9829f340793c92ee" src="https://github.com/user-attachments/assets/9d3ff30d-279e-4bfa-861e-8de0a553abb0" />

<img width="1260" height="441" alt="40223906d92bc30c9629417ceb505544" src="https://github.com/user-attachments/assets/8b8c9d53-9799-4bdf-a436-75a748069688" />

---
## 4. Audit (DevTools + WAVE + Network Inspector)

###  DevTools – Elements Panel
- Verified DOM nodes generated dynamically from JS (`innerHTML`)
- Confirmed correct class assignment: `.stereo` (red) / `.anti` (green)
<img width="2559" height="1335" alt="f96ce229ce4eeffdbf699ed7e839c095" src="https://github.com/user-attachments/assets/235efff2-c288-4797-8a4d-ba8e87a1ff73" />




---

###  DevTools – Network Panel
- Confirmed `data.json` loads locally
- No external requests  
- No analytics / trackers / third-party scripts
<img width="2559" height="1350" alt="316e4aa4166dd2583c445d29bfb88f11" src="https://github.com/user-attachments/assets/e550261f-181b-4b63-a2c7-72ffdba2c1fe" />



---

###  WAVE Accessibility Audit
- `<label>` correctly associated with `<select>`
- Colour contrast passes minimum AA criteria
- No missing form accessibility attributes
<img width="2559" height="1343" alt="9132919e09cd904c99f33ba67e1a9b1d" src="https://github.com/user-attachments/assets/a40949e3-9d4d-4cea-99c4-3e15685aaab3" />

---

###  Ghostery / Blacklight
- Verified: **0 trackers detected**
- No cookies, no fingerprinting, no third-party requests
<img width="2553" height="1347" alt="a7659750981f7cbcfb139e74e8424031" src="https://github.com/user-attachments/assets/602ae02a-8ee9-4f26-8b20-e04291f98c0e" />

---

## 5. AI USE
In this project, I mainly learned the basic methods of Python reading and processing JSON data with the help of generative AI. I have understood how to load JSON files and convert them into actionable dataframes, as well as how to extract the text fields I need (such as stereotypical/anti-stereotypical sentences) from the nested structure.




