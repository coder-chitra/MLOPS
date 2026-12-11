# Assignment 2: Jenkins pipelines, step by step

Dec 11, 2026 · @CS

## Before you start

In Assignment 2 you write each job as code, called a *pipeline*, instead of filling in forms. Do Set A first.

**Words you need**

- `pipeline`: the whole job
- `agent`: which machine runs it, chosen by its *label*
- `tools`: which Maven and JDK to use
- `stages` and `steps`: the phases, and the commands inside each
- `post`: what to do after the stages finish

**How to run any script below**

1. **New Item** → name it → **Pipeline** → **OK**.
2. Scroll to **Pipeline** → Definition **Pipeline script**.
3. Paste the script → **Save** → **Build Now**.
4. Click the build number → **Console Output**.

**One-time setup**

1. **Manage Jenkins → Nodes → Built-In Node → Configure → Labels:** `builtinubuntu builtin`. Keep at least 2 executors.
2. **Tools:** JDK `openjdk 21.0.7` and Maven `maven 3.9.10`, as in Assignment 1.
3. **Plugins:** Pipeline, Git, Credentials Binding, Email Extension, Slack Notification, SonarQube Scanner, Docker Pipeline, Amazon EC2.

If you have no admin rights in the college Jenkins, ask the instructor to do these.

**Gaps in the lab book:** the Maven command in A4, the file name formats in A4 and B1, the Slack message in B1 and the image tag in B2 are blank. The scripts use sensible choices, so confirm them with your instructor.

## Set A, Q1: Five-stage Maven pipeline

**What is asked:** fetch, test, build, archive and "deploy" the vprofile app, and print a message if anything fails.

**Concept:** stages run top to bottom. If one fails, the rest are skipped, so deploy runs only when everything before it passed.

**Steps:** create pipeline job `A2-Q1` and paste:

```groovy
pipeline {
    agent { label 'builtinubuntu' }
    tools {
        maven 'maven 3.9.10'
        jdk 'openjdk 21.0.7'
    }
    stages {
        stage('fetch code') {
            steps { git branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git' }
        }
        stage('unit test') {
            steps { sh 'mvn test' }
        }
        stage('build the code') {
            steps { sh 'mvn package -DskipTests' }
        }
        stage('archive the artifact') {
            steps { archiveArtifacts artifacts: '**/*.war' }
        }
        stage('deploy to staging') {
            steps { echo 'Deploying artifact to staging server.' }
        }
    }
    post {
        failure {
            sh "echo 'Build failed. Notifying the development team.'"
        }
    }
}
```

The question mentions a *Jenkinsfile*. If your instructor wants a real file, save this as `Jenkinsfile` in your own GitHub repo and choose **Pipeline script from SCM**.

**Check:** all five stages are green and the WAR is listed on the build page. To see the failure message, change `mvn test` to `mvn wrong` once.

## Set A, Q2: Run a Node.js app in Docker

**What is asked:** build an image `my-node-app`, run it as `nodeserver` on port 5000, wait 10 seconds, list containers, remove it, and email on failure.

**Concept:** the pipeline does a quick *smoke test*: start the app, confirm it stays up, then clean up.

**Check the repo first.** `https://github.com/ajay-raut/spnodeserver.git` asked for a login when checked on 11 December 2026, so it may be private or removed. Open it in your browser and tell your instructor if it fails. To practise, create your own public repo `spnodeserver` (branch `main`) with two files.

`server.js`

```javascript
const http = require('http');
http.createServer((req, res) => res.end('Hello from Node\n')).listen(5000);
```

