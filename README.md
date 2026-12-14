# What Makes a Snowy Winter in Bulgaria?

## Project Overview

This project explores how data science and statistical methods can be used to investigate snowy winters in Bulgaria.

Using historical meteorological data from **34 winter seasons (1991–2025)**, the analysis examines the relationships between temperature, Mediterranean cyclone activity, snowfall, and natural snow cover across four Bulgarian ski resorts: Bansko, Borovets, Pamporovo, and Vitosha.

The project was developed as part of the **Data Science** course at SoftUni.

## Research Questions

The analysis focuses on five main questions:

1. **Which Factors Are Associated with Snowfall and Snow Cover Persistence?**
2. **How Does Mediterranean Cyclone Activity Relate to Snowfall?**
3. **How Have Winter Temperatures and Snow Conditions Changed Over Time?**
4. **Which Atmospheric Conditions Are Associated with the Highest Snowfall?**
5. **Which Ski Resorts Have the Most Reliable Natural Snow Cover?**

## Methods

The project applies the following data science methods:

- **Data Preparation:** Data cleaning, transformation, aggregation, and validation.
- **Exploratory Data Analysis:** Comparison of snowfall, snow depth, and snow reliability.
- **Statistics:** Hypothesis testing, Pearson correlation, ANOVA, and linear regression.
- **Probability:** Conditional probability of heavy snowfall.
- **Geographical Analysis:** Cyclone track analysis, distance calculations, and elevation comparison.
- **Sensitivity Analysis:** Evaluation of different cyclone distance thresholds.
- **Text Processing:** Tokenization, stopword removal, stemming, frequency analysis, and TF-IDF.

## Key Findings

- Borovets has the most reliable natural snow cover, with approximately **70 days per winter season** with a mean snow depth of at least 30 cm.
- Pamporovo receives the highest average seasonal snowfall (**157.16 cm**).
- Mean winter temperatures have increased by approximately **0.66–0.74°C per decade** across the four resorts.
- Average daily snowfall is approximately **5–6 times higher** on days with nearby Mediterranean cyclones.
- Cyclone days account for approximately **34–40% of total snowfall**, despite representing only about 9–10.5% of winter days during the cyclone analysis period.

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Cartopy
- Scikit-learn
- NLTK

## Data Sources

- [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) – historical weather and snow depth data.
- [Zenodo](https://doi.org/10.5281/zenodo.7378600) – Mediterranean cyclone tracks (1979–2020).
- [Crossref REST API](https://www.crossref.org/) – scientific abstracts.
- [Nikolov and Dimitrov (2025)](https://doi.org/10.3390/cli13100212) – research on winter temperatures, precipitation, and snow cover in Bulgaria.
- [Nikolov and Dimitrov (2026)](https://doi.org/10.3390/cli14100220) – research on snow cover depth and duration in the Bulgarian mountains.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Make sure the `data/` directory contains:
   - Weather and snow depth CSV files for all four ski resorts.
   - `data_cyclones/` – Mediterranean cyclone data.
4. Open `snow_cover_analysis.ipynb` in Jupyter Notebook or VS Code.
5. Run the notebook cells in order.

The scientific abstracts are automatically retrieved and saved in the `data/scientific_articles/` directory during notebook execution if they are not already available.

## Conclusion

The analysis demonstrates how data science can help identify the meteorological and geographical factors associated with snowy winters in Bulgaria.

Mediterranean cyclone activity combined with low temperatures provides the most favorable observed conditions for snowfall. However, persistent natural snow cover also depends on local temperature conditions and may be influenced by geographical characteristics.

The results provide a better understanding of natural snow reliability and long-term winter climate trends in the Bulgarian mountains.
