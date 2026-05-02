## Author

**Varun Mehrotra**

---
# Football xG Model

This project builds and analyzes an Expected Goals (xG) model for football shot data. Expected Goals is a football analytics metric that estimates the probability that a given shot will result in a goal based on shot characteristics such as location, angle, distance, body part, and match context.

The project combines exploratory data analysis, shot map visualizations, machine learning classification models, player finishing analysis, and rolling xG visualizations to understand how shot quality can be quantified in football.

---

## Project Overview

Expected Goals, commonly known as xG, is used to measure the quality of a scoring chance. Instead of only counting goals, xG assigns each shot a probability between 0 and 1, where higher values indicate better scoring opportunities.

For example:

- A close-range central shot may have a high xG.
- A long-distance shot from a wide angle may have a low xG.
- A header, blocked shot, or weak-angle attempt may have a different scoring probability depending on the model features.

This project uses shot-level football data to build an xG model and then applies the model to analyze players, shot maps, and match momentum.

---

## What is Expected Goals?

Expected Goals is a statistical estimate of how likely a shot is to become a goal.

The main idea is that football performance should not only be judged by the final score. A team may lose a match but create better chances, or a player may score fewer goals than expected despite consistently getting high-quality opportunities.

An xG model helps answer questions such as:

- How good was the chance?
- Did a team create high-quality shots?
- Is a player finishing above or below expectation?
- Which players are taking better shots?
- How did momentum shift during a match?

The model does not directly account for player skill. Instead, it estimates the average probability that a shot from a given situation would become a goal.

---

## Dataset

The main dataset included in this repository is:

```text
Expected-Goals-main/allShots.csv
```

The dataset contains shot-level football data from multiple competitions.

### Key Columns

```text
playerId
id
x_coordinates
y_coordinates
blocked
goal
time
matchPeriod
counter
competition
foot
bodypart
preferrence
angles
distance
headers
xG
```

### Important Features

| Feature | Description |
|---|---|
| `x_coordinates` | Shot x-location on the pitch |
| `y_coordinates` | Shot y-location on the pitch |
| `angles` | Shooting angle to goal |
| `distance` | Distance from goal |
| `blocked` | Whether the shot was blocked |
| `goal` | Target variable indicating whether the shot became a goal |
| `time` | Match time of the shot |
| `matchPeriod` | Match half or period |
| `counter` | Whether the shot came from a counter-attacking situation |
| `foot` | Whether the shot was taken by foot |
| `bodypart` | Body part used for the shot |
| `headers` | Whether the shot was a header |
| `xG` | Expected goals value |

---

## Project Components

The project includes several notebooks, each covering a different part of the football analytics workflow.

### `Preprocess.ipynb`

Preprocesses raw football event data and extracts shot-level information.

Main tasks include:

- Reading football event data.
- Filtering shot events.
- Extracting shot coordinates.
- Creating shot features.
- Saving processed shot data for modeling.

Note: Some preprocessing cells reference local file paths and raw event files that are not included in this repository.

---

### `EDA_shots.ipynb`

Performs exploratory data analysis on shot-level data.

Main analysis includes:

- Distribution of shot distances.
- Distribution of shot angles.
- Relationship between distance and scoring probability.
- Relationship between angle and scoring probability.
- Shot outcome analysis.
- Feature correlation checks.

---

### `xGModel.ipynb`

Builds machine learning models to predict whether a shot becomes a goal.

Models explored include:

```text
Logistic Regression
Random Forest
AdaBoost
```

The notebook evaluates model performance using classification metrics and ROC/AUC-style evaluation.

The main goal is to predict the probability of a shot becoming a goal, which becomes the xG value.

---

### `Expected Goals.ipynb`

Main project notebook for the xG analysis.

It includes:

- Data exploration
- xG model construction
- Model evaluation
- Player analysis
- Finishing performance analysis
- Conclusions about the xG model

This notebook provides the most complete walkthrough of the project.

---

### `ShotMaps.ipynb`

Creates shot maps for selected players.

The notebook separates:

- Goals
- Non-goal shots

Shot maps help visualize where players are shooting from and how their shot locations differ.

---

### `goalscorers.ipynb`

Analyzes player finishing performance.

The notebook compares:

- Goals scored
- Expected goals
- Shot volume
- Finishing efficiency

This helps identify players who overperform or underperform relative to their expected goals.

---

### `RollingxG.ipynb`

Creates rolling xG plots for match-level analysis.

Rolling xG is useful for understanding how chance creation changes over the course of a match. It can show:

- Which team created better chances
- When momentum shifted
- Whether the final score reflected chance quality
- How dangerous each team was over time

