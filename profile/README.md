![FluxShell](./banner.svg)

# ❯_ FluxShell

**Терминал. SSH/SFTP. Sync 2.0 E2EE. FluxShell Remote. Android и Windows.**  
**Terminal. SSH/SFTP. E2EE Sync 2.0. FluxShell Remote. Android and Windows.**

[Официальный сайт / Website](https://fluxshell.github.io/) · [Скачать / Download](https://fluxshell.github.io/download.html) · [Релизы / Releases](https://github.com/FluxShell/fluxshell-releases/releases) · [Документация / Docs](https://fluxshell.github.io/docs.html) · [Issues](https://github.com/FluxShell/fluxshell-app/issues)

FluxShell — бесплатный терминал, SSH/SFTP-клиент, рабочее пространство разработчика и средство удалённого управления для Android и Windows (на основе Termux, GPL-3.0-only). Без рекламы, обязательной регистрации и платных подписок.  
FluxShell is a free terminal, SSH/SFTP client, developer workspace and remote control tool for Android and Windows (based on Termux, GPL-3.0-only), with no ads, mandatory registration or paid subscriptions.

## Актуальные версии / Current versions

| Компонент / Component | Версия / Version | Канал / Channel |
| --- | --- | --- |
| **FluxShell Android** | `0.1.0-alpha.4.5.7` (versionCode 32, ARM64, signed APK) | Alpha (предварительный) |
| **FluxShell Desktop** (Windows x64) | `0.1.0-alpha.8.8` (предыдущая 8.7 в релизах) | Alpha (предварительный) |
| **FluxShell Relay** (self-hosted) | `1.0.1` (исходники и Docker Compose + Caddy) | Alpha |

Все текущие сборки — **предварительные Alpha**. Стабильный канал обновлений пока не содержит релизов. / All current builds are **pre-release Alpha**; the Stable update channel has no release yet.

## Компоненты / Components

| Репозиторий / Repository | Назначение / Purpose |
| --- | --- |
| [fluxshell-app](https://github.com/FluxShell/fluxshell-app) | Исходники Android, Windows Desktop и Relay, документация, F-Droid-заметки / Android, Windows Desktop and Relay sources, docs, F-Droid notes |
| [fluxshell-releases](https://github.com/FluxShell/fluxshell-releases) | Официальные подписанные релизы: APK, Setup.exe, архив Relay, SHA256SUMS / Official signed releases: APK, Setup.exe, Relay archive, SHA256SUMS |
| [fluxshell.github.io](https://github.com/FluxShell/fluxshell.github.io) | Официальный сайт RU/EN: загрузка, инструкции, гайд по Relay, FAQ, безопасность / Official RU/EN website |
| [fluxshell-repository](https://github.com/FluxShell/fluxshell-repository) | Подписанный APT-репозиторий и HTTPS-манифесты обновлений Android/Windows / Signed APT repository and Android/Windows update manifests |
| [fluxshell-packages](https://github.com/FluxShell/fluxshell-packages) | Рецепты сборки Linux-пакетов для FluxShell / Linux package build recipes and tooling |
| [.github](https://github.com/FluxShell/.github) | Профиль организации и оформление / Organization profile and branding |

## Возможности / Features

- **Терминал / Terminal:** Termux-оболочка на Android, ConPTY (PowerShell/CMD/WSL) на Windows, вкладки, поиск, настройка шрифта.
- **SSH, SFTP, tmux, ProxyJump:** профили и группы, ключи/пароли/SSH Agent, проверка ключа сервера, постоянные tmux-сессии, jump-хосты, очередь передач SFTP и редактор.
- **Flux AI:** Codex (Windows локально/по SSH; Android в SSH-сессии), OpenCode (Windows ACP), OpenAI-совместимый API (Windows). Пользователь подключает собственный аккаунт или API-ключ.
- **Sync 2.0 · E2EE:** ECDSA P-256, ECDH P-256 + HKDF-SHA256, AES-256-GCM; синхронизация профилей, настроек и (по отдельному согласию) паролей SSH; приватные SSH-ключи и AI-ключи не передаются. Режимы LAN, Cloud, Self-hosted, AUTO.
- **FluxShell Remote:** управление Windows-ПК с Android или другого ПК; выключен по умолчанию, права на доверенное устройство, обязательное подтверждение каждого сеанса, видимый индикатор и мгновенное отключение; без unattended-доступа.
- **Безопасные обновления:** Android — HTTPS-манифест, SHA-256 и проверка подписи APK, установка с подтверждением (F-Droid-сборка без self-update); Windows 8.4+ — выбор канала Alpha/Stable, HTTPS-манифест, проверка SHA-256, без автоустановки.
- **Встроенное руководство:** 28 статей RU/EN, поиск, 6 мастеров настройки, работа без интернета.

## Установка / Install

- **Android:** подписанный ARM64 APK из [релизов](https://github.com/FluxShell/fluxshell-releases/releases) — `FluxShell-0.1.0-alpha.4.5.7-arm64.apk`, существующий сертификат FluxShell (`ac3a688b…b555f`).
- **Windows:** `FluxShell-0.1.0-alpha.8.8-Setup-x64.exe` из [релизов](https://github.com/FluxShell/fluxshell-releases/releases) (self-contained, x64). Alpha-установщик без Authenticode — проверяйте SHA-256.
- **Relay:** архив исходников `FluxShell-Relay-1.0.1-src.tar.gz` и инструкция на [сайте](https://fluxshell.github.io/relay.html).

## Безопасность и статус / Security and status

- E2EE, HTTPS с проверкой сертификатов и ограничения доступа не ослабляются; секреты, пароли, ключи, базы данных и конфигурация серверов не публикуются.
- **Честно о проверках:** на физическом устройстве iQOO I2405 (Android 15, QA-сборка 4.5.5/4.5.7) проверены Sync 2.0 Android↔Windows и FluxShell Remote Android→Windows через публичный Relay (PASS). Не проверялись: Windows→Windows Remote, live MFA/приглашения/лимиты, восстановление бэкапа Relay, часть разделов Android UI; независимый аудит безопасности не проводился.
- Поддержка и сообщения об ошибках: [Issues](https://github.com/FluxShell/fluxshell-app/issues). Уязвимости — через приватные GitHub Security Advisories, см. [SECURITY.md](https://github.com/FluxShell/fluxshell-app/blob/main/SECURITY.md).

---

**Built for people who work beyond the desktop.**
