Absolutely! We'll approach this like you're learning DevOps and MLOps for the first time. I'll assume you have **zero practical knowledge of Ansible, Kubernetes, or their configuration**, and explain what we're doing, why we're doing it, and exactly which commands to execute.

We'll use your college lab and AWS EC2 together, just as you described.

# **Our practical environment**

**College laboratory**

**Ubuntu machine**

Browser, terminal, practical execution

**College Jenkins server**

Jenkins URL and password provided by college

**Docker**

Already installed in college lab

**AWS EC2 environment**

**EC2 Instance 1**

Ansible Controller / Kubernetes Master

**EC2 Instance 2**

Ansible Managed Node 1 / Kubernetes Worker

**EC2 Instance 3**

Ansible Managed Node 2

We'll use Ubuntu 22.04 LTS or 24.04 LTS on EC2.

**Important:** The lab book asks for three Debian-family VMs in Assignment 4 Set A, but only two managed nodes. Therefore, our first EC2 will act as the control node, and the other two as managed nodes. All three will be Ubuntu, satisfying the Debian-family requirement.

For Assignment 5, we'll reuse the first two EC2 instances as the Kubernetes master and worker. This saves money and avoids launching unnecessary machines.

# **What we'll complete**

| Assignment | Practical                                | Set |
| ---------- | ---------------------------------------- | --- |
| 4          | Ansible Variables, host_vars, group_vars | A   |
| 5          | PostgreSQL + Adminer on Kubernetes       | A   |

The workbook identifies Set A as mandatory (see the instructions on page 5). We'll complete these mandatory sets first. We'll keep the optional Sets B and C separate rather than mixing additional requirements into your practical.

# **ASSIGNMENT 4: Ansible Variable Management, Templating and Roles**

Set A – Mandatory

_Lab book: Pages 19–20._

## **1. What exactly is the assignment asking?**

There are five tasks:

1. Launch three Debian-family virtual machines.
2. Create an Ansible project containing `ansible.cfg` and an inventory file. Connect to two managed nodes.
3. Use variables to create a user and add a comment. Use the debug module to display the username and comment.
4. Create `host_vars` and define `username` and `comment` for a selected host.
5. Create `group_vars` and define `username` and `comment` for the `all` group and at least one other inventory group.

Let's understand each concept before executing it.

## **2. Understand Ansible from scratch**

Imagine you have 10 servers and want to create the same Linux user on all of them.

Without Ansible, you would:

- SSH into server 1.
- Create a user.
- SSH into server 2.
- Create the same user.
- Repeat for all 10 servers.

With Ansible, you write one configuration and execute one command. Ansible performs the task on all selected servers.

**Ansible is an automation and configuration management tool.**

