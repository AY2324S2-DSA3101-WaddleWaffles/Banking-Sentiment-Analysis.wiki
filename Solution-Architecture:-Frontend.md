<a name="readme-top"></a>

On this page, we will discuss the architecture we utilised for the frontend and elaborate on the different components in the dashboard.

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#solution-architecture">Solution Architecture</a></li>
    <li><a href="#directory-structure">Directory Structure</a></li>
    <li><a href="#dashboard">Dashboard</a></li>
    <li><a href="#gxs-bank-sentiment-overview">GXS Bank Sentiment Overview</a></li>
    <li><a href="#comparative-analysis-with-other-banks">Comparative Analysis with Other Banks</a></li>
    <li><a href="#header-and-navigation-bar">Header and Navigation Bar</a></li>
    <li><a href="#references">References</a></li>
  </ol>
</details>

<!-- SOLUTION ARCHITECTURE -->
## Solution Architecture
![Solution Architecture][solution-architecture]
The frontend architecture embraces a component-based approach, each responsible for a specific piece of functionality or UI element.This design paradigm enables easier management, maintenance, and scalability of the application, fostering a more organised and efficient development process.

<!-- DIRECTORY STRUCTURE -->
## Directory Structure
Our directory structure tree is as follows:

```sh
client/
    ├── src/
    │   ├── assets/
    │   │   └── ... 
    │   ├── components/
    │   │   └── ... 
    │   ├── App.jsx
    │   ├── HeaderSimple.jsx
    │   ├── NavbarTooltip.jsx
    │   ├── Overview.jsx
    │   ├── Comparison.jsx
    │   ├── Comparison.jsx
    │   └── NewProductReviews.jsx
    ├── .gitignore
    ├── .eslintrc.cjs
    ├── Dockerfile
    ├── index.html
    ├── package-lock.json
    ├── package.json
    └── vite.config.js
```
<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- DASHBOARD -->
## Dashboard 
Our dashboard serves as a comprehensive tool, offering insights and analysis crucial for informed decision-making within the realm of customer experience management. We used React to create the application and utilised Mantine as the React Components library. Designed with clarity and purpose, our dashboard consists of three distinct tabs, addressing specific objectives.
1. Overview of GXS (referenced as *Overview*)
2. Comparison with Competitors (referenced as *Comparison*)
3. Individual GXS Bank Reviews (referenced as *Product Reviews*)

Tooltips have been implemented for most charts on the *Overview* and *Comparison* tabs to improve understanding of the values displayed. This helps users interpret the data accurately. Moreover, tooltips make our dashboard more interactive by allowing users to hover over elements and instantly access relevant details, engaging users and facilitating a hands-on approach (Shah, 2023).

<!-- Overview -->
### GXS Bank Sentiment Overview 
![Product Screen Shot][product-page1] 
The first tab of our dashboard provides a holistic overview of the sentiment ratings attributed to GXS Bank. 


#### Components: 
**1. Total number of reviews:**  Users can reference the total number of reviews displayed at the top of the tab to better understand the percentage in relation to absolute numbers.

**2. Line chart for time series analysis:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/DqxUeAtNGED6.jpg?o=1" alt="line chart" width="700">
</p>

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/kECPxPAwIhG9.png?o=1" alt="info button">
</p>

This chart offers a dynamic portrayal of trends in average rating over time, displaying data points aggregated by week for a date range of 90 days or less, and by month for longer periods. The dates on the x-axis represent the Monday of each week, with a Popover info button available for users to clarify the change in scale of the x-axis according to the selected date period, preventing misinterpretation of data.

**3. Donut chart for average rating:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/GXrNV6GqQi7J.jpg?o=1" width="500">
</p>

This chart provides users with an immediate overview of the application's sentiments based on the average rating.

4. **Bar chart for sentiment analysis by topic:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/x61KuIYZ9yL6.jpg?o=1" width="500">
</p>


Sentiments are classified by topics such as interface, speed and security, enabling users to gain a nuanced understanding of customer perceptions. In particular, the proportions of each sentiment guides prioritisation of areas for improvement, and thus indicates where resources should be allocated to enhance the overall customer experience.

**5. Topic filter:** 
<p align="center">
  <img src="https://gcdnb.pbrd.co/images/VkG3zovNAUgN.png?o=1 " alt="topic filter">
</p>

Users can utilise this filter to select specific features for inspection from the data retrieved. They might be interested in specific topics or categories, hence this feature places emphasis on the information that is most relevant to them, reducing clutter.

**6. Table for generated insights from LLM:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/fh4XummimtoS.jpg?o=1 " alt="overview insights" width="500">
</p>

Insights are tagged with corresponding ratings and grouped into three main categories: 
- Negative: Identifies areas with relatively low ratings; 
- Positive: Highlights areas users found useful or good;
- Topic: Provides a general census of areas needing further improvement despite improvements in ratings.
These insights enable the CX team to quickly identify areas of improvement, reinforce successful features and understand overarching trends. Coupled with the original reviews in the *Product Reviews* tab, the team can understand specifically why they are lacking in certain areas and implement solutions accordingly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<! -- Comparison -- >
### Comparative Analysis with Other Banks
![Product Screen Shot][product-page2]

Our second tab facilitates a comparative analysis of GXS Bank against competitors, offering interactive visualisations to assess key performance indicators. (Fig. X)

#### Components

**1. Time Series Analysis of Ratings :**  

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/7UM91DVx2RD5.png?o=1" alt="timeseries" width="700">
</p>

