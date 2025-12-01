# Language Bias Ranking Prototype  
A code-based demonstration of how algorithmic ranking amplifies racial stereotypes using the StereoSet dataset.

---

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


## 2. Dataset Processing (Python)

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

