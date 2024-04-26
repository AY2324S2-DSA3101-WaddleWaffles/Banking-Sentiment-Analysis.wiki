On this page, we delve into our unit testing approach, focusing on the tools, strategies, and rationale behind our decisions.

## Importance of Unit Testing
<div align="center"> 
<img src="https://gcdnb.pbrd.co/images/0rXQqzUHAFLm.png?o=1" alt="Sentiment Analysis" width="800"> 
</div>

Unit testing plays a crucial role in identifying and mitigating bugs and errors in our codebase. By subjecting individual units of code to testing, we can detect and address issues early in the development cycle, preventing them from escalating into larger problems during integration or deployment phases. Additionally, unit tests provide a safety net for refactoring and code changes, ensuring that existing functionalities remain intact after modifications.

## Testing Framework: pytest

We have chosen pytest as our testing framework for its simplicity, flexibility, and robust features. pytest offers a rich set of functionalities for writing and executing tests, including support for fixtures, parameterisation, and test discovery. Its intuitive syntax and extensive plugin ecosystem make it a preferred choice for unit testing in Python projects.

## Unit Testing Strategy

### Focus Areas

Our unit testing strategy prioritises the testing of components involved in data processing tasks. Given the nature of our project, where data manipulation and analysis are central, we anticipate that the majority of bugs will originate from these areas. Therefore, we dedicate significant efforts to writing comprehensive unit tests for data processing functionalities.

### Deferred Testing

While we strive to maintain thorough test coverage across all project components, we acknowledge that certain code sections, such as those involving API calls or model utilisation, may be challenging to test comprehensively. Due to time constraints and resource limitations, we have deferred testing of these areas to future iterations.


## Project Structure

All unit testing codes are organized within the `server/testing/` directory. This directory contains individual test files corresponding to specific project components, along with a common configuration file.

### Test Files

- `test_appstore_textpreprocess.py`: This file contains tests for the text processing functionalities applied to scraped App Store review data.
- `test_data_processor.py`: Here, we write tests for the data processor module responsible for handling review data retrieved from the database.
- `test_playstore_textpreprocess.py`: Similar to the App Store text processing tests, this file focuses on testing text preprocessing for scraped Play Store review data.

### Common Configuration

The `conftest.py` file within the `testing/` directory is used to define fixtures and hooks globally for multiple test files. This centralisation of fixtures and hooks helps streamline test setup and teardown processes, ensuring consistency and efficiency across our test suite.

## Testing Process

To run pytest and execute our unit tests, follow these steps:

1. Navigate to the project directory and then to the server directory:
    ```
    cd server
    ```

2. Create a Python virtual environment:
    ```
    python -m venv venv
    ```

3. Activate the virtual environment based on your operating system:
    - **Windows:**
        ```
        venv\Scripts\activate
        ```
    - **MacOS/Linux:**
        ```
        source venv/bin/activate
        ```

4. Install the required dependencies (pytest and pandas):
    ```
    pip install pytest pandas
    ```

5. Run pytest on files with the 'test' prefix as their filename:
    ```
    python -m pytest -k test -v
    ```

You should see each test being executed in your terminal with the '-v' flag enabled.
<p align="center">
  <img src="https://gcdnb.pbrd.co/images/XfQMcMYNQmGJ.png?o=1" alt="sentiment analysis bar chart">
</p>

## Conclusion

Unit testing is an integral part of our development workflow, serving as a cornerstone for code quality and reliability. Through our adoption of pytest and our strategic approach to testing, we aim to build a robust and resilient codebase that meets the evolving needs of our project while maintaining high standards of quality and performance.
