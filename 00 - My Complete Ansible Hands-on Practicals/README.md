# My Ansible Hands-on Practicals

I performed the following hands-on practicals using Ansible and AWS EC2 instances. These practicals helped me understand how to automate server management, application deployment, configuration management and cloud infrastructure tasks.

## 1. SSH Key-Based Authentication

### What I did:

- Created one Ansible Control Node and two Managed Nodes using AWS EC2.
- Generated an SSH key pair on the Control Node using `ssh-keygen`.
- Generated two keys:
  - `id_rsa` – Private key.
  - `id_rsa.pub` – Public key.
- Copied the same public key from the Control Node to both Managed Nodes using `ssh-copy-id`.
- Tested SSH connections to both Managed Nodes without repeatedly entering the SSH account password.

### Commands used:

Generate SSH keys on the Control Node:

```bash
ssh-keygen
```

Copy the same public key to Managed Node 1:

```bash
ssh-copy-id ubuntu@<MN1-PUBLIC-IP>
```

Copy the same public key to Managed Node 2:

```bash
ssh-copy-id ubuntu@<MN2-PUBLIC-IP>
```

Test the connections:

```bash
ssh ubuntu@<MN1-PUBLIC-IP>
ssh ubuntu@<MN2-PUBLIC-IP>
```

### How it helps:

Provides secure authentication and allows Ansible to connect to multiple servers without repeatedly asking for SSH account passwords.

**Important:** The private key stays on the Control Node. Only the public key is copied to the Managed Nodes.

---

## 2. Password-Based SSH Authentication

### What I did:

- Connected to the Managed Nodes using SSH.
- Set a password for the Ubuntu user using `passwd`.
- Enabled password authentication in the SSH server configuration.
- Checked the SSH configuration and restarted the SSH service.
- Tested password-based SSH authentication from the Control Node.

### Commands used:

Set the Ubuntu user's password:

```bash
sudo passwd ubuntu
```

Edit the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Enable password authentication:

```text
PasswordAuthentication yes
```

Check SSH configuration:

```bash
sudo sshd -t
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

Test password-based authentication from the Control Node:

```bash
ssh -o PubkeyAuthentication=no ubuntu@<MN-PUBLIC-IP>
```

### How it helps:

Helps understand password-based remote access and how SSH authentication can be configured when key-based authentication is not available.

---

## 3. Ansible Ad-hoc Commands

### What I did:

- Used the Ansible Control Node to execute commands on multiple Managed Nodes.
- Created an inventory file containing Managed Node details.
- Tested connectivity using the Ansible ping module.
- Checked server information, disk space and memory usage.
- Created files and directories.
- Copied files between servers.
- Installed packages and managed services.

### Commands used:

Test connectivity:

```bash
ansible all -i inventory.ini -m ping
```

Check uptime:

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

Check disk usage:

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

Check memory usage:

```bash
ansible all -i inventory.ini -m command -a "free -h"
```

Create a directory:

```bash
ansible all -i inventory.ini -m file -a "path=/home/ubuntu/demo state=directory"
```

Install Apache:

```bash
ansible all -i inventory.ini -m apt -a "name=apache2 state=present update_cache=yes" -b
```

### How it helps:

Helps perform quick administrative tasks on multiple servers without writing a complete playbook. It saves time when managing many Linux servers.

---

## 4. Apache Installation and Deployment Using Playbook

### What I did:

- Created an Ansible inventory file containing Managed Node details.
- Created a custom `index.html` file.
- Wrote an Ansible playbook to install Apache on Managed Nodes.
- Used the `apt` module to install Apache.
- Used the `copy` module to copy the HTML file to `/var/www/html/`.
- Used the `service` module to start and enable Apache.
- Checked Apache service status and tested the application using `curl` and a browser.

### Example playbook:

```yaml
---
- name: Install and Deploy Apache
  hosts: managed
  become: true

  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Copy website file
      copy:
        src: index.html
        dest: /var/www/html/index.html

    - name: Start Apache service
      service:
        name: apache2
        state: started
        enabled: yes
