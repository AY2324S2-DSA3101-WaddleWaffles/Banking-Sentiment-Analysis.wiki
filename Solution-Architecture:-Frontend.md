On this page, we will discuss the architecture we utilised for the frontend and elaborate on the different components in the dashboard.

<!-- SOLUTION ARCHITECTURE -->
## Solution Architecture
![Solution Architecture][solution-architecture]\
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

### Comparative Analysis with Other Banks

### Individual GXS Bank Reviews 

### Header and Navigation Bar

<!-- REFERNCES -->
## References
Shah,V (2023). What is an interactive dashboard? A complete overview. ThoughSpot. https://www.thoughtspot.com/data-trends/dashboard/interactive-dashboard

<!-- MARKDOWN LINKS & IMAGES -->
[solution-architecture]: https://gcdnb.pbrd.co/images/w5cdR9nTUoAf.png?o=1