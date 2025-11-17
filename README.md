# RentVideo - Video Rental Service API

A backend application for a video rental service, built with Spring Boot. It provides a RESTful API to manage video inventory and customer rentals. This project demonstrates the principles of building a scalable and maintainable microservice-based system.

## Features

*   **RESTful API**: Exposes endpoints for managing videos and processing customer rentals.
*   **Data Persistence**: Uses Spring Data JPA and Hibernate for reliable, transactional database operations.
*   **Robust Testing**: Includes a comprehensive testing suite using an in-memory H2 database to ensure data integrity and application reliability.
*   **Microservice Architecture**: Designed as an efficient, standalone service for easy integration and deployment.

## Technologies Used

*   **Java**: Core programming language.
*   **Spring Boot**: Framework for creating stand-alone, production-grade Spring based Applications.
*   **Spring Web**: For building RESTful APIs.
*   **Spring Data JPA**: For simplifying data access layers.
*   **Hibernate**: JPA implementation for Object-Relational Mapping (ORM).
*   **H2 Database**: In-memory database for running tests.
*   **Gradle**: Dependency management and build automation tool.

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   JDK 17 or later
*   Git

### Installation & Running

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/RentVideo.git
    cd RentVideo
    ```

2.  **Build the application using the Gradle wrapper:**
    *   On Windows:
        ```sh
        gradlew.bat build
        ```
    *   On macOS/Linux:
        ```sh
        ./gradlew build
        ```

3.  **Run the application:**
    The application will be packaged as a `.jar` file in the `build/libs` directory.
    ```sh
    java -jar build/libs/RentVideo-0.0.1-SNAPSHOT.jar
    ```
    The server will start on the default port `8080`.

## Running the Tests

To run the automated tests for the application, execute the following command from the project root:

*   On Windows:
    ```sh
    gradlew.bat test
    ```
*   On macOS/Linux:
    ```sh
    ./gradlew test
    ```
A test report will be generated in the `build/reports/tests/test/` directory.