```

### Commands used:

Check playbook syntax:

```bash
ansible-playbook -i inventory.ini first-playbook.yaml --syntax-check
```

Execute the playbook:

```bash
ansible-playbook -i inventory.ini first-playbook.yaml
```

Check Apache service:

```bash
sudo systemctl status apache2
```

Test the website:

```bash
curl http://localhost
```

### How it helps:

Automates web server installation and application deployment across multiple servers. It ensures that all servers receive the same configuration without manually connecting to each one.

---

## 5. Creating and Using Ansible Roles

### What I did:

- Learned how Ansible Roles organize automation into reusable components.
- Created a custom role named `httpd` using `ansible-galaxy role init`.
- Explored role directories such as `tasks`, `files`, `handlers`, `templates`, `vars` and `defaults`.
- Created an `index.html` file inside the role's `files` directory.
- Added Apache installation, file copying and service management tasks inside `tasks/main.yml`.
- Called the custom role from a separate playbook.

### Commands used:

Create a role:

```bash
ansible-galaxy role init httpd
```

Example role structure:

```text
httpd/
├── tasks/
│   └── main.yml
├── files/
│   └── index.html
├── handlers/
├── defaults/
├── vars/
└── README.md
```

Example `tasks/main.yml`:

```yaml
---
- name: Install Apache
  apt:
    name: apache2
    state: present
    update_cache: yes

- name: Copy website file
  copy:
    src: index.html
    dest: /var/www/html/index.html

- name: Start Apache
  service:
    name: apache2
    state: started
    enabled: yes
```

Call the role from a playbook:

```yaml
---
- name: Deploy Apache using Role
  hosts: managed
  become: true

  roles:
    - httpd
```

### How it helps:

Makes automation reusable, organized and easier to maintain. We can use the same role in multiple projects instead of writing the same tasks again.

---

## 6. Ansible Galaxy – Installing Docker Using a Galaxy Role

### What I did:

- Explored Ansible Galaxy to find reusable community roles.
- Selected the `geerlingguy.docker` role by Jeff Geerling.
- Installed the role on the Ansible Control Node.
- Created an inventory file containing the Managed Node's private IP address.
- Used the installed Galaxy role inside an Ansible playbook.
- Executed the playbook to install Docker on the Managed Node.
- Verified Docker installation and ran a test container.

### Commands used:

Install the Docker role:

```bash
ansible-galaxy role install geerlingguy.docker
```

Check installed roles:

```bash
ansible-galaxy role list
```

Test connectivity:

```bash
ansible docker_servers -i inventory.ini -m ping
```

Example playbook:

```yaml
---
- name: Install Docker Using Ansible Galaxy Role
  hosts: docker_servers
  become: true

  roles:
    - geerlingguy.docker
