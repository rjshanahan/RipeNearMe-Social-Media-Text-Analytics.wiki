## Welcome to the RipeNearMe Social Media Text Analytics wiki!

This wiki describes the analyses undertaken in analysing <a href="http://www.ripenear.me/" target="_blank">Ripe Near Me</a> and related social media data. This is intended as a basic demonstration of how text mining, machine learning and sentiment analysis techniques can be used to turn text-based data into actionable insights.

The final dataset consisted of the following:
- a total of `n = 13,401` observations
- 17 different attributes
- data sourced from Facebook (`n = 5,470`), Twitter (`n = 7,233`) and Twitter @RipeNearMe (`n = 698`)
- through _analysis of variance_ on average posts with _positive_ sentiment had higher average likes/faves, followed by _negative_ sentiment and then _neutral_
- on average posts that were _subjective_ had slightly higher average likes/faves than _objective_ posts
- when looking at Twitter posts only, tweets with _neutral_ sentiment had the highest like/fave, with _positive_ the lowest
- for Facebook only posts, _positive_ then _negative_ sentiment produced the most likes, while _objective_ posts received more likes than _subjective_

### Approach
1. scrape data from social media sites: the datasources used are displayed in Appendix 1. The data were from 2015 generally up to November 2015
2. pre-process data: this included cleaning data removing punctuation and other items irrelevant to the analyses
3. feature selection & engineering: some of the attributes obtained through web scraping were used to create new attributes. For example, the distribution of values for the `like_fave` attribute were analysed and three categories created, namely `high`, `medium`, `low` or `none` depending on the number of `likes` or `favorites` a post received
4. sentiment analysis: blog/post text was analysed using the Aylien Python API to determine the `polarity` and `subjectivity`. This uses natural language processing (NLP) algorithms to distil the prevailing sentiment of the blog/post
5. visualisations: throughout the preprocessing and inspection process the dataset was visualised to improve understanding of its underlying 'shapes'. A few of these visualisations and attributes have been turned into an <a href="https://rjshanahan.shinyapps.io/shiny_ripenearme01" target="_blank">interactive app available here</a>
6. Text analytics: using SAS Enterprise Miner the dataset was imported and text mining undertaken to further extract insights
7. predictive modelling: again using SAS Enterprise Miner several predictive models were trained and validated. The overall aim was to determine if a post's popularity can be predicted by its text-based attributes alone.

### Text Mining
SAS Enterprise Miner allows for raw text to be analysed to identify patterns, groupings and other insights. The following points summarise the text mining activities undertaken:
- parsing: this step performs tokenisation of text characters. This turns text elements into identifiable components in the dataset, laying the foundation for further analyses
- filter: this step performs critical tasks such as removing 'stop words', which are those words, or 'terms' of little value. For example, 'and', 'or' etc. It also allows for 'stemming', which groups words of similar meaning, for example 'like' and 'liked'.
- topic: this step is particularly useful as it allows topics occurring in the posts to be extracted. Each topic may multiple word, with different topics often containing the same word. Refer to Appendix 3 for the topics, their word count and the frequency in which they appeared in the dataset. In total 15 topics were identified and the numbers or terms within each were determined. Theses topics would later become attributes used in predictive modelling
- clustering: this technique identifies the underlying 'shapes' in the dataset. It partitions the data into mutually exclusive groupings, or 'clusters' of words based on their meaning. Refer to Appendix 4 for a breakdown of these clusters, their descriptive terms and size.

### Predictive Modelling
Predictive modelling was undertaken as a basic demonstration of how text-based attributes can be used to predict the popularity of a post. The model assumed that a post's `likes` or `favorites` are synonymous and are a key indicator of popularity overall. With this assumption a series of predictive models were developed using SAS Enterprise Miner and their performance compared.
- firstly the dataset was partition: 75% for training, 5% for validation and 20% for testing. By withholding parts of the dataset, the models can be recalibrated to ensure they 'learn' the data effectively. This makes for an extensible, robust model.
- model types
  - decision tree (cross validated & gradient boosting)
  - neural networks with various activation functions (multi-layer perceptron & radial basis function)
  - logistic regression: this method looks at the linear relationship of each predictor and the target attribute, namely likes/favorites.
  - ensemble: this method combines the outputs of all prior models, using their individual prediction probabilities to construct a more robust model
- selected model and performance: overall the `Neural Network - Multi-Layer Perceptron` was the best performer. It was able to predict the popularity level of a post using its topic, sentiment and subjectivity with 62% accuracy.

### Practical Applications
Over and above simple descriptive statistics, through simple _analysis of variance_ we can say that being neutral on Twitter and positive in Facebook will lead to more likes. The predictive modelling goes a step further: it tells us that if you use words related to certain topics and tailor your sentiment and subjectivity you can reasonably reliably predict how popular your post will be.
This is a simplistic demonstration of how text mining insights can be used to extract insights and engineer popular posts. The demonstration is _simplistic_ in that it disregards influential elements, most obviously how big and engaged your network is. By incorporating these and other attributes in predictive models, and continuing to 'train' them on new data, effective social media tools can be developed.