Note: Some cells reference raw World Cup event files using local file paths. Those raw files are not included in this repository.

---

## Machine Learning Approach

The xG model is framed as a binary classification problem.

The target variable is:

```text
goal
```

where:

```text
1 = shot resulted in a goal
0 = shot did not result in a goal
```

The model predicts the probability that `goal = 1`.

That probability is interpreted as the shot's expected goals value.

---

## Features Used for xG Modeling

Important features include:

```text
x_coordinates
y_coordinates
angles
distance
blocked
counter
foot
bodypart
headers
matchPeriod
time
```

These features describe the location and context of each shot.

General intuition:

- Shots closer to goal usually have higher xG.
- Shots from central angles usually have higher xG.
- Headers often have different scoring probabilities than footed shots.
- Blocked shots and difficult angles usually reduce scoring probability.
- Counter-attacking shots may have different chance quality.

---

## Visual Outputs

The repository includes output images generated from the notebooks. These plots are stored in:

```text
Expected-Goals-main/plots/
```

### Plot Gallery

![Output 1](Expected-Goals-main/plots/output-1.png)

![Output 2](Expected-Goals-main/plots/output-2.png)

![Output 3](Expected-Goals-main/plots/output-3.png)

![Output 4](Expected-Goals-main/plots/output-4.png)

![Output 5](Expected-Goals-main/plots/output-5.png)

![Output 6](Expected-Goals-main/plots/output-6.png)

![Output 7](Expected-Goals-main/plots/output-7.png)

![Output 8](Expected-Goals-main/plots/output-8.png)

![Output 9](Expected-Goals-main/plots/output-9.png)

![Output 10](Expected-Goals-main/plots/output-10.png)

![Output 11](Expected-Goals-main/plots/output-11.png)

![Output 12](Expected-Goals-main/plots/output-12.png)

---

## Project Structure

```text
Football-xG-Model/
│
├── README.md
├── B106_Varun Mehrotra_AI-Project.pdf
│
└── Expected-Goals-main/
    ├── EDA_shots.ipynb
    ├── ShotMaps.ipynb
    ├── RollingxG.ipynb
    ├── goalscorers.ipynb
    ├── xGModel.ipynb
    ├── Expected Goals.ipynb
    ├── Expected Goals.html
    ├── Preprocess.ipynb
    ├── allShots.csv
    │
    └── plots/
        ├── output-1.png
        ├── output-2.png
        ├── output-3.png
        ├── output-4.png
        ├── output-5.png
        ├── output-6.png
        ├── output-7.png
        ├── output-8.png
        ├── output-9.png
        ├── output-10.png
        ├── output-11.png
        └── output-12.png
```

---

## Requirements

The project uses Python and the following main libraries:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
mplsoccer
jupyter
```

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy mplsoccer jupyter
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/varun11i/Football-xG-Model.git
cd Football-xG-Model
```

2. Install the required packages.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy mplsoccer jupyter
```

3. Open Jupyter Notebook.

```bash
jupyter notebook
```

4. Open the main project folder.

```text
Expected-Goals-main/
```

5. Run the notebooks as needed.

Suggested order:

```text
EDA_shots.ipynb
xGModel.ipynb
Expected Goals.ipynb
ShotMaps.ipynb
goalscorers.ipynb
RollingxG.ipynb
```

---

## Notes on Reproducibility

Some notebooks reference files or paths that are not included in this repository, such as:

```text
shots.csv
events.csv
ginf.csv
players.json
teams.json
events_World_Cup.json
matches_World_Cup.json
```

The included dataset is:

```text
Expected-Goals-main/allShots.csv
```

For full reproducibility, users may need to update notebook file paths or provide the missing raw event files.

The project still includes the processed shot dataset and generated outputs needed to understand the main xG analysis.

---

## Report

The project PDF is included as:

```text
B106_Varun Mehrotra_AI-Project.pdf
```

It provides a presentation-style summary of:

- What Expected Goals means
- Why shots are the foundation of xG modeling
- Data flow diagrams
- Model outputs
- Player comparison
- Final conclusions

---

## Future Improvements

Possible future improvements include:

- Standardizing notebook file paths to make the project fully portable.
- Adding a `requirements.txt` file.
- Using a cleaner train-test split for model evaluation.
- Comparing additional models such as XGBoost, LightGBM, or neural networks.
- Adding calibration curves to evaluate whether predicted xG probabilities are well-calibrated.
- Adding more detailed model explainability using feature importance or SHAP.
- Improving player analysis with season-level and competition-level filters.
- Creating an interactive Streamlit dashboard for shot maps and xG predictions.

---