On this page, we will discuss the architecture we utilised for the backend and justify decisions made within its development.

## Introduction: Flask-Based Microservice Architecture
<div align="center">
<img src="https://gcdnb.pbrd.co/images/sAPX7qQfxJJi.png?o=1" alt="Backend Architecture" width="650">
</div>

Our backend system follows a Flask-based microservice architecture, where a single Flask application, `server.py`, acts as the central orchestrator for various components such as model initialisation, data processing, and API interactions. This architecture offers several benefits in terms of modularity, scalability, and maintainability.

## Architecture Overview

### Directory Structure

Our directory structure tree is as follows:

```sh
server/
    ├── cache/
    │   └── cache_client.py
    ├── data_processor/
    │   └── data_processor.py
    ├── database/
    │   ├── database_pipeline.py
    │   ├── database_setup.py
    │   └── database_updater.py
    ├── explainer/
    │   └── explainer.py
    ├── inquirer/
    │   └── inquirer.py
    ├── models/
    │   ├── sentiment_analysis_model.py
    │   ├── text_generation_model.py
    │   └── topic_model.py
    ├── scraper/
    │   ├── appstore_scraper.py
    │   ├── appstore_textpreprocess.py
    │   ├── playstore_scraper.py
    │   ├── playstore_textpreprocess.py
    │   └── scrape_pipeline.py
    ├── .dockerignore
    ├── .gitignore
    ├── Dockerfile
    ├── requirements.txt
    ├── server.py
    ├── evaluations/
    │   └── [evaluation notebooks]
    ├── testing/
    │   └── [unit testing files]
    └── util/
        └── stdout_supress.py
```

### Flask Application (`server.py`)

At the core of our backend architecture lies a Flask application, `server.py`, which serves as the central entry point for all incoming requests. This application initialises and manages various components of the backend system, including machine learning models, data managers, and data processors. When an API request is received, the Flask application delegates the execution of the intended function to the appropriate component, retrieves the output, and generates a response for the frontend.

### Components

1. **Models**: These models, initialised within the Flask application, handle tasks such as sentiment analysis, topic modelling, explainable AI, and text generation. By encapsulating these models within the Flask application, we ensure seamless integration and efficient execution of predictive tasks.

2. **DataManager (`database_pipeline.py`)**: The data manager component is responsible for managing interactions with the database, including data retrieval, updates, and uploads. By centralising database operations within the Flask application, we streamline data access and ensure data consistency across different parts of the system.

3. **DataProcessor (`data_processor.py`)**: The data processor component handles processing and aggregating of database review data before it is passed to the frontend. This component ensures data consistency and standardisation, facilitating accurate predictions and analysis.

4. **API Endpoints**: The Flask application exposes API endpoints that enable communication between the backend system and the frontend. These endpoints serve as the interface through which users interact with the system, executing various functions and retrieving relevant information.

## Data Flow Pathways

Under the server, there are essentially three main data pathways that can be executed:

1. **Retrieval of aggregated reviews**: Any regular API calls to get aggregated data will first involve the DataManager in `database_pipeline.py` retrieving the necessary review data from the cloud database. Afterward, depending on the parameters used in the API call, the DataProcessor in `data_processor.py` will aggregate and format the data to be sent to the frontend.

2. **Generation of Insights/Comparisons/Suggestions**: API calls requesting for textual inquiries follow a similar process as in (1). Except, the retrieved review data is instead fed into the Inquirer in `inquirer.py` with a curated prompt. The output of the model is then directly converted to a JavaScript Object Notation (JSON) object and sent to the frontend.

3. **Updating of database**: The API call to update the database with new data will trigger this pathway. The initialised DataUpdater in `database_updater.py` encapsulates the whole process. Within, the ScrapePipeline in `scrape_pipeline.py` first retrieves the latest reviews from review sources, while ensuring previously scraped reviews are not part of this new batch. After processing the data, the reviews are fed into the SentimentAnalysisModel in `sentiment_analysis_model.py`, TopicModel in `topic_model.py`, and Explainer in `explainer.py` sequentially to obtain the reviews’ sentiment, topics, and associated words. This freshly modelled data is finally stored in the database.

## Advantages of Flask-Based Microservice Architecture

### Modularity

The Flask-based microservice architecture offers modularity, allowing us to encapsulate different functionalities within separate components. This modular design promotes code reusability, facilitates easier testing and debugging, and enables independent development and deployment of individual components.

### Scalability

By decoupling different components and services, the microservice architecture enables horizontal scalability, allowing us to scale individual components independently based on demand. This scalability ensures optimal resource utilisation and performance, even under varying workloads and traffic patterns.

### Maintainability

The isolation of various componenets minimises the risk of unintended side effects and simplifies troubleshooting and maintenance tasks, ultimately leading to a more robust and reliable backend system.

### Flexibility

The microservice architecture offers flexibility in technology selection, allowing us to choose the most appropriate tools and frameworks for each component. This flexibility enables us to leverage the strengths of different technologies and adapt to evolving requirements and technological advancements over time.

## Conclusion

In conclusion, our Flask-based microservice architecture offers a scalable, modular, and maintainable solution for building robust backend systems. By centralising orchestration within a single Flask application while maintaining modularity and flexibility, we ensure efficient execution of tasks, optimal resource utilisation, and seamless integration with frontend applications. This architecture lays the foundation for a scalable and adaptable backend system capable of meeting the evolving needs of our users and business requirements.
