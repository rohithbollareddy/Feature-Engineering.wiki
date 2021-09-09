**Autonomous Cars Text classification using beautiful soup**

*Github Repo: https://github.com/rohithbollareddy/Feature-Engineering **

This Assignment is done on Text Classification on Autonomous Cars which also includes General briefing, Legislation, and few corporate firms who are working on Autonomous Cars and Vehicles.We have used different Classifiers.

**Scrapping the Articles from web using Beautiful Soup**

We scraped few different articles from internet related the autonomous cars and vehicles.The following are the websites which we used

https://custom.statenet.com/public/resources.cgi?id=ID:bill:AZ2021000H2813&ciq=ncsl&client_md=ff297d936da74fc6a9f23123c27b51e3&mode=current_text

https://custom.statenet.com/public/resources.cgi?id=ID:bill:AR2021000H1562&ciq=ncsl&client_md=712e464939521d482263f4cb4b27361c&mode=current_text

https://www.cbinsights.com/research/autonomous-driverless-vehicles-corporations-list/

*The following is code written in python for one of these url's*
`
import requests
from bs4 import BeautifulSoup
import numpy as np
import pandas as pd
import time
import csv

In [2]:

url = "https://www.cbinsights.com/research/autonomous-driverless-vehicles-corporations-list/"
r = requests.get(url)
print(r.status_code)
page_content = r.content

# Soup creation
soup = BeautifulSoup(page_content, 'html.parser')

# News identification
article_text = soup.find_all('p')
len(article_text)

200

Out[2]:

464

In [3]:

print(soup.title.text)

Autonomous Vehicles & Car Companies l CB Insights

In [4]:

n=0
title = article_text[n].get_text()
article = requests.get(url)
article_content = article.content
soup_article = BeautifulSoup(article_content,'html5lib')

In [5]:

x = soup_article.find_all('p')
x

[Output : I couldn't write here as it takes lot of space.Please find it in " CBInsights.ipynb " of my Github Repo.]

number_of_paragraphs = 464

In [7]:

news_contents = []
list_links = []
list_titles = []
for n in np.arange(0, number_of_paragraphs):
        
    # Getting the link of the article
    #link = article_text[n]['href']
    list_links.append(url)
    
    # Getting the title
    title = article_text[n].get_text()
    list_titles.append(title)
    
    # Reading the content (it is divided in paragraphs)
    article = requests.get(url)
    article_content = article.content
    soup_article = BeautifulSoup(article_content, 'html5lib')
    x = soup_article.find_all('p')
    
    # Unifying the paragraphs
    list_paragraphs = []
    for p in np.arange(0, len(x)):
        paragraph = x[p].get_text()
        list_paragraphs.append(paragraph)
        final_article = " ".join(list_paragraphs)
        
    news_contents.append(final_article)

In [10]:

df_features = pd.DataFrame(
     {'Article Content': news_contents
    })

df_show_info = pd.DataFrame(
    {'Article Title': list_titles,
     'Article Link': list_links})

In [11]:

df_features

Out[11]:
	Article Content
0 	Join 700,000+ CB Insights newsletter readers B...
1 	Join 700,000+ CB Insights newsletter readers B...
2 	Join 700,000+ CB Insights newsletter readers B...
3 	Join 700,000+ CB Insights newsletter readers B...
4 	Join 700,000+ CB Insights newsletter readers B...
... 	...
459 	Join 700,000+ CB Insights newsletter readers B...
460 	Join 700,000+ CB Insights newsletter readers B...
461 	Join 700,000+ CB Insights newsletter readers B...
462 	Join 700,000+ CB Insights newsletter readers B...
463 	Join 700,000+ CB Insights newsletter readers B...

464 rows × 1 columns
In [12]:

data= df_show_info

In [13]:

data.columns=['Article Content','Article Link']

In [14]:

data

Out[14]:
	Article Content 	Article Link
0 	Join 700,000+ CB Insights newsletter readers 	https://www.cbinsights.com/research/autonomous...
1 	Beyond trendy names like Tesla and Alphabet ch... 	https://www.cbinsights.com/research/autonomous...
2 	Start your free trial today 	https://www.cbinsights.com/research/autonomous...
3 	Start your free trial today 	https://www.cbinsights.com/research/autonomous...
4 	Private companies working in auto tech are att... 	https://www.cbinsights.com/research/autonomous...
... 	... 	...
459 	At CES 2018, Nvidia’s founder Jensen Huang ann... 	https://www.cbinsights.com/research/autonomous...
460 	ZF made another bet in March 2019 on autonomou... 	https://www.cbinsights.com/research/autonomous...
461 	Read more: Automotive News, Nvidia, TechCrunch... 	https://www.cbinsights.com/research/autonomous...
462 	Start your free trial today 	https://www.cbinsights.com/research/autonomous...
463 	Start your free trial today 	https://www.cbinsights.com/research/autonomous...

464 rows × 2 columns
In [15]:

def get_article_content():
    
    # url definition
    url = "https://www.autopilotreview.com/cars-with-autopilot-self-driving/"
    
    # Request
    r = requests.get(url)
    r.status_code

    # We'll save in coverpage the cover page content
    coverpage = r.content

    # Soup creation
    soup = BeautifulSoup(coverpage, 'html5lib')

    # News identification
    article_text = soup.find_all('a', class_='tdb-logo-a')
    len(article_text)
    
    number_of_articles = 1

    # Empty lists for content, links and titles
    news_contents = []
    list_links = []
    list_titles = []

    for n in np.arange(0, number_of_articles):

        # Getting the link of the article
        link = article_text[n]['href']
        list_links.append(link)

        # Getting the title
        title = article_text[n].get_text()
        list_titles.append(title)

        # Reading the content (it is divided in paragraphs)
        article = requests.get(link)
        article_content = article.content
        soup_article = BeautifulSoup(article_content, 'html5lib')
        body = soup_article.find_all('div', class_='tdb-logo-a')
        x = soup_article.find_all('p')

        # Unifying the paragraphs
        list_paragraphs = []
        for p in np.arange(0, len(x)):
            paragraph = x[p].get_text()
            list_paragraphs.append(paragraph)
            final_article = " ".join(list_paragraphs)

        news_contents.append(final_article)

    # df_features
    df_features = pd.DataFrame(
         {'Content': news_contents 
        })

    # df_show_info
    df_show_info = pd.DataFrame(
        {'Article content': list_titles,
         'Article Link': list_links})
    
    return (df_features, df_show_info)

In [16]:

start = time.time()
x, y = get_article_content()
end =time.time()
te = end-start
print("The time elapsed is %f seconds" %(te))

The time elapsed is 0.981842 seconds

In [17]:

#Converting the dataset in .csv file
df = pd.DataFrame(
        {'Article Content':list_titles,
            }) 
df['Category'] = 'Companies Working on Autonomous Cars'
df.to_csv('content1.csv', index=False, encoding='utf-8')`

