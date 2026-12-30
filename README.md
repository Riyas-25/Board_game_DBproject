# BoardgameListingWebApp

## Description

**Board Game Database Full-Stack Web Application.**
This web application displays lists of board games and their reviews. While anyone can view the board game lists and reviews, they are required to log in to add/ edit the board games and their reviews. The 'users' have the authority to add board games to the list and add reviews, and the 'managers' have the authority to edit/ delete the reviews on top of the authorities of users.  

## Technologies

- Java
- Spring Boot
- Amazon Web Services(AWS) EC2
- Thymeleaf
- Thymeleaf Fragments
- HTML5
- CSS
- JavaScript
- Spring MVC
- JDBC
- H2 Database Engine (In-memory)
- JUnit test framework
- Spring Security
- Twitter Bootstrap
- Maven

## Features

- Full-Stack Application
- UI components created with Thymeleaf and styled with Twitter Bootstrap
- Authentication and authorization using Spring Security
  - Authentication by allowing the users to authenticate with a username and password
  - Authorization by granting different permissions based on the roles (non-members, users, and managers)
- Different roles (non-members, users, and managers) with varying levels of permissions
  - Non-members only can see the boardgame lists and reviews
  - Users can add board games and write reviews
  - Managers can edit and delete the reviews
- Deployed the application on AWS EC2
- JUnit test framework for unit testing
- Spring MVC best practices to segregate views, controllers, and database packages
- JDBC for database connectivity and interaction
- CRUD (Create, Read, Update, Delete) operations for managing data in the database
- Schema.sql file to customize the schema and input initial data
- Thymeleaf Fragments to reduce redundancy of repeating HTML elements (head, footer, navigation)

## How to Run

1. Clone the repository
2. Open the project in your IDE of choice
3. Run the application
4. To use initial user data, use the following credentials.
  - username: bugs    |     password: bunny (user role)
  - username: daffy   |     password: duck  (manager role)
5. You can also sign-up as a new user and customize your role to play with the application! 😊


.....
hello this is to check webhook trigger in e3 batch project
hello this is to check webhook trigger in m21 batch project
hello this is to check webhook trigger in E43 batch project

## CI/CD Pipeline (DevOps Practice Project)

I practised and implemented the CI/CD and DevOps workflow for this project by following my teacher's project as a reference. The original board game application is not my own creation; my contribution was setting up, practising, and implementing the pipeline and deployment workflow described below.

### Pipeline flow

GitHub webhook -> Jenkins -> Maven test -> SonarQube -> Nexus -> Docker -> Trivy -> DockerHub -> EKS

1. **GitHub webhook** triggers Jenkins automatically when code is pushed.
2. **Jenkins** runs the pipeline defined for the project.
3. **Maven test** builds the Java application and runs the tests.
4. **SonarQube** performs code quality and static analysis.
5. **Nexus** stores the built artifact.
6. **Docker** builds the application container image.
7. **Trivy** scans the image for vulnerabilities.
8. **DockerHub** stores and publishes the scanned image.
9. **Amazon EKS** deploys and runs the application on Kubernetes.

### Infrastructure and configuration

- **Terraform** is used for provisioning cloud infrastructure.
- **Ansible** is used for configuration management and server setup.

### Notifications

- Pipeline status notifications are sent by **mail** after builds, so success and failure results are visible quickly.

### Monitoring

- **Prometheus** collects metrics.
- **Grafana** provides dashboards and visualisation.
- **Blackbox Exporter** monitors endpoint availability and health.

### Project diagram

![CI/CD project diagram](b531905c7eb302a197d9a92f499975ef884e56ea1acd5e94536a43e1e2f51c4c.jpg)
