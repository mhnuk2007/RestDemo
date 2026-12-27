# RestDemo

This is a simple Spring Boot REST application packaged as a Docker container.

## Prerequisites

To build and run this project, you will need:

*   Java (JDK 17 or later)
*   Maven
*   Docker

## Building the Application

First, build the application using Maven. This will compile the code and package it into a `.jar` file inside the `target` directory.

```sh
mvn clean package
```

## Building and Running with Docker

1.  **Build the Docker Image**

    Use the `docker build` command to create a container image from the `Dockerfile`.

    ```sh
    docker build -t rest-demo .
    ```

2.  **Run the Docker Container**

    Run the application inside a Docker container. This command maps port 8080 on your local machine to port 8080 in the container, which is the default for Spring Boot applications.

    ```sh
    docker run -p 8080:8080 rest-demo
    ```

You should now be able to access the application at `http://localhost:8080`.

---

**Mohan Lal** · [Portfolio](https://mhnuk2007.tech/) · [LinkedIn](https://www.linkedin.com/in/mhnuk2007/) · [GitHub Profile](https://github.com/mhnuk2007)
