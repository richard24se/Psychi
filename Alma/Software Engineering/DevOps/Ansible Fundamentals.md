# Ansible Fundamentals 🔧

> Automatización de infraestructura con Ansible: idempotente, agentless, YAML.

---

## ¿Qué es Ansible?

| Feature | Descripción |
|---------|-------------|
| **Agentless** | Solo necesita SSH |
| **Idempotente** | Ejecutar N veces = mismo resultado |
| **YAML** | Configuración como código |
| **Modules** | 3000+ módulos built-in |

---

## Inventario

```ini
# inventory.ini
[webservers]
web1.example.com
web2.example.com

[databases]
db1.example.com ansible_user=admin

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

---

## Playbook Básico

```yaml
# deploy.yml
---
- name: Deploy web application
  hosts: webservers
  become: yes
  vars:
    app_version: "1.2.3"
  
  tasks:
    - name: Update packages
      apt:
        update_cache: yes
        upgrade: dist
    
    - name: Install dependencies
      apt:
        name:
          - nginx
          - python3-pip
          - supervisor
        state: present
    
    - name: Copy application code
      copy:
        src: ../dist/
        dest: /opt/myapp/
      notify: restart app
    
    - name: Configure nginx
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/myapp
      notify: restart nginx
  
  handlers:
    - name: restart app
      supervisorctl:
        name: myapp
        state: restarted
    
    - name: restart nginx
      service:
        name: nginx
        state: restarted
```

---

## Comandos

```bash
# Ad-hoc
ansible all -m ping
ansible webservers -m shell -a "df -h"

# Playbook
ansible-playbook -i inventory.ini deploy.yml
ansible-playbook deploy.yml --check      # Dry run
ansible-playbook deploy.yml --tags nginx  # Solo tags
ansible-playbook deploy.yml -e "app_version=2.0.0"
```

---

## Conceptos Relacionados

- [[Ansible Playbooks]] - Playbooks avanzados
- [[Ansible Tower and AWX]] - GUI
- [[Terraform Modules]] - IaC alternativa

---

*"Ansible: simple IT automation that anyone can use."*