`Dockerfile`

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY server.js .
EXPOSE 5000
CMD ["node", "server.js"]
```

**Steps:** set up email as in Assignment 1 Set A Q4. Create job `A2-Q2`, then change the repo URL and email address:

```groovy
pipeline {
    agent { label 'builtin' }
    stages {
        stage('fetch') {
            steps { git branch: 'main', url: 'https://github.com/YOUR_USERNAME/spnodeserver.git' }
        }
        stage('build image') {
            steps { sh 'docker build -t my-node-app .' }
        }
        stage('run') {
            steps {
                sh 'docker run -d --name nodeserver -p 5000:5000 my-node-app'
                sh 'sleep 10'
                sh 'docker ps'
                sh 'docker stop nodeserver && docker rm nodeserver'
            }
        }
    }
    post {
        failure {
            emailext to: 'username@gmail.com',
                     subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                     body: "Build failed. Console: ${env.BUILD_URL}console"
        }
        always { sh 'docker rm -f nodeserver || true' }
    }
}
```

**Check:** `docker ps` output in the console shows `nodeserver`.

## Set A, Q3: PostgreSQL with a hidden password

**What is asked:** start a `postgres` container without writing the password in the script.

**Concept:** Jenkins *credentials* store secrets. `withCredentials` lends the secret to the steps inside its braces and masks it in the log.

**Steps**

1. **Manage Jenkins → Credentials → (global) → Add Credentials**: kind **Secret text**, ID `postgres-password`, any password as the secret.
2. Create job `A2-Q3`:

```groovy
pipeline {
    agent { label 'builtin' }
    stages {
        stage('run postgres') {
            steps {
                withCredentials([string(credentialsId: 'postgres-password', variable: 'PG_PASS')]) {
                    sh 'docker rm -f some-postgres || true'
                    sh 'docker run -d --name some-postgres -e POSTGRES_PASSWORD="$PG_PASS" postgres'
                }
                sh 'sleep 10'
                sh 'docker ps'
                sh 'docker logs some-postgres'
            }
        }
    }
}
```

Keep the single quotes around the `docker run` line, so the shell reads the secret rather than Groovy.

**Check:** the log shows `database system is ready to accept connections`. Remove the container afterwards with `docker rm -f some-postgres`.

## Set A, Q4: Build on an EC2 cloud agent

**What is asked:** run the Maven build on an EC2 machine that Jenkins creates, version the WAR and run tests.

**Concept:** the Jenkins server only gives orders; a temporary EC2 *agent* does the work.

**Steps**

1. Set up the EC2 cloud with label `ec2-agent`, following [Assignment 1](https://claude.ai/artifact/JNk1vd2mNSrzjAKGWRDT9o), Set C. The init script must install `openjdk-21-jdk` and `git`.
2. Create job `A2-Q4`:

```groovy
pipeline {
    agent { label 'ec2-agent' }
    tools {
        maven 'maven 3.9.10'
        jdk 'openjdk 21.0.7'
    }
    stages {
        stage('fetch') {
            steps { git branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git' }
        }
        stage('build') {
            steps { sh 'mvn clean package -DskipTests' }
        }
        stage('version') {
            steps {
                sh '''
                    mkdir -p versions
                    cp target/vprofile-v2.war versions/vprofile-${BUILD_NUMBER}-$(date +%Y%m%d_%H%M%S).war
                '''
                archiveArtifacts artifacts: 'versions/*.war'
            }
        }
        stage('unit test') {
            steps { sh 'mvn test' }
        }
    }
}
```

Archiving matters here, because files on the agent disappear when it is terminated.

**Check:** the console says `Running on` followed by your EC2 agent's name. Stop leftover instances afterwards.

## Set B, Q1: Slack notifications

**What is asked:** build, version and test, then post a coloured result message to `#jenkinsserver`.

**Concept:** the plugin lets Jenkins post as a Slack *bot*. `good`, `danger` and `warning` show as green, red and yellow.

**Slack setup**

1. Create a free workspace and a channel `#jenkinsserver`.
2. At `api.slack.com/apps`, **Create New App → From scratch**.
3. **OAuth & Permissions → Bot Token Scopes:** add `chat:write`. Click **Install to Workspace** and copy the **Bot User OAuth Token**.
4. In the channel, type `/invite @your-app-name`.
5. **Manage Jenkins → System → Slack:** enter the workspace name, add the token as a **Secret text** credential, tick **Custom slack app bot user**, then **Test Connection** and **Save**.

**Job** `A2-B1`

```groovy
pipeline {
    agent { label 'builtinubuntu' }
    tools {
        maven 'maven 3.9.10'
        jdk 'openjdk 21.0.7'
    }
    stages {
        stage('fetch code') {
            steps { git branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git' }
        }
        stage('build the code') {
            steps {
                sh '''
                    mvn clean package -DskipTests
                    mkdir -p versions
                    cp target/vprofile-v2.war versions/vprofile-${BUILD_NUMBER}-$(date +%Y%m%d_%H%M%S).war
                '''
            }
        }
        stage('unit test') {
            steps { sh 'mvn test' }
        }
    }
    post {
        always {
            script {
                def colors = [SUCCESS: 'good', FAILURE: 'danger', UNSTABLE: 'warning']
                slackSend channel: '#jenkinsserver',
                          color: colors[currentBuild.currentResult] ?: '#808080',
                          message: "${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}\n${env.BUILD_URL}"
            }
        }
    }
}
```

**Check:** a coloured message appears in the channel.

## Set B, Q2: Push an image to Docker Hub

**What is asked:** build the Node app image and push it with tags `latest` and the build number.

**Concept:** the pipeline logs in with a stored token, so no password appears in the script.

**Steps:** add a **Username with password** credential with ID `docker-hub-credentials`, using your Docker Hub token as the password. Create job `A2-B2` (use your own repo URL if the given one still fails):

```groovy
pipeline {
    agent { label 'builtinubuntu' }
    stages {
        stage('fetch') {
            steps { git branch: 'main', url: 'https://github.com/ajay-raut/spnodeserver.git' }
        }
        stage('build and push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''
                        IMAGE=$DH_USER/spnodeserver
                        docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE:$BUILD_NUMBER
                        docker push $IMAGE:latest
                    '''
                }
            }
        }
    }
    post {
        always { sh 'docker logout' }
    }
}
```

**Check:** both tags appear on Docker Hub.

## Set B, Q3: Code quality with SonarQube

**What is asked:** build, test, run Checkstyle and SonarQube, and stop the pipeline if the quality gate fails.

**Concept:** *Checkstyle* checks coding style. *SonarQube* finds bugs and weak code. A *quality gate* is its pass or fail rule, and a *webhook* sends that result back to Jenkins.

**Start SonarQube** (the lab book requires the container). Jenkins plus SonarQube needs memory, so use `t3.large` on your own EC2.

```bash
sudo sysctl -w vm.max_map_count=524288
docker run -d --name sonarqube -p 9000:9000 sonarqube:community
```

Open port 9000 to your IP, and let ports 8080 and 9000 be reached between Jenkins and SonarQube.

**Inside SonarQube** (`http://SERVER_IP:9000`, first login `admin` / `admin`)

1. Create a local project with key `jenkins` and main branch `atom`.
2. **My Account → Security:** generate a token.
3. **Administration → Configuration → Webhooks → Create:** URL `http://JENKINS_PRIVATE_IP:8080/sonarqube-webhook/` (keep the last `/`; do not use `localhost`).

**Inside Jenkins**

1. **System → SonarQube servers:** name `sonarserver`, URL `http://SERVER_PRIVATE_IP:9000`, token as a **Secret text** credential.
2. **Tools → SonarQube Scanner installations:** name `sonarscaner720` (spelled as in the lab book), install automatically, version 7.2.

**Job** `A2-B3`

```groovy
pipeline {
    agent { label 'builtinubuntu' }
    tools {
        maven 'maven 3.9.10'
        jdk 'openjdk 21.0.7'
    }
    stages {
        stage('fetch code') {
            steps { git branch: 'atom', url: 'https://github.com/hkhcoder/vprofile-project.git' }
        }
        stage('build') {
            steps { sh 'mvn install -DskipTests' }
            post { success { archiveArtifacts artifacts: 'target/*.war' } }
        }
        stage('unit test') {
            steps { sh 'mvn test jacoco:report' }
        }
        stage('checkstyle') {
            steps { sh 'mvn checkstyle:checkstyle' }
        }
        stage('sonar analysis') {
            environment { SCANNER = tool 'sonarscaner720' }
            steps {
                withSonarQubeEnv('sonarserver') {
                    sh '''$SCANNER/bin/sonar-scanner \
                        -Dsonar.projectKey=jenkins \
                        -Dsonar.sources=src/ \
                        -Dsonar.java.binaries=target/test-classes/com/visualpathit/account/controllerTest/ \
                        -Dsonar.junit.reportPaths=target/surefire-reports/ \
                        -Dsonar.jacoco.reportPaths=target/jacoco.exec \
                        -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml \
                        -Dsonar.java.checkstyle.reportPaths=target/checkstyle-result.xml
                    '''
                }
            }
        }
        stage('quality gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
```

The XML report line is an addition to the lab book's list, because current SonarQube reads coverage from XML.

**Check:** the project dashboard shows results and the last stage passes. To show a failing gate, create a gate under **Quality Gates** requiring 70% overall coverage, assign it to the project and run again.

## Set C, Q1: Jenkins Shared Library

**What is asked:** show reusable pipeline code using the `vars`, `src` and `resources` folders.

**Concept:** when many projects repeat the same steps, you write them once in a separate repo and every pipeline reuses them.

| Folder | Holds | Example here |
| --- | --- | --- |
| `vars` | Simple custom steps | `mavenBuild`, `showReport` |
| `src` | Groovy classes with logic | `Notifier` |
| `resources` | Non-Groovy files | `report.sh` |

**Steps:** create a GitHub repo `jenkins-shared-lib` (branch `main`) with these files.

`vars/mavenBuild.groovy`

```groovy
def call(Map cfg) {
    git branch: cfg.branch, url: cfg.url
    sh 'mvn clean package -DskipTests'
}
```

`vars/showReport.groovy`

```groovy
def call() {
    writeFile file: 'report.sh', text: libraryResource('org/spc/report.sh')
    sh 'bash report.sh'
}
```

`src/org/spc/Notifier.groovy`

```groovy
package org.spc

class Notifier implements Serializable {
    def steps
    Notifier(steps) { this.steps = steps }
    void send(String msg) { steps.echo "NOTIFY: ${msg}" }
}
```

`resources/org/spc/report.sh`

```bash
echo "Report for $JOB_NAME #$BUILD_NUMBER"
ls -lh target/*.war
```

Then **Manage Jenkins → System → Global Trusted Pipeline Libraries → Add:** name `my-lib`, default version `main`, **Modern SCM → Git**, your repo URL. Create job `A2-C1`:

```groovy
@Library('my-lib') import org.spc.Notifier

pipeline {
    agent { label 'builtinubuntu' }
    tools {
        maven 'maven 3.9.10'
        jdk 'openjdk 21.0.7'
    }
    stages {
        stage('build') {
            steps { mavenBuild(branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git') }
        }
        stage('report') {
            steps { showReport() }
        }
    }
    post {
        success {
            script { new Notifier(this).send('Build succeeded') }
        }
    }
}
```

**Check:** the log shows the report and the `NOTIFY` line.

## Set C, Q2: Docker agents with several containers

**What is asked:** run pipeline stages inside containers, using more than one.

**Concept:** each stage gets a clean container with its own tools, so nothing needs installing on the server. A *sidecar* is a helper container, such as a database, running beside your step.

**Job** `A2-C2` (needs the Docker Pipeline plugin)

```groovy
pipeline {
    agent none
    stages {
        stage('maven container') {
            agent { docker { image 'maven:3.9-eclipse-temurin-21'; label 'builtinubuntu' } }
            steps {
                git branch: 'main', url: 'https://github.com/hkhcoder/vprofile-project.git'
                sh 'mvn -Dmaven.repo.local=.m2 clean package -DskipTests'
            }
        }
        stage('node container') {
            agent { docker { image 'node:22-alpine'; label 'builtinubuntu' } }
            steps { sh 'node --version' }
        }
        stage('database sidecar') {
            agent { label 'builtinubuntu' }
            steps {
                script {
                    docker.image('postgres:17').withRun('-e POSTGRES_HOST_AUTH_METHOD=trust') { db ->
                        docker.image('postgres:17').inside("--link ${db.id}:db") {
                            sh 'until pg_isready -h db; do sleep 1; done'
                        }
                    }
                }
            }
        }
    }
}
```

The `trust` setting skips the password and is only for this throwaway database.

**Check:** each stage pulls its image and the last one prints `accepting connections`.

## Common errors

| What you see | Fix |
| --- | --- |
| `There are no nodes with the label` | Add the label to the node, or check the EC2 cloud label |
| `Tool type "maven" does not have an install of` | The name under Tools must match exactly |
| `docker: permission denied` | Add `jenkins` to the `docker` group and restart Jenkins |
| `No such DSL method` | The plugin for that step is not installed |
| `not_in_channel` from Slack | Invite the bot to the channel |
| Quality gate stays pending until timeout | Check the webhook URL and the last `/` |
| SonarQube container exits | Check memory and run the `sysctl` command; read `docker logs sonarqube` |

## Viva questions

- **What is a Jenkinsfile?** A file holding the pipeline code, kept with the project.
- **Declarative vs scripted pipeline?** Declarative has a fixed `pipeline { }` structure; scripted is free-form Groovy.
- **Stage vs step?** A stage is a phase; a step is one action in it.
- **What does `post` do?** Runs actions based on the result, such as on failure or always.
- **Why `withCredentials`?** It keeps secrets out of the code and masks them in logs.
- **What is a quality gate?** The conditions code must meet to pass analysis.
- **Why a shared library?** To write common pipeline code once.

## Sources

- [Jenkins: SonarQube pipeline steps](https://www.jenkins.io/doc/pipeline/steps/sonar/)
- [Jenkins Slack plugin](https://github.com/jenkinsci/slack-plugin)

These pipelines have not been run on a Jenkins server, so expect to adjust small things such as screen labels.
