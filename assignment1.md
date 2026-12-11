# Assignment 1: Jenkins freestyle jobs, step by step

Dec 11, 2026 · @CS

## Before you start

All nine questions use Jenkins freestyle jobs, where you fill in forms instead of writing pipeline code. Log in with the college URL and password. Do Set A first, since the lab book marks it mandatory.

**Words you need:** a *job* is a saved list of instructions, a *build* is one run of it, the *workspace* is the job's working folder, and an *artifact* is a file the build produces.

### Accounts to create at home

- GitHub account (Q5, B2, C1)
- Docker Hub account, plus an access token from Account settings (Q5, B2, C1)
- Gmail app password, which needs 2-Step Verification (Q4, B2)

### Check the lab machine first

Create a freestyle job `check-setup`, add **Build Steps → Execute shell**, paste this and click **Build Now**:

```bash
java -version
git --version
docker ps
```

If `docker ps` says *permission denied*, ask the lab admin to add the `jenkins` user to the `docker` group.

### Tool names and plugins

In **Manage Jenkins → Tools**, you need a JDK called `openjdk 21.0.7` and a Maven called `maven 3.9.10`. For Maven, tick *Install automatically*. For the JDK, untick it and set JAVA\_HOME to `/usr/lib/jvm/java-21-openjdk-amd64`.

In **Manage Jenkins → Plugins**, check for: Git, Email Extension, Credentials Binding, Parameterized Trigger, Copy Artifact and Amazon EC2. If you can't see **Manage Jenkins**, ask the instructor to add the missing ones.

On a shared Jenkins, add your roll number to every job and container name.

### Only if you practise on your own EC2

Launch Ubuntu 24.04, `t3.medium`, 20 GB, with ports 22 and 8080 open to your IP. Then run:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jdk git docker.io
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open `http://YOUR_EC2_IP:8080`, paste that password and choose **Install suggested plugins**. Stop the instance when you finish, to limit cost.

## Set A, Q1: Build with Maven and archive the WAR

**What is asked:** get the code from GitHub (branch `main`), build it with Maven and keep the output file.

**Concept:** Maven reads `pom.xml`, downloads libraries, compiles, tests and packages the app into a WAR file. *Archiving* saves that file with the build so you can download it later.

**Steps**

1. **New Item** → name `A1-Q1-build` → **Freestyle project** → **OK**.
2. **General:** if a **JDK** dropdown shows, choose `openjdk 21.0.7`.
3. **Source Code Management → Git**
   - Repository URL: `https://github.com/hkhcoder/vprofile-project.git`
   - Branch Specifier: `*/main` (replace `*/master`)
4. **Build Steps → Invoke top-level Maven targets**
   - Maven Version: `maven 3.9.10`
   - Goals: `clean install`
5. **Post-build Actions → Archive the artifacts:** `target/*.war`
6. **Save → Build Now → #1 → Console Output**.

**Check:** the log ends with `Finished: SUCCESS` and the build page lists `vprofile-v2.war`.

## Set A, Q2: Version the WAR file

**What is asked:** save each WAR as `projectname-build_id-timestamp.war` inside a `versions` folder.

**Concept:** every Maven build produces the same file name, so the old one is lost. Adding the build number and time keeps every version. Jenkins supplies `BUILD_ID` as a ready-made variable.

**Steps**

1. **New Item** → name `A1-Q2-version` → under **Copy from**, type `A1-Q1-build` → **OK**.
2. Change the Maven goals to `clean package`.
3. **Add build step → Execute shell**, placed below the Maven step:

```bash
mkdir -p versions
cp target/vprofile-v2.war versions/vprofile-${BUILD_ID}-$(date +%Y%m%d_%H%M%S).war
ls -l versions
```

4. Change **Archive the artifacts** to `versions/*.war`.
5. **Save → Build Now** twice.

**Check:** open **Workspace → versions**. You should see two files with different numbers and times.

## Set A, Q3: Run it every 5 minutes

**What is asked:** make the Q2 job start by itself every 5 minutes.

**Concept:** Jenkins uses *cron* syntax with five fields: minute, hour, day, month, weekday. `H/5` means every 5 minutes, and `H` spreads jobs out so they don't all start together.

**Steps**

1. Open `A1-Q2-version` → **Configure**.
2. Under **Triggers** (or **Build Triggers**), tick **Build periodically**.
3. Schedule: `H/5 * * * *`
4. **Save** and wait 10 minutes.

**Check:** new builds appear with *Started by timer*. After your screenshot, **untick the trigger**, or it keeps filling the disk.

## Set A, Q4: Email when the build is unstable

**What is asked:** send an email when the Q2 job is *unstable*.

