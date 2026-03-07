# Ansible Playbooks 📋

> Playbooks avanzados: roles, templates, vault, y estrategias.

---

## Roles

```
roles/
└── webserver/
    ├── tasks/main.yml
    ├── handlers/main.yml
    ├── templates/nginx.conf.j2
    ├── files/
    ├── vars/main.yml
    ├── defaults/main.yml
    └── meta/main.yml
```

```yaml
# roles/webserver/tasks/main.yml
---
- name: Install nginx
  apt:
    name: nginx
    state: present

- name: Deploy config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: reload nginx

# Usar role
- hosts: webservers
  roles:
    - webserver
    - { role: database, when: "install_db | default(false)" }
```

---

## Ansible Vault

```bash
# Crear vault
ansible-vault create secrets.yml

# Editar
ansible-vault edit secrets.yml

# Usar en playbook
ansible-playbook deploy.yml --ask-vault-pass
```

```yaml
# secrets.yml (encrypted)
db_password: "super-secret"
api_key: "sk-12345"
```

---

## Jinja2 Templates

```nginx
# templates/nginx.conf.j2
server {
    listen {{ nginx_port | default(80) }};
    server_name {{ server_name }};

    {% for location in app_locations %}
    location {{ location.path }} {
        proxy_pass http://{{ location.backend }};
    }
    {% endfor %}
}
```

---

## Condicionales y Loops

```yaml
tasks:
  - name: Install packages by OS
    apt:
      name: "{{ item }}"
    loop: "{{ packages }}"
    when: ansible_os_family == "Debian"

  - name: Create users
    user:
      name: "{{ item.name }}"
      groups: "{{ item.groups }}"
    loop:
      - { name: deploy, groups: "www-data" }
      - { name: monitor, groups: "adm" }
```

---

## Conceptos Relacionados

- [[Ansible Fundamentals]] - Fundamentos
- [[Ansible Tower and AWX]] - GUI management
- [[Jenkins Pipelines]] - CI/CD

---

*"Roles: Ansible's way of making playbooks reusable."*
