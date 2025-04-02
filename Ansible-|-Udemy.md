---
- hosts: localhost
  tasks:
   - name: Create Application Configuration Directory
  ansible.builtin.file:
    path: ./new-base-application-directory
    # path: /home/labsuser/code/app-data
    state: Directory
    
    
   - name: Create an empty file
  ansible.builtin.file:
    path: /tmp/scatchfile.txt
    state: touch
    mode: '0644'

- name: Remove a file
  ansible.builtin.file:
    path: /tmp/scatchfile.txt
    state: absent