---
### Appendix
#### 1. Datasources
|URL										| Site                  |
|:---------------------------------------------------|:-------|
|https://twitter.com/hashtag/growyourown				| Twitter	|
|https://twitter.com/ripenearme			| Twitter	|
|http://www.ripenear.me/blog				| RipeNearMe	|
|https://m.facebook.com/groups/JETTOSPATCH/   							| Facebook	|
|https://m.facebook.com/groups/335757083118409/							| Facebook	|
|https://m.facebook.com/groups/447193975415704/						| Facebook	|
|https://m.facebook.com/Bitsouttheback/					| Facebook	|
|https://m.facebook.com/groups/QC.EdibleLandscape/				| Facebook	|
|https://m.facebook.com/groups/dig.your.way.to.a.better.world/				| Facebook	|
  
#### 2. Final Dataset Attributes
|Attribute										| Description     |Source|
|:---------------------------------------------------|:-------|:-------|
|```blog_text```     |text field containing the post content from facebook, twitter and RipeNearMe| webscraper |      
|```header```         |description of the post, often the title|  webscraper |           
|```url```            |url of the individual post|   webscraper |  
|```user```               |userid for the post's author|   webscraper |         
|```date```    |string containing the post date|   webscraper |  
|```popularity```         |string containing the popularity metrics (likes, retweets, shares, favorites)|   webscraper |  
|```like_fave```       |integer representing the number of likes and favorites for a post|   feature selection |            
|```share_rtwt```      |integer representing the number of shares and retweets for a post|   feature selection |            
|```id```      |unique identification value allocated|    feature selection |   
|```like_fav_group```      |categorical value for the post's likes/favorites eg, high, medium, low or none |    feature selection |   
|```shr_rtwt_group```      |categorical value for the post's shares/retweets eg, high, medium, low or none|    feature selection |   
|```source```             |the post's source either facebook, twitter or twitter_ripenearme|    feature selection |          
|```hashtag```            |extracted hashtags from the post where applicable|    feature selection |      
|```polarity```    |an indicator as to whether the post's overall sentiment was positive, negative or neutral|  sentiment analysis API |
|```polarity_confidence```    |the probability of the sentiment allocated|  sentiment analysis API | 
|```subjectivity```    |an indicator as to whether the post's overall sentiment was objective or subjective|   sentiment analysis API |
|```subjectivity_confidence```    |the probability of the subjectivity allocated|   sentiment analysis API |
  
####3. Text Mining Topics & Descriptive Terms
|	Topic ID	|	Topic	|	Words	|	Docs	|
|:---------------------------------------------------|:-------|:-------|:-------|
|	1	|	garden	|	1	|	1315	|
|	2	|	pic twitter	|	1	|	2158	|
|	3	|	pic	|	1	|	2266	|
|	4	|	pic twitter,+pic,+twitter,+grow,+business	|	23	|	2214	|
|	5	|	miracle farm,+micro,+innovative micro farm system,miracle,+innovative	|	16	|242	|
|	6	|	+herb,+herb garden,+garden,+fresh,fantastic	|	34	|	593	|
|	7	|	+know,+plant,+plant,+good,+im	|	96	|	1782	|
|	8	|	+growyourown,+tomato,+harvest,+allotment,+homegrown	|	63	|	1964	|
|	9	|	+food,+grow,+healthy,+eat,+plant	|	49	|	1307	|
|	10	|	+retweet,groseeds,+plant,+robert,news	|	7	|	254	|
|	11	|	+garden,diy,+urban,+grow,rt	|	27	|	956	|
|	12	|	+vegetable,+want,youre,+live,apartment	|	34	|	923	|
|	13	|	+fruit,+tree,+veg,+year,+tree	|	41	|	1061	|
|	14	|	+garden,+growyourown,+veggie,+start,+love	|	60	|	1259	|
|	15	|	+ripenearme,+food,+find,+homegrown,+local	|	67	|	1238	|

####4. Text Mining Clusters & Descriptive Terms

|	Cluster ID	|	Descriptive Terms	|	Frequency	|
|:---------------------------------------------------|:-------|:-------|
|	1	|	'fantastic collection'  +collection  +plant  fantastic  far  +today  +edible  +herb  +pot  +keep	|	475	|
|	2	|	cannabis  +fruit  +good  +grow  +marijuana  +patch  +smoke  +veg  +weed  +year	|	1872	|
|	3	|	buy  +day  +dont  +first  +im  +know  +look  +permaculture  +retweet  +seed	|	5138	|
|	4	|	'pic twitter'  +allotment  +food  +fresh  +garden  +growyourown  +harvest  +herb  +homegrown  +organic	|	4439	|
|	5	|	'miracle farm'  +'innovative micro farm system'  +'organic food'  +farm  +farming  +food  +innovative  +micro  +organic  +plant	|	1477	|