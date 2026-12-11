# Assignment 3: Ansible playbooks, step by step

Dec 11, 2026 · @CS

## Before you start

Ansible lets you set up many servers by running commands on just one. All of Assignment 3 is done on EC2, not Jenkins.

**Words you need**

- *Control node:* the machine where Ansible is installed and where you type
- *Managed node:* a server that Ansible configures over SSH; it needs no Ansible installed
- *Inventory:* the list of managed nodes
- *Module:* a ready-made action, such as installing a package
- *Ad-hoc command:* a one-line, one-off action
- *Playbook:* a YAML file of tasks you can run again and again
- *Idempotent:* running it again changes nothing if all is already correct

**Set up the control node**

1. Launch an Ubuntu 24.04 instance named `control` (`t3.micro` is enough). Security group `control-sg`: SSH (22) from your IP.
2. Create a second security group `node-sg`: SSH (22) from `control-sg`, and HTTP (80) from your IP.
3. Use one key pair, `ansible.pem`, for the control node and all managed nodes.
4. From your laptop, copy the key to the control node:

```bash
scp -i ansible.pem ansible.pem ubuntu@CONTROL_PUBLIC_IP:~/
```

5. Log in to the control node and install Ansible:

```bash
ssh -i ansible.pem ubuntu@CONTROL_PUBLIC_IP
mkdir -p ~/.ssh
mv ~/ansible.pem ~/.ssh/
chmod 400 ~/.ssh/ansible.pem
sudo apt update
sudo apt install -y ansible
ansible --version
```

To create a file, type `nano filename`, paste, press `Ctrl+O`, `Enter`, then `Ctrl+X`. YAML is strict about spaces, so keep the indentation exactly and never use tabs.

## Set A, Q1: Launch two managed nodes

**What is asked:** one Debian-family server and one Red Hat-family server.

**Concept:** the two families install software differently. Debian and Ubuntu use `apt`; Red Hat uses `dnf` (older name `yum`).

**Steps:** launch both with key `ansible.pem` and security group `node-sg`.

| Name | Image | Login user |
| --- | --- | --- |
| `node-deb` | Ubuntu 24.04 | `ubuntu` |
| `node-rhel` | Red Hat Enterprise Linux 9 | `ec2-user` |

Note each node's **private IP**. RHEL can cost more than Ubuntu, so terminate it when done.

## Set A, Q2: Project folder and connection test

**What is asked:** create `ansible.cfg` and an inventory, then prove Ansible can reach both nodes.

**Concept:** `ansible.cfg` holds settings; the inventory holds addresses and login names. Ansible reads both from the folder you are in.

**Steps**

```bash
mkdir ~/ansible-seta && cd ~/ansible-seta
```

File `ansible.cfg`:

```ini
[defaults]
inventory = ./inventory
private_key_file = ~/.ssh/ansible.pem
host_key_checking = False
```

File `inventory` (put in your private IPs):

```ini
[debian]
deb1 ansible_host=DEB_PRIVATE_IP ansible_user=ubuntu

[redhat]
rhel1 ansible_host=RHEL_PRIVATE_IP ansible_user=ec2-user
```

Test:

```bash
ansible-inventory --graph
ansible all -m ansible.builtin.ping
```

**Check:** both nodes reply `SUCCESS` with `"ping": "pong"`. Turning host key checking off is acceptable for practice, not for production.

## Set A, Q3: Ad-hoc commands

**What is asked:** show ten single-line actions.

**Concept:** read a command as `ansible WHO -b -m MODULE -a "OPTIONS"`. `-b` means run as root (like `sudo`). Run these from `~/ansible-seta`.

**I. Install apache2 on Debian**

```bash
ansible debian -b -m ansible.builtin.apt -a "name=apache2 state=present update_cache=yes"
```

**II. Install httpd on Red Hat**

```bash
ansible redhat -b -m ansible.builtin.dnf -a "name=httpd state=present"
```

**III. `ansible.builtin.copy`: write a file**

```bash
ansible all -m ansible.builtin.copy -a "content='Hello from Ansible' dest=/tmp/hello.txt"
ansible all -m ansible.builtin.command -a "cat /tmp/hello.txt"
```

**IV. `ansible.builtin.file`: create a folder**

```bash
ansible all -m ansible.builtin.file -a "path=/tmp/demo state=directory mode=0755"
```

**V. `copy` module: send a local file as the web page**

