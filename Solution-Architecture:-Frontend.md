On this page, we will discuss the architecture we utilised for the frontend and elaborate on the different components in the dashboard.

<!-- SOLUTION ARCHITECTURE -->
## Solution Architecture
![Solution Architecture][solution-architecture]\
The frontend architecture embraces a component-based approach, each responsible for a specific piece of functionality or UI element.This design paradigm enables easier management, maintenance, and scalability of the application, fostering a more organised and efficient development process.

## Architecture Overview

<!-- DIRECTORY STRUCTURE -->
### Directory Structure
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
### Dashboard 


<!-- MARKDOWN LINKS & IMAGES -->
[solution-architecture]: https://gcdnb.pbrd.co/images/w5cdR9nTUoAf.png?o=1