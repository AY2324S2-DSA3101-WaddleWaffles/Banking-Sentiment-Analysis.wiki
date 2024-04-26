<a name="readme-top"></a>

On this page, we will discuss the architecture we utilised for the frontend.

<!-- SOLUTION ARCHITECTURE -->
## Solution Architecture
![Solution Architecture][solution-architecture]
The frontend architecture embraces a component-based approach, each responsible for a specific piece of functionality or UI element. This design paradigm enables easier management, maintenance, and scalability of the application, fostering a more organised and efficient development process.

## Advantages of the Component-based Approach

### Modularity

Components encapsulate functionality and styling, making them reusable across different parts of the application. This modular design promotes code reusability, reducing redundancy and facilitating easier maintenance and updates.

### Scalability

As the application grows, new features can be implemented by adding new components or extending existing ones. This scalability allows the application to evolve without major restructuring.

### Isolation

Each component operates independently, with clearly defined inputs and outputs. This isolation reduces the risk of unintended side effects when making changes, making it easier to debug and test individual components in isolation.

### Team Collaboration

With well-defined components, our team can work on different parts of the application simultaneously without interfering with each other's work.

### Consistency

By enforcing a consistent structure and design patterns across components, the application maintains a cohesive look and feel. This consistency enhances user experience and reduces cognitive load for both developers and users.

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

<!-- MARKDOWN LINKS & IMAGES -->
[solution-architecture]: https://gcdnb.pbrd.co/images/w5cdR9nTUoAf.png?o=1

