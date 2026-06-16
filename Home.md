# TorrentMonitor в Docker — Вики

Добро пожаловать в документацию проекта **TorrentMonitor Dockerized** — контейнера Docker для
[TorrentMonitor](https://github.com/ElizarovEugene/TorrentMonitor), веб-приложения для
отслеживания и автоматической загрузки торрентов с различных трекеров.

Этот раздел вики содержит подробные пошаговые инструкции с примерами: от установки Docker
до тонкой настройки контейнера, интеграции с Sonarr и связки с TOR + Transmission.

> 📌 Если вам нужна краткая справка — смотрите [README](https://github.com/alfonder/torrentmonitor-dockerized/blob/master/README.md).
> Эта вики предназначена для подробного изучения.

---

## С чего начать

Если вы здесь впервые, пройдите по шагам:

1. **[Установка Docker](Installing-Docker)** — установка Docker на Linux, Windows и macOS.
2. **[Быстрый старт](Quick-Start)** — запуск контейнера за 5 минут.
3. **[Настройка и использование](Configuration-and-Usage)** — первый вход в веб-интерфейс и работа с приложением.

---

## Содержание

### Установка и запуск
- **[Установка Docker](Installing-Docker)** — все способы установить Docker.
- **[Запуск на NAS (Synology, QNAP)](NAS-Synology-QNAP)** — есть ли Docker на вашем NAS и как быть, если его нет.
- **[Быстрый старт](Quick-Start)** — минимальный рабочий пример.
- **[Запуск через `docker run`](Run-with-docker-run)** — подробно про запуск одной командой.
- **[Запуск через Docker Compose](Run-with-Docker-Compose)** — рекомендуемый способ для постоянной эксплуатации.

### Конфигурация
- **[Переменные окружения](Environment-Variables)** — полный справочник всех переменных.
- **[Тома и постоянные данные](Volumes-and-Data)** — как не потерять базу и торренты.
- **[Настройка и использование](Configuration-and-Usage)** — веб-интерфейс, клиенты, трекеры.

### Сценарии использования
- **[Интеграция с Sonarr](Sonarr-Integration)** — связка с Sonarr + qBittorrent.
- **[TorrentMonitor + TOR + Transmission](TOR-and-Transmission)** — обход блокировок трекеров.

### Эксплуатация
- **[Обновление и обслуживание](Updating-and-Maintenance)** — обновление образа, бэкапы, логи.
- **[Решение проблем](Troubleshooting)** — частые ошибки и их решения.
- **[Платформы, теги и версии](Platforms-Tags-and-Versions)** — поддерживаемые архитектуры и теги образов.

---

## Что такое TorrentMonitor

TorrentMonitor — это веб-приложение на PHP, которое:

- следит за страницами раздач на торрент-трекерах;
- обнаруживает обновления (новые серии, новые версии раздач, изменения в группах релизов);
- автоматически скачивает свежие `.torrent`-файлы или передаёт их в торрент-клиент
  (Transmission, qBittorrent, Deluge и др.);
- работает по расписанию (cron) внутри контейнера.

Контейнер собран на базе **Alpine Linux** с **Nginx** и **PHP 8.5**.

### Поддерживаемые трекеры

**Отслеживание обновлений тем:** anidub.com, animelayer.ru, baibako.tv, booktracker.org,
casstudio.tv, hamsterstudio.org, kinozal.me, lostfilm.tv, newstudio.tv, nnmclub.to,
pornolab.net, riperam.org, rustorka.com, rutor.info, **rutracker.org**, tfile.cc

**Отслеживание групп релизов:** booktracker.org, nnm-club.ru, pornolab.net, rutracker.org, tfile.me

**Парсинг лент:** baibako.tv, hamsterstudio.org, lostfilm.tv (+ собственное зеркало), newstudio.tv

---

## Благодарности

Особая благодарность [nawa](https://github.com/nawa) за создание оригинального проекта
`torrentmonitor-dockerized`, который вдохновил на этот форк, и
[Евгению Елизарову](https://github.com/ElizarovEugene) за само приложение TorrentMonitor.
