# Cohort-12-Capstone-Project

# From Niche to Mainstream: The Global Rise of Anime

## Table of Contents
* [Motivation](#motivation)
* [Questions](#questions)
* [Normalizing the Data](#normaling-the-data)
* [Problems and Challenges](#problems-and-challenges)
* [Technologies Used](#technologies-used)
* [Sources](#sources)

## Motivation:
Anime has evolved from a niche form of entertainment into a global cultural phenomenon with millions of viewers worldwide. This project was created to better understand the factors that contribute to anime popularity and how audience engagement has changed over time.

I wanted to explore not only which anime are considered the most popular or critically acclaimed, but also how broader societal and technological changes may have influenced anime’s growth internationally. This included analyzing the effects of streaming services, social media, improved internet access, and major world events such as the COVID-19 pandemic.

The goal of this project was to use data analysis and visualization to identify trends in anime popularity, demographics, and audience behavior while demonstrating how entertainment consumption evolves over time. 

## Questions:
Primary Questions
1. What factors most strongly influence anime popularity?
2. How do audience ratings differ from critical reception?
3. Which anime demographics are most commonly produced and consumed?

## Additional Questions
4. How have anime trends changed over time?
5. Did major world events influence anime interest and audience engagement?
6. How did social media, streaming platforms, and internet accessibility contribute to anime’s global growth?

## Acquiring and Normalizing the Data
The primary dataset was acquired from publicly available anime databases and APIs, including MyAnimeList and the Jikan API. Additional trend data was gathered using Google Trends to analyze changes in anime search interest over time.

The data required extensive cleaning and normalization before analysis. Key steps included:

- Handling missing or incomplete values
- Standardizing genre and demographic formatting
- Converting release dates and extracting release years
- Cleaning member and popularity counts
- Removing duplicate or incomplete records
- Splitting multi-value genre and demographic fields
- Aligning anime release dates with world event timelines
- Formatting popularity and score metrics for Tableau visualizations

After cleaning, the datasets were merged into a structured format suitable for exploratory analysis and dashboard creation.

## Problems and Challenges 
One of the largest challenges was cleaning and standardizing inconsistent anime metadata across multiple sources. Genre and demographic fields often contained multiple values in different formats, requiring additional preprocessing before visualization.

Another challenge involved measuring popularity accurately. Anime popularity can be subjective and varies depending on the platform, user base, and scoring behavior. To address this, multiple popularity indicators such as member counts, rankings, and average scores were analyzed together.

Analyzing world events also introduced challenges because correlation does not necessarily imply causation. While trends such as increased anime interest during the COVID-19 pandemic were observable, it was important to avoid overstating direct causal relationships.

Google Trends data also required explanation because it represents relative search interest rather than exact search volume.

Finally, building interactive Tableau dashboards required careful formatting, filtering, and dashboard action setup to ensure a clean and professional user experience.

## Technologies Used
### Python

Used for:

- Data cleaning
- Exploratory data analysis
- Data transformation
- Handling missing values
- Parsing and normalizing metadata

Libraries included:

- pandas
- numpy

### Tableau

Used to create:

- Interactive dashboards
- KPI cards
- Trend visualizations
- Treemaps
- Time-series analysis dashboards

### Git & GitHub

Used for:

- Version control
- Tracking project changes
- Managing project files and iterations

### Google Trends

Used to analyze:

- Relative search interest over time
- Global anime engagement trends
- Interest spikes during major world events 

## Data Sources

### Anime Databases

- MyAnimeList
Jikan API (Unofficial MyAnimeList API)
AniList
Anime-Planet

### Trend & Interest Data

- Google Trends
### Additional Sources

- Historical timelines of major world events
- Publicly available internet usage and streaming growth statistics