```bash
echo "<h1>Deployed by Ansible</h1>" > index.html
ansible debian -b -m copy -a "src=index.html dest=/var/www/html/index.html"
```

**VI. `ansible.builtin.service`: start the web servers**

```bash
ansible debian -b -m ansible.builtin.service -a "name=apache2 state=started enabled=yes"
ansible redhat -b -m ansible.builtin.service -a "name=httpd state=started enabled=yes"
```

**VII. `ansible.builtin.apt`: install a tool**

```bash
ansible debian -b -m ansible.builtin.apt -a "name=tree state=present"
```

**VIII. `ansible.builtin.yum`: install a tool**

```bash
ansible redhat -b -m ansible.builtin.yum -a "name=git state=present"
```

**IX. `ansible.builtin.user`: add a user**

```bash
ansible all -b -m ansible.builtin.user -a "name=demo_user state=present create_home=yes"
ansible all -m ansible.builtin.command -a "id demo_user"
```

**X. `ansible.builtin.setup`: collect system facts**

```bash
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

**Check:** `CHANGED` (yellow) means something was done; `SUCCESS` (green) means nothing needed changing. Run command I twice to show this. Open the Debian node's public IP in a browser to see your page.

## Set B, Q1 and Q2: Three nodes

**What is asked:** two Debian-family nodes and one Red Hat-family node, with a project folder containing playbooks.

Launch fresh nodes as the question says. If you reuse Set A nodes, remove Apache first, because it occupies port 80 and Nginx will not start:

```bash
cd ~/ansible-seta
ansible debian -b -m ansible.builtin.apt -a "name=apache2* state=absent purge=yes"
ansible redhat -b -m ansible.builtin.dnf -a "name=httpd state=absent"
```

**Steps**

```bash
mkdir -p ~/ansible-setb/playbooks && cd ~/ansible-setb
cp ~/ansible-seta/ansible.cfg .
```

File `inventory`:

```ini
[debian]
deb1 ansible_host=IP_1 ansible_user=ubuntu
deb2 ansible_host=IP_2 ansible_user=ubuntu

[redhat]
rhel1 ansible_host=IP_3 ansible_user=ec2-user
```

Run `ansible all -m ansible.builtin.ping` and confirm three successes. Run every playbook from `~/ansible-setb`.

## Set B, Q3: Install Java and show the version

**Concept:** `when` is a condition, so each family gets its own package. `register` saves a command's output and `debug` prints it.

File `playbooks/java.yml`:

```yaml
---
- name: Install Java and show its version
  hosts: all
  become: true
  tasks:
    - name: Update apt and install Java (Debian family)
      ansible.builtin.apt:
        name: openjdk-21-jdk
        update_cache: true
      when: ansible_os_family == "Debian"

    - name: Install Java (Red Hat family)
      ansible.builtin.dnf:
        name: java-21-openjdk
      when: ansible_os_family == "RedHat"

    - name: Check Java version
      ansible.builtin.command: java -version
      register: java_out
      changed_when: false

    - name: Show Java version
      ansible.builtin.debug:
        var: java_out.stderr_lines
```

```bash
ansible-playbook playbooks/java.yml
```

**Check:** each node prints a version. Java writes it to the error stream, which is why `stderr_lines` is used.

## Set B, Q4: Install and start Nginx

File `playbooks/nginx.yml`:

```yaml
---
- name: Install and start Nginx
  hosts: all
  become: true
  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
      when: ansible_os_family == "Debian"

    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook playbooks/nginx.yml
```

**Check:** each node's public IP shows an Nginx welcome or test page.

## Set B, Q5: Add several users

**Concept:** `loop` repeats one task for every item in a list.

File `playbooks/users.yml`:

```yaml
---
- name: Add multiple users
  hosts: all
  become: true
  vars:
    new_users:
      - asha
      - ravi
      - meena
  tasks:
    - name: Create users with home directories
      ansible.builtin.user:
        name: "{{ item }}"
        create_home: true
        shell: /bin/bash
        state: present
      loop: "{{ new_users }}"
