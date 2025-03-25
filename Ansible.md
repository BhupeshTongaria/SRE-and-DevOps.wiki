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

timedatectl show --property=Timezone --value
ansible localhost -m timezone -a "name=Asia/Kolkata" --become
![image](https://github.com/user-attachments/assets/820481ac-c926-4149-8f43-96f083dc63ed)
![image](https://github.com/user-attachments/assets/7e237d90-3650-40ef-9e20-b72c5fafd383)


Creating docker using podman:
[user@SLB-5CG4361G2H ~]$ podman run -d --name node1 ubuntu
