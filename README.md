# Production-ready веб-сервер на Podman (RHEL 9)

Первый проект моего портфолио в области Linux System Administration / DevOps.

## О проекте
Настроен полноценный веб-сервер с использованием **Podman** (rootless), persistent volumes и автоматическим запуском через **systemd user units**.

## Технологии и инструменты
- **ОС**: Red Hat Enterprise Linux 9.8
- **Контейнеризация**: Podman 5.8.2
- **Веб-сервер**: Nginx (alpine)
- **Автоматизация**: systemd (user mode)
- **Безопасность**: Firewalld, SELinux, SSH по ключу

## Особенности проекта
- Persistent Volume — файлы сайта хранятся на хосте
- Автозапуск контейнера при старте системы
- Rootless режим Podman (без root)
- SELinux метка
- Удобный SSH-доступ по ключу
