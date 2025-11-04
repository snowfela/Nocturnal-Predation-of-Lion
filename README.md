# 🦁 Lion Attacks and Moonlight — Understanding Nocturnal Predation  

## Overview  
This project explores the relationship between **moonlight levels and lion attacks on humans**, revealing how lunar brightness influences predator behavior.  
Using real-world data on attack frequency across the lunar cycle, it demonstrates how environmental factors like light availability can affect hunting activity, survival instincts, and predator-prey interactions.  

---

## Objectives  
- Analyze how **evening moonlight intensity** correlates with the **number of lion attacks**.  
- Visualize the relationship between **lunar phases** and predator activity.  
- Build a **linear model** to quantify the relationship between moon brightness and attacks.  
- Understand behavioral ecology patterns through statistical modeling.  

---

## Dataset  
**File:** `lion-attacks-lunar-cycle.csv`  

This dataset tracks the number of lion attacks on humans for each day of the lunar cycle (≈29.5 days).  

| Column Name | Description |
|--------------|-------------|
| `day` | Day of the lunar cycle (1–30) |
| `attacks` | Number of lion attacks on humans that day |
| `evening_moonlight` | Brightness of the moon between 6pm–10pm (0 = dark, 1 = bright) |

- Evening is defined as **6pm–10pm**, when humans are most active outdoors.  
- Moonlight depends on both the **phase of the moon** and **moonrise time**.  
- For roughly half of each cycle, the moon is not visible before 10pm.  

---

## Key Steps and Analysis  

### 1. Data Loading and Exploration  
- Loaded the dataset using **pandas**.  
- Inspected the data to understand patterns across the lunar cycle.  
- Noted that **evening moonlight** varies cyclically from 0 (new moon) to 1 (full moon).  

### 2. Relationship Exploration  
- Created a **scatter plot** of evening moonlight vs. number of attacks.  
- Observed a **negative correlation** — attacks decreased as moonlight increased.  
- Visualized how lions prefer darker conditions for hunting.  

### 3. Modeling the Relationship  
- Implemented a **linear regression model** using `scikit-learn`.  
- Fitted the model to predict attacks from moonlight brightness.  
- Found that **attack frequency drops sharply** as evening illumination increases.  

### 4. Interpretation  
- Lions, as nocturnal predators, rely on stealth.  
- **Bright moonlight reduces their advantage**, leading to fewer successful hunts.  
- Darker nights (new moon phases) correspond to **spikes in attack activity**.  

---

## Key Insights  
- There is a **strong inverse relationship** between moonlight and lion attacks.  
- Lions attack **more often during darker nights**, consistent with their nocturnal adaptation.  
- Human activity and visibility play a role — **humans are less aware or protected in darkness**.  
- The data showcases how **natural lunar cycles** influence predator behavior in measurable ways.  

---

## Tools & Libraries  
- **Python**  
- **Pandas** – for data manipulation  
- **Matplotlib** and **Seaborn** – for visualizing moonlight vs. attack frequency  
- **Scikit-learn** – for linear regression modeling  
- **Jupyter Notebook** – for analysis and documentation  

---

## Author  
Developed as a **data analysis and behavioral ecology project**, using real-world data to uncover how lunar illumination influences nocturnal predator activity and human-wildlife interactions.
