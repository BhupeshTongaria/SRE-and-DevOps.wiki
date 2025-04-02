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
