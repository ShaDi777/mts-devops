# counter-deploy

## homework3 - Шаланов Дмитрий

## namespace - shalanov

### ingress: https://shalanov.kube.itmo.devops-teta.ru

### harbor: https://harbor.devops-teta.ru/harbor/projects/235/repositories

---

### frontend: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework3/counter-frontend
### backend: https://git.devops-teta.ru/itmo-1/group-2/shalanov/homework3/counter-backend
### gitlab-runner: https://git.devops-teta.ru/groups/itmo-1/group-2/shalanov/-/runners/1863#/
---

Для того, чтобы был доступ к harbor из kubernetes была выполнена команда (вручную) для добавления секрета:
```
kubectl create secret docker-registry harbor-creds \
 --docker-server=harbor.devops-teta.ru \
 --docker-username=robot_shalanov-itmo+gitlab \
 --docker-password=<password> \
 --docker-email=shalanov@devops-teta.ru \
 -n shalanov
```

---

Для работы с Kubernetes из gitlab-runner добавлена переменная KUBECONFIG https://git.devops-teta.ru/groups/itmo-1/group-2/shalanov/homework3/-/settings/ci_cd 

---
Репозиторий, который занимается деплоем приложений. Для каждого приложения есть соответствующий файл в `/env/prod/`. Эти файлы формата `<app_name>.env` и содержат единственную строчку, которая указывает на расположение образа в Harbor `<app_name>_IMAGE=<harbor_url>`.

В .gitlab-ci.yaml:

Деплой происходит через команду `helm upgrade --install`;

Откат через команду `helm rollback <release> 0`. То есть на одну версию назад
