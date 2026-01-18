# Ansible Training Curriculum (Beginner → Intermediate)

🔹 Day 1 – Ansible Basics  
What is Configuration Management?  
Why Ansible? (vs Shell, Puppet, Chef)  
Ansible Architecture  
Control Node & Managed Nodes  
Push vs Pull Model  
Ansible Installation  
Inventory file basics  

🧪 Lab:  
Install Ansible  
Setup inventory  
Ping all hosts  

🔹 Day 2 – Ansible Ad-hoc Commands  
Modules overview  
Common modules: ping, command, shell, copy, file  
Privilege escalation (become)  
Running commands on multiple hosts  

🧪 Lab:  
Create files on remote nodes  
Install packages using ad-hoc commands  

🔹 Day 3 – Ansible Playbooks (Core Topic)  
YAML basics  
Playbook structure  
Tasks, hosts, become  
Variables  
Facts & gather_facts  

🧪 Lab:  
Apache / Nginx installation using playbook  
Variables-based playbook  

🔹 Day 4 – Handlers, Templates & Conditionals  
Handlers & notify  
Jinja2 templates  
When conditions  
Loops (loop, with_items)  

🧪 Lab:  
Dynamic config using templates  
Conditional service restart  

🔹 Day 5 – Roles & Best Practices  
What are roles?  
Role directory structure  
Reusability  
Ansible Galaxy  
Best practices  

🧪 Lab:  
Convert playbook into role  
Use Galaxy role  

🔹 Day 6 – Ansible Vault & Error Handling  
Ansible Vault  
Encrypt/decrypt secrets  
Debug module  
Error handling (ignore_errors, failed_when)  

🧪 Lab:  
Secure credentials using vault  

🔹 Day 7 – Real-Time Mini Project  
Configure multi-node environment  
App + Web + DB setup  
End-to-end automation using roles  

🧪 Project:  
Complete infra configuration using Ansible  

🧰 Tools Needed  

Linux VM (local / cloud)  
Ansible  
SSH  
Git & GitHub  
VS Code  
Optional: AWS / Azure VMs  