# Predicting Video Game Sales
 
**Authors:** Martin Oruste, Märten Kõrv
 
## Motivation
 
The video game industry is one of the largest entertainment markets in the world. Publishers, developers and investors all have to decide early which projects to fund, which platforms to release on and how to market a game, long before sales figures are known. We wanted to find out how much of a game's commercial success can be explained by information that is available before or at release, such as its platform, genre, release year, publisher and their previous sales.
 
## Goal
 
The goal of this project is to build and compare machine learning models that predict a video game's sales from its basic attributes. We compare several methods, including:
 
- **K-Nearest Neighbours (KNN)**
- **Decision tree / Random Forest**

and evaluate which approach gives the most accurate predictions and which features matter most.
 
## Data
 
The data comes from [VGChartz](https://www.vgchartz.com/), a site that tracks video game sales along with other related features used in this project. The dataset contains games with sales of over 100,000 copies, with the following columns:
 
| Column | Description |
|---|---|
| `title` | Game title |
| `console` | Console the game was released for (e.g. PS4, Wii, PC) |
| `release_date` | Date the game was released on |
| `genre` | Genre of the game |
| `publisher` | Publisher of the game |
| `na_sales` | Sales in North America (millions) |
| `pal_sales` | Sales in Europe and Africa (millions) |
| `jp_sales` | Sales in Japan (millions) |
| `other_sales` | Sales in the rest of the world (millions) |
| `total_sales` | Total worldwide sales (millions) |
| `total_sales` | Total worldwide sales (millions) |
 
## How to reproduce the analysis
 
1. **Clone the repository**
```bash
git clone <repository-url>
cd <repository-folder>
```

 
