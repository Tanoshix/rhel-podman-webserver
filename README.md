# Проект 1: Production-ready стек на RHEL 9 с Podman

## О проекте
Первый проект моего портфолио. Стек на Red Hat Enterprise Linux 9 с использованием контейнеризации Podman.

## Технологии
- **ОС**: Red Hat Enterprise Linux 9.8
- **Контейнеризация**: Podman (rootless)
- **Сервисы**:
  - Nginx (веб-сервер)
  - PostgreSQL (база данных)
  - Zabbix (мониторинг)
- **Автоматизация**: systemd user units
- **Безопасность**: SELinux флаги, Firewalld, SSH по ключу

## Архитектура
- Все сервисы работают в отдельных контейнерах
- Persistent volumes для данных
- Автозапуск при старте системы
- Reverse Proxy (в Проекте 2)
