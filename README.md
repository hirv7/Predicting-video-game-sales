# Predicting Video Game Sales
 
**Authors:** Martin Oruste, Märten Kõrv
 
## Motivation
 
The video game industry is one of the largest entertainment markets in the world. Publishers, developers and investors all have to decide early which projects to fund, which platforms to release on and how to market a game, long before sales figures are known. We wanted to find out how much of a game's commercial success can be explained by information that is available before or at release, such as its platform, genre, release year, publisher and their previous sales.
 
## Goal
 
The goal of this project is to build and compare machine learning models that predict a video game's sales from its basic attributes. We compare several methods, including:
 
- **Ridge regression**
- **Random Forest**
- **...**

and evaluate which approach gives the most accurate predictions and which features matter most.

## Repository contents

| File / folder | Contents |
|---|---|
| `README.md` | This file: project overview and instructions |
| `data/vgchartz-2024.csv` | Kaggle dataset with VGChartz sales data |
| `project.ipynb` | All the code related to the project |
| `poster.pdf` | Final project report or poster |
 
## Data
 
The data comes from [VGChartz](https://www.vgchartz.com/), a site that tracks video game sales along with other related features used in this project. The dataset contains games with sales of over 100,000 copies, with the following columns:
 
| Column | Description |
|---|---|
| `title` | Game title |
| `console` | Console the game was released for (e.g. PS4, Wii, PC) |
| `release_date` | Date the game was released on |
| `genre` | Genre of the game |
| `publisher` | Publisher of the game |
| `total_sales` | Total worldwide sales (millions) |
 
## How to reproduce the analysis
 
1. **Clone the repository**
```bash
git clone https://github.com/hirv7/Predicting-video-game-sales.git
cd Predicting-video-game-sales/
```

2. **Run the notebook**
```bash
jupyter notebook
```
    1. `project.ipynb`
  
3. **Randomness.** Random seeds are fixed (`random_state=42`) for the train/test split and the random forest, so results should match ours exactly.