[What is Ansible and How Does It Work? | igmGuru](https://images.openai.com/static-rsc-4/2r-ku5QQPfCCqrWmx2Yw0nEnAgRTFnNGq6yS-81sqt2jcBSQs0HIbvsRPeL2k-4o0O6SsQWp6O-KwpeYRXOtRGtNhY-YioGDbMDbHZJWjyRt5CWZZwuYoyG3j50wRdXhl8ciwbK1ym247V99c9kBJNM8oOjXNJVUYbloSEp0Eds?purpose=inline)

[igmguru.com](https://www.igmguru.com/blog/what-is-ansible?utm_source=chatgpt.com)

| Term         | Meaning                                          |
| ------------ | ------------------------------------------------ |
| Control Node | Machine from which Ansible commands are executed |
| Managed Node | Remote machine controlled by Ansible             |
| Inventory    | List of managed servers                          |
| Playbook     | YAML file containing automation instructions     |
| Module       | Prebuilt functionality, such as user, copy, apt  |
| Variable     | A reusable value                                 |
| host_vars    | Variables specific to one host                   |
| group_vars   | Variables shared by a group of hosts             |
| ansible.cfg  | Ansible configuration file                       |

**How does Ansible connect?**

Ansible uses SSH to connect to Linux managed nodes. It doesn't require installing Ansible on every managed node.

## **3. Launch your three EC2 instances**

[Setting Up the Ansible Lab (AWS + GCP) | by Udara Shanuka Senarath | Dec, 2025 | Medium](https://images.openai.com/static-rsc-4/26jTYoCxrhlOFkw2JW3VieqykXdw5TrO8-3JZ-2aEwTrG23QKf2PFnY8y9XGPDbOZerpXVnWC2TWEmcJqjeXB0EYWFrFcouQF2gQPAH4OqErw_-bMpWiJKe4TLlK2FP1tjAc5xod_jR61O5rN0Wu5CZ9dQUuVtHEYbDln4IJtN0?purpose=inline)

[medium.com](https://medium.com/%40udarasenarath/setting-up-the-ansible-lab-aws-gcp-bea9b50c3151?utm_source=chatgpt.com)

Open AWS Console → EC2 → Launch Instance.

Launch three instances:

| Setting  | EC2-1              | EC2-2             | EC2-3             |
| -------- | ------------------ | ----------------- | ----------------- |
| Name     | ansible-controller | ansible-node1     | ansible-node2     |
| OS       | Ubuntu 22.04       | Ubuntu 22.04      | Ubuntu 22.04      |
| Type     | t2.micro/t3.micro  | t2.micro/t3.micro | t2.micro/t3.micro |
| Key pair | Same key           | Same key          | Same key          |

Use a key pair you can access from your computer.

Security group:

- SSH port 22: allow your current public IP for administration.
- Also allow SSH from the controller's private IP/security group to both managed nodes.
- Do not expose SSH to everyone (`0.0.0.0/0`) unnecessarily.

For now, we need:

- Public IP of controller.
- Private IP of node 1.
- Private IP of node 2.
- Your `.pem` key file.

Keep these three instances running during Assignment 4. You can stop them when you're finished to reduce charges, subject to your practical schedule.

## **4. Connect to your EC2 controller**

From your college Ubuntu terminal, navigate to the folder containing your downloaded key.

```
chmod 400 ansible-key.pem
```

Connect:

```
ssh -i ansible-key.pem ubuntu@CONTROLLER_PUBLIC_IP
```

Replace `CONTROLLER_PUBLIC_IP` with your actual EC2 public IP.

You should now see something similar to:

```
ubuntu@ip-172-31-xx-xx:~$
```

Congratulations! You're inside your EC2 controller.

## **5. Install Ansible on the controller**

Execute these commands one by one:

```
sudo apt update
```

This updates the package information.

```
sudo apt install ansible -y
```

This installs Ansible.

Verify:

```
ansible --version
```

You should see Ansible's version and configuration information.

We don't need to install Ansible on node 1 or node 2.

## **6. Configure SSH access to managed nodes**

Ansible needs SSH access to both managed nodes.

First, copy your private key to the controller.

From your college Ubuntu machine, open another terminal (not the existing SSH session):

```
scp -i ansible-key.pem ansible-key.pem ubuntu@CONTROLLER_PUBLIC_IP:/home/ubuntu/
```

Now return to your controller SSH terminal:

```
chmod 400 ~/ansible-key.pem
```

Test node 1:

```
ssh -i ~/ansible-key.pem ubuntu@NODE1_PRIVATE_IP
```

Type `yes` if asked to trust the host.

Exit:

```
exit
```

Test node 2:

```
ssh -i ~/ansible-key.pem ubuntu@NODE2_PRIVATE_IP
```

Exit again:

```
exit
```

Expected result

You should be able to SSH from your controller into both managed nodes.

**Important:** Use private IPs for communication between EC2 instances in the same VPC. Make sure their security groups permit that communication.

## **7. Create the Ansible project folder**

Now we start the actual assignment.

On your controller:

```
mkdir ansible-assignment4
cd ansible-assignment4
```

Create the following structure:

```
ansible-assignment4/
│
├── ansible.cfg
├── inventory
│
├── host_vars/
│   └── node1.yml
│
└── group_vars/
    ├── all.yml
    └── webservers.yml
```

We'll create these files one by one.

## **8. Create ansible.cfg**

What is `ansible.cfg`?

It is the configuration file that tells Ansible which inventory file and SSH settings to use by default.

Create it:

```
nano ansible.cfg
```

Paste:

```
[defaults]
inventory = ./inventory
remote_user = ubuntu
private_key_file = ~/ansible-key.pem
host_key_checking = False
```

Save using:

- Ctrl + O
- Enter
- Ctrl + X

Explanation:

| Configuration     | Meaning                                   |
| ----------------- | ----------------------------------------- |
| inventory         | Location of server list                   |
| remote_user       | SSH username                              |
| private_key_file  | SSH private key                           |
| host_key_checking | Disables first-time SSH host confirmation |

For an actual production setup, host-key checking should remain enabled. We're disabling it here to simplify this lab.

## **9. Create the inventory file**

Inventory means the list of servers Ansible should manage.

```
nano inventory
```

Paste this, replacing the IP addresses:

```
[webservers]
node1 ansible_host=NODE1_PRIVATE_IP

[databases]
node2 ansible_host=NODE2_PRIVATE_IP
```

Here:

- `webservers` is a group.
- `databases` is another group.
- `node1` is the first managed machine.
- `node2` is the second managed machine.

We created two groups because later we need to demonstrate group variables.

## **10. Test the Ansible connection**

First:

```
ansible all -m ping
```

What does this mean?

| Part    | Meaning                    |
| ------- | -------------------------- |
| ansible | Run Ansible                |
| all     | Target all inventory hosts |
| -m      | Specify a module           |
| ping    | Test connectivity          |

Expected output:

```
node1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

node2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Connection established

If you receive `pong` from both nodes, your Ansible configuration is working.

## **11. Task 3 – Create a user using variables and debug module**

Now we reach the actual variable-management part.

### **First understand variables**

Suppose you want to create a Linux user named `chitra`.

Instead of hardcoding that name everywhere, you define:

```
username: chitra
comment: MLOps Practical User
```

Then Ansible can reuse these values.

### **Create your first playbook**

```
nano user.yml
```

Paste:

```
---
- name: Create user using variables
  hosts: all
  become: yes

  vars:
    username: chitra
    comment: MLOps Practical User

  tasks:
    - name: Create Linux user
      ansible.builtin.user:
        name: "{{ username }}"
        comment: "{{ comment }}"
        state: present

    - name: Display user details
      ansible.builtin.debug:
        msg: "Created user {{ username }} with comment {{ comment }}"
```

Save it.

### **Understand the code**

| Code                    | Purpose                         |
| ----------------------- | ------------------------------- |
| `---`                   | YAML document starts            |
| `hosts: all`            | Run on both nodes               |
| `become: yes`           | Use sudo privileges             |
| `vars:`                 | Define variables                |
| `username`              | Name of the Linux user          |
| `comment`               | Description of the user         |
| `ansible.builtin.user`  | Creates or manages a Linux user |
| `state: present`        | Ensures the user exists         |
| `ansible.builtin.debug` | Prints information              |

Notice this syntax:

```
name: "{{ username }}"
```

This is Jinja2 variable substitution. Ansible replaces `{{ username }}` with the actual value of the variable.

### **Execute the playbook**

```
ansible-playbook user.yml
```

Expected result:

- User `chitra` created on node 1.
- User `chitra` created on node 2.
- Username and comment displayed in the output.

Verify:

```
ansible all -m command -a "id chitra" -b
```

You should see the user details for both nodes.

## **12. Task 4 – Create host_vars**

Now let's understand an important concept.

**What is host_vars?**

Sometimes, different servers need different configurations.

For example:

| Server | Username | Comment                  |
| ------ | -------- | ------------------------ |
| node1  | webadmin | Web server administrator |
| node2  | dbadmin  | Database administrator   |

Instead of writing separate playbooks, we can define variables for each host.

Ansible automatically loads variables from `host_vars` when the filename matches the inventory hostname.

### **Create the directory**

```
mkdir host_vars
```

Create the file:

```
nano host_vars/node1.yml
```

Paste:

```
---
username: webadmin
comment: Web Server Administrator
```

Save.

### **Create a playbook to use these variables**

```
nano host-user.yml
```

Paste:

```
---
- name: Create host-specific user
  hosts: all
  become: yes

  tasks:
    - name: Create user
      ansible.builtin.user:
        name: "{{ username }}"
        comment: "{{ comment }}"
        state: present

    - name: Display user details
      ansible.builtin.debug:
        msg: "User: {{ username }}, Comment: {{ comment }}"
```

Execute:

```
ansible-playbook host-user.yml
```

What happens?

- `node1` gets `webadmin`.
- `node2` does not have its own host_vars file, so it falls back to the `all` group variables if available.

At this stage, if you have not yet created `group_vars/all.yml`, node2 will have undefined variables. We'll create that in the next step, then rerun the playbook.

## **13. Task 5 – Create group_vars**

**What is group_vars?**

Instead of defining variables separately for every machine, we can define variables for an entire group.

For example:

- All servers have a common project name.
- Web servers have a particular administrator account.
- Database servers have a different administrator account.

Ansible automatically loads variables from the `group_vars` directory.

### **Create the directory**

```
mkdir -p group_vars
```

### **A. Create group_vars/all.yml**

```
nano group_vars/all.yml
```

Paste:

```
---
username: commonuser
comment: Common MLOps User
```

This is applicable to all inventory hosts.

### **B. Create group_vars/webservers.yml**

```
nano group_vars/webservers.yml
```

Paste:

```
---
username: webadmin
comment: Web Server Administrator
```

This applies only to the `webservers` group.

### **C. Create group_vars/databases.yml**

```
nano group_vars/databases.yml
```

Paste:

```
---
username: dbadmin
comment: Database Administrator
```

This applies only to the `databases` group.

### **D. Execute the playbook again**

```
ansible-playbook host-user.yml
```

Now:

| Server | Variable source          | Username |
| ------ | ------------------------ | -------- |
| node1  | host_vars/node1.yml      | webadmin |
| node2  | group_vars/databases.yml | dbadmin  |

The `host_vars` and more specific group variables override the `all` group variables.

Verify:

```
ansible all -m command -a "id webadmin" -b
```

This command will succeed on node1, but node2 won't have `webadmin`.

Instead, verify separately:

```
ansible node1 -m command -a "id webadmin" -b
```

```
ansible node2 -m command -a "id dbadmin" -b
```

Assignment 4 – Set A completed

## **14. Final folder structure**

Your project should now look like this:

```
ansible-assignment4/
│
├── ansible.cfg
├── inventory
├── user.yml
├── host-user.yml
│
├── host_vars/
│   └── node1.yml
│
└── group_vars/
    ├── all.yml
    ├── webservers.yml
    └── databases.yml
```

## **15. Important commands to remember**

| Command                          | Purpose                    |
| -------------------------------- | -------------------------- |
| `ansible --version`              | Check Ansible              |
| `ansible all -m ping`            | Test connections           |
| `ansible-inventory --list`       | Display inventory          |
| `ansible-playbook user.yml`      | Run playbook               |
| `ansible-playbook host-user.yml` | Run host-specific playbook |
| `ansible all -m setup`           | Collect system information |

## **16. Assignment 4 Viva Questions**

1. What is Ansible?
2. What is the difference between a control node and a managed node?
3. What is an Ansible inventory?
4. What is the purpose of `ansible.cfg`?
5. What is the difference between `host_vars` and `group_vars`?
6. What is the purpose of the debug module?
7. What is Jinja2?
8. What does `become: yes` mean?
9. What is the purpose of `state: present`?
10. Does Ansible require an agent on managed nodes?

# **ASSIGNMENT 5: Kubernetes Deployment Practical**

Set A – Mandatory

_Lab book: Page 21._

## **1. What exactly is the assignment asking?**

Your lab book says:

> Deploy PostgreSQL Database with Adminer on Kubernetes cluster having one master and one worker node.

There are three things we need to understand:

1. Kubernetes cluster
2. PostgreSQL database
3. Adminer web interface

Let's understand them individually.

## **2. Understand Kubernetes from scratch**

Imagine you have a web application that needs to run inside Docker containers.

You can start containers manually using Docker, but what happens if:

- A container crashes?
- You want to run multiple copies?
- You want to manage containers across multiple machines?
- You want to expose an application to users?

This is where Kubernetes comes in.

**Kubernetes (K8s) is a container orchestration platform.**

It manages containers, deployments, networking, scaling and recovery.

[The Kubernetes architecture​ simplified](https://images.openai.com/static-rsc-4/veT2X82uokBUJM66XJXEGldoXN_PQYVYfGxsaiLzUjQGvoh9lHuD0jqCIIqClCSzB7JLqQ8DtjKaU1gd3kuGmtNZkrXKzBrDa7vm9noR2tjDs2M8SPi_-9PHqsumfg7MjpimQ6oz_EKwvmA54lrrXoTM9VbkS7Ro43l56z82Idc?purpose=inline)

[educative.io](https://www.educative.io/edpresso/the-kubernetes-architecture-simplified?utm_source=chatgpt.com)

### **Important Kubernetes terminology**

| Term                   | Simple meaning                          |
| ---------------------- | --------------------------------------- |
| Cluster                | Collection of Kubernetes machines       |
| Master / Control Plane | Controls the cluster                    |
| Worker Node            | Runs application containers             |
| Pod                    | Smallest deployable Kubernetes unit     |
| Deployment             | Manages Pods and their replicas         |
| Service                | Provides network access to Pods         |
| Namespace              | Logical separation of resources         |
| ConfigMap              | Stores non-sensitive configuration      |
| Secret                 | Stores sensitive configuration          |
| kubectl                | Command-line tool to control Kubernetes |

### **What are PostgreSQL and Adminer?**

[PostgreSQL | AIQ Integrations](https://images.openai.com/static-rsc-4/EHiLhEq6sahKKDTIRbaG1I4NLRieLf8_FEyfGa8wAekLqHDDR7FULJX8VBkXH_YnAYmuOkyFPUi0TvCWw8wgjT4t5PhiNq_c_DVwhsPU4wNroAjNC6zpyieUkTmIgDPyTpWyHc6Un40cqeCpur1X1qqQGJTp6UNfFjMir-cWVNw?purpose=inline)

**PostgreSQL**

An open-source relational database used to store data.

[Set up a PostgreSQL database with Docker - Tinz Twins Hub](https://images.openai.com/static-rsc-4/2kEXH869IhtTBtSoGSybirjoG7_UOozi3mXVzxNcok5jSXrGBAC1dWk7jKLCSZp72QylVcNnPPAa7X3NHopeAw6KSZfQRCrMRsswK-PxNftgEF_kmAA_YXQq0Pn9tGig0vtnFyZbTDv6_aUP4YLX9mOMN9Z2TjaTfjseYQi7sCM?purpose=inline)

**Adminer**

A browser-based tool to manage databases through a graphical interface.

Our architecture will look like this:

**Kubernetes Master Node**

EC2 Instance 1 – Control Plane

API Server · Scheduler · Controller Manager

**Kubernetes Worker Node**

EC2 Instance 2

**PostgreSQL Pod**

**Adminer Pod**

PostgreSQL: internal Service · Adminer: NodePort Service

**Your Browser**

http\://WORKER_PUBLIC_IP:30080

## **3. Important: EC2 requirements**

Kubernetes requires more resources than a basic Ansible practical.

The official Kubernetes documentation recommends at least 2 GB RAM per machine and 2 CPUs for control-plane machines.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io&sz=32)

Kubernetes+1

I recommend:

| Setting       | Master       | Worker       |
| ------------- | ------------ | ------------ |
| Instance type | t3.medium    | t3.medium    |
| vCPU          | 2            | 2            |
| RAM           | 4 GB         | 4 GB         |
| OS            | Ubuntu 22.04 | Ubuntu 22.04 |
| Disk          | 20 GB        | 20 GB        |

A small `t2.micro` or `t3.micro` may not be sufficient.

**Cost warning:** These instances can incur AWS charges. Use them only while practising and stop or terminate them when finished. Check your AWS Free Tier eligibility and regional pricing first.

## **4. Configure AWS Security Groups**

We need communication between the two Kubernetes machines.

Open EC2 → Security Groups → Inbound Rules.

Add the following rules, restricting the source to the other cluster instance's security group wherever possible.

| Port        | Protocol | Purpose               |
| ----------- | -------- | --------------------- |
| 22          | TCP      | SSH                   |
| 6443        | TCP      | Kubernetes API server |
| 2379–2380   | TCP      | etcd communication    |
| 10250       | TCP      | Kubelet API           |
| 10257       | TCP      | Controller manager    |
| 10259       | TCP      | Scheduler             |
| 8472        | UDP      | Flannel networking    |
| 30000–32767 | TCP      | NodePort services     |

For the lab:

- Kubernetes control-plane ports should be accessible only within your cluster.
- Flannel UDP 8472 should be accessible between the cluster nodes.
- NodePort 30000–32767 should be accessible from your own public IP.
- SSH should be restricted to your IP.

Do not expose etcd or Kubernetes administration ports to the entire internet.

## **5. Connect to both EC2 machines**

Connect to master:

```
ssh -i ansible-key.pem ubuntu@MASTER_PUBLIC_IP
```

Open another terminal and connect to worker:

```
ssh -i ansible-key.pem ubuntu@WORKER_PUBLIC_IP
```

Keep both terminal sessions available.

From now on, I'll mark commands with:

- **MASTER:** Execute only on master.
- **WORKER:** Execute only on worker.
- **BOTH:** Execute on both machines.

## **6. Step 1 – Prepare both Ubuntu machines**

First, we need to prepare Linux for Kubernetes.

### **Execute on BOTH machines**

```
sudo apt update
sudo apt upgrade -y
```

Install required packages:

```
sudo apt install -y curl wget gpg apt-transport-https ca-certificates
```

### **Disable swap**

Kubernetes requires swap to be disabled for this standard kubeadm setup.

```
sudo swapoff -a
```

Make it persistent:

```
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

Verify:

```
free -h
```

The Swap row should show zero usage/total.

### **Enable required kernel modules**

```
sudo modprobe overlay
sudo modprobe br_netfilter
```

Make them persistent:

```
sudo tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

Configure networking:

```
sudo tee /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply:

```
sudo sysctl --system
```

Why are we doing this?

Kubernetes needs Linux networking and packet forwarding to allow containers to communicate across machines.

## **7. Step 2 – Install containerd on both machines**

Here's something important.

You already know Docker from your previous practicals.

But Kubernetes does not directly use Docker Engine as its container runtime anymore. It uses a CRI-compatible runtime, such as containerd.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io&sz=32)

Kubernetes+1

Containerd is responsible for running the containers inside Kubernetes.

### **Execute on BOTH machines**

```
sudo apt install -y containerd
```

Create the configuration directory:

```
sudo mkdir -p /etc/containerd
```

Generate the default configuration:

```
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Now we need to configure the systemd cgroup driver.

Open:

```
sudo nano /etc/containerd/config.toml
```

Find:

```
SystemdCgroup = false
```

Change it to:

```
SystemdCgroup = true
```

Save the file.

Restart containerd:

```
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Verify:

```
sudo systemctl status containerd
```

Expected:

```
Active: active (running)
```

Container runtime ready

## **8. Step 3 – Install Kubernetes components**

We need three tools:

| Tool    | Purpose                             |
| ------- | ----------------------------------- |
| kubeadm | Creates and initializes the cluster |
| kubelet | Runs on every node and manages Pods |
| kubectl | Allows us to control Kubernetes     |

We'll use the official Kubernetes v1.37 package repository. Kubernetes uses version-specific package repositories, so don't use the old deprecated `apt.kubernetes.io` repository.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io&sz=32)

Kubernetes+1

### **Execute on BOTH machines**

Create the keyring directory:

```
sudo mkdir -p -m 755 /etc/apt/keyrings
```

Download the signing key:

```
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the repository:

```
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.37/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Update packages:

```
sudo apt update
```

Install:

```
sudo apt install -y kubelet kubeadm kubectl
```

Prevent automatic upgrades:

```
sudo apt-mark hold kubelet kubeadm kubectl
```

Enable kubelet:

```
sudo systemctl enable --now kubelet
```

Verify:

```
kubeadm version
kubectl version --client
```

Do not worry if kubelet restarts before cluster initialization. That is expected while it waits for kubeadm configuration.

## **9. Step 4 – Initialize the Kubernetes master**

MASTER only

Now we create the actual Kubernetes cluster.

Run:

```
sudo kubeadm init --apiserver-advertise-address=MASTER_PRIVATE_IP --pod-network-cidr=10.244.0.0/16
```

Replace `MASTER_PRIVATE_IP` with the actual private IP of your master EC2.

For example:

```
sudo kubeadm init --apiserver-advertise-address=172.31.10.100 --pod-network-cidr=10.244.0.0/16
```

What is happening?

- `kubeadm init` initializes Kubernetes.
- `--apiserver-advertise-address` tells other machines which IP to use to reach the API server.
- `--pod-network-cidr` reserves the network range for Kubernetes Pods.

Wait. It can take several minutes.

If successful, you'll see:

```
Your Kubernetes control-plane has initialized successfully!
```

Master initialized

### **Configure kubectl**

The initialization process will show three commands. Execute them on MASTER:

```
mkdir -p $HOME/.kube
```

```
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

```
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Now test:

```
kubectl get nodes
```

You should see your master node.

It might show `NotReady` at this stage. That's because we haven't installed the network plugin yet.

### **Save the worker join command**

At the end of `kubeadm init`, Kubernetes provides a command similar to:

```
sudo kubeadm join MASTER_PRIVATE_IP:6443 --token TOKEN --discovery-token-ca-cert-hash sha256:HASH
```

**Copy your actual command and keep it private.** Do not use the example token above.

If you lose it, generate another on MASTER:

```
kubeadm token create --print-join-command
```

## **10. Step 5 – Install the Pod networking plugin**

Kubernetes needs a networking plugin so Pods running on different nodes can communicate.

We will use **Flannel**.

[Tracing pod to pod network traffic in Kubernetes - The Ops Community ⚙️](https://images.openai.com/static-rsc-4/sa6NF5l38JVmneRffno_AH-5TF8fNdj8IK8k9VqYI8YgFV5l6XdhPdbBMu-26fvuSg9y2uXcrTHJsyJQviGdJbVOZUEsK9DN6gk6g37ZmerGSGJY4AZj3Z3KomG523XaQOxKMMJIzyXZ_94YoZy2YpXKjXwWwbpZHbUO2fDdhj4?purpose=inline)

[community.ops.io](https://community.ops.io/danielepolencic/tracing-pod-to-pod-network-traffic-in-kubernetes-2g24?utm_source=chatgpt.com)

Execute on MASTER:

```
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

Wait a few minutes.

Check:

```
kubectl get pods -n kube-flannel
```

Flannel Pods should eventually show `Running`.

Also:

```
kubectl get pods -n kube-system
```

CoreDNS should eventually become `Running`.

## **11. Step 6 – Join the worker node**

WORKER only

Go to your worker terminal.

Paste the actual join command generated by the master.

Example format:

```
sudo kubeadm join MASTER_PRIVATE_IP:6443 --token YOUR_TOKEN --discovery-token-ca-cert-hash sha256:YOUR_HASH
```

Wait for the process to finish.

Expected:

```
This node has joined the cluster
```

Worker joined

### **Verify the cluster**

Return to MASTER:

```
kubectl get nodes -o wide
```

Expected structure:

```
NAME           STATUS   ROLES
master-node    Ready    control-plane
worker-node   Ready    <none>
```

Both machines should eventually show `Ready`.

If they show `NotReady`, don't proceed with deployment. First check:

```
kubectl get pods -A
```

and:

```
sudo systemctl status containerd
```

Also verify the Flannel networking and AWS security group rules.

**Your Kubernetes cluster is now ready!**

[image](https://www.google.com/s2/favicons?domain=https://kubernetes.io&sz=32)

Kubernetes+1

## **12. Step 7 – Deploy PostgreSQL database**

Now the actual assignment starts!

We have a working Kubernetes cluster. Let's deploy PostgreSQL.

### **First, understand Deployment and Pod**

When we want to run PostgreSQL in Kubernetes, we don't manually start a Docker container.

Instead, we create a Deployment.

A Deployment tells Kubernetes:

> I want one PostgreSQL instance running. If it crashes, create another one.

Kubernetes creates and manages the Pod for us.

### **Create a PostgreSQL password Secret**

On MASTER:

```
kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_PASSWORD='College@12345'
```

This creates a Kubernetes Secret.

Why?

We shouldn't write database passwords directly inside our Deployment YAML.

For this practical, the password is just an example. Use your own lab password and don't reuse an important personal password.

Verify:

```
kubectl get secrets
```

Expected:

```
NAME              TYPE
postgres-secret   Opaque
```

### **Create the PostgreSQL Deployment and Service**

Create a project directory:

```
mkdir k8s-assignment5
cd k8s-assignment5
```

Create the YAML file:

```
nano postgres.yaml
```

Paste:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1

  selector:
    matchLabels:
      app: postgres

  template:
    metadata:
      labels:
        app: postgres

    spec:
      containers:
        - name: postgres
          image: postgres:16

          ports:
            - containerPort: 5432

          env:
            - name: POSTGRES_DB
              value: college

            - name: POSTGRES_USER
              value: admin

            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: postgres-secret
                  key: POSTGRES_PASSWORD

          readinessProbe:
            exec:
              command:
                - pg_isready
                - -U
                - admin
                - -d
                - college
            initialDelaySeconds: 10
            periodSeconds: 5

          volumeMounts:
            - name: postgres-storage
              mountPath: /var/lib/postgresql/data

      volumes:
        - name: postgres-storage
          emptyDir: {}

---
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

Save the file.

### **Understand this YAML**

| Configuration         | Meaning                             |
| --------------------- | ----------------------------------- |
| `apiVersion: apps/v1` | Deployment API version              |
| `kind: Deployment`    | Creates a Deployment                |
| `replicas: 1`         | Maintain one PostgreSQL Pod         |
| `image: postgres:16`  | PostgreSQL Docker image             |
| `containerPort: 5432` | PostgreSQL port                     |
| `POSTGRES_DB`         | Database name                       |
| `POSTGRES_USER`       | Database username                   |
| `secretKeyRef`        | Retrieves password from Secret      |
| `volumeMounts`        | Mounts storage inside the container |
| `emptyDir`            | Temporary Pod-associated storage    |
| `kind: Service`       | Creates network access              |
| `ClusterIP`           | Internal cluster access only        |

**One important limitation:** `emptyDir` is temporary storage. If the Pod is replaced, its database files are lost. This is acceptable for our basic demonstration, but production databases should use persistent volumes.

### **Deploy PostgreSQL**

Run:

```
kubectl apply -f postgres.yaml
```

Expected:

```
deployment.apps/postgres created
service/postgres created
```

Check:

```
kubectl get deployments
```

```
kubectl get pods
```

```
kubectl get services
```

Expected structure:

```
NAME       TYPE        CLUSTER-IP
postgres   ClusterIP   10.x.x.x
```

Wait until the PostgreSQL Pod shows:

```
STATUS: Running
READY: 1/1
```

### **Check PostgreSQL logs**

```
kubectl logs deployment/postgres
```

You should find a message indicating PostgreSQL is ready to accept connections.

PostgreSQL deployed

## **13. Step 8 – Deploy Adminer**

Now we need Adminer.

Adminer provides a graphical interface to interact with PostgreSQL.

Instead of typing SQL commands in the terminal, we can open a browser and manage the database.

### **Create adminer.yaml**

```
nano adminer.yaml
```

Paste:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adminer

spec:
  replicas: 1

  selector:
    matchLabels:
      app: adminer

  template:
    metadata:
      labels:
        app: adminer

    spec:
      containers:
        - name: adminer
          image: adminer:latest

          ports:
            - containerPort: 8080

          env:
            - name: ADMINER_DEFAULT_SERVER
              value: postgres

---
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

### **Understand this YAML**

| Configuration            | Meaning                                  |
| ------------------------ | ---------------------------------------- |
| `kind: Deployment`       | Creates Adminer Deployment               |
| `replicas: 1`            | One Adminer Pod                          |
| `image: adminer:latest`  | Downloads Adminer image                  |
| `containerPort: 8080`    | Adminer runs on port 8080                |
| `ADMINER_DEFAULT_SERVER` | Default PostgreSQL hostname              |
| `nodePort: 30080`        | Exposes Adminer outside the cluster      |
| `type: NodePort`         | Exposes the application on a node's port |

Notice:

```
value: postgres
```

Why did we use `postgres`?

Because we created a Kubernetes Service named `postgres`.

Kubernetes provides internal DNS, so Adminer can connect to PostgreSQL using the service name.

### **Deploy Adminer**

```
kubectl apply -f adminer.yaml
```

Expected:

```
deployment.apps/adminer created
service/adminer created
```

Check:

```
kubectl get pods
```

```
kubectl get services
```

Expected services:

| Name     | Type      | Port       |
| -------- | --------- | ---------- |
| postgres | ClusterIP | 5432       |
| adminer  | NodePort  | 8080:30080 |

Wait until both Pods show `Running` and `1/1` ready.

## **14. Step 9 – Access Adminer in your browser**

Final practical demonstration

Open your AWS EC2 dashboard.

Copy the **Worker EC2 Public IPv4 address**.

Open your browser:

```
http://WORKER_PUBLIC_IP:30080
```

For example:

```
http://13.200.XX.XX:30080
```

You should see the Adminer login screen.

[Analyzing 13F SEC Filings and Buy/Sell Activities of Institutional Investment Managers using Python | by Dr J | Medium](https://images.openai.com/static-rsc-4/ZHHp73glJiGpkKxlKwYyi42-85nyLkW0Km4T6sI17l5Hjalc-zU_PLeUE6H9RTPt5efttOJihnfeA_0UFzY2x-6GaNiByJm4S9JrPl2HzzAp0iY7Uy18OnaXzKiWrgK3xPNh12LBtpWClh5R-7_-dqUslcCzymZF5SZc0uTxOOk?purpose=inline)

[medium.com](https://medium.com/%40jan_5421/analyzing-13f-sec-filings-and-buy-sell-activities-of-institutional-investment-managers-using-python-8bba3dfafd7d?utm_source=chatgpt.com)

Enter these credentials:

| Field    | Value                |
| -------- | -------------------- |
| System   | PostgreSQL           |
| Server   | postgres             |
| Username | admin                |
| Password | Your Secret password |
| Database | college              |

Click **Login**.

You should now be inside the PostgreSQL database.

Database connection successful

## **15. Step 10 – Verify that everything works**

Let's perform one final verification.

On MASTER:

### **Check nodes**

```
kubectl get nodes
```

Both master and worker should be `Ready`.

### **Check all Pods**

```
kubectl get pods -o wide
```

Expected:

```
NAME                        READY   STATUS
postgres-xxxxxxxxxx-xxxxx   1/1     Running
adminer-xxxxxxxxxx-xxxxx    1/1     Running
```

### **Check services**

```
kubectl get svc
```

Expected:

```
NAME       TYPE        PORT(S)
postgres   ClusterIP   5432/TCP
adminer    NodePort    8080:30080/TCP
```

### **Check the deployment**

```
kubectl get deployments
```

Expected:

```
NAME       READY
postgres   1/1
adminer    1/1
```

### **Test database connectivity**

Execute:

```
kubectl exec deployment/postgres -- \
  psql -U admin -d college -c "SELECT version();"
```

This executes an SQL command inside the PostgreSQL container.

If PostgreSQL responds with its version, your database is working.

You can also log into Adminer and execute:

```
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(100)
);

INSERT INTO students (name, course)
VALUES ('Chitra', 'MSc Computer Science');

SELECT * FROM students;
```

You should see your inserted record.

Assignment 5 – Set A completed

## **16. Troubleshooting – Common errors**

These are important because practical exams rarely go perfectly on the first attempt.

| Problem                     | What to check                          |
| --------------------------- | -------------------------------------- |
| Node shows NotReady         | Flannel and containerd                 |
| Worker cannot join          | Port 6443 and security group           |
| Connection timeout          | Private IP and VPC connectivity        |
| ImagePullBackOff            | Internet access and image availability |
| Adminer website unavailable | NodePort security rule and Adminer Pod |
| PostgreSQL not ready        | Pod logs and Secret                    |
| `kubectl` permission error  | kubeconfig setup                       |

Useful commands:

**Describe a Pod:**

```
kubectl describe pod POD_NAME
```

**View Pod logs:**

```
kubectl logs POD_NAME
```

**View all resources:**

```
kubectl get all
```

**Delete a Deployment:**

```
kubectl delete deployment postgres
```

**Delete a Service:**

```
kubectl delete service postgres
```

**Delete all resources from our YAML files:**

```
kubectl delete -f adminer.yaml
kubectl delete -f postgres.yaml
```

**Delete the password Secret:**

```
kubectl delete secret postgres-secret
```

## **17. Assignment 5 Viva Questions**

1. What is Kubernetes?
2. What is the difference between a master node and a worker node?
3. What is a Pod?
4. What is a Kubernetes Deployment?
5. What is the purpose of kubectl?
6. What is the difference between ClusterIP and NodePort?
7. What is a Kubernetes Secret?
8. What is the purpose of containerd?
9. What is kubeadm?
10. Why do we need a networking plugin such as Flannel?
11. What is the purpose of a Kubernetes Service?
12. What is the difference between Docker and Kubernetes?

# **18. What to write in your practical journal**

Here are short write-ups you can use in your lab book.

**Assignment 4 – Aim**

To demonstrate Ansible variable management using playbooks, host-specific variables and group-specific variables, and to automate Linux user creation on managed nodes.

**Assignment 4 – Result**

Successfully configured Ansible on an Ubuntu control node, established SSH connectivity with two managed nodes, created users using variables, and demonstrated host_vars and group_vars.

**Assignment 5 – Aim**

To deploy a PostgreSQL database and Adminer application on a Kubernetes cluster consisting of one master node and one worker node.

**Assignment 5 – Result**

Successfully configured a Kubernetes cluster using kubeadm, deployed PostgreSQL and Adminer using Kubernetes Deployments and Services, and accessed the database through the Adminer web interface.

# **19. Important differences to remember for your practical exam**

| Ansible                        | Kubernetes                       |
| ------------------------------ | -------------------------------- |
| Automates server configuration | Orchestrates containers          |
| Uses inventory                 | Uses cluster nodes               |
| Uses playbooks                 | Uses YAML manifests              |
| Uses SSH                       | Uses Kubernetes API              |
| Uses modules                   | Uses Pods, Deployments, Services |
| host_vars                      | Host-specific configuration      |
| group_vars                     | Group-specific configuration     |

# **20. Your practical preparation checklist**

**Practical completion tracker**

0/20 completed

**Assignment 4**

Launch three Ubuntu EC2 instances

Install Ansible on controller

Configure SSH connectivity

Create ansible.cfg and inventory

Run Ansible ping

Create user using variables and debug

Configure host_vars

Configure group_vars

Verify users on both nodes

**Assignment 5**

Launch/configure two suitable EC2 instances

Install containerd on both nodes

Install kubeadm, kubelet and kubectl

Initialize Kubernetes master

Install Flannel networking

Join worker node

Verify both nodes are Ready

Deploy PostgreSQL

Deploy Adminer

Access Adminer through browser

Verify database connectivity

Reset checklist

## **A few important things before your college practical**

1. You do not need Jenkins for Assignments 4 and 5. These two practicals are based on Ansible and Kubernetes.
2. You can perform both assignments from your EC2 instances using SSH.
3. Assignment 4 Set A uses three machines; Assignment 5 Set A uses two.
4. Assignment 4 Set B introduces Jinja2 templates, while Set C introduces Ansible roles. These are additional sets in your workbook, not covered by the mandatory Set A walkthrough above.
5. Assignment 5 Set B and C introduce Go API and frontend integration, respectively. We haven't included those additional requirements here.

**Official documentation for reference:**

- [Kubernetes installation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/?utm_source=chatgpt.com)
- [Creating a Kubernetes cluster](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/?utm_source=chatgpt.com)
- [Kubernetes container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/?utm_source=chatgpt.com)

**My recommendation:** Before going to college, perform these two assignments at least once on EC2. Don't simply copy commands. Understand what each command does, especially `ansible-playbook`, `host_vars`, `group_vars`, `kubeadm init`, `kubectl apply`, and Kubernetes Services.

One final thing: In Assignment 5, keep in mind that our PostgreSQL example uses temporary storage. It is for the basic lab demonstration, not production deployment.

The relevant workbook requirements are Assignment 4 on pages 19–20 and Assignment 5 on page 21.&#x20;

Automation MLOPS LABBOOK(1).pdf

When you're ready, we can also do **Assignment 4 Set B and Set C**, covering Jinja2 templating, NGINX configuration, and building reusable Ansible roles.