**Concept:** *Success* means all went well, *Failed* means the build broke, and *Unstable* means it built but something is wrong, such as failing tests.

**Steps**

1. **Manage Jenkins → System → Extended E-mail Notification** (needs admin):
   - SMTP server `smtp.gmail.com`, port `465`
   - Under **Advanced**, add a credential (your Gmail address and app password) and tick **Use SSL**
   - **Save**
2. Job → **Configure → Post-build Actions → Editable Email Notification**.
3. **Project Recipient List:** your email address.
4. **Advanced Settings → Triggers:** remove the default, add **Unstable (Test Failures)**, and set **Send To** to **Recipient List**.
5. To test, add one more **Execute shell** step containing `exit 2`. In that step click **Advanced** and set **Exit code to set build unstable** to `2`.
6. **Save → Build Now**.

**Check:** the build turns yellow and the email arrives (look in spam too). Then delete the `exit 2` step. If the lab blocks email, show your configuration and the console log to the instructor.

## Set A, Q5: Build, run and push a Docker image

**What is asked:** take code from your own GitHub repo, build a Docker image, run it and push it to Docker Hub with tags `latest` and the build number.

**Concept:** a *Dockerfile* is the recipe, an *image* is the packed app, a *container* is a running image, and *Docker Hub* is an online store for images. A *tag* is the version label.

**Step 1: create the repo.** On GitHub, make a public repo `a1-web` (branch `main`) with two files.

`index.html`

```html
<h1>Hello from Jenkins and Docker</h1>
```

`Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

**Step 2: store the Docker Hub token.** **Manage Jenkins → Credentials → (global) → Add Credentials**, kind **Username with password**, ID `docker-hub-credentials`. Use the token as the password. On a shared Jenkins, delete it after your practical.

**Step 3: create the job** `A1-Q5-docker` (freestyle).

1. Git: your repo URL, branch `*/main`.
2. **Environment** (or **Build Environment**) → **Use secret text(s) or file(s)** → **Add → Username and password (separated)**. Variables: `DH_USER`, `DH_PASS`. Pick your credential.
3. **Execute shell:**

```bash
IMAGE=$DH_USER/a1-web
docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .
docker rm -f a1-web || true
docker run -d --name a1-web -p 8081:80 $IMAGE:$BUILD_NUMBER
sleep 3
docker exec a1-web wget -qO- http://127.0.0.1
echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
docker push $IMAGE:$BUILD_NUMBER
docker push $IMAGE:latest
docker logout
```

4. **Save → Build Now**.

**Check:** the console prints your heading and Docker Hub shows both tags. If port 8081 is taken, use another number.

## Set B, Q1: Code coverage check and release versioning

**What is asked:** build branch `atom`, mark the build unstable if test coverage is under 70%, archive the WAR and report, and name the WAR `projectname-RELEASE_VERSION-build_id.war`.

**Concept:** *code coverage* is the share of your code that the tests actually run. *JaCoCo* measures it. A *build parameter* is a value Jenkins asks you for before building.

**Steps**

1. New freestyle job `A1-B1-coverage`.
2. **General → This project is parameterized → String Parameter:** name `RELEASE_VERSION`, default `1.0.0`.
3. Git: the vprofile URL, branch `*/atom`.
4. **Invoke top-level Maven targets:** `maven 3.9.10`, goals `clean package jacoco:report`.
5. **Execute shell** (versioning):

```bash
mkdir -p releases
cp target/vprofile-v2.war releases/vprofile-${RELEASE_VERSION}-${BUILD_ID}.war
```

6. A second **Execute shell** (the conditional check). Click **Advanced** and set **Exit code to set build unstable** to `2`.

```bash
COVERAGE=$(awk -F, 'NR>1 {m+=$8; c+=$9} END {if (m+c>0) printf "%d", c*100/(m+c); else print 0}' target/site/jacoco/jacoco.csv)
echo "Line coverage: $COVERAGE%"
if [ "$COVERAGE" -lt 70 ]; then
  echo "Below 70%. Marking build UNSTABLE."
  exit 2
