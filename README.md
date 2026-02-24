# IMDb Movie Data Analysis


This project focuses on analyzing IMDb movie data using Python.The goal is to explore trends in movie ratings, genres, popularity, and other key features through data cleaning, enrichment, and visualization.

## Project Overview


### In this project:

*   Raw IMDb dataset (imdb\_data.csv) was analyzed
    
*   Data cleaning and preprocessing steps were applied
    
*   Additional features were engineered to create an enriched dataset
    
*   Insights were extracted using exploratory data analysis (EDA)
    
*   Visualizations were created to better understand rating distributions, genre trends, and other patterns
    

The final processed dataset is stored as:
```bash
imdb_enriched_data.csv
```
## Technologies & Libraries Used

* **Language:** Python 3.12
* **Environment:** Jupyter Notebook
* **Data Manipulation:** `pandas`
* **Data Visualization:** `matplotlib`, `seaborn`

## Project Structure

```text
IMDB-Data-Analysis/
├── imdb_analysis.ipynb       # Main Jupyter Notebook containing EDA and code
├── imdb_data.csv             # Original raw dataset
├── imdb_enriched_data.csv    # Processed dataset including engineered features
└── README.md
```

## Questions Explored

During the exploratory data analysis, the following key questions were investigated:

* How are IMDb ratings distributed?
* Is there a direct correlation between a movie's rating and its box office revenue?**
* Who are the most commercially successful directors?**
* What are the "Hidden Gems" of cinema?** 
* Which movies make the most money per minute?**  

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mertbayramkoksal/IMDB-TOP-1000-FILM-ANALYSIS.git
   ```

2. **Install the required dependencies:**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. **Launch the Jupyter Notebook:**
   ```bash
   jupyter notebook imdb_analysis.ipynb
   ```
