Pluralsight course : Getting started with Ansible

Things we will cover in this course:
![image](https://github.com/user-attachments/assets/402b9d75-c287-45da-be55-e2f2f2e31cf4)

### "Ansible is supposed to make sure ... that your system is in the desired state of config"

# Modules make changes
 - a unit with ansible that lets you make any change to your system , for ex: copy a file, set a system config.
Modules : https://docs.ansible.com/ansible/latest/collections/ansible/builtin/index.html#plugins-in-ansible-builtin 


1.  ansible -m ping localhost
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
ansible -m ansible.builtin.ping localhost
ansible -m file -a "dest=hello state=touch" localhost
ansible -m file -a "dest=test1 state=directory" localhost
ansible -m file -a "dest=test1 state=absent" localhost

![image](https://github.com/user-attachments/assets/e38cd3f2-e184-4091-8018-aa6340bac225)
Check flag : 
ansible -m copy -a "dest=hello content=woest" localhost --check
![image](https://github.com/user-attachments/assets/7af1c69a-ded0-4831-a627-47706df003a0)

