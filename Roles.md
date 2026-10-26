# Ansible Role

An **Ansible Role** is a **standard way of organizing Ansible automation into reusable components**.

Instead of putting everything inside one large playbook, you divide the automation into folders and files based on their purpose.

### Simple Example

Suppose you want to install and configure **Nginx**.

### Without a Role

```yaml
- hosts: webservers
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Copy nginx config
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf

    - name: Start nginx
      service:
        name: nginx
        state: started
```

### With a Role

The project can be organized like this:

```text
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── files/
    ├── vars/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    └── meta/
        └── main.yml
```

Your playbook becomes much cleaner:

```yaml
- hosts: webservers
  roles:
    - nginx
```

### What Each Folder Does

| Folder | Purpose |
|---|---|
| `tasks/` | Main automation tasks |
| `handlers/` | Actions triggered by `notify`, such as restarting a service |
| `templates/` | Jinja2 configuration templates |
| `files/` | Static files to copy |
| `vars/` | Role variables with higher precedence |
| `defaults/` | Default variables that can be overridden |
| `meta/` | Role dependencies and metadata |

### Real DevOps Example

You could create the following roles:

```text
roles/
├── docker/
├── nginx/
├── jenkins/
├── java/
└── kubernetes/
```

Then reuse them across different environments:

```yaml
- hosts: dev
  roles:
    - java
    - docker

- hosts: prod
  roles:
    - java
    - docker
    - nginx
```

The same `docker` or `java` role can be reused across multiple servers and environments.

### Interview Answer

> Ansible Role is a reusable and standardized structure for organizing Ansible automation. It separates tasks, variables, templates, files, and handlers into predefined directories, making automation modular, maintainable, and reusable across different environments.

### Key Point

- **Playbook:** What you want to automate.
- **Role:** A reusable structure containing the automation logic.