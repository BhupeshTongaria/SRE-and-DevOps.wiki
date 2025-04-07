# Ansible Playbook for Application Setup

## Overview
This Ansible playbook performs the following tasks:
- Creates a configuration directory.
- Creates a file specific to Debian or RedHat-based systems.
- Collects system information.
- Fetches application code from a repository.
- Ensures `g++` is installed.
- Compiles and runs a C++ program.

## Playbook

```yaml
---
- hosts: localhost
  tasks:
    - name: Create Application Configuration Directory
      ansible.builtin.file:
        path: /home/labsuser/code/app-data
        state: directory
    
    - name: Create file for Debian-based or Redhat-based systems
      ansible.builtin.file:
        path: "/home/labsuser/code/app-data/{{ ansible_os_family }}_file.txt"
        state: touch
      when: ansible_os_family == "RedHat" or ansible_os_family == "Debian"
   
    - name: Collect the host system's information related to the Operating System Family and the Kernel Version
      ansible.builtin.setup:
    
    - name: Adding kernel Information to System File
      ansible.builtin.lineinfile:
        path: /home/labsuser/code/app-data/ansible.cfg
        line: "Kernel version of {{ ansible_os_family }} is : {{ ansible_kernel }}"
        create: yes
    
    - name: Fetch Application Code from Repository
      ansible.builtin.get_url:
        url: https://raw.githubusercontent.com/demokplabsuser/demorepo/main/demo.cpp
        dest: /home/labsuser/code/app-data/demo.cpp
    
    - name: Ensure g++ is installed
      ansible.builtin.package:
        name: g++
        state: present
       
    - name: Compile C++ program
      ansible.builtin.command:
        cmd: g++ /home/labsuser/code/app-data/demo.cpp -o /home/labsuser/code/app-data/democode
       
    - name: Run the Application
      ansible.builtin.command:
        cmd: "/home/labsuser/code/app-data/democode > /home/labsuser/code/app-data/app-output.txt"
```

## Roles

In **Ansible**, *roles* are a way to organize your playbooks and related files (tasks, variables, handlers, templates, etc.) in a **structured, reusable, and scalable** way.

### 📦 Role Structure
Here's the basic folder structure of a role:

```
my_role/
├── defaults/
│   └── main.yml          # Default variables
├── files/
│   └── ...               # Static files to copy
├── handlers/
│   └── main.yml          # Handlers (e.g., restart services)
├── meta/
│   └── main.yml          # Role metadata (dependencies, etc.)
├── tasks/
│   └── main.yml          # Main list of tasks to execute
├── templates/
│   └── ...               # Jinja2 templates
├── tests/
│   └── inventory
│   └── test.yml          # Test playbook
└── vars/
    └── main.yml          # Variables with higher precedence
```

### 🛠 How to Use a Role
In a playbook:

```yaml
- hosts: webservers
  roles:
    - my_role
```

You can also pass parameters using `vars` or include roles with `include_role`.

### ✅ Benefits
- **Reusability**: Share roles across multiple playbooks/projects.
- **Modularity**: Break large playbooks into logical units.
- **Maintainability**: Easier to update/test smaller, self-contained pieces.


---
## An Example : 

### 📝 Step 1: A Simple Playbook (without roles)

Suppose we want to install and start **Apache (httpd)** on a CentOS/RedHat server.

```yaml
# apache_playbook.yml
- hosts: webservers
  become: true
  vars:
    apache_pkg: httpd
    apache_service: httpd

  tasks:
    - name: Install Apache
      yum:
        name: "{{ apache_pkg }}"
        state: present

    - name: Start and enable Apache service
      service:
        name: "{{ apache_service }}"
        state: started
        enabled: yes
```

---

### 🧱 Step 2: Convert It into a Role

We'll name the role `apache`.

#### Role Directory Structure

```
roles/
└── apache/
    ├── defaults/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    └── handlers/
        └── main.yml  (optional for this example)
```

#### `defaults/main.yml`

```yaml
# roles/apache/defaults/main.yml
apache_pkg: httpd
apache_service: httpd
```

#### `tasks/main.yml`

```yaml
# roles/apache/tasks/main.yml
- name: Install Apache
  yum:
    name: "{{ apache_pkg }}"
    state: present

- name: Start and enable Apache service
  service:
    name: "{{ apache_service }}"
    state: started
    enabled: yes
```

---

### ▶️ Step 3: New Playbook Using the Role

```yaml
# site.yml
- hosts: webservers
  become: true
  roles:
    - apache
```

Then run it with:

```bash
ansible-playbook -i inventory site.yml
```

---