fi
```

7. **Archive the artifacts:** `releases/*.war, target/site/jacoco/**`
8. **Save → Build with Parameters**.

**Check:** the log prints the coverage percentage. Below 70% the build is yellow, which is the expected behaviour and not an error.

## Set B, Q2: Advanced Docker job

**What is asked:** build on every push, pass build details into the image, use a multi-stage build, tag with commit hash and build number, push, and email on unstable or failed builds.

**Concept:** a *multi-stage build* compiles in a large image, then copies only the result into a small one. A *webhook* is GitHub telling Jenkins that new code arrived. *Build arguments* are values passed into `docker build`.

**Step 1: create a repo** `a1-go` (branch `main`) with three files.

`main.go`

```go
package main

import (
	"fmt"
	"net/http"
)

var (
	buildID = "dev"
	commit  = "none"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello! Build %s, commit %s\n", buildID, commit)
	})
	http.ListenAndServe(":8080", nil)
}
```

`go.mod`

```
module app

go 1.22
```

`Dockerfile`

```dockerfile
FROM golang:1-alpine AS build
WORKDIR /src
COPY . .
ARG BUILD_ID=dev
ARG GIT_COMMIT=none
RUN CGO_ENABLED=0 go build -ldflags "-X main.buildID=${BUILD_ID} -X main.commit=${GIT_COMMIT}" -o /app .

FROM alpine:3
COPY --from=build /app /app
USER nobody
EXPOSE 8080
CMD ["/app"]
```

**Step 2: create the job** `A1-B2-docker`.

1. Git: your `a1-go` URL, branch `*/main`.
2. **Triggers:** tick **GitHub hook trigger for GITScm polling**. In GitHub, go to **Settings → Webhooks → Add webhook**, payload URL `http://JENKINS_URL/github-webhook/`, content type JSON.
3. If GitHub can't reach the college Jenkins, use **Poll SCM** with `H/2 * * * *` instead.
4. Bind `DH_USER` and `DH_PASS` as in Set A Q5.
5. **Execute shell:**

```bash
TAG=$(echo $GIT_COMMIT | cut -c1-7)-$BUILD_NUMBER
IMAGE=$DH_USER/a1-go:$TAG
docker build --build-arg BUILD_ID=$BUILD_ID --build-arg GIT_COMMIT=$GIT_COMMIT -t $IMAGE .
echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
docker push $IMAGE
docker logout
docker images | grep -E 'a1-go|golang'
```

**Step 3: email.** After the SMTP setup from Set A Q4, add **Editable Email Notification**:

- Recipients: the group's addresses, separated by commas
- Subject: `$PROJECT_NAME #$BUILD_NUMBER: $BUILD_STATUS`
- Content:

```
Status: $BUILD_STATUS
Console: ${BUILD_URL}console
Changes since last success:
${CHANGES_SINCE_LAST_SUCCESS}
```

- Triggers: **Unstable (Test Failures)** and **Failure - Any**, each sending to **Recipient List**

**Check:** run **Build Now** once, then edit a file on GitHub. A new build should start by itself. To test email, break the Dockerfile, push, then fix it.

## Set B, Q3: Two linked jobs (build, then deploy)

**What is asked:** Job A builds with a chosen branch and environment. When it succeeds, Job B starts and copies the artifact to a deployment folder.

**Concept:** this is a small CI/CD chain. *CI* builds the code and *CD* delivers it. Job A is the *upstream* job and Job B the *downstream* job.

The lab book says to pass `BUILD_ID`. Job B has its own `BUILD_ID`, so pass Job A's number as `SOURCE_BUILD_ID` and mention this in your viva.

**Job B first:** `A1-B3-deploy`

1. **This project is parameterized:** a String Parameter `SOURCE_BUILD_ID`, and a Choice Parameter `BUILD_ENV` with `development` and `staging` on separate lines.
2. **Add build step → Copy artifacts from another project**
   - Project name: `A1-B3-build`
   - Which build: **Specific build**, number `${SOURCE_BUILD_ID}`
   - Artifacts to copy: `target/*.war`
   - Tick **Flatten directories**
3. **Execute shell:**

```bash
DEST=$JENKINS_HOME/deployments/$BUILD_ENV
mkdir -p $DEST
cp vprofile-v2.war $DEST/vprofile-$SOURCE_BUILD_ID.war
ls -l $DEST
```

**Then Job A:** `A1-B3-build`

1. Parameters: String `GIT_BRANCH` (default `main`) and Choice `BUILD_ENV` (same two values).
2. **General → Permission to Copy Artifact:** `A1-B3-deploy`
3. Git: the vprofile URL, branch `*/${GIT_BRANCH}`.
4. Maven goals: `clean package`
5. **Archive the artifacts:** `target/*.war`
6. **Add post-build action → Trigger parameterized build on other projects**
   - Project: `A1-B3-deploy`
   - Trigger when: **Stable**
   - **Add Parameters → Predefined parameters:**

```
SOURCE_BUILD_ID=$BUILD_NUMBER
BUILD_ENV=$BUILD_ENV
```

**Check:** run Job A with **Build with Parameters**. Job B starts on its own and lists the WAR in the deployment folder.

## Set C, Q1: CI/CD with on-demand EC2 agents

**What is asked:** Jenkins should create EC2 machines when builds are waiting, run the builds there and remove the machines afterwards.

**Concept:** the Jenkins server is the *controller*. A machine that runs builds for it is an *agent*. Creating and removing agents with demand is *elastic scaling*.

