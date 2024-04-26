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

We initially structured the dashboard with two tabs. A date filter feature enables users to select reviews from specified date ranges across both pages. The first tab, labelled "Statistics," would host six components. These components present statistical information through bar graphs and line charts, providing users with an overview of sentiment analysis:

**1. Numerical depiction of total number of GXS bank reviews**

**2. Numerical depiction of total number of other bank reviews**

**3. Time-series line chart for sentiment composition**

- Incorporated filters for different banks (major banks such as UOB, OCBC and DBS), reviewed features and source of reviews integrated, offering more focused and in-depth analysis.
- To identify inherent trends of review sentiments over time.

**4. Time-series line chart for review ratings across different banks**

To access the ranking of GXS banks among the major banks in Singapore over time.

**5. Bar Chart of sentiment composition for various reviewed features**

To discern negatively reviewed features for improvement and positively reviewed features for positive reinforcement.

**6. Bar Chart of sentiment composition across different banks**

To allow viewers to quickly understand the overall sentiment trend towards each bank, enabling comparisons between them.


To analyse reviews individually, we designed the second tab titled "Product Reviews." This page features three components, each tailored to facilitate thorough evaluation of individual reviews:

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/iHgRKL2w0z3B.png?o=1" width="500">
</p>

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/Qdzh4k0DyydS.png?o=1" width="500">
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
  <img src="https://gcdnb.pbrd.co/images/vtIaBsztWVvH.png?o=1" alt="sentiment analysis bar chart" width="400">
</p>

Dashboard lacked directness in communicating insights to users. The graphs required users to infer insights cumbersomely by themselves. For instance, the initial comparison analysis graph lacked contextual implications. To address this limitation, one potential approach is to implement a tagging system explicitly stating insights such as, *"OCBC is receiving higher positive feedback compared to GXS. The positivity primarily stems from feedback tagged under 'FEATURES'. GXS may consider conducting feature comparisons with OCBC"*. 

**Feedback 2:**

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/wxmA13y3vF8l.png?o=1" alt="word cloud" width="400">
</p>


The word cloud was found to be ineffective in conveying their intended messages. Simply displaying words with high frequencies did not serve a meaningful purpose. There is a need for a more discerning selection of words to better reflect the intended insights.

**Feedback 3:** The GXS CX team requested conducting analysis on review ratings, in addition to sentiment analysis.

**Feedback 4:** To adopt a more aesthetically pleasing colour scheme for the web page


<p align="right">(<a href="#readme-top">back to top</a>)</p>


<! -- Second Prototype -->

## Second Protoype

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<! -- Second User Interview -->

## Second User Interview and Feedback

Our product has garnered positive feedback from our peers and professor during the recent roadshow presentation. Among the feedback received, we noted minor issues with our dashboard, namely: 

1. The date axis of the line chart on the *Comparison* tab 
2. Ambiguous naming of the *Product Reviews* component which misled users to believe that the reviews encompassed those of competitor banks

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Final Modifications

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## References