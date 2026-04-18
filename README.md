## Fedora KDE — оптимизация под лёгкий хост

«Превращение стандартной Fedora KDE в минимальный, контролируемый хост для архитектуры: контейнеры + виртуальные машины»

---

## Цель

Получить систему:

- **Лёгкую** (минимум RAM и сервисов)  
- **С минимальной поверхностью атаки**  
- **Базу под Podman / Distrobox**  
- **Базу под KVM/QEMU (виртуалки)**  
- **Предсказуемое поведение** (без фонового мусора)

---

## Архитектурная идея

Host (Fedora KDE)  
├── Минимальные systemd сервисы  
├── Чистый KDE (без PIM / индексации)  
├── SELinux + firewalld  
├── Podman / Distrobox (DEV / DIRTY)  
└── VM (CLEAN зона)

---

## Результат

| Параметр | До | После |
|---|---:|---:|
| RAM (idle) | ~3.4 GB | ~1.8 GB |
| Фоновые сервисы | много | минимально |
| Akonadi / MariaDB | есть | удалены |
| Индексация KDE | включена | отключена |

---

## Этап 1 — отключение сервисов

Отключение ABRT (сбор ошибок)
```bash
sudo systemctl disable --now abrtd.service
sudo systemctl disable --now abrt-journal-core.service
sudo systemctl disable --now abrt-oops.service
sudo systemctl disable --now abrt-xorg.service
sudo systemctl disable --now abrt-vmcore.service
```

Убираем задержку загрузки сети
```bash
sudo systemctl disable --now NetworkManager-wait-online.service
```

Отключаем Avahi (mDNS)
```bash
sudo systemctl disable --now avahi-daemon.service
sudo systemctl disable --now avahi-daemon.socket
```

Отключаем печать (CUPS)
```bash
sudo systemctl disable --now cups.service
sudo systemctl disable --now cups.socket
```

Отключаем лишние сервисы
```bash
sudo systemctl disable --now gssproxy.service
sudo systemctl disable --now tuned.service tuned-ppd.service
sudo systemctl disable --now switcheroo-control.service
sudo systemctl disable --now mcelog.service
sudo systemctl disable --now smartd.service
```

Жёсткое отключение авто-сервисов (mask)
```bash
sudo systemctl mask passim.service
sudo systemctl mask fwupd.service
```

Удаляем хвосты виртуалок
```bash
sudo systemctl disable --now vboxservice.service
sudo systemctl disable --now vmtoolsd.service
sudo systemctl disable --now vgauthd.service
```

Удаляем live installer
```bash
sudo systemctl disable --now livesys.service livesys-late.service
```

---

## Этап 2 — очистка KDE

Отключаем Baloo (индексация файлов)
```bash
systemctl --user stop kde-baloo.service
systemctl --user disable kde-baloo.service
rm -rf ~/.local/share/baloo
```

Отключаем Activities
```bash
systemctl --user mask plasma-kactivitymanagerd.service
```

Убираем автозапуск лишнего
```bash
mkdir -p ~/.config/autostart

for f in \
  org.kde.discover.notifier.desktop \
  org.kde.kalendarac.desktop \
  sealertauto.desktop \
  geoclue-demo-agent.desktop
do
  cp /etc/xdg/autostart/$f ~/.config/autostart/
  echo "Hidden=true" >> ~/.config/autostart/$f
done
```

---

## Этап 3 — удаление KDE PIM (Akonadi)

Полное удаление
```bash
sudo dnf remove akonadi* kdepim* kmail korganizer kontact
```

Что удаляется

- Akonadi (сервер)  
- KMail  
- Календарь  
- Контакты  
- MariaDB  
- Фоновые демоны

Эффект

- -300 → -800 MB RAM  
- -10+ процессов  
- Удаление фоновой БД

---

## Этап 4 — доп. оптимизация

Отключаем accessibility
```bash
cp /etc/xdg/autostart/kaccess.desktop ~/.config/autostart/
echo "Hidden=true" >> ~/.config/autostart/kaccess.desktop
```

Что оставляем

| Компонент | Решение |
|---|---|
| Bluetooth | оставить |
| KDE Connect | оставить |
| PipeWire | оставить |
| firewalld | оставить |
| SELinux | оставить |

---

## Безопасность

Включено

- SELinux (enforcing)  
- firewalld  
- минимум сервисов

Убрано

- Avahi  
- ABRT  
- KDE PIM  
- Индексация

---

## Роль системы

Хост используется для:

- запуск контейнеров  
- запуск VM  
- базовой работы

НЕ используется для:

- разработки напрямую  
- опасного серфинга  
- тяжёлых задач

---

## Архитектура дальше

Рекомендуемая схема:

Host (Fedora KDE)  
│  
├── Distrobox (DEV)  
│     └── VS Code  
│  
├── Podman (DIRTY)  
│     └── браузер  
│  
└── VM (CLEAN)  
      └── безопасная работа

---

## Важно

Контейнер ≠ VM

- контейнеры делят ядро  
- VM — полноценная изоляция

KDE Workspace ≠ безопасность

- только визуальное разделение  
- не изоляция

---

## Итог

- система очищена  
- RAM снижена  
- сервисы минимизированы  
- KDE оптимизирован  
- готова под контейнеры и VM

---

## Статус

✔ Хост готов для модульной архитектуры

---
