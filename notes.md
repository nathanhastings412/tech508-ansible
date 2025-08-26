# Ansible

## What is Ansible and how does it work?

### What is Ansible?
- Configuration management tool
- Red Hat leads development, so guarantee of quality open-source code
- Written in python
- Works with almost any system

### How does it work?


### Ansible Architecture for 2-tier deployment of Sparta test app
![alt text](image.png)

### setting up the link between controller and app node
- ssh into controller
- update and upgrade
- add ansible repo to the list of sources
  - `sudo apt-add-repository ppa:ansible/ansible`
  - press enter to continue
- install ansible
  - `sudo apt install ansible -y`
- `ansible --version`
- `cd /etc/ansible`
- `cd ~/.ssh`
- `nano tech508-nathan-aws.pem`
- copy and paste that key into this folder from your local machine
- save and exit
- ssh in from the controller (just to check it works)
- cd back into ansible folder
- `ansible all -m ping`
  - on all hosts run the ping module
- there are no hosts, we need to add the app to the hosts file
- `sudo nano hosts`
- [web] - group of machines
- add target-node app public ip to hosts
- this didnt work: instead
- `ec2-instance ansible_host=34.244.43.92 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/tech508-nathan-aws.pem`
  - the first part `ec2-instance` does not needed to be specified, but it makes it easier to work with if there is a reference

### running commands on the controller for target nodes
- `ansible web -a "uname -a"`
- `ansible web -m ansible.builtin.command -a "uname -a"`
  - these two commands do the same thing
  - if you dont specify a module, the default module, the command module, will be used
- adding `--become` at the end is the equivalent of running sudo
- `ansible web -m ansible.builtin.apt -a "update_cache=yes" --become`
  - if its a built-in module usually you dont need to specify the `ansible.builtin.` 
- `ansible web -m ansible.builtin.apt -a "upgrade=dist" --become`


### Running an ansible playbook
- create a new yaml file
  - `sudo nano install_nginx.yml`
- yaml files start with `---`
- name of the play
  `- name: install nginx`
- where to run this play
  `hosts: web`
- get comprehensive facts on each host
  `gather_facts: yes`
- provide sudo access
  `become: true`
- specify the tasks in this play
  `tasks:`
- apt update
  `- name: Update apt cache
    ansible.builtin.apt:
      update_cache: yes`
- apt upgrade
  `- name: Upgrade all packages
    ansible.builtin.apt:
      upgrade: dist`
- name: install nginx
    `apt: pkg=nginx state=present`
NOTE: spacing and indentation very important for yaml
- Example for spacing
- ![alt text](image-1.png)

### print facts
- print the facts from the debug module
---
- name: print facts
  hosts: all
  gather_facts: true
  tasks:
  - name: print facts
    ansible.builtin.debug:
      var: ansible_facts

## Best practice
- `ansible.builtin.apt` is best practice but `apt` does the same thing
- 