After this we got CSV files from this scrapping which we have combined and used for Exploratory data analysis.


## ****Exploratory data analysis**** 

We have used python libraries like  #Altair,Pandas,Matplotlib,Seaborn# for plotting the graphs.The following code is for EDA``


In [1]:

import pandas as pd
import matplotlib.pyplot as plt
import pickle
import seaborn as sns
sns.set_style("whitegrid")
import altair as alt
alt.renderers.enable("default")

# Code for hiding seaborn warnings
import warnings
warnings.filterwarnings("ignore")

In [3]:

df = pd.read_csv(r"C:\ICE-1\ICE-1\01 Dataset Creation\output.csv", sep=',')

In [4]:

df.head()

Out[4]:
	Article Content 	Category
0 	The term ‘autopilot’ has been used for decades... 	Autonomous Cars
1 	Tesla most famously branded its self-driving f... 	Autonomous Cars
2 	This article provides a breakdown of cars with... 	Autonomous Cars
3 	First, let’s define exactly what constitutes ‘... 	Autonomous Cars
4 	Learn more about this by reading our article o... 	Autonomous Cars
In [5]:

bars = alt.Chart(df).mark_bar(size=50).encode(
    x=alt.X("Category"),
    y=alt.Y("count():Q", axis=alt.Axis(title='Number of Paragraphs')),
    tooltip=[alt.Tooltip('count()', title='Number of Paragraphs'), 'Category'],
    color='Category'

)