The line chart displays the average review ratings for each bank over time, based on the user's selected date filter. The graph utilises distinct colours to enhance clarity and accessibility, aiding users in quickly interpreting and deriving insights from the chart. Filter buttons at the bottom of the line chart enable users to customise their data viewing experience according to their interests and analytical needs. Additionally, a Popover button, similar to that in the *Overview* tab, is present for supplementary information.


**2. Table of Review Counts:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/dw8oOixXR74X.png?o=1" alt="reviewscount" width="350">
</p>

The table displays review counts for each bank, providing insights into market presence during the specified period. Users are alerted to possible biases when referring to other graphs due to potential significant review count discrepancies during a specified period.


**3. Bar Chart of Sentiment Distribution:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/Cw1adVg6U7vo.png?o=1" alt="comparison-barchart" width="350">
</p>

This bar chart displays relative sentiment distribution between banks, allowing users to compare sentiment between them. Intuitive colours are utilised to represent respective user sentiments, eliminating the need for a legend and reducing clutter.


 **4. Insights:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/jem7AKdu4gzP.png?o=1" alt="comparison-insights" width="500">
</p>

This component displays comparative insights generated by LLM, enabling users to discern the feature performance of GXS Bank against that of other competitor banks. A drop-down button allows users to choose one other bank for comparison with GXS Bank, facilitating identification of specific features and their relative performance with other banks. This feature empowers stakeholders with invaluable insights into market positioning and competitive advantages.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Individual GXS Bank Reviews 

![Product Screen Shot][product-page3]
The third tab holds three components, offering an in-depth analysis pertaining to each user review of GXS Bank App. 


#### Components


**1. GXS Bank Reviews:** 


<p align="center">
  <img src="https://gcdnb.pbrd.co/images/cxQZw7KePHen.png?o=1" alt="bankreviews" width="400">
</p>


This component provides users with access to the GXS bank’s original reviews from various channels. Each review is enclosed within blockquotes, accompanied by star ratings and labels that identify which topic is being reviewed upon. There is also an embedded topic filter similar to that in the *Overview* tab, allowing users to focus on certain product features if necessary. Users can assess the review sentiments by looking at the emoticons and colours: negative feedback in red, neutral in yellow, and positive in green. 


In summary, this collation of original reviews aids in gaining first hand insights into customer sentiment and experiences, identifying ongoing issues as well as verifying analysis accuracy.


 **2. Top Words::** 


<p align="center">
  <img src="https://gcdnb.pbrd.co/images/Mh0sZmv8aqQd.png?o=1" alt="topwords" width="400">
</p>


The component offers users a selection of the prevalent words within the reviews, focusing on those significant for sentiment evaluation. Words with higher frequencies are extracted for presentation, with icons representing the features integrated alongside. This approach furnishes a concise summary of the review texts, enabling the users to learn specific concerns at just one glance.


3. **Suggestions for Different Areas:** 
<p align="center">
  <img src="https://gcdnb.pbrd.co/images/FSo9WmH8EH2A.png?o=1" alt="suggestions" width="400">
</p>


The component showcases suggested solutions generated by Large Language Models (LLM), tailored to address the concerns of the negatively rated features. Given the substantial volume of content produced by the LLM, we have implemented a list of drop-down accordions. These accordions enable users to toggle between displaying and hiding the suggestions, thus optimising space while maintaining accessibility. The solutions could offer actionable insights for the CX team, assisting them to drive improvements and elevate customer satisfaction.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Header and Navigation Bar

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/GnyltFDy7qUg.png?o=1" alt="navbar" width="200">
</p>

The Navigation Bar facilitates tab switching through button presses and provides tab name previews on hover.

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/veEkoVrSHKi0.png?o=1" alt="datefilter" width="400">
</p>

Within the header, users can adjust the date range using the Calendar pop-up in the date filter component. Selecting a range filters all dashboard components accordingly. 

<p align="center">
   <div style="text-align: center, align-items: center">
     <img src="https://gcdnb.pbrd.co/images/vgrDvWMqoggd.png?o=1" alt="refreshbutton-1" width="400">
     <p><em>Notification that will appear if there are no new reviews</em></p>
   </div>


   <div style="text-align: center, align-items: center">
     <img src="https://gcdnb.pbrd.co/images/GN1pWSJKHoWO.png?o=1" alt="refreshbutton-2" width="400">
     <p><em>Notification that will appear if there are new reviews</em></p>
  </div>
</p>

Next, the “Refresh Database” button allows for a near real-time analysis by fetching the latest reviews from data sources and updating the dashboard with the most recent data. If there are **no new reviews* to be fetched, a notification beside the button will indicate that the database is already up-to-date. If **there are reviews** to be fetched, the notification will reflect the time the user refreshed the database. For both situations, the notification will show the date of the latest review in the database (“Last review as of: ...”).

With a user-centric design and actionable insights, our dashboard empowers stakeholders to make data-driven decisions, ultimately enhancing customer experience and driving business success. 

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- REFERENCES -->
## References
Shah,V (2023). What is an interactive dashboard? A complete overview. ThoughSpot. https://www.thoughtspot.com/data-trends/dashboard/interactive-dashboard

Fass, M (n.d.) Colour Theory in Dashboard Design. Fresh BI. https://www.freshbi.com/blogs/color-theory-in-dashboard-design


<!-- MARKDOWN LINKS & IMAGES -->
[solution-architecture]: https://gcdnb.pbrd.co/images/w5cdR9nTUoAf.png?o=1
[product-page1]: https://gcdnb.pbrd.co/images/37lQXfk5qQu7.png?o=1
[product-page2]: https://gcdnb.pbrd.co/images/i7tLBqRgVbNe.png?o=1
[product-page3]: https://gcdnb.pbrd.co/images/CY62XqRhEgGb.png?o=1
