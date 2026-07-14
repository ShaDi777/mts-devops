# Homework-1 | Ansible
## Шаланов Дмитрий Владиславович M3402

---

## Описание роли [здесь](roles/nginx/README.md)

---

### Ссылки

#### vm1:
http://group-2-st-20-1.itmo.devops-teta.ru

https://group-2-st-20-1.itmo.devops-teta.ru:10239/

#### vm2
http://group-2-st-20-2.itmo.devops-teta.ru

https://group-2-st-20-2.itmo.devops-teta.ru:10240/

---

### Как запускать:

Можно запустить сразу на всех хостах с помощью команды: `ansible-playbook -i inventory/prod/hosts.yml playbook.yml`

Либо только на один хост, а ниже пример такого запуска: `ansible-playbook -i inventory/prod/hosts.yml playbook.yml --limit vm2`

![ansible](images_readme/ansible_full_run.png)

---

### Переменные хостов
В `inventory/prod/host_vars` для каждого хоста определены их домены и ssl порты, которые переопределяют default vars роли и используются (так как host_vars более приоритетные)

---

### Результат

80 порт проксируется на https/ssl порт
![http](images_readme/http_redirect.png)

По ssl порту можно увидеть статический контент и 'действительный' сертификат (так как при использовался LetsEncrypt)
![http](images_readme/https_with_cert.png)
