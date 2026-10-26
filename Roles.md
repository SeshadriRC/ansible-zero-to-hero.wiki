<html>
<body>
<!--StartFragment--><html><head></head><body><p><span>An </span><strong><span>Ansible Role</span></strong><span> is a </span><strong><span>standard way of organizing Ansible automation into reusable components</span></strong><span>.</span></p><p><span>Instead of putting everything inside one large playbook, you divide the automation into folders/files based on purpose.</span></p><h3><span>Simple example</span></h3><p><span>Suppose you want to install and configure </span><strong><span>Nginx</span></strong><span>.</span></p><p><span>Without a role:</span></p><div><pre dir="ltr"><code>- hosts: webservers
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
        state: started</code></pre></div><p><span>With a role:</span></p><div><pre dir="ltr"><code>roles/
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
        └── main.yml</code></pre></div><p><span>Your playbook becomes much cleaner:</span></p><div><pre dir="ltr"><code>- hosts: webservers
  roles:
    - nginx</code></pre></div><h3><span>What each folder does</span></h3><div><div><div>
Folder | Purpose
-- | --
tasks/ | Main automation tasks
handlers/ | Actions triggered by notify, e.g. restart service
templates/ | Jinja2 configuration templates
files/ | Static files to copy
vars/ | Role variables with higher precedence
defaults/ | Default variables; easy to override
meta/ | Role dependencies/metadata

</div></div></div><h3><span>Real DevOps example</span></h3><p><span>You could create:</span></p><div><pre dir="ltr"><code>roles/
├── docker/
├── nginx/
├── jenkins/
├── java/
└── kubernetes/</code></pre></div><p><span>Then reuse them across different environments:</span></p><div><pre dir="ltr"><code>- hosts: dev
  roles:
    - java
    - docker

- hosts: prod
  roles:
    - java
    - docker
    - nginx</code></pre></div><h3><span>Interview answer</span></h3><blockquote><p><strong><span>"Ansible role is a reusable and standardized structure for organizing Ansible automation. It separates tasks, variables, templates, files, and handlers into predefined directories, making automation modular, maintainable, and reusable across different environments."</span></strong></p></blockquote><p><strong><span>Key point:</span></strong><br><strong><span>Playbook = what you want to automate</span></strong><br><strong><span>Role = reusable structure containing the automation logic</span></strong></p></body></html><!--EndFragment-->
</body>
</html>