<a name="readme-top"></a>

On this page, we cover our frontend devlopment process - user interviews, our different drafts and the changes we made.

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#first-prototype">First Prototype</a></li>
    <li><a href="#first-user-interview-and-feedback">First User Interview and Feedback</a></li>
    <li><a href="#second-prototype">Second Prototype</a></li>
    <li><a href="#second-user-interview-and-feedback">Second User Interview and Feedback</a></li>
    <li><a href="#final-modifications">Final Modifications</a></li>
    <li><a href="#references">References</a></li>
  </ol>
</details>

## First Prototype

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/DYh84YSULvbA.jpg?o=1" width="500">
</p>

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/V9M9bYvFcnZw.png?o=1" width="500">
</p>

We initially structured the dashboard with two tabs. A date filter feature enables users to select reviews from specified date ranges across both pages. 

### First Tab: *Statistics*

The first tab, labelled *Statistics* would host six components. These components present statistical information through bar graphs and line charts, providing users with an overview of sentiment analysis:

**1. Numerical depiction of total number of GXS bank reviews**

**2. Numerical depiction of total number of other bank reviews**

**3. Time-series line chart for sentiment composition**

- Incorporated filters for different banks (major banks such as UOB, OCBC and DBS), reviewed features and source of reviews integrated, offering more focused and in-depth analysis.
- To identify inherent trends of review sentiments over time.

**4. Time-series line chart for review ratings across different banks:** To access the ranking of GXS banks among the major banks in Singapore over time.

**5. Bar Chart of sentiment composition for various reviewed features:** To discern negatively reviewed features for improvement and positively reviewed features for positive reinforcement.

**6. Bar Chart of sentiment composition across different banks:** To allow viewers to quickly understand the overall sentiment trend towards each bank, enabling comparisons between them.

### Second Tab: *Product Reviews*

To analyse reviews individually, we designed the second tab titled *Product Reviews*. This page features three components, each tailored to facilitate thorough evaluation of individual reviews:

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/iHgRKL2w0z3B.png?o=1" width="600">
</p>

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/Qdzh4k0DyydS.png?o=1" width="600">
</p>

**1. Table of Original reviews**

- Containing three columns, displaying review contents, review sentiment and review feature.
- Specific words that are related to the sentiments are colour-coded accordingly.
- To offer a comprehensive understanding of the sentiment associated with each review.

**2. Word cloud of top words that appeared in reviews for different banks**

To gain insights into the specific issue at hand and identify areas of strength or improvement from the higher frequency words shown, informing product development. 

**3. Suggested solution based on the review contents**

To convey possible solutions to the problems identified from the reviews directly to the users.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## First User Interview and Feedback

Upon launching the first prototype frontend webpage, we arranged feedback sessions with Professor Sergio and the GXS CX Team to identify areas of improvement. 

**Feedback 1:**

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/vtIaBsztWVvH.png?o=1" alt="sentiment analysis bar chart" width="600">
</p>

Dashboard lacked directness in communicating insights to users. The graphs required users to infer insights cumbersomely by themselves. For instance, the initial comparison analysis graph lacked contextual implications. To address this limitation, one potential approach is to implement a tagging system explicitly stating insights such as, *"OCBC is receiving higher positive feedback compared to GXS. The positivity primarily stems from feedback tagged under 'FEATURES'. GXS may consider conducting feature comparisons with OCBC"*. 

**Feedback 2:**

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/wxmA13y3vF8l.png?o=1" alt="word cloud" width="600">
</p>


The word cloud was found to be ineffective in conveying their intended messages. Simply displaying words with high frequencies did not serve a meaningful purpose. There is a need for a more discerning selection of words to better reflect the intended insights.

**Feedback 3:** The GXS CX team requested conducting analysis on review ratings, in addition to sentiment analysis.

**Feedback 4:** To adopt a more aesthetically pleasing colour scheme for the web page


<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- SECOND PROTOTYPE -->

## Second Prototype

Post feedback, we implemented three separate tabs, fulfilling each primary objective.

**1. Enhance customer understanding (*Overview*)**: To provide the CX team to gather insights, sentiments and possible areas of improvement in general based on customer reviews

**2. Comparative Analysis (*Comparison*)**: Enables the CX team to assess their ranking among competitor banks and identify particular areas for enhancement 

**3. Improved Service Excellence through Data-Driven Insights (*Product Reviews*)**: Generate potential solutions provided by LLMs to address challenges faced by customers