```

Execute the playbook:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Verify Docker:

```bash
docker --version
```

Check Docker service:

```bash
sudo systemctl status docker
```

Verify Docker Compose:

```bash
docker compose version
```

Run a test container:

```bash
sudo docker run hello-world
```

### How it helps:

Allows us to reuse existing community automation instead of writing every installation task from scratch. It saves time and makes automation easier to maintain.

---

## 7. AWS Collection (`amazon.aws`) and Boto3 Verification

### What I did:

- Explored the `amazon.aws` collection used for AWS automation.
- Installed and checked the AWS collection.
- Verified Boto3, the Python SDK used by Ansible AWS modules.
- Explored how AWS credentials and collection modules are used in Ansible playbooks.
- Worked with AWS EC2 provisioning and management through Ansible.

### Commands used:

Install the AWS collection:

```bash
ansible-galaxy collection install amazon.aws
```

Check installed collections:

```bash
ansible-galaxy collection list
```

Verify Boto3:

```bash
python3 -m pip show boto3
```

### How it helps:

Allows Ansible to communicate with AWS services and automate cloud infrastructure tasks such as EC2 instance provisioning and management.

---

## 8. Ansible Vault – Encrypting Sensitive Data

### What I did:

- Learned how Ansible Vault protects sensitive information.
- Created a credentials file named `password.yaml` containing AWS access key variables.
- Created a vault password file named `password.txt`.
- Encrypted the credentials file using `ansible-vault`.
- Practised viewing, editing and decrypting encrypted files.
- Used encrypted variables inside an Ansible playbook.
- Executed the playbook using the vault password file to automate AWS EC2 provisioning.

### Commands used:

Create a vault password file:

```bash
vim password.txt
```

Set file permissions:

```bash
chmod 600 password.txt
```

Encrypt the credentials file:

```bash
ansible-vault encrypt password.yaml --vault-password-file password.txt
```

View encrypted content:

```bash
ansible-vault view password.yaml --vault-password-file password.txt
```

Edit encrypted content:

```bash
ansible-vault edit password.yaml --vault-password-file password.txt
```

Decrypt the file:

```bash
ansible-vault decrypt password.yaml --vault-password-file password.txt
```

Execute the playbook:

```bash
ansible-playbook ec2-create.yaml --vault-password-file password.txt
```

### How it helps:

Protects sensitive information such as AWS credentials, passwords and API tokens from being stored in plain text. It is useful when working with secrets in automation projects.

**Important:** Never upload private SSH keys, AWS credentials or vault password files to GitHub. Keep the vault password file protected and separate from encrypted credentials.

---

## What I Learned

Through these hands-on practicals, I learned how to:

- Configure secure SSH connections between Control Nodes and Managed Nodes.
- Execute commands remotely using Ansible Ad-hoc commands.
- Automate software installation and application deployment using Playbooks.
- Create reusable automation using Ansible Roles.
- Use community roles from Ansible Galaxy.
- Integrate Ansible with AWS services.
- Verify dependencies required for AWS automation.
- Protect sensitive information using Ansible Vault.

## Conclusion

These hands-on practicals helped me understand how Ansible is used in real-world DevOps environments to automate server configuration, application deployment and cloud infrastructure management.

Instead of manually connecting to every server and performing tasks individually, I learned how to use Ansible to automate these tasks from a central Control Node.

# My Ansible Hands-on Practicals

This document contains my hands-on Ansible practicals performed using AWS EC2 instances. Through these practicals, I learned how to automate server management, install applications, organize reusable automation, download community roles and protect sensitive information.

## 1. Ansible Playbook – Installing Apache and Nginx

### Objective

To automate the installation of Apache and Nginx on remote Ubuntu EC2 Managed Nodes using Ansible Playbooks.

### Practical 1: Install Apache

Created a playbook named `install-apache.yaml`.

```yaml
---
- name: Install Apache
  hosts: all
  become: yes

  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present
```

### Practical 2: Install Nginx

Created a playbook named `install-nginx.yaml`.

```yaml
---
- name: Install Nginx
  hosts: all
  become: yes

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
```

### Execute the Playbook

```bash
ansible-playbook -i inventory.yaml install-nginx.yaml
```

### Verify Installation

```bash
# Check Apache version
apache2 -v

# Check Nginx version
nginx -v

# Check Nginx service
sudo systemctl status nginx
```

### What I Learned

- Creating Ansible Playbooks using YAML.
- Installing packages on remote servers.
- Using the `apt` module.
- Understanding `hosts`, `become` and `tasks`.
- Executing playbooks against multiple Managed Nodes.

---

## 2. Ansible Roles – Apache Installation

### Objective

To organize Ansible automation into reusable components using Ansible Roles.

### What I Did

- Created an Apache role named `httpd`.
- Used the `ansible-galaxy role init` command to initialize the role.
- Created tasks to install Apache.
- Copied an HTML file to the Apache web directory.
- Started and enabled the Apache service.
- Stored the HTML file inside the `files` directory.
- Defined automation tasks inside `tasks/main.yml`.
- Created a separate playbook to call the role.
- Executed the playbook against two Ubuntu EC2 Managed Nodes.

### Step 1: Create an Ansible Role

```bash
ansible-galaxy role init httpd
```

### Step 2: Role Directory Structure

```text
httpd/
├── tasks/
│   └── main.yml
├── files/
│   └── index.html
├── handlers/
│   └── main.yml
├── templates/
├── vars/
│   └── main.yml
├── defaults/
│   └── main.yml
└── README.md
```

### Step 3: Define Tasks

Inside `tasks/main.yml`:

```yaml
---
- name: Install Apache
  apt:
    name: apache2
    state: present

- name: Copy HTML file
  copy:
    src: index.html
    dest: /var/www/html/index.html

