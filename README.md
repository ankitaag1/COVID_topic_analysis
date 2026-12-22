# COVID_topic_analysis
Code for the analysis done in the published paper 'Leveraging Natural Language Processing to Mine Issues on Twitter During the COVID-19 Pandemic' https://ieeexplore.ieee.org/abstract/document/9378028

In the file, 'COVID_topic_analysis.ipynb', add the names of your datafiles in .csv format in the lines: LABELED_CSV = os.environ.get("LABELED_CSV", "labeled_tweets.csv") and ALL_CSV = os.environ.get("ALL_CSV", "all_tweets.csv") before running the code.

The column containing the tweets is named as 'content'. The labeled file also needs a 'label' column, and the file with all tweets needs a 'date' column.
