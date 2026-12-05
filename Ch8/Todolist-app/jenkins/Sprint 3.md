# Sprint 3: Docker Application Deployment Guide

## Requirements:
- Create new docker image to reflect the newly added features for backend,frontend, database and push it to registry
- Create a docker file from jenkins base image and install docker 
- Build this docker file, run container from this custom image and persist jenkins data
- Jenkins container should be running on port 8080 
- Add docker hub credentials to jenkins and Create CI/CD pipeline to build, test, and deploy your application.
- Update github repo with the new features, jenkins dockerfile and Jenkins file 


## Create a custom image for jenkins with docker cli installed

https://docs.docker.com/engine/install/ubuntu/


## Jenkins Docker Setup & Docker Socket Permission Fix

## Build Jenkins Image

```bash
docker build -t my-jenkins .
```

## Run Jenkins Container

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -v /var/jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  my-jenkins
```

## Get Initial Admin Password

```bash
docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

## Jenkins read the same container as the host machine
```bash
docker exec -it jenkins  /bin/bash
jenkins@389d88529965:/$ docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS         PORTS                                                    NAMES
389d88529965   my-jenkins   "/usr/bin/tini -- /u…"   11 minutes ago   Up 8 minutes   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp, 50000/tcp   jenkins
```

## Issue: Wrong Permissions on Docker Socket

```bash
ll /var/run/docker.sock
```

Output:

```
srw-rw---- 1 root docker 0 Jun 1 14:55 /var/run/docker.sock
```

## Temporary Solution (NOT Recommended for Production)

```bash
sudo chmod 666 /var/run/docker.sock
```

## After Fix

```bash
ll /var/run/docker.sock
```

Output:

```
srw-rw-rw- 1 root docker 0 Jun 1 14:55 /var/run/docker.sock
```

> This gives full access to all users and is **not secure for production environments**.

## Jenkins Documentation Page 
https://hub.docker.com/r/jenkins/jenkins/tags


## Recommendend playlist for Jenkins Beginner
https://www.youtube.com/watch?v=pMO26j2OUME&list=PLy7NrYWoggjw_LIiDK1LXdNN82uYuuuiC



# Jenkins Scripted Vs Declarative Pipeline
Jenkins provides two types of pipelines: Scripted Pipeline and Declarative Pipeline. Both are used to automate build, test, and deployment processes in CI/CD.

## Scripted Pipeline
- The Scripted Pipeline is the original pipeline syntax in Jenkins, and it is based on the Groovy scripting language.
- It provides flexibility and control over the pipeline process. 
- It requires a better understanding of Groovy scripting for the implementation of the complex code. 

### Example
```bash
node {
    stage('Build Step') {
        // Build the application
        sh 'mvn clean install'
    }
    stage('Test Step') {
        // Run tests
        sh 'mvn test'
    }
    stage('Deploy Step') {
        // Deploy the application
        sh 'deploy.sh'
    }
}
```
### Use Case:
- If your pipeline requires custom logic, parallel execution, or complex error handling
- When your team is comfortable writing Groovy scripts
- If you need greater flexibility and control over execution

## Declarative Pipeline
- The Declarative Pipeline is a more recent addition to Jenkins and provides a more structured and simpler syntax compared to the Scripted Pipeline. 
- The syntax uses a Domain-Specific Language (DSL) based on Groovy, designed to be intuitive and more readable. 
- Declarative Pipelines are defined inside a pipeline block and are less verbose than Scripted Pipelines.

### Example
Note: Same as pipeline in our Jenkins File.

```bash 
pipeline {
    agent any
    stages {
        stage('Build Step') {
            steps {
                // Build the application
                sh 'mvn clean install'
            }
        }
        stage('Test Step') {
            steps {
                // Run tests
                sh 'mvn test'
            }
        }
        stage('Deploy Step') {
            steps {
                // Deploy the application
                sh 'deploy.sh'
            }
        }
    }
}
```

### Use Cases:
- If you want a simpler, more readable pipeline.
- For standard CI/CD workflows.
- When you need quick setup with minimal coding.


| Feature                | Scripted Pipeline                                            | Declarative Pipeline                         |
| ---------------------- | ------------------------------------------------------------ | -------------------------------------------- |
| **Definition**         | Written using Groovy scripting with full programming control | Written using a predefined structured syntax |
| **Syntax Style**       | Flexible and code-based                                      | Simple and structured                        |
| **Complexity**         | More complex                                                 | Easier to learn and maintain                 |
| **Flexibility**        | Highly flexible and customizable                             | Limited flexibility compared to Scripted     |
| **Readability**        | Less readable for beginners                                  | More readable and user-friendly              |
| **Error Handling**     | Manual handling required                                     | Built-in post conditions and validation      |
| **Pipeline Structure** | No fixed structure                                           | Follows a fixed pipeline structure           |
| **Recommended For**    | Advanced users and complex workflows                         | Beginners and standard CI/CD pipelines       |
| **Maintenance**        | Harder to maintain                                           | Easier to maintain                           |
| **Example Start**      | `node { }`                                                   | `pipeline { }`                               |



# Connect Jenkins to Private GitHub Repository (Using Token)

##  Step 1: Create GitHub Personal Access Token (PAT)

1. Go to **GitHub**

2. Navigate to:

   ```
   Settings → Developer Settings → Personal Access Tokens
   ```

3. Click:

   ```
   Generate new token (classic)
   ```

4. Select permissions:

   * `repo` (required for private repositories)

5. Click **Generate token**

6. Copy the token

   > You won’t be able to see it again



##  Step 2: Add GitHub Credentials in Jenkins

1. Go to:

   ```
   Manage Jenkins → Credentials
   ```

2. Select:

   ```
   Global → Add Credentials
   ```

3. Fill the following:

   * **Kind**:

     ```
     Username with password
     ```
   * **Username**:

     ```
     marwaahmed11
     ```
   * **Password**:

     ```
     <paste your GitHub token here>
     ```
   * **ID**:

     ```
     github-creds
     ```

4. Click **Save**


##  Step 3: Create and Configure Pipeline Job

1. Go to **Jenkins Dashboard**
2. Click **New Item**
3. Enter a name (e.g., `my-pipeline`)
4. Select:

   ```
   Pipeline
   ```
5. Click **OK**



##  Step 4: Configure Pipeline from SCM

In the job configuration:

* Scroll to **Pipeline** section

### Set:

* **Definition**:

  ```
  Pipeline script from SCM
  ```

* **SCM**:

  ```
  Git
  ```

* **Repository URL**:

  ```
  https://github.com/marwaahmed11/Internship.git
  ```

* **Credentials**:

  ```
  github-creds
  ```

* **Branch Specifier**:

  ```
  */main
  ```

* **Script Path**:

  ```
  jenkins/Jenkinsfile
  ```



##  Final Step

1. Click **Save**
2. Click **Build Now**


## Result

Jenkins will:

* Authenticate using your GitHub token
* Clone the private repository
* Load Jenkinsfile from:

  ```
  jenkins/Jenkinsfile
  ```
* Execute the pipeline successfully