- name: Start Apache service
  service:
    name: apache2
    state: started
    enabled: yes
```

### Step 4: Create HTML File

Inside `files/index.html`:

```html
<html>
<head>
    <title>My Ansible Website</title>
</head>
<body>
    <h1>Apache Installed Using Ansible Roles!</h1>
</body>
</html>
```

### Step 5: Create a Playbook

Created `site.yml`:

```yaml
---
- name: Configure Apache Web Server
  hosts: all
  become: yes

  roles:
    - httpd
```

### Step 6: Execute the Playbook

```bash
ansible-playbook -i inventory.ini site.yml
```

### What I Learned

- Creating reusable Ansible Roles.
- Organizing automation into separate directories.
- Using the `copy` module.
- Installing and configuring Apache.
- Calling roles from a separate playbook.
- Managing multiple servers using a single playbook.

---

## 3. Ansible Galaxy – Docker Installation

### Objective

To automate Docker installation on an AWS EC2 Managed Node by downloading and reusing an existing community-maintained Ansible Role.

### What I Did

- Created one Control Node and one Managed Node.
- Installed Ansible on the Control Node.
- Configured SSH connectivity between both servers.
- Searched Ansible Galaxy for the `geerlingguy.docker` role.
- Downloaded the role using the Ansible Galaxy command.
- Created an inventory file containing the Managed Node.
- Created a playbook to call the downloaded role.
- Executed the playbook to automate Docker installation.
- Verified Docker installation using Docker commands.

### Step 1: Install Ansible

Installed Ansible on the Control Node.

### Step 2: Configure SSH Connectivity

Configured passwordless SSH authentication between the Control Node and Managed Node.

### Step 3: Install an Ansible Galaxy Role

```bash
ansible-galaxy role install geerlingguy.docker
```

### Step 4: List Installed Roles

```bash
ansible-galaxy role list
```

### Step 5: Create Inventory

Created `inventory.ini`:

```ini
[webservers]
managed-node ansible_host=MANAGED_NODE_PUBLIC_IP ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
```

Replace the IP address and SSH key path with the actual values.

### Step 6: Create a Playbook

Created `docker.yml`:

```yaml
---
- name: Install Docker
  hosts: webservers
  become: yes

  roles:
    - geerlingguy.docker
```

### Step 7: Execute the Playbook

```bash
ansible-playbook -i inventory.ini docker.yml
```

### Step 8: Verify Docker Installation

On the Managed Node:

```bash
# Check Docker version
docker --version

# Check Docker service
sudo systemctl status docker

# Run a test container
sudo docker run hello-world
```

### What I Learned

- Understanding Ansible Galaxy.
- Downloading community-maintained roles.
- Reusing existing automation instead of writing everything from scratch.
- Calling downloaded roles from playbooks.
- Automating Docker installation on remote EC2 instances.

---

## 4. Ansible Vault – Managing Sensitive Information

### Objective

To protect sensitive information such as AWS credentials, database passwords and API tokens using Ansible Vault.

### What I Did

- Created encrypted YAML files using Ansible Vault.
- Encrypted existing YAML files.
- Viewed encrypted file contents.
- Edited encrypted files.
- Decrypted encrypted files.
- Practised encrypting individual strings.
- Integrated encrypted credentials into a playbook using `vars_files`.
- Executed the playbook using a Vault password.

### Step 1: Create an Encrypted File

```bash
ansible-vault create credentials.yaml
```

This command creates a new encrypted YAML file.

Example contents:

```yaml
aws_access_key: "YOUR_ACCESS_KEY"
aws_secret_key: "YOUR_SECRET_KEY"
api_token: "YOUR_API_TOKEN"
```

### Step 2: Encrypt an Existing File

```bash
ansible-vault encrypt credentials.yaml
```

Encrypts an existing normal YAML file.

### Step 3: View an Encrypted File

```bash
ansible-vault view credentials.yaml
```

Enter the Vault password to view the decrypted contents in the terminal. The original file remains encrypted.

### Step 4: Edit an Encrypted File

```bash
ansible-vault edit credentials.yaml
```

Enter the Vault password, make changes and save the file.

Ansible automatically encrypts the file again after saving.

### Step 5: Decrypt an Encrypted File

```bash
ansible-vault decrypt credentials.yaml
```

This converts the encrypted file back into readable YAML.

### Step 6: Integrate Vault into a Playbook

Created an encrypted file named `credentials.yaml` containing AWS credentials.

Created `ec2-playbook.yml`:

```yaml
---
- name: Provision EC2 Instance
  hosts: localhost
  connection: local

  vars_files:
    - credentials.yaml

  tasks:
    - name: Display message
      debug:
        msg: "AWS credentials loaded successfully"
