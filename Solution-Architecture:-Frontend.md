On this page, we will discuss the architecture we utilised for the frontend and elaborate on the different components in the dashboard.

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

<!-- DASHBOARD -->
## Dashboard 
Our dashboard serves as a comprehensive tool, offering insights and analysis crucial for informed decision-making within the realm of customer experience management. We used React to create the application and utilised Mantine as the React Components library. Designed with clarity and purpose, our dashboard consists of three distinct tabs, addressing specific objectives.
1. Overview of GXS (referenced as *Overview*)
2. Comparison with Competitors (referenced as *Comparison*)
3. Individual GXS Bank Reviews (referenced as *Product Reviews*)

Tooltips have been implemented for most charts on the *Overview* and *Comparison* tabs to improve understanding of the values displayed. This helps users interpret the data accurately. Moreover, tooltips make our dashboard more interactive by allowing users to hover over elements and instantly access relevant details, engaging users and facilitating a hands-on approach (Shah, 2023).

### GXS Bank Sentiment Overview 
![Product Screen Shot][product-page1] 
The first tab of our dashboard provides a holistic overview of the sentiment ratings attributed to GXS Bank. 


#### Components: 
**1. Total number of reviews:**  Users can reference the total number of reviews displayed at the top of the tab to better understand the percentage in relation to absolute numbers.

**2. Line chart for time series analysis:** 

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/DqxUeAtNGED6.jpg?o=1" alt="line chart">
</p>

<p align="center">
  <img src="https://gcdnb.pbrd.co/images/kECPxPAwIhG9.png?o=1" alt="info button">
</p>

This chart offers a dynamic portrayal of trends in average rating over time, displaying data points aggregated by week for a date range of 90 days or less, and by month for longer periods. The dates on the x-axis represent the Monday of each week, with a Popover info button available for users to clarify the change in scale of the x-axis according to the selected date period, preventing misinterpretation of data.

**3. Donut chart for average rating:** 

![donut chart][donutchart]

This chart provides users with an immediate overview of the application's sentiments based on the average rating.

4. **Bar chart for sentiment analysis by topic:** 

![bar chart for sentiment analysis][overview-barchart]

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


### Comparative Analysis with Other Banks

### Individual GXS Bank Reviews 

### Header and Navigation Bar

<!-- REFERNCES -->
## References
Shah,V (2023). What is an interactive dashboard? A complete overview. ThoughSpot. https://www.thoughtspot.com/data-trends/dashboard/interactive-dashboard

Fass, M (n.d.) Colour Theory in Dashboard Design. Fresh BI. https://www.freshbi.com/blogs/color-theory-in-dashboard-design


<!-- MARKDOWN LINKS & IMAGES -->
[solution-architecture]: https://gcdnb.pbrd.co/images/w5cdR9nTUoAf.png?o=1
[product-page1]: https://gcdnb.pbrd.co/images/37lQXfk5qQu7.png?o=1
[product-page2]: https://gcdnb.pbrd.co/images/i7tLBqRgVbNe.png?o=1
[product-page3]: https://gcdnb.pbrd.co/images/CY62XqRhEgGb.png?o=1
[overview-linechart]: https://gcdnb.pbrd.co/images/DqxUeAtNGED6.jpg?o=1 
[infobutton]: https://gcdnb.pbrd.co/images/kECPxPAwIhG9.png?o=1 
[donutchart]: https://gcdnb.pbrd.co/images/GXrNV6GqQi7J.jpg?o=1
[overview-barchart]: https://gcdnb.pbrd.co/images/x61KuIYZ9yL6.jpg?o=1 
[topicfilter]: https://gcdnb.pbrd.co/images/VkG3zovNAUgN.png?o=1 
[overview-insights]: https://gcdnb.pbrd.co/images/fh4XummimtoS.jpg?o=1 
[timeseries]: https://gcdnb.pbrd.co/images/7UM91DVx2RD5.png?o=1 
[reviewscount]: https://gcdnb.pbrd.co/images/dw8oOixXR74X.png?o=1 
[comparison-barchart]: https://gcdnb.pbrd.co/images/Cw1adVg6U7vo.png?o=1 
[comparison-insights]: https://gcdnb.pbrd.co/images/jem7AKdu4gzP.png?o=1 
[bankreviews]: https://gcdnb.pbrd.co/images/cxQZw7KePHen.png?o=1
[topwords]: https://gcdnb.pbrd.co/images/Mh0sZmv8aqQd.png?o=1
[suggestions]: https://gcdnb.pbrd.co/images/KB2fqUXhTv3J.png?o=1
[navbar]: https://gcdnb.pbrd.co/images/GnyltFDy7qUg.png?o=1
[datefilter]: https://gcdnb.pbrd.co/images/veEkoVrSHKi0.png?o=1
[refreshbutton-1]: https://gcdnb.pbrd.co/images/vgrDvWMqoggd.png?o=1
[refreshbutton-2]: https://gcdnb.pbrd.co/images/GN1pWSJKHoWO.png?o=1
