# Microsoft Movie Studio EDA Project
## Project overview
This analysis provides data-driven recommendations for Microsoft's new movie studio, identifying characteristics of successful films based on box office performance and uncover  
trends that guide decision-making for future productions


## 1. BUSINESS UNDERSTANDING
This analysis provides data-driven recommendations for Microsoft's new movie studio, identifying characteristics of successful films based on box office performance and uncover  
trends that guide decision-making for future productions.
What type of films are currently doing best?

**Key Objectives**

Which genres perform best?

What characteristics lead to box office success?
## 2.Data Understanding
### source: IMDB title basics, IMDB title Ratings, Box Office Mojo
### columns used:title,studio,year,genres,averageratings,numvotes,domestic_gross, foreign_gross, worldwide_gross,gross_per_votes

##Descriptive statistics
Average runtime - 100 mins
Gross: highly skewed a few movies earn extremely high amount



### feature justification
genres- determine high film performing categories
runtime_minutes - identifies audience preference for film length
averagerarting - measures quality perception
worldwide_gross - shows the primary success metric
  ### Data limitations
1. Missing values in some  foreign gross and runtime_minutes for some entries
2. Some genre entries include multiple genres

  ## 3.Data preparation
  1. Loaded the data using pandas
  2. Cleaned null values- like dropping rows where foreign gross was missing
  3. Merged datasets
  4. Created new features - worldwide_gross, gross_per_vote
  5. Used '.groupby()'
  6. Data types fixed for numeric operations
## 4.Data analysis
Correlation matrix: identified how genres,ratings and runtime relate to earnings
Found extreme values and visualized them with boxplots
   ### Key findings
1. Top performing genres are Sci-Fi, Adventure and Animation
2. Most successful movies are  100-130 minutes long
3. Averagerating vs Worldwide_gross:   I observed that highly-rated movies do not always earn the most.
   ### Recommendations
- *Genre Focus*: Focus on Action, Adventure and Sci-Fi as they are the best performing

- *Release timing*: 100-130 minute films have best gross per vote ratio

- *Trends*: Focus on audience ratings and votes
## 5.Visualizations
Bar charts for genre-revenue comparison
Lineplot for revenue trends over the years
Histplot to analyze the distribution of runtime for movies
Heatmap to visualize the correlations between numeric features in the dataset
  