text = bars.mark_text(
    align='center',
    baseline='bottom',
).encode(
    text='count()'
)

(bars + text).interactive().properties(
    height=300, 
    width=700,
    title = "Number of Paragraphs in Each Article",
)

Out[5]:
In [6]:

df['id'] = 1
df2 = pd.DataFrame(df.groupby('Category').count()['id']).reset_index()

bars = alt.Chart(df2).mark_bar(size=50).encode(
    x=alt.X('Category'),
    y=alt.Y('PercentOfTotal:Q', axis=alt.Axis(format='.0%', title='% of Articles')),
    color='Category'
).transform_window(
    TotalArticles='sum(id)',
    frame=[None, None]
).transform_calculate(
    PercentOfTotal="datum.id / datum.TotalArticles"
)

text = bars.mark_text(
    align='center',
    baseline='bottom',
    #dx=5  # Nudges text to right so it doesn't appear on top of the bar
).encode(
    text=alt.Text('PercentOfTotal:Q', format='.1%')
)

(bars + text).interactive().properties(
    height=300, 
    width=700,
    title = "% of articles in each category",
)

Out[6]:
In [7]:

df['News_length'] = df['Article Content'].str.len()

In [8]:

plt.figure(figsize=(12.8,6))
sns.distplot(df['News_length']).set_title('News length distribution');

[Please find image in my GITHUB]

In [9]:

df['News_length'].describe()

Out[9]:

count    1056.000000
mean      193.076705
std       159.233016
min         4.000000
25%        57.750000
50%       157.500000
75%       299.250000
max       863.000000
Name: News_length, dtype: float64

In [10]:

quantile_95 = df['News_length'].quantile(0.95)
df_95 = df[df['News_length'] < quantile_95]

In [11]:

plt.figure(figsize=(12.8,6))
sns.distplot(df_95['News_length']).set_title('News length distribution');

[Please find image in my GITHUB]

In [12]:

df_more700 = df[df['News_length'] > 700]
len(df_more700)

Out[12]:

9

In [13]:

df_more700['Article Content'].iloc[0]

Out[13]:

'Mobileye, which was purchased by Intel, is arguably the leading OEM in providing autopilot technology, via their EyeQ line of visual perception chips, to auto manufacturers. They famously provided Autopilot technology for the first-generation Tesla Model S vehicles that came with Enhanced Autopilot. Later, Tesla began to develop its own technology as Elon Musk wanted to push autonomous driving technology faster. \xa0Mobileye previously focused on perception technology (i.e. identifying objects) with its EyeQ chips and it was up to the manufacturers to integrate driving control hardware and software but now Mobileye is also beginning to offer “full-stack” autopilot solutions.  Today Mobileye is providing autopilot-like technology to manufacturers such as Audi, BMW and Nissan via their EyeQ 4 and EyeQ 5 chipsets.  '

In [14]:

plt.figure(figsize=(12.8,6))
sns.boxplot(data=df, x='Category', y='News_length', width=.5);

[Please find image in my GITHUB]

In [15]:

plt.figure(figsize=(12.8,6))
sns.boxplot(data=df_95, x='Category', y='News_length');

[Please find image in my GITHUB]

In [17]:

with open('News_dataset.pickle', 'wb') as output:
    pickle.dump(df, output)

**Feature Engineering**

We have done Feature engineering based on various parameters.We have called upon NLTK punket and NLTK wordnet and used Lemmatizer as an object.
Based on stopwords we have removed few unwanted words and then splitted them into Train and Test sets.We have also performed Chi-Square test to know most correlated unigrams and bigrams.At last we have created pickle files.

** Model Training**

We have used a range of classifiers such as Random forest,Support Vector Machines,Multinomial Logistic Regression, Multinomial Naive Bias,K-Nearest neighbors,Gradient Boosting Machines to check the best model we can get.Logistic Regression,Multinomial Naive Bias,Gradient Boosting,Random Forest have performed well based on Training and Testing data sets based on best model selection.
We have also performed Dimentionality reduction.

GITHUB: **https://github.com/rohithbollareddy/Feature-Engineering**

