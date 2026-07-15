# MTS DevOps — Домашние задания

---

## Структура репозитория

Репозиторий содержит три работы, каждая из которых посвящена отдельной теме DevOps-практик:

| Задание | Тема | Описание |
|---------|------|----------|
| [homework1](homework1/) | **Ansible** | Автоматизация развертывания и конфигурации серверов с помощью Ansible |
| [homework2](homework2/) | **CI/CD + Docker** | Непрерывная интеграция и доставка, контейнеризация приложений |
| [homework3](homework3/) | **Kubernetes + Helm** | Оркестрация контейнеров, развертывание в K8s с помощью Helm |

---

## 📋 Краткое описание заданий

### Homework 1 — Ansible

Настройка веб-серверов с помощью Ansible:
- Роль nginx для настройки reverse proxy
- SSL-сертификаты от Let's Encrypt
- Перенаправление HTTP → HTTPS
- Управление конфигурацией через inventory и host_vars

📖 [Подробнее о homework1 →](homework1/README.md)

---

### Homework 2 — GitLab CI/CD + Docker

Приложение "Счетчик" с полным циклом CI/CD:
- **counter-backend** — бэкенд на Python (Poetry)
- **counter-frontend** — фронтенд на Next.js
- **counter-proxy** — nginx reverse proxy
- **counter-deploy** — Docker Compose развертывание
- **ci-templates** — шаблоны GitLab CI/CD

**Возможности:**
- Автоматический деплой на prod
- Ручной откат версий (rollback) для backend/frontend

📖 [Подробнее о homework2 →](homework2/)

---

### Homework 3 — Kubernetes + Helm

Развертывание приложения "Счетчик" в Kubernetes:
- **counter-backend** — бэкенд (Python)
- **counter-frontend** — фронтенд (Next.js)
- **counter-deploy** — Helm чарты для K8s
- **ci-templates** — GitLab CI/CD для K8s

📖 [Подробнее о homework3 →](homework3/)
