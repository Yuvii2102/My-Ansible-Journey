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
