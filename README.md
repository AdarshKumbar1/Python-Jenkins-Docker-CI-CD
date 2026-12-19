\# Python CI/CD Pipeline Using Jenkins, Docker and AWS EC2



\## Project Overview



This project demonstrates a CI/CD pipeline for a Python application using Jenkins and Docker.



Jenkins is configured with a separate AWS EC2 worker node. The pipeline executes on the worker using the `worker-node` label and automates application checkout, Python compilation, unit testing, Docker image creation and container execution.



\## Architecture



\- \*\*Jenkins Controller:\*\* Manages pipeline execution.

\- \*\*AWS EC2 Worker Node:\*\* Executes pipeline stages remotely.

\- \*\*GitHub:\*\* Stores the application source code and Jenkinsfile.

\- \*\*Docker:\*\* Builds and runs the Python application container.



\## Technologies Used



\- AWS EC2

\- Ubuntu Linux

\- Jenkins

\- Python 3

\- Docker

\- Git and GitHub

\- Groovy

\- SSH



\## Project Structure



```text

Python-Jenkins-Docker-CI-CD/

│

├── Jenkinsfile

├── app.py

├── Dockerfile

├── docker-compose.yml

├── requirements.txt

└── tests/

```



\## Jenkins Pipeline Stages



1\. \*\*Checkout:\*\* Retrieves source code from GitHub.

2\. \*\*Build:\*\* Compiles Python application code.

3\. \*\*Test:\*\* Executes unit tests using Python unittest.

4\. \*\*Docker Build:\*\* Builds the Docker image.

5\. \*\*Docker Run:\*\* Runs the application inside a Docker container.



\## Distributed Build Configuration



The pipeline uses the following agent configuration:



```groovy

agent {

&#x20;   label 'worker-node'

}

```



This directs Jenkins to execute the pipeline on the configured AWS EC2 worker node.



\## Key Learning Outcomes



\- Configuring Jenkins controller and worker nodes.

\- Connecting Jenkins agents using SSH.

\- Executing pipelines using node labels.

\- Automating Python compilation and unit testing.

\- Building and running Docker containers through Jenkins.

\- Integrating GitHub with Jenkins.



\## Acknowledgement



The Python application example was sourced from the tutorial repository:



https://github.com/theshubhamgour/jenkins-tutorial



The Jenkins distributed execution setup and pipeline configuration were adapted and practiced as part of this project.



\## Project Outcome



Successfully executed a Python CI/CD pipeline on a remote AWS EC2 Jenkins worker, including code checkout, compilation, testing and Docker container execution.

\## Project Screenshots



\### Jenkins Pipeline Execution

!\[Jenkins Pipeline](screenshots/jenkins-pipeline-success.png)



\### Jenkins Console Output

!\[Jenkins Console Output](screenshots/jenkins-console-output.png)



\## Project Screenshots



\### Jenkins Pipeline Execution

!\[Jenkins Pipeline](screenshots/jenkins-pipeline-success.png)



\### Jenkins Console Output

!\[Jenkins Console Output](screenshots/jenkins-console-output.png)



\## CI/CD Architecture



!\[Python Jenkins Docker CI/CD Architecture](screenshots/python-jenkins-docker-architecture.png)

