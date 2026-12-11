Let's do this properly. I want you to understand **DevOps from Assignment 1 to Assignment 5**, not just learn commands to execute in your practical exam.

We'll treat this like a classroom session. I'll explain everything from the basics, using simple real-world examples, and connect every concept to what you're actually doing in the lab.

Your MLOps lab book follows a logical sequence:

1. Assignment 1 – Jenkins: Automate building and testing software.
2. Assignment 2 – Jenkins Pipeline: Automate multiple stages using Groovy.
3. Assignment 3 – Ansible: Automate server configuration.
4. Assignment 4 – Ansible Advanced: Manage variables, templates and roles.
5. Assignment 5 – Kubernetes: Deploy and manage applications in containers.

# **First, understand the big picture: What is DevOps?**

Imagine you're a software developer.

You develop a website on your laptop. Now you need to:

- Store your code.
- Build your application.
- Test whether it works.
- Deploy it on a server.
- Monitor whether it's running properly.

Traditionally, people performed these activities manually.

DevOps makes this process automated and collaborative.

**DevOps = Development + Operations**

[What Is a DevOps Toolchain and How Does It Work? | xMatters](https://images.openai.com/static-rsc-4/iLWWZzTkDbg2uae1b_psG-PGFnnCb9fAisbI8xMyD9YuuWPI2wB5-0WuQbCchbCe7m3kCNvsjd2WBYNoNB5q6F3o-F9oPFRXnoCF0D8-KyrYFW7X4WZSRcvL_UN1UHmix1MHgqYdbYZ0M4jImLSvRYgqOXR3TwufPEiSbdk3Jds?purpose=inline)

[xmatters.com](https://www.xmatters.com/blog/what-is-a-devops-toolchain-and-how-does-it-work?utm_source=chatgpt.com)

Let's understand the complete flow:

**1. Developer writes code**

Java, Python, Node.js, etc.

**2. Git and GitHub**

Store and manage source code

**3. Jenkins**

Automate build and testing

**4. Docker**

Package application into containers

**5. Ansible**

Configure servers automatically

**6. Kubernetes**

Deploy and manage containers

Think of it this way:

- Jenkins is your automation manager.
- Ansible is your server administrator.
- Docker is your application packaging system.
- Kubernetes is your container manager.

Now let's understand each assignment.

# **ASSIGNMENT 1 – Job Build & Test Execution using Jenkins**

Foundation of CI/CD

## **1. What is Jenkins?**

Imagine you are developing a Java application.

Every time you change your code, you need to:

1. Download the latest code.
2. Compile it.
3. Run tests.
4. Generate a `.war` or `.jar` file.
5. Save the generated file.

Doing this manually every time is boring and time-consuming.

Jenkins automates these tasks.

**Jenkins is an open-source automation server used for Continuous Integration and Continuous Delivery/Deployment.**

[Migration Guide - Jenkins to Razorops | Razorops Blog](https://images.openai.com/static-rsc-4/gpnkgn8vg4is9d64zrI5vNA8JD0owl4uf2bK-5p6gO0HCM60u6T3rerGXF1PtSMc-fjimwmyfF4EgX1Skd7s5ncii6_8ow_gDUJMkQPpX-grsJD5HkkLHBt-IT3_y73T9h26HptnQqGEKDewn3DMVC2J-TNzB3BavzcWjoRlkEs?purpose=inline)

[razorops.com](https://razorops.com/blog/migration-guide-jenkins-to-razorops?utm_source=chatgpt.com)

## **2. What is CI/CD?**

These two terms are extremely important.

**CI – Continuous Integration**

Developers frequently push code into a shared repository. Jenkins automatically fetches the code, builds it and runs tests.

Example:

You push code to GitHub → Jenkins detects the change → Jenkins builds and tests your project.

**CD – Continuous Delivery / Deployment**

After the application is built and tested, the next step is to prepare it for release or deploy it automatically.

| CI                | CD                       |
| ----------------- | ------------------------ |
| Fetch code        | Prepare release          |
| Compile code      | Deploy application       |
| Run tests         | Release to environment   |
| Find errors early | Deliver working software |

## **3. Understand the concepts used in Assignment 1**

### **A. What is Git?**

Git is a version control system.

Imagine you're editing a project and accidentally delete some code.

How do you recover the previous version?

Git tracks changes in your project and allows you to return to earlier versions.

Important Git commands:

```
git init
git add .
git commit -m "First commit"
git status
git log
```

| Command      | Why we use it                      |
| ------------ | ---------------------------------- |
| `git init`   | Initialize a Git repository        |
| `git add .`  | Stage changes                      |
| `git commit` | Save a version                     |
| `git status` | Check file changes                 |
| `git log`    | View commit history                |
| `git push`   | Upload commits to remote           |
| `git pull`   | Fetch and integrate remote changes |
| `git clone`  | Download a repository              |

### **B. What is GitHub?**

[Microsoft to acquire GitHub - AfterDawn](https://images.openai.com/static-rsc-4/-lb_iogiq5zXHpBnKDc8Lb24rsScaXiGkVPIhVqUjQLdgxvGSpw0LfxuG6m40ULo4Sw34iEPG3NhT0rLde4Nu301igEbmVt05UxDGMXCRON1uH7CZlh5oyG5qUhVJte8wnHKTNXHRw5gC9Apys_o0H9sBkJA7teAuSAAtkxZktY?purpose=inline)

**GitHub**

An online platform where you store Git repositories and collaborate with developers.

Git and GitHub are different:

- Git is the tool that tracks changes.
- GitHub is the platform that hosts your repositories.

For your Assignment 1, the workbook provides:

`https://github.com/hkhcoder/vprofile-project.git`

Jenkins will download this repository.

### **C. What is Maven?**

Imagine you have a Java project containing 100 Java files and several external libraries.

You need to:

- Compile Java files.
- Download dependencies.
- Run tests.
- Package the application.

Maven automates these tasks.

**Maven is a build automation and dependency management tool.**

[Introduction to Maven. What is Maven? | by Nirmal Amanda | Medium](https://images.openai.com/static-rsc-4/kOssR_8i0mo98HOMPQKpetxBcnNGR4KctFFM0UUJZJ8vCjcx9iKo6rO-SS4GXd-rUQ5W41_OzCwpgV8SAGuPhWel4UK90ZjC24_9d8T_OoJBRTNShy1ZKl43mRBREkFkQXlq7ErR-0H9uoudWOAzkP9mVr-L2Q6XaX-J9wmCDWI?purpose=inline)

Maven uses a file called:

```
pom.xml
```

It contains project information, dependencies, plugins and build configuration.

Important Maven commands:

| Command             | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `mvn clean`         | Remove previous build output                 |
| `mvn compile`       | Compile source code                          |
| `mvn test`          | Execute unit tests                           |
| `mvn package`       | Generate JAR/WAR                             |
| `mvn install`       | Install artifact into local Maven repository |
| `mvn clean install` | Clean, build, test and install               |

### **D. What is JAR and WAR?**

These are packaged Java application files.

- JAR = Java Archive.
- WAR = Web Application Archive.

A JAR is commonly used for standalone Java applications, while a WAR is commonly used for Java web applications deployed to a servlet container.

For your VProfile project, we'll be generating:

```
vprofile-v2.war
```

### **E. What is a Jenkins Job?**

A Jenkins Job is a task configured in Jenkins.

For example:

```
Job: Build-Java-Project

Tasks:
1. Clone GitHub repository
2. Execute Maven build
3. Archive WAR file
```

When you click **Build Now**, Jenkins performs these tasks.

[How to create a Freestyle project in Jenkins to build a Maven Java project - DevopsPilot](https://images.openai.com/static-rsc-4/Zxlun_-WmpATkqXEqem2mZLr-N_Mo4e2yHpK3olK51iYigK5dx-bsjH5Khhz_fmpU9wv0DOlBQO4G7AuQTNGkCh9hK2eu7kaaVZ3qr_ev-OEmnUYMuwS8rRZDDQC_2RmAeBL6X0UUcXqtKKwmfyq6NXpVkuFGVg5VB-eiKMjVL8?purpose=inline)

[docs.devopspilot.com](https://docs.devopspilot.com/jenkins/tutorials/freestyle-project-maven/?utm_source=chatgpt.com)

## **4. Freestyle Project – The most important concept**

Your Assignment 1 primarily uses Freestyle Projects.

A Freestyle Project is a traditional Jenkins job where you configure steps through the Jenkins web interface.

Think of it as creating a task using a graphical form rather than writing a complete program.

Typical workflow:

**Freestyle Job Workflow**

1. **Source Code Management**

   Enter GitHub repository URL and branch.

2. **Build Triggers**

   Decide when the job should execute.

3. **Build Environment**

   Configure the environment if required.

4. **Build Steps**

   Execute Maven commands or shell commands.

5. **Post-build Actions**

   Archive generated files or send notifications.

### **How to perform it in your college lab**

1. Open the Jenkins URL provided by your college.
2. Log in using the provided credentials.
3. Click **New Item**.
4. Enter `Java-Build`.
5. Select **Freestyle project**.
6. Under Source Code Management, select Git.
7. Enter:

```
https://github.com/hkhcoder/vprofile-project.git
```

8\. Set branch:

```
*/main
```

9. Under Build Steps, select Invoke top-level Maven targets.
10. Enter:

```
clean install
```

11. Under Post-build Actions, select Archive the artifacts.
12. Enter:

```
target/*.war
```

13. Click Save.
14. Click Build Now.
15. Open Console Output.

If successful, you should see a successful build and archived WAR artifact.

### **F. What is Build Trigger?**

A trigger decides when Jenkins should run a job.

For example, Assignment 1 asks you to schedule a job every five minutes.

Jenkins uses cron syntax.

```
H/5 * * * *
```

This means Jenkins should schedule the job every five minutes, with `H` distributing execution times based on the job's hash.

Other common triggers:

- Build periodically.
- Poll SCM.
- GitHub webhook.
- Build after another project.

### **G. What is Artifact Archiving?**

Imagine Jenkins builds your Java project and generates:

```
target/vprofile-v2.war
```

After the job finishes, Jenkins might clean up its workspace later.

If you archive the artifact, Jenkins saves it as a build output that you can download from that build's page.

**Artifact = A file generated by the build process.**

### **H. What is Docker?**

Assignment 1 also introduces Docker.

[docker Logo PNG Vector (SVG) Free Download](https://images.openai.com/static-rsc-4/R3tE02yQDDdrIl6Y80p2egXN6vwiSR9hKiNlew9xJDHhHCd8CZixMDiOe_pHIFhQZOscJaB4FYXNP06W9P60nxIT5jsSVnyIMRI3Gj2fry6bJ-Z1UcJzVLjvbHqfUZXJNpiT7V7Yl9VplHUBGs4QsgfSbR35dVUxWHcDx7_FPyg?purpose=inline)

**Docker**

A platform for packaging and running applications in containers.

Suppose your Java application runs on your laptop but not on another machine because of missing dependencies.

Docker solves this problem by packaging your application with its required runtime environment.

Important terms:

| Term       | Meaning                            |
| ---------- | ---------------------------------- |
| Dockerfile | Instructions for creating an image |
| Image      | Template used to create containers |
| Container  | Running instance of an image       |
| Docker Hub | Online registry for Docker images  |
| Tag        | Label/version assigned to an image |

Important commands:

```
docker images
```

Lists images.

```
docker build -t myapp .
```

Builds an image.

```
docker run -d -p 8080:8080 myapp
```

Runs a container.

```
docker ps
```

Lists running containers.

```
docker stop CONTAINER_ID
```

Stops a container.

```
docker push username/myapp:latest
```

Pushes an image to Docker Hub after authentication.

### **I. What is Docker Image Tagging?**

Assignment 1 asks you to push images with `latest` and build-number tags.

Example:

```
docker build -t chitra/myapp:latest .
docker tag chitra/myapp:latest chitra/myapp:15
```

Here:

- `latest` represents a commonly used moving tag.
- `15` represents build number 15.

This lets you identify which build produced an image.

### **J. What are Build Parameters and Versioning?**

Suppose you build your application five times.

You don't want every build to overwrite the previous WAR file.

So you create versioned artifacts:

```
versions/
├── vprofile-build1.war
├── vprofile-build2.war
└── vprofile-build3.war
```

Jenkins provides environment variables such as:

```
BUILD_NUMBER
BUILD_ID
GIT_COMMIT
```

These help generate unique filenames and image tags.

## **5. What Assignment 1 teaches you**

Your lab book covers these major concepts:

| Set | What you learn                                                                     |
| --- | ---------------------------------------------------------------------------------- |
| A   | Freestyle job, Maven, Git, artifacts, Docker, scheduling, email                    |
| B   | Code coverage, Docker build arguments, multi-stage builds, parameters, linked jobs |
| C   | Dynamic EC2 build agents                                                           |

**The key takeaway:** Jenkins automates the process of fetching code, building applications, testing them and saving or delivering the output.

# **ASSIGNMENT 2 – Cross-Environment Pipeline Synthesis with Groovy DSL**

Moving from GUI to code-based automation

Now that you understand Jenkins Freestyle Projects, let's understand why Assignment 2 exists.

## **1. Why do we need Jenkins Pipelines?**

In Assignment 1, you configured every step through the Jenkins interface.

Imagine you have 30 stages and 10 projects.

Manually configuring everything becomes difficult.

What if you want to:

- Store build instructions in GitHub?
- Reuse the same build process?
- Track changes to build configurations?
- Add conditional stages?
- Run different environments?

You need a programmable workflow.

That's where Jenkins Pipeline comes in.

**A Jenkins Pipeline is a sequence of automated stages that defines the software delivery process.**

[Create and Run a Basic Jenkins Pipeline | LabEx](https://images.openai.com/static-rsc-4/ydiiLxEC5GPVHnViYMCNhHoJQ6TQGOi_yNQpvdmZb6g7XhMWhqBz5olslOgZqui4zUUs20CN6Ha8-lBm2loIWp6A_MFzxoexhTbPgcGmAAIsvDjqocddWFTh-RgQL6BcOMAab1UmQC_civKpzZNpL3jO53UnUidXLQ_e3w-04HM?purpose=inline)

[labex.io](https://labex.io/tutorials/jenkins-introduction-to-jenkins-pipelines-595305?utm_source=chatgpt.com)

## **2. What is Groovy?**

Groovy is a programming language that runs on the Java Virtual Machine.

Jenkins uses Groovy-based Pipeline syntax to describe automated workflows.

Don't confuse it with Java.

Groovy looks similar to Java but has a simpler and more flexible syntax.

For example:

```
def name = "Chitra"

println "Hello $name"
```

Output:

```
Hello Chitra
```

In Jenkins, we write Groovy pipeline code in a file called:

```
Jenkinsfile
```

## **3. What is a Jenkinsfile?**

A Jenkinsfile contains the instructions for your Jenkins Pipeline.

Instead of clicking and configuring every stage, you write the process in a file.

Example:

```
pipeline {

    agent any

    stages {

        stage('Fetch Code') {
            steps {
                echo 'Fetching source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
```

This is a Declarative Pipeline.

Let's understand every keyword.

| Keyword    | Meaning                          |
| ---------- | -------------------------------- |
| `pipeline` | Starts pipeline definition       |
| `agent`    | Specifies where it runs          |
| `stages`   | Container for pipeline stages    |
| `stage`    | Individual task/group            |
| `steps`    | Commands executed in a stage     |
| `echo`     | Prints a message                 |
| `post`     | Actions after pipeline execution |

## **4. What is an Agent?**

An agent is the machine where Jenkins executes pipeline commands.

Imagine:

- Jenkins server is in one machine.
- Your application needs to build on another Ubuntu machine.

Jenkins can assign the job to a different machine called an agent.

Common agent configurations:

```
agent any
```

Run on any available agent.

```
agent { label 'builtinubuntu' }
```

Run on an agent with the label `builtinubuntu`.

```
agent none
```

Don't allocate one agent for the entire pipeline. Individual stages can specify their own agents.

This is particularly useful when different stages need different machines.

## **5. What are Stages?**

A stage is a logical section of your pipeline.

For example:

**Java CI/CD Pipeline**

1. **Fetch Code**

   Download source code from GitHub.

2. **Unit Test**

   Run Maven tests.

3. **Build**

   Generate the WAR file.

4. **Archive**

   Save the generated artifact.

5. **Deploy**

   Simulate deployment to staging.

Jenkins executes the stages in order unless you explicitly configure parallel execution or other flow control.

## **6. What is Declarative vs Scripted Pipeline?**

There are two major Jenkins Pipeline styles.

| Declarative             | Scripted                    |
| ----------------------- | --------------------------- |
| Structured syntax       | More flexible Groovy syntax |
| Easier for beginners    | Requires more programming   |
| Uses `pipeline {}`      | Uses `node {}`              |
| Has predefined sections | Uses Groovy control flow    |

For example:

Declarative:

```
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building'
            }
        }
    }
}
```

Scripted:

```
node {
    stage('Build') {
        echo 'Building'
    }
}
```

Your Assignment 2 primarily teaches Declarative Pipelines.

## **7. What is&#x20;**`post`**?**

Sometimes you want to execute something after a pipeline finishes.

For example:

- If the build succeeds, send a success notification.
- If the build fails, notify the development team.

Example:

```
post {

    success {
        echo 'Build successful!'
    }

    failure {
        echo 'Build failed!'
    }

    always {
        echo 'Pipeline finished!'
    }
}
```

Important conditions:

| Condition  | When executed               |
| ---------- | --------------------------- |
| `success`  | Successful pipeline         |
| `failure`  | Failed pipeline             |
| `always`   | Regardless of outcome       |
| `unstable` | Unstable pipeline           |
| `cleanup`  | After other post conditions |

## **8. What is&#x20;**`withCredentials`**?**

This is extremely important.

Imagine you want Jenkins to push a Docker image to Docker Hub.

It needs your Docker Hub password or access token.

Would you write your password directly inside Jenkinsfile?

Absolutely not!

Instead, save it in Jenkins Credentials.

Example:

```
withCredentials([
    usernamePassword(
        credentialsId: 'docker-hub-credentials',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS'
    )
]) {
    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
}
```

The password is injected into environment variables during execution.

**Credentials are used to securely manage sensitive information.**

## **9. What is a Docker Agent?**

A Docker agent allows Jenkins to execute pipeline steps inside a Docker container.

For example:

```
pipeline {
    agent {
        docker {
            image 'maven:3.9.10-eclipse-temurin-21'
        }
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn --version'
            }
        }
    }
}
```

Instead of installing Maven manually on the Jenkins machine, Jenkins uses a Docker image containing Maven and Java.

## **10. What is SonarQube?**

[SonarQube](https://images.openai.com/static-rsc-4/9d7vhPnsdlaqxb2I4TP7zX3cj79n5aADqRSsCgzRptuXSNY71g8hpp2Rq9F3PQVQ8l5Tn7b8fnAbRJhhuHrd68rFh-Foj1-PKkRJhuR2XG9sNJrO0e-jF666kaa4DjJoQQvwbGlKo67Lyr4g83xJ_DbrHLDgo5jUSid1a1YQ0es?purpose=inline)

**SonarQube**

Analyses source code to identify bugs, vulnerabilities and code-quality issues.

Think of it as a code-quality inspector.

It checks:

- Bugs.
- Code smells.
- Security vulnerabilities.
- Duplicated code.
- Maintainability.

Your Assignment 2 Set B includes SonarQube integration.

### **What is a Quality Gate?**

A Quality Gate is a set of conditions that determines whether the code meets defined quality requirements.

For example:

```
Code coverage >= 80%
No critical vulnerabilities
No blocker issues
```

If the project doesn't meet the configured conditions, the Quality Gate can fail and Jenkins can stop the pipeline.

## **11. What is a Slack notification?**

Your Assignment 2 also includes Slack integration.

Jenkins can send a notification to a Slack channel after a build.

For example:

```
Project: VProfile
Build: #15
Status: SUCCESS
```

This keeps the development team informed.

## **12. How to perform Assignment 2 in college**

Your college Jenkins server already exists.

1. Log into Jenkins.
2. Click New Item.
3. Select Pipeline.
4. Give it a name, such as `VProfile-Pipeline`.
5. Scroll to Pipeline.
6. Select Pipeline script.
7. Paste your Jenkinsfile.
8. Save.
9. Click Build Now.
10. Open Console Output or Pipeline Stage View.

Your first pipeline can simply print messages. Then you can add Git checkout, Maven build, testing and artifact archiving.

**The key takeaway:** Assignment 2 teaches you to write your entire CI/CD process as code rather than configuring everything manually through the Jenkins GUI.

# **ASSIGNMENT 3 – Deploying Configurations with Ansible Playbooks**

Server Automation

Now we move from Jenkins to Ansible.

In Assignments 1 and 2, we learned how to automate building software.

But we haven't learned how to configure the servers where our applications will run.

For example, imagine you have five Ubuntu servers.

You need to:

- Install Apache on all five servers.
- Create Linux users.
- Copy configuration files.
- Start services.
- Install Java.

Will you SSH into each machine and do everything manually?

No. We'll use Ansible.

## **1. What is Ansible?**

**Ansible is an open-source IT automation and configuration management tool.**

It automates repetitive server administration tasks.

[Mastering Ansible: An Easy Guide for DevOps Beginners | by Aman Sharma | Medium](https://images.openai.com/static-rsc-4/DyYKNibwMkhY5ih-Xpsnt88w3uhYtdJeP-dfA9zvKuE7GmBW5fJAZFPObeMradLVZ76YtNRj-64mBpox88iYTv0O14L4EjuqixJpXVbw5Kad_Uuz0biyEFKkt8HBywwUGN9OJAFMDMtcUAzrFdvAJMv6oF0u2GxzWxiGV5kRbEw?purpose=inline)

[medium.com](https://medium.com/%40aman-devops/mastering-ansible-an-easy-guide-for-devops-beginners-30289e34da29?utm_source=chatgpt.com)

Imagine this:

**Ansible Control Node**

Your EC2 instance – runs Ansible commands

**Ubuntu Server**

Managed Node 1

**Red Hat Server**

Managed Node 2

You give one command to Ansible.

Ansible connects to both machines through SSH and executes the requested tasks.

## **2. Important concepts of Ansible**

### **A. Control Node**

The machine from which you execute Ansible commands.

In our practical:

```
EC2 Instance 1 = Ansible Control Node
```

We install Ansible here.

### **B. Managed Node**

A machine that Ansible controls.

For example:

```
EC2 Instance 2 = Managed Node 1
EC2 Instance 3 = Managed Node 2
```

We don't need to install Ansible on managed nodes.

### **C. SSH – Secure Shell**

How does Ansible communicate with remote machines?

It uses SSH.

SSH allows you to securely connect to another machine over a network.

For example:

```
ssh -i key.pem ubuntu@SERVER_IP
```

Here:

- `ssh` establishes the connection.
- `-i` specifies the private key.
- `ubuntu` is the remote username.
- `SERVER_IP` is the server's IP address.

Ansible uses the same underlying SSH mechanism to communicate with Linux servers.

### **D. Inventory**

How does Ansible know which servers to manage?

We provide a file called `inventory`.

Example:

```
[webservers]
server1 ansible_host=192.168.1.10

[databases]
server2 ansible_host=192.168.1.20
```

Explanation:

- `[webservers]` is a group.
- `[databases]` is another group.
- `server1` and `server2` are inventory hostnames.
- `ansible_host` contains the actual IP addresses.

Think of inventory as your contact list of servers.

### **E. ansible.cfg**

This is the main Ansible configuration file.

Instead of typing all settings repeatedly, we configure them once.

Example:

```
[defaults]
inventory = ./inventory
remote_user = ubuntu
private_key_file = ~/key.pem
host_key_checking = False
```

This tells Ansible:

- Where to find the inventory.
- Which SSH username to use.
- Which SSH key to use.

For a production environment, keep SSH host-key checking enabled.

### **F. Ansible Modules**

This is one of the most important concepts.

A module is a predefined unit of functionality in Ansible.

Instead of manually writing Linux commands for everything, you use modules.

For example:

| Module    | What it does                                           |
| --------- | ------------------------------------------------------ |
| `ping`    | Tests connectivity                                     |
| `apt`     | Installs packages on Debian/Ubuntu                     |
| `yum`     | Installs packages on older Red Hat-family systems      |
| `dnf`     | Installs packages on modern Fedora/RHEL-family systems |
| `user`    | Creates or manages Linux users                         |
| `copy`    | Copies files                                           |
| `file`    | Manages files and directories                          |
| `service` | Manages system services                                |
| `setup`   | Collects system information                            |
| `debug`   | Displays messages and values                           |

## **3. What is an Ad-hoc Command?**

Imagine you only want to install Apache on one server.

You don't need to create a separate YAML playbook for such a simple task.

You can execute an Ansible ad-hoc command.

Example:

```
ansible all -m ping
```

Let's understand:

| Part      | Meaning                    |
| --------- | -------------------------- |
| `ansible` | Execute Ansible            |
| `all`     | Target all inventory hosts |
| `-m`      | Select a module            |
| `ping`    | Test connectivity          |

Another example:

```
ansible webservers -m apt -a "name=apache2 state=present" -b
```

This installs Apache on the webservers group.

Here:

- `-m apt`: Use the apt module.
- `-a`: Pass module arguments.
- `name=apache2`: Package name.
- `state=present`: Ensure the package is installed.
- `-b`: Become root using sudo.

### **What is&#x20;**`state: present`**?**

It means:

> Make sure this resource exists.

If it is already installed, Ansible doesn't need to install it again.

This is an important Ansible feature called **idempotency**.

## **4. What is Idempotency?**

Suppose you run:

```
ansible all -m apt -a "name=apache2 state=present" -b
```

The first time:

- Apache isn't installed.
- Ansible installs it.
- The output shows `changed`.

The second time:

- Apache is already installed.
- Ansible does nothing.
- The output generally shows `ok`.

This is idempotency.

**An idempotent operation produces the same desired state even if you execute it multiple times.**

Why is this useful?

Because in real-world automation, you may run playbooks hundreds of times. You don't want every execution to unnecessarily modify the server.

## **5. What is a Playbook?**

Ad-hoc commands are useful for individual tasks.

But imagine you need to perform 20 operations on 10 servers.

Writing 20 separate commands is inconvenient.

A Playbook solves this.

**An Ansible Playbook is a YAML file containing a sequence of automation tasks.**

Example:

```
---
- name: Install Apache
  hosts: webservers
  become: yes

  tasks:
    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: yes
```

Execute:

```
ansible-playbook apache.yml
```

Let's understand the structure.

| Keyword          | Meaning                             |
| ---------------- | ----------------------------------- |
| `name`           | Description of the play/task        |
| `hosts`          | Target machines                     |
| `become`         | Use privilege escalation            |
| `tasks`          | List of operations                  |
| `apt`            | Install packages                    |
| `service`        | Manage services                     |
| `state: started` | Ensure service is running           |
| `enabled: yes`   | Start service automatically at boot |

## **6. What is YAML?**

YAML is a human-readable data serialization format.

Ansible uses YAML to write playbooks.

For example:

```
student:
  name: Chitra
  course: MSc Computer Science
  year: First
```

Important YAML rules:

1. Use spaces, not tabs.
2. Indentation matters.
3. Key-value pairs use a colon.
4. Lists use `-`.
5. Use proper indentation consistently.

Example:

```
tasks:
  - name: Install Java
    ansible.builtin.apt:
      name: default-jdk
      state: present
```

If indentation is wrong, the playbook may fail.

## **7. What is&#x20;**`become: yes`**?**

Imagine you log into Ubuntu using:

```
ubuntu
```

This user may not have permission to install software directly.

You normally use:

```
sudo apt install apache2
```

Ansible needs the same elevated privileges.

That's why we use:

```
become: yes
```

It tells Ansible to execute the task with elevated privileges, typically using sudo.

## **8. What is the difference between&#x20;**`apt`**,&#x20;**`yum`**&#x20;and&#x20;**`dnf`**?**

Different Linux distributions use different package managers.

| Operating system | Package manager |
| ---------------- | --------------- |
| Ubuntu           | apt             |
| Debian           | apt             |
| CentOS 7         | yum             |
| Modern RHEL      | dnf             |
| Fedora           | dnf             |

Your Assignment 3 specifically asks you to demonstrate:

- `apt` on Debian-family systems.
- `yum` on Red Hat-family systems.

For newer Red Hat distributions, `dnf` is generally preferred, although Ansible's yum module can be compatible through DNF.

## **9. Understand the other important modules**

### **Copy module**

Suppose you have a file on your control node:

```
index.html
```

You want to copy it to:

```
/var/www/html/
```

Use:

```
ansible all -m ansible.builtin.copy \
  -a "src=index.html dest=/var/www/html/index.html" -b
```

The copy module transfers files from the control node to managed nodes.

### **File module**

Suppose you want to create a directory.

```
ansible all -m ansible.builtin.file \
  -a "path=/opt/myapp state=directory" -b
```

It can manage:

- Files.
- Directories.
- Permissions.
- Ownership.
- Symbolic links.

### **Service module**

Start Apache:

```
ansible all -m ansible.builtin.service \
  -a "name=apache2 state=started enabled=yes" -b
```

It manages services such as Apache, Nginx and SSH.

### **User module**

Create a Linux user:

```
ansible all -m ansible.builtin.user \
  -a "name=student state=present create_home=yes" -b
```

### **Setup module**

Collect system information:

```
ansible all -m ansible.builtin.setup
```

It gathers information called Ansible Facts.

For example:

- Hostname.
- IP address.
- Operating system.
- CPU information.
- Memory.

## **10. How to perform Assignment 3**

Your workbook Set A asks you to launch:

- One Debian-family machine.
- One Red Hat-family machine.
- One Ansible controller.

Then:

1. Install Ansible on the controller.
2. Configure SSH connectivity.
3. Create `ansible.cfg`.
4. Create an inventory containing both machines.
5. Test using `ansible all -m ping`.
6. Install Apache using apt on Ubuntu.
7. Install HTTPD using yum on a compatible Red Hat system.
8. Demonstrate copy, file, service, apt, yum, user and setup modules.

Your Set B adds playbooks for Java installation, Nginx and multiple Linux users.

Your Set C introduces downloading a website template, deploying it through Ansible and configuring a time service using handlers and conditionals.

**The key takeaway:** Assignment 3 teaches you how to automate repetitive Linux server administration using Ansible commands and YAML playbooks.

# **ASSIGNMENT 4 – Ansible Variable Management, Templating and Roles**

Making Ansible reusable and scalable

Assignment 3 taught you to automate tasks.

Now imagine your company has 100 servers.

You need to:

- Create different users on different machines.
- Configure different web pages for different servers.
- Reuse the same server configuration.
- Avoid writing the same tasks repeatedly.

We need more advanced Ansible features.

That's what Assignment 4 teaches.

## **1. What are Variables?**

A variable is a named value that can change.

Example:

```
username: chitra
comment: MLOps Student
```

Instead of hardcoding the username everywhere, we store it once and reuse it.

For example:

```
- name: Create user
  hosts: all
  become: yes

  vars:
    username: chitra
    comment: MLOps Student

  tasks:
    - name: Create user
      ansible.builtin.user:
        name: "{{ username }}"
        comment: "{{ comment }}"
        state: present
```

Here:

```
"{{ username }}"
```

is replaced by the actual variable value.

Why use variables?

- Reusability.
- Easy modification.
- Less hardcoding.
- Easier configuration management.

## **2. What is Jinja2?**

[Jinja Simple Example at Phyllis Bolick blog](https://images.openai.com/static-rsc-4/BX2gkOhUtH9EkfAxmhGG_F6D-4IEt_8TEQUoDcDYOE_-qY_imKaIoyb-B6sRpgLCiw7XyYkuebRpkOhN7ixrN6cIfw-2asydYWYIsKEKL6wZNoGiFIy_GKAIRbEBOYAoL2Q__U3a_61rsrcbGAXoPd54SSraGncISlvrBstMMRo?purpose=inline)

**Jinja2**

A templating engine that inserts dynamic values into text and configuration files.

Imagine you want to create an HTML page for 50 servers.

Every page should display:

- Server hostname.
- Server IP address.

Will you create 50 separate HTML files?

No.

Create one template:

```
<html>
<body>

<h1>Welcome to {{ ansible_hostname }}</h1>

<p>Server IP: {{ ansible_default_ipv4.address }}</p>

</body>
</html>
```

Now Ansible replaces the placeholders with actual values.

For example, on one server:

```
<h1>Welcome to node1</h1>
<p>Server IP: 172.31.10.100</p>
```

On another:

```
<h1>Welcome to node2</h1>
<p>Server IP: 172.31.10.101</p>
```

One template, different outputs!

This is the power of templating.

## **3. What is the difference between Copy and Template?**

This is a very common viva question.

| Copy module              | Template module                |
| ------------------------ | ------------------------------ |
| Copies files as they are | Processes Jinja2 variables     |
| No variable substitution | Supports variable substitution |
| Useful for static files  | Useful for dynamic files       |
| Source can be any file   | Usually uses `.j2` templates   |

Example:

Copy:

```
- name: Copy HTML file
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
```

Template:

```
- name: Generate HTML file
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
```

The template module evaluates the Jinja2 expressions before transferring the generated file.

## **4. What are&#x20;**`host_vars`**?**

Suppose you have two servers:

| Server | Username |
| ------ | -------- |
| node1  | webadmin |
| node2  | dbadmin  |

You want different values for each server.

Instead of creating separate playbooks, use `host_vars`.

Directory structure:

```
project/
│
├── inventory
│
└── host_vars/
    ├── node1.yml
    └── node2.yml
```

`host_vars/node1.yml`:

```
username: webadmin
comment: Web administrator
```

`host_vars/node2.yml`:

```
username: dbadmin
comment: Database administrator
```

Ansible automatically associates these files with their corresponding inventory hostnames.

Why?

Because each host may require a different configuration.

## **5. What are&#x20;**`group_vars`**?**

Now imagine you have 50 web servers.

All 50 need the same configuration.

Instead of defining variables individually, create group variables.

Structure:

```
project/
│
├── inventory
│
└── group_vars/
    ├── all.yml
    ├── webservers.yml
    └── databases.yml
```

`all.yml`:

```
project_name: MLOps
```

`webservers.yml`:

```
username: webadmin
comment: Web Server Administrator
```

`databases.yml`:

```
username: dbadmin
comment: Database Administrator
```

The variables apply to the corresponding inventory groups.

### **host_vars vs group_vars**

| host_vars                | group_vars                  |
| ------------------------ | --------------------------- |
| Specific to one machine  | Shared by a group           |
| Host-level configuration | Group-level configuration   |
| `host_vars/node1.yml`    | `group_vars/webservers.yml` |

One important rule: when variables conflict, Ansible applies variable precedence. Host-specific variables generally override group variables, and more specific group variables generally override `all` group variables. Other variable sources can have higher precedence.

## **6. What are Ansible Facts?**

Ansible Facts are automatically collected details about managed machines.

Example:

```
ansible all -m setup
```

This may return:

```
ansible_hostname
ansible_distribution
ansible_default_ipv4
ansible_memtotal_mb
ansible_processor_vcpus
```

Why are facts useful?

Suppose you want your web page to display the actual server IP address.

Instead of manually entering the IP, use:

```
{{ ansible_default_ipv4.address }}
```

Ansible automatically retrieves it.

## **7. What are Ansible Roles?**

This is one of the most important concepts in Assignment 4.

Imagine you have to configure Apache on 20 Ubuntu servers.

Your playbook contains:

- Install Apache.
- Start Apache.
- Copy HTML file.
- Configure Apache.
- Restart service.

Now you need the same Apache configuration in another project.

Will you copy all the tasks again?

Instead, create an Ansible Role.

**An Ansible Role is a reusable, structured collection of tasks, variables, templates, handlers and other resources.**

Think of it as a reusable software package for server configuration.

[Ansible: The Powerful Configuration Management | by 8grams | Medium](https://images.openai.com/static-rsc-4/Osq4ptp9LJcisRVGqiyqsqzvYc3pVzCZVNNDK9O_R45rQhAzSlD6MHeA8K8ih41YpO1RzSfjeW0zZ_CMTcAsX2Iz7_IDdZvuq10kgHE3ps1wPQ0LwsfpIsB7zv1zO4PZYdM77efxQvSMglkGRGhwiqOLWcZLqK-4Dy57xiiYz0I?purpose=inline)

[8grams.medium.com](https://8grams.medium.com/ansible-the-powerful-configuration-management-c73a2c7499b8?utm_source=chatgpt.com)

### **How to create a role**

Ansible provides a command:

```
ansible-galaxy role init apache
```

It creates:

```
apache/
│
├── defaults/
│   └── main.yml
│
├── files/
├── handlers/
│   └── main.yml
│
├── meta/
│   └── main.yml
│
├── tasks/
│   └── main.yml
│
├── templates/
├── tests/
├── vars/
│   └── main.yml
└── README.md
```

Let's understand the folders.

| Folder      | Purpose                                  |
| ----------- | ---------------------------------------- |
| `tasks`     | Tasks to execute                         |
| `handlers`  | Special tasks triggered by notifications |
| `templates` | Jinja2 templates                         |
| `files`     | Static files                             |
| `defaults`  | Default variables                        |
| `vars`      | Role variables                           |
| `meta`      | Role metadata and dependencies           |

### **Example: Apache Role**

Inside:

```
apache/tasks/main.yml
```

Write:

```
---
- name: Install Apache
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: yes

- name: Start Apache
  ansible.builtin.service:
    name: apache2
    state: started
    enabled: yes
```

Create an HTML template inside:

```
apache/templates/index.html.j2
```

Paste:

```
<html>
<body>
    <h1>Welcome to {{ ansible_hostname }}</h1>
    <p>IP: {{ ansible_default_ipv4.address }}</p>
</body>
</html>
```

Inside `apache/tasks/main.yml`, add a task to deploy it:

```
- name: Deploy website
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
```

Now create a playbook:

```
---
- name: Configure Apache servers
  hosts: debian
  become: yes

  roles:
    - apache
```

Run:

```
ansible-playbook apache.yml
```

Ansible automatically executes the tasks inside the role.

## **8. What are Handlers?**

Imagine your Nginx configuration changes.

You need to restart Nginx to apply that configuration.

But you don't want to restart Nginx every time the playbook runs.

A handler solves this.

A handler executes only when notified by a task.

Example:

```
tasks:
  - name: Update Nginx configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx

handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

How does it work?

1. Ansible checks the configuration file.
2. If it changes, the task reports `changed`.
3. It notifies the handler.
4. The handler restarts Nginx.
5. If the configuration hasn't changed, the handler isn't triggered.

**Handler = A special task triggered by a notification, typically after a change.**

## **9. What are Conditionals?**

Sometimes you need to execute a task only if a condition is true.

Example:

```
- name: Install Apache on Debian
  ansible.builtin.apt:
    name: apache2
    state: present
  when: ansible_os_family == "Debian"
```

This task executes only on Debian-family machines.

For Red Hat-family systems:

```
- name: Install Apache on Red Hat
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_os_family == "RedHat"
```

Why use conditions?

Because different operating systems have different packages and configuration requirements.

## **10. How to perform Assignment 4**

Your workbook divides it into three sets.

| Set | What you learn                                             |
| --- | ---------------------------------------------------------- |
| A   | Variables, debug, host_vars, group_vars                    |
| B   | Jinja2 templates, Nginx configuration, template deployment |
| C   | Apache and HTTPD roles for Debian and Red Hat              |

Remember the distinction:

- Set A teaches you how to manage different values.
- Set B teaches you how to generate different configuration files.
- Set C teaches you how to organize and reuse complete automation tasks.

**The key takeaway:** Assignment 4 makes your Ansible automation dynamic, reusable and scalable.

# **ASSIGNMENT 5 – Kubernetes Deployment Practical**

Container Orchestration

Now we've reached the final assignment in this group.

You already know Docker from Assignment 1.

You know Ansible from Assignments 3 and 4.

Now let's understand Kubernetes.

## **1. Why do we need Kubernetes?**

Imagine your company has developed a web application.

You package it into a Docker image.

Now you need to run it.

Suppose:

- 1,000 users visit your website.
- Your container crashes.
- You want three copies of your application.
- You need to distribute traffic across them.

Manually managing all these containers is difficult.

**Kubernetes automates the deployment, scaling and management of containerized applications.**

[Deploy "Voting App" using Azure Kubernetes Cluster Service](https://images.openai.com/static-rsc-4/TLkYSz9uyz0abvAX1Ve_2bsLum9jQZuMAOiQs5kFUmvWH4hYxtHcMUvEGNtuBt-5LNNdy6jzQgo83xlAb1Z_t6N2p6gbpA4tm0Oea5zHvGJd-UdRz4YRQ_kvK36a4Eiz8W8PGgJmsuqsxWRN8N7U8kFO7A2iISkUWX4od4KmfQI?purpose=inline)

[blog.jineshkumar.com](https://blog.jineshkumar.com/deploy-voting-app-using-azure-kubernetes-cluster-service?utm_source=chatgpt.com)

## **2. What is a Kubernetes Cluster?**

A Kubernetes Cluster is a collection of machines that work together to run containerized applications.

Your lab book asks for:

- One master node.
- One worker node.

### **A. Master Node / Control Plane**

The control plane manages the cluster.

It decides:

- Where to run applications.
- How many copies should run.
- What happens when a Pod fails.
- Whether the cluster is in the desired state.

Important components:

| Component          | Purpose                                    |
| ------------------ | ------------------------------------------ |
| API Server         | Entry point for Kubernetes requests        |
| Scheduler          | Selects which worker node should run a Pod |
| Controller Manager | Maintains the desired cluster state        |
| etcd               | Stores cluster configuration and state     |

### **B. Worker Node**

A worker node runs your applications.

It contains:

| Component         | Purpose                                                      |
| ----------------- | ------------------------------------------------------------ |
| Kubelet           | Communicates with control plane and manages Pods             |
| Container Runtime | Runs containers                                              |
| kube-proxy        | Implements Service networking rules in common configurations |

In our earlier practical, we used containerd as the container runtime.

## **3. What is a Pod?**

A Pod is the smallest deployable unit in Kubernetes.

Think of it as a wrapper around one or more containers.

For example:

```
Worker Node
│
├── PostgreSQL Pod
│    └── PostgreSQL Container
│
└── Adminer Pod
     └── Adminer Container
```

Each Pod has its own network identity within the cluster.

Why does Kubernetes use Pods rather than directly managing containers?

Because Pods provide a common environment for containers that need to work together, including networking and shared storage.

## **4. What is a Deployment?**

Suppose you want three copies of your application.

You can create three Pods manually, but what happens if one crashes?

You would need to create another one yourself.

A Deployment automates this.

Example:

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

This tells Kubernetes:

> Maintain three replicas of the Nginx application.

If a Pod fails, Kubernetes attempts to create another one to maintain the desired number of replicas.

## **5. What is a Kubernetes Service?**

Here's a problem.

Imagine Kubernetes created three Pods.

Their IP addresses can change when Pods are recreated.

How will another application reliably communicate with them?

A Service provides a stable network endpoint for accessing a group of Pods.

There are three common Service types.

| Service      | Purpose                                                                  |
| ------------ | ------------------------------------------------------------------------ |
| ClusterIP    | Internal access within the cluster                                       |
| NodePort     | Exposes an application through a port on each node                       |
| LoadBalancer | Exposes an application through an external load balancer where supported |

### **ClusterIP example**

```
apiVersion: v1
kind: Service

metadata:
  name: postgres

spec:
  selector:
    app: postgres

  ports:
    - port: 5432
      targetPort: 5432

  type: ClusterIP
```

This makes PostgreSQL available inside the cluster through the service name:

```
postgres:5432
```

### **NodePort example**

```
apiVersion: v1
kind: Service

metadata:
  name: adminer

spec:
  selector:
    app: adminer

  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080

  type: NodePort
```

Now you can access Adminer using:

```
http://WORKER_PUBLIC_IP:30080
```

Provided your AWS security group permits access.

## **6. What is a Kubernetes Manifest?**

In Ansible, you wrote YAML playbooks.

In Kubernetes, you write YAML manifests.

A manifest defines what resources Kubernetes should create.

For example:

```
kind: Deployment
```

Creates a Deployment.

```
kind: Service
```

Creates a Service.

```
kind: Pod
```

Creates a Pod directly.

You submit these definitions using `kubectl`.

## **7. What is kubectl?**

`kubectl` is the command-line tool used to communicate with the Kubernetes API server.

Think of it as the remote control of your Kubernetes cluster.

Important commands:

| Command                       | Purpose                             |
| ----------------------------- | ----------------------------------- |
| `kubectl get nodes`           | List cluster nodes                  |
| `kubectl get pods`            | List Pods                           |
| `kubectl get deployments`     | List Deployments                    |
| `kubectl get services`        | List Services                       |
| `kubectl apply -f file.yaml`  | Create or update resources          |
| `kubectl delete -f file.yaml` | Delete resources                    |
| `kubectl describe pod NAME`   | Inspect a Pod                       |
| `kubectl logs NAME`           | View Pod logs                       |
| `kubectl exec`                | Execute commands inside a container |

## **8. What is kubeadm?**

You cannot simply install Kubernetes and expect the cluster to be ready.

You need to initialize the control plane and join worker nodes.

`kubeadm` helps you do that.

Important commands:

Initialize master:

```
sudo kubeadm init
```

Join worker:

```
sudo kubeadm join MASTER_IP:6443 --token TOKEN --discovery-token-ca-cert-hash sha256:HASH
```

The second command uses the actual join command generated by your control plane.

Remember:

- `kubeadm` creates and joins the cluster.
- `kubectl` manages resources inside the cluster.
- `kubelet` runs on each node and manages Pods.

## **9. What is a CNI Plugin?**

CNI stands for Container Network Interface.

Kubernetes needs a networking implementation so that Pods can communicate.

Examples:

- Flannel.
- Calico.
- Cilium.

In our practical, we used Flannel.

Why?

Without a working Pod network, Pods on different machines may not be able to communicate correctly.

## **10. What is PostgreSQL?**

[Docker Hub Container Image Library | App Containerization](https://images.openai.com/static-rsc-4/Pole4xk5FkyhFJxxWDBh3yHjF1pQlxteoZyEQA0ykJQSPxLpLcdTrKWhkIQ2-SeCQp9ObINiyVMBFzoUkAM9P9RUAWW761nUuSEzxGOPsF9Keb0OX7HGw8IiQD84tSEoRfxnWrmYPSxGM1Bq9IBWZrT-EGb7Ta0uoZ1t6-qsVoY?purpose=inline)

**PostgreSQL**

An open-source relational database management system.

PostgreSQL stores structured information in tables.

Example:

| ID  | Student | Course |
| --- | ------- | ------ |
| 1   | Chitra  | MSc CS |
| 2   | Rahul   | BSc CS |

It uses SQL to create, read, update and delete data.

Common SQL operations:

```
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

```
INSERT INTO students(name)
VALUES ('Chitra');
```

```
SELECT * FROM students;
```

## **11. What is Adminer?**

[Adminer Icon & Logo | Dashboard Icons & Logos](https://images.openai.com/static-rsc-4/u_mVWrwJ9znreQDmGdXh4mSUFXa2aY7V8GzIUV6IK22ylVLxT_cWPYQmQfqU5buT6Pm4q6AlI1IzTUMDGCw7tlOweDhDKG9AaGhN7momaOE06sjfG_CLvb3n5w2pCKDx9OrlqeASkBWZBDdDToBiSxWT1AthyaRJzKL3dXL34hs?purpose=inline)

**Adminer**

A web-based interface to manage PostgreSQL and other databases.

Normally, you execute SQL commands through a terminal.

Adminer gives you a graphical interface.

You can:

- Connect to PostgreSQL.
- View databases.
- Create tables.
- Insert records.
- Execute SQL queries.

This is why the lab book asks you to deploy PostgreSQL with Adminer.

## **12. What is a Secret?**

Suppose PostgreSQL requires a password.

Should we hardcode the password in the Deployment YAML?

No.

Kubernetes Secrets are designed to store sensitive configuration such as:

- Passwords.
- Tokens.
- Credentials.

Example:

```
kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_PASSWORD='MyPassword123'
```

The Deployment can reference this Secret.

Note that Kubernetes Secrets are base64-encoded by default, not automatically encrypted at rest. Production environments should configure appropriate encryption and access controls.

## **13. What is Persistent Storage?**

Suppose PostgreSQL stores 1,000 student records.

Now imagine its Pod gets deleted.

If you only use temporary container storage, your database data can disappear.

Persistent storage solves this problem.

Important concepts:

| Term                        | Meaning                                |
| --------------------------- | -------------------------------------- |
| Volume                      | Storage available to a Pod             |
| PersistentVolume (PV)       | Storage resource in the cluster        |
| PersistentVolumeClaim (PVC) | Request for storage by an application  |
| StorageClass                | Defines how storage can be provisioned |

For a production database, you would normally use persistent storage rather than the temporary `emptyDir` used in our basic demonstration.

## **14. How to perform Assignment 5**

Your workbook has three sets.

| Set | Practical                          |
| --- | ---------------------------------- |
| A   | PostgreSQL + Adminer on Kubernetes |
| B   | PostgreSQL + Go API                |
| C   | PostgreSQL + Go API + Frontend     |

Let's understand the progression.

**Set A – Two components**

**PostgreSQL**

Database

**Adminer**

Database UI

**Set B – Two-tier application**

**Go API**

**PostgreSQL Database**

**Set C – Three-tier application**

**Frontend – React / HTML**

Presentation layer

**Go API**

Application layer

**PostgreSQL**

Data layer

**The key takeaway:** Assignment 5 teaches you to deploy containerized applications, manage their networking, and maintain the desired state using Kubernetes.

# **FINAL REVISION – Connect all 5 assignments**

Now let's connect everything so you can understand why these assignments are arranged in this particular order.

## **1. What does each tool actually do?**

| Tool       | Main responsibility          | Simple analogy           |
| ---------- | ---------------------------- | ------------------------ |
| Git        | Tracks source code changes   | History book             |
| GitHub     | Stores repositories online   | Cloud storage for code   |
| Maven      | Builds Java applications     | Factory                  |
| Jenkins    | Automates software workflows | Project manager          |
| Groovy     | Defines Jenkins pipelines    | Instructions for manager |
| Docker     | Packages applications        | Shipping container       |
| Ansible    | Configures servers           | System administrator     |
| Kubernetes | Manages containers           | Container supervisor     |

## **2. The most important differences for viva**

These questions are very commonly confused.

**Jenkins vs Ansible**

- Jenkins automates the software build and delivery process.
- Ansible automates server configuration and application setup.

**Docker vs Kubernetes**

- Docker builds and runs containers.
- Kubernetes manages containers across a cluster.

**Freestyle vs Pipeline**

- Freestyle: Configure tasks through Jenkins GUI.
- Pipeline: Define tasks through code in a Jenkinsfile.

**Ad-hoc vs Playbook**

- Ad-hoc: Execute an individual Ansible task from the command line.
- Playbook: Execute multiple automation tasks written in YAML.

**host_vars vs group_vars**

- host_vars: Variables for individual machines.
- group_vars: Variables for inventory groups.

**Copy vs Template**

- Copy: Transfers a file as it is.
- Template: Generates a file using dynamic Jinja2 variables.

**Deployment vs Service in Kubernetes**

- Deployment: Manages application Pods.
- Service: Provides stable network access to Pods.

## **3. Essential commands cheat sheet**

These are the commands I recommend memorising for your practical examination.

**Git and GitHub**

```
git clone REPOSITORY_URL
git status
git add .
git commit -m "message"
git push origin main
git pull origin main
```

**Maven**

```
mvn clean
mvn compile
mvn test
mvn package
mvn clean install
```

**Jenkins**

- Build Now
- Console Output
- Configure
- Build History
- Pipeline Stage View

**Docker**

```
docker images
docker ps
docker ps -a
docker build -t myapp .
docker run -d -p 8080:8080 myapp
docker stop CONTAINER_ID
docker push username/myapp:latest
```

**Ansible**

```
ansible --version
ansible all -m ping
ansible-inventory --list
ansible all -m setup
ansible-playbook playbook.yml
ansible-galaxy role init apache
```

**Kubernetes**

```
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl apply -f app.yaml
kubectl describe pod POD_NAME
kubectl logs POD_NAME
kubectl delete -f app.yaml
```

## **4. How everything works together in a real company**

Let's imagine you're working as a DevOps Engineer in a company.

Your company has developed a student management application.

Here's how you could use all these technologies:

1. **Developer writes code**

   Java developer creates the student management application.

   Tool: Git

2. **Code is uploaded**

   Developer pushes code to GitHub.

   Tool: GitHub

3. **Automated build starts**

   Jenkins fetches code and executes Maven.

   Tools: Jenkins + Maven

4. **Automated testing**

   Jenkins executes unit tests.

   Tools: Jenkins + Maven

5. **Application packaging**

   Application is packaged into a Docker image.

   Tool: Docker

6. **Server configuration**

   Ansible installs required software and configures servers.

   Tool: Ansible

7. **Application deployment**

   Kubernetes deploys the application and maintains the required replicas.

   Tool: Kubernetes

This is the kind of workflow your five assignments are preparing you to understand.

## **5. How I recommend you study for your practical examination**

Don't try to memorise 100 commands.

Instead, learn these five questions for every technology:

1. What is it?
2. Why do we need it?
3. How does it work?
4. What are its important components?
5. How do we execute a basic practical using it?

Here's your revision priority:

| Assignment | Concepts you must understand                              |
| ---------- | --------------------------------------------------------- |
| 1          | Git, GitHub, Maven, Jenkins Freestyle, Docker             |
| 2          | Groovy, Jenkinsfile, Pipeline, Agent, Stages, Credentials |
| 3          | SSH, Inventory, Modules, Ad-hoc commands, Playbooks       |
| 4          | Variables, host_vars, group_vars, Jinja2, Roles, Handlers |
| 5          | Cluster, Nodes, Pods, Deployments, Services, kubectl      |

## **6. Let's test your understanding**

I want you to be able to explain these concepts without looking at notes.

**DevOps practical concept quiz**

10 questions

**1. Which tool automates Java project building and dependency management?**

Jenkins

Maven

Ansible

Docker

**2. What is the main difference between Jenkins Freestyle and Pipeline?**

They are identical

Freestyle uses Docker

Freestyle uses GUI configuration; Pipeline uses code

Pipeline only works with Python

**3. Which Ansible file contains the list of managed servers?**

Jenkinsfile

inventory

pom.xml

Dockerfile

**4. What is the purpose of host_vars?**

Store variables for individual hosts

Store Docker images

Create Kubernetes Pods

Run Maven tests

**5. What is Jinja2 used for in Ansible?**

Building Docker images

Creating EC2 instances

Generating dynamic configuration files

Running Jenkins

**6. Which Ansible feature executes a task only after a notified change?**

Inventory

Handler

Role

Fact

**7. What is the smallest deployable unit in Kubernetes?**

Cluster

Node

Pod

Service

**8. Which Kubernetes Service type exposes an application through a port on a node?**

ClusterIP

NodePort

Deployment

Secret

**9. What is the purpose of kubeadm?**

Build Docker images

Initialize and join Kubernetes clusters

Manage Git repositories

Install Java packages

**10. What is the primary difference between Docker and Kubernetes?**

Both do exactly the same thing

Docker manages Git; Kubernetes manages Java

Docker builds and runs containers; Kubernetes orchestrates them

Kubernetes only runs databases

Submit answers

Answer all 10 questions to see your result.

**My final advice:** Your goal should be to understand the workflow, not just pass the practical. Once you understand why Jenkins builds an application, why Ansible configures the server and why Kubernetes deploys the application, the individual commands become much easier.

The concepts above follow the five assignments in your lab book, pages 8–21.&#x20;

Automation MLOPS LABBOOK(1).pdf
