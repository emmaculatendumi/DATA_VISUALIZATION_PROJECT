# Box Office Mojo Data Analysis
Starting was reading the data and converting it to a dataframe for easy analysis,imported necesary libraries in handy:df = pd.read_csv('bom.movie_gross.csv.gz')
---
Explore Data Distribution;general data summary statistics like describing the data, getting data information and converting the data  from object to numerical data to help  in understanding the dataset was done:df['foreign_gross'] = pd.to_numeric(df['foreign_gross'], errors='coerce').data cleaning was done for the missing values
---
Explore Differences between Subsets:separately and for understanding each set of data pulled best movie,number of movies produced per yeardf['studio'].value_counts().head(20),best performing movies top_movie = df.groupby('title')['domestic_gross'].sum().sort_values(ascending=False).head(10)
---
Engineer and Explore a New Feature,a new column of total_gross from sumation of domestic and foreign gross was created,total_revenue = df['foreign_gross'] + df['domestic_gross'] df['total_revenue'] = total_revenue
---
Explore Correlations,a heatmap gave the correlation between foreign,domestic and total gross:positively correlated
---
Visualization,different visualition were produced in the subsets where insight could be drawn from for future decison making,bargraph,histograph,linegraph were visualised to give diagramatic presetion of the data
---
Findings and recommendations were given from the analysis