<p align="center">
  <img src="https://gcdnb.pbrd.co/images/sFXwRmlsTLzK.jpg?o=1" width="600">
</p>

### Changes across all components
Generated insights are added for all three tabs for a more comprehensive understanding of how users find the bank’s application, along with suggestions targeting the previously identified negative areas (in *Product Reviews*).

To match the theme of the GXS website, we implemented the tabs in dark theme, with colours inspired from other dashboards (ThemeForest, n.d.). This also allows for greater contrast between the background and the chart components, thereby drawing more attention.

### Changes in Date Filter and line graphs
Previously, line graphs in the *Statistics* tab (currently 1 in *Overview* and another in *Comparison*) could only be aggregated by months, limiting insights when filtering date ranges within a month to a single data point. To enhance granularity, we proposed aggregating values by week when users filter for 90 days or less; otherwise, by month. The aggregation starts from the Monday of the week. This enables identifying smaller variations or anomalies overlooked with monthly aggregation.

### Changes in Overview Tab
In addition, the *Percentage by Sentiment* line graph was replaced with actual insights grouped by Negative, Positive and Topic classes. To emphasise ratings, the component will generate perceptions on reviewed topics, tagged with rating values aiding decision-making and improvements in application stability, security and user interface. The initial line graph displayed the percentage of Positive, Neutral and Negative at any point in time. However, this information overlapped with the *Average Ratings* line graph – both are correlated. This redundancy led to its removal, as higher ratings in December 2023 (e.g., 4.5/5) would intuitively yield a higher percentage of positive reviews, and vice versa.

We also adjusted the donut chart to indicate “(out of 5 stars)” beside the chart for better clarity.

### Replacing word cloud

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/Mh0sZmv8aqQd.png?o=1" alt="topwords" width="600">
</p>

While word clouds provide a quick visualisation of word frequency, we sought a more detailed analysis by showcasing important word frequencies for all reviewed features. Given the varying number of available features, generating word clouds for each feature would result in cluttered visuals, as mentioned in our first user interview. Hence, we replaced the word cloud with the top words of higher frequencies and higher sentiment significance, presenting the words directly, allowing for a more straightforward and visually-engaging approach.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- SECOND USER INTERVIEW -->

## Second User Interview and Feedback

Our product has garnered positive feedback from our peers and professor during the recent roadshow presentation. Among the feedback received, we noted minor issues with our dashboard, namely: 

1. The date axis of the line chart on the *Comparison* tab 
2. Ambiguous naming of the *Product Reviews* component which misled users to believe that the reviews encompassed those of competitor banks

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Final Modifications

To tackle the problems observed from the roadshow, our team resolved the issue of the date axis and renamed the title of the *Original Reviews* component to ‘GXS Bank Reviews’.

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/00wW7FwJEfZ2.png?o=1 " alt="x-axis label orientation">
</p>

Another problem was the insufficient space in the line chart of the *Comparison* tab, which led to uneven spacing and missing x-axis labels.We hence abbreviated the date and adjusted the orientation of the labels. 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/VkG3zovNAUgN.png?o=1 " alt="topic filter">
</p>

Next, we added an option for users to filter by topics (e.g. services, login and security) for 2 components - *Sentiment by Topic* bar chart in *Overview* and *Original Reviews* in *Product Reviews*, making our dashboard more interactive.

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/kECPxPAwIhG9.png?o=1" alt="info button">
</p>

To provide clarity about the change in axis scaling for the charts with time-series analysis according to user-selected date intervals, we added an *Info* icon to provide information on when ratings are aggregated weekly (<= 3 months interval) and monthly (> 3 months interval).


<p align="right">(<a href="#readme-top">back to top</a>)</p>

## References

Frontend Dashboard Website Templates | ThemeForest. (n.d.). Www.Google.Com. Retrieved April 26, 2024, from 
https://www.google.com/imgres?imgurl=https://themeforest.img.customer.envatousercontent.com/files/446676596/03_preview.png?auto%3Dcompress%252Cformat%26fit%3Dcrop%26crop%3Dtop%26w%3D590%26h%3D300%26s%3D429b8376ac03bc24029e9351e2b37546&tbnid=vY9uXqMjjj7_zM&vet=1&imgrefurl=https://themeforest.net/search/frontend%2520dashboard&docid=2G2K2n5tjhOjyM&w=590&h=300&source=sh/x/im/can/1&kgs=16d6cb2f90b7f0c5&shem=abme,trie&sfr=vfe 