```

```bash
ansible-playbook playbooks/users.yml
ansible all -m ansible.builtin.command -a "ls /home"
```

**Check:** all three names appear under `/home` on every node.

## Set C, Q1: Deploy a website

**What is asked:** install Nginx, download a sample site from Tooplate, put it in the web folder and open it by public IP.

**Concept:** the *document root* is the folder a web server shows to visitors. It differs between the two families.

File `playbooks/website.yml` (in `~/ansible-setb`):

```yaml
---
- name: Deploy a Tooplate website on Nginx
  hosts: all
  become: true
  vars:
    template: 2137_barista_cafe
    docroot: "{{ '/var/www/html' if ansible_os_family == 'Debian' else '/usr/share/nginx/html' }}"
  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
      when: ansible_os_family == "Debian"

    - name: Install Nginx and unzip
      ansible.builtin.package:
        name:
          - nginx
          - unzip
        state: present

    - name: Download and extract the template
      ansible.builtin.unarchive:
        src: "https://www.tooplate.com/zip-templates/{{ template }}.zip"
        dest: /tmp
        remote_src: true

    - name: Check the existing index page
      ansible.builtin.stat:
        path: "{{ docroot }}/index.html"
      register: index_page

    - name: Remove the default index link (Red Hat)
      ansible.builtin.file:
        path: "{{ docroot }}/index.html"
        state: absent
      when: index_page.stat.islnk | default(false)

    - name: Copy website files to the document root
      ansible.builtin.copy:
        src: "/tmp/{{ template }}/"
        dest: "{{ docroot }}/"
        remote_src: true
        mode: preserve

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook playbooks/website.yml
```

**Check:** `http://NODE_PUBLIC_IP` shows the [Barista Cafe](https://www.tooplate.com/view/2137-barista-cafe) site. The direct zip address was not test-downloaded. If that task fails, copy the link from the page's Download button and match `template` to the folder inside the zip.

## Set C, Q2: Time service with conditionals and handlers

**What is asked:** install and configure a time service on all nodes so that repeat runs change nothing.

**Concept:** *chrony* keeps the server clock correct. A *handler* is a task that runs only when another task reports a change, here to restart the service. Service and file names differ by family, so the playbook chooses them with a condition.

File `playbooks/time.yml`:

```yaml
---
- name: Configure the time service
  hosts: all
  become: true
  vars:
    time_service: "{{ 'chrony' if ansible_os_family == 'Debian' else 'chronyd' }}"
    time_conf: "{{ '/etc/chrony/chrony.conf' if ansible_os_family == 'Debian' else '/etc/chrony.conf' }}"
  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600
      when: ansible_os_family == "Debian"

    - name: Install chrony
      ansible.builtin.package:
        name: chrony
        state: present

    - name: Use the Amazon time server
      ansible.builtin.lineinfile:
        path: "{{ time_conf }}"
        line: "server 169.254.169.123 prefer iburst"
      notify: Restart time service

    - name: Set the timezone
      community.general.timezone:
        name: Asia/Kolkata
      notify: Restart time service

    - name: Start and enable the time service
      ansible.builtin.service:
        name: "{{ time_service }}"
        state: started
        enabled: true

  handlers:
    - name: Restart time service
      ansible.builtin.service:
        name: "{{ time_service }}"
        state: restarted
```

```bash
ansible-playbook playbooks/time.yml
ansible-playbook playbooks/time.yml
ansible all -m ansible.builtin.command -a "chronyc sources"
```

**Check:** the second run shows `changed=0` and the handler does not run. This is your proof of idempotency. The address `169.254.169.123` works only inside AWS.

## Common errors

| What you see | Fix |
| --- | --- |
| `UNREACHABLE` with timeout | Use private IPs and allow SSH from `control-sg` |
| `Permission denied (publickey)` | Check the login user, key path and `chmod 400` |
| `No inventory was parsed` | Run the command from your project folder |
| `Missing sudo password` or permission errors | Add `-b`, or `become: true` in the playbook |
| YAML syntax error | Fix indentation; test with `ansible-playbook file.yml --syntax-check` |
| Nginx fails to start | Apache is still using port 80 |
| Website not loading | Open port 80 in `node-sg` and use `http`, not `https` |

## Viva questions

- **Why is Ansible called agentless?** Managed nodes need no Ansible software; it connects over SSH.
- **Ad-hoc command vs playbook?** One is a single quick action; the other is a saved, repeatable file.
- **What are facts?** Details Ansible collects about a node, such as its OS and IP.
- **`command` vs `shell` module?** `shell` supports pipes and redirection; `command` does not.
- **`copy` vs `file` module?** `copy` sends content; `file` manages folders, permissions and links.
- **What is a handler?** A task triggered by `notify` only when something changed.
- **What is idempotency?** Repeating a run leaves a correct system unchanged.

Terminate the instances after your practice to avoid charges. The playbooks passed a syntax check but have not been run against real servers.