This needs Jenkins admin rights and creates paid AWS resources. Use your own EC2 Jenkins unless the instructor says otherwise.

**AWS side**

1. **IAM:** create a user `jenkins-ec2` and an access key. `AmazonEC2FullAccess` is acceptable for a short practice, but it is broad, so delete the user afterwards. The [plugin page](https://plugins.jenkins.io/ec2) has a narrower policy.
2. **Key pair:** create one and keep the `.pem` file.
3. **Security group** `jenkins-agent-sg`: allow SSH (22) from the Jenkins server's security group.

**Jenkins side**

1. Install the **Amazon EC2** plugin.
2. **Manage Jenkins → Clouds → New cloud → Amazon EC2**
   - AWS credentials: the access key
   - Region: the same as your Jenkins server
   - SSH key: add **SSH Username with private key** (user `ubuntu`, paste the `.pem`)
   - Instance cap `2`, then **Test Connection**
3. Add an **AMI** template:
   - AMI ID: Ubuntu 24.04 for your region (copy it from the EC2 launch screen)
   - Type `t3.medium`, security group `jenkins-agent-sg`
   - Remote user `ubuntu`, remote FS root `/home/ubuntu/jenkins`
   - AMI type Unix, root command prefix `sudo`
   - Labels `ec2-agent`, usage: only jobs matching this label
   - Executors `1`, idle termination time `5` minutes
   - Host key verification: **Accept New**
   - Init script:

```bash
cloud-init status --wait
sudo apt-get update
sudo apt-get install -y openjdk-21-jdk git docker.io
# only for a throwaway practice agent
sudo chmod 666 /var/run/docker.sock
```

**Deploy job** `A1-C1-deploy` (create it first)

1. String parameter `IMAGE_TAG`. Tick **Restrict where this project can be run:** `built-in`.
2. Bind `DH_USER` and `DH_PASS`, then **Execute shell:**

```bash
docker rm -f a1-prod || true
docker run -d --name a1-prod -p 8082:80 $DH_USER/a1-web:$IMAGE_TAG
```

**CI job** `A1-C1-ci`

1. Tick **Restrict where this project can be run:** `ec2-agent`.
2. Tick **Execute concurrent builds if necessary**, and add a String parameter `RUN`.
3. Git: your `a1-web` repo. **Poll SCM:** `H/2 * * * *`
4. Bind `DH_USER` and `DH_PASS`, then **Execute shell:**

```bash
IMAGE=$DH_USER/a1-web:$BUILD_NUMBER
docker build -t $IMAGE .
docker run -d --name test $IMAGE
sleep 3
docker exec test wget -qO- http://127.0.0.1 | grep Hello
docker rm -f test
echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
docker push $IMAGE
docker logout
```

5. **Trigger parameterized build:** `A1-C1-deploy`, when stable, with `IMAGE_TAG=$BUILD_NUMBER`.

**Show the scaling:** start two builds quickly with `RUN=1` and `RUN=2`. Watch two instances appear in the EC2 console and terminate after being idle.

**Document it:** write the flow (push → agent → build and test → Docker Hub → deploy) and add screenshots of the cloud settings, both agents, console logs and the running page.

**Clean up:** terminate any leftover agents and delete the access key.

## Common errors

| What you see | Fix |
| --- | --- |
| `Couldn't find any revision to build` | The branch is still `*/master` |
| `mvn: not found` or no Maven in the list | Add Maven under Manage Jenkins → Tools |
| `release version not supported` | The job is using an older JDK; select JDK 21 |
| Docker `permission denied` | Add `jenkins` to the `docker` group and restart Jenkins |
| `port is already allocated` | Change the left number in `-p 8081:80` |
| Email not sent | Check the app password, port 465 and SSL |
| EC2 agent stays offline | Check the security group, remote user and key; read the node's log |

## Viva questions

- **What is Jenkins?** An automation server that builds, tests and delivers code.
- **Freestyle vs pipeline?** Freestyle is set up in forms; a pipeline is written as code in a Jenkinsfile.
- **Build periodically vs Poll SCM?** The first always builds on schedule; the second builds only if the code changed.
- **Failed vs unstable?** Failed means the build broke; unstable means it built but a quality check did not pass.
- **Image vs container?** An image is the package; a container is a running copy of it.
- **Why store credentials in Jenkins?** So passwords stay out of scripts and logs.

## Sources

- [Assignment project: vprofile](https://github.com/hkhcoder/vprofile-project)
- [Amazon EC2 plugin](https://plugins.jenkins.io/ec2)

The coverage script and the Go program were test-run with sample data. The Jenkins jobs themselves have not been run, so some screen labels may differ slightly in the college version.