```

### Step 7: Execute the Playbook

Using the Vault password prompt:

```bash
ansible-playbook ec2-playbook.yml --ask-vault-pass
```

Alternatively, use a password file:

```bash
ansible-playbook ec2-playbook.yml --vault-password-file vault.pass
```

### Step 8: Protect the Password File

```bash
chmod 600 vault.pass
```

### Step 9: Generate a Random Password

```bash
openssl rand -base64 32
```

### What I Learned

- Protecting sensitive information using encryption.
- Managing AWS credentials securely.
- Creating and managing encrypted YAML files.
- Using `vars_files` to load encrypted variables.
- Executing playbooks using Vault passwords.
- Avoiding plain-text credentials inside playbooks.

---

## 5. Important Ansible Commands

### Ansible Playbooks

| Command | Purpose |
|---|---|
| `ansible-playbook playbook.yml` | Execute a playbook |
| `ansible-playbook -i inventory.ini playbook.yml` | Execute using an inventory file |

### Ansible Roles

| Command | Purpose |
|---|---|
| `ansible-galaxy role init httpd` | Create a new role |
| `ansible-galaxy role list` | List installed roles |

### Ansible Galaxy

| Command | Purpose |
|---|---|
| `ansible-galaxy role install geerlingguy.docker` | Download a role |
| `ansible-galaxy role list` | View installed roles |

### Ansible Vault

| Command | Purpose |
|---|---|
| `ansible-vault --help` | Show available commands |
| `ansible-vault create credentials.yaml` | Create encrypted file |
| `ansible-vault encrypt credentials.yaml` | Encrypt existing file |
| `ansible-vault view credentials.yaml` | View encrypted contents |
| `ansible-vault edit credentials.yaml` | Edit encrypted file |
| `ansible-vault decrypt credentials.yaml` | Decrypt file |
| `ansible-vault encrypt_string` | Encrypt an individual string |
| `chmod 600 vault.pass` | Restrict password file permissions |
| `openssl rand -base64 32` | Generate a random password |

---

## 6. Important Interview Questions

| Question | Answer |
|---|---|
| What is an Ansible Playbook? | A YAML file containing tasks to automate server management. |
| What is an Ansible Role? | A reusable way to organize automation tasks. |
| What is Ansible Galaxy? | A platform to find and share reusable Ansible roles and collections. |
| What is Ansible Vault? | A security feature used to encrypt sensitive information. |
| Which command creates a role? | `ansible-galaxy role init httpd` |
| Which command downloads a Galaxy role? | `ansible-galaxy role install geerlingguy.docker` |
| Where are role tasks defined? | `tasks/main.yml` |
| Where are role files stored? | `files/` |
| How do we call a role? | Using `roles:` inside a playbook. |
| How do we execute a playbook? | `ansible-playbook -i inventory.ini playbook.yml` |
| How do we encrypt credentials? | `ansible-vault encrypt credentials.yaml` |
| How do we use Vault in a playbook? | Using `vars_files`. |

---

## 7. What I Learned from These Practicals

Through these hands-on practicals, I gained experience in:

- Automating application installation using Ansible Playbooks.
- Managing multiple Ubuntu EC2 instances remotely.
- Creating reusable automation using Ansible Roles.
- Downloading and reusing community roles through Ansible Galaxy.
- Automating Docker installation on remote servers.
- Protecting sensitive credentials using Ansible Vault.
- Using SSH for secure communication between servers.
- Understanding configuration management and automation in real-world DevOps workflows.

**Technologies and Tools Used:** AWS EC2, Ubuntu, Ansible, Ansible Playbooks, Ansible Roles, Ansible Galaxy, Ansible Vault, SSH, Apache, Nginx and Docker.
