On this page, we provide insights into our containerisation approach, highlighting its importance and the rationale behind our decisions.

## Importance of Containerisation
<div align="center"> 
<img src="https://gcdnb.pbrd.co/images/AGFMOwp7WePA.png?o=1" alt="Sentiment Analysis" width="800"> 
</div>
Containerisation is a fundamental aspect of our development practices, leveraging Docker to encapsulate our application and its dependencies into isolated containers. It offers several benefits for software development and deployment, including:

1. **Consistency and Reproducibility**: By packaging our application and its dependencies into containers, we ensure consistent behavior across different environments, from development to production. This consistency enhances collaboration and simplifies deployment workflows.

2. **Portability**: Containers are portable and can run on any platform that supports Docker, making it easier to migrate applications between different infrastructure environments, such as on-premises servers and cloud platforms.

## Containerisation Configuration

### Frontend (client)

We utilise a Dockerfile located in the `client/` directory to define the environment for our frontend application. The Dockerfile specifies Node version 17 as the base image and outlines the steps for installing npm dependencies and executing the deployment command. This configuration ensures consistency in our frontend environment and facilitates deployment of our client-side application.

### Backend (server)

Similarly, our backend environment is containerised using a Dockerfile located in the `server/` directory. The Dockerfile specifies Python version 3.12 as the base image and includes instructions for installing dependencies listed in the requirements.txt file. Additionally, it specifies the command to execute the `server.py` script, ensuring that our backend services are properly configured and ready for deployment.

### Docker Compose Configuration

To streamline the orchestration of our containerised services, we utilise Docker Compose with version 3.8 configuration. The `docker-compose.yaml` file defines two services: `client` and `server`. The `client` service is built from the `./client` directory and exposes port 5173, while the `server` service is built from the `./server` directory and exposes port 5001. This configuration simplifies the management of our multi-service architecture and enables easy scaling and deployment of our application.

## Local Deployment with Containers

### Prerequisites

Ensure you have Docker installed on your machine. You can download and install Docker from [here](https://www.docker.com/get-started).

Before proceeding, you will need to obtain the necessary API key for the database and the text generation model. Please contact the project developers to request the API keys.

### Installation

1. Clone the repository:
    ```
    git clone https://github.com/AY2324S2-DSA3101-WaddleWaffles/Banking-Sentiment-Analysis.git
    ```

2. Navigate to the project directory:
    ```
    cd Banking-Sentiment-Analysis
    ```

3. With the `.env` file received, place it in the server directory:
    ```
    mv /path/to/.env server/.env
    ```
    **NOTE:** Replace `/path/to/.env` with the actual path to the `.env` file provided to you, or you can simply drag it into the server folder.

4. While in the root project directory, build and run the Docker containers:
    ```
    docker-compose up
    ```

The project should now be running locally. You can access it in your web browser at [http://localhost:5173](http://localhost:5173).

### Caution

The first time you run `docker-compose up`, it may take around 10 minutes to finish running as it needs to install server dependencies using `pip install`. Please be patient during this process.

The client container will become ready faster than the server container. Please wait until both containers are running before accessing the project.

## Conclusion

Containerisation with Docker is a cornerstone of our development practices, providing us with a flexible, consistent, and portable environment for building and deploying our applications. By containerising our frontend and backend services and utilising Docker Compose for orchestration, we ensure seamless collaboration, deployment, and scalability of our project.
