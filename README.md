Вот готовый файл README.md, адаптированный под GitHub. Текст переведен на русский язык, технические команды оформлены в соответствующие блоки кода, а структура оптимизирована для удобного чтения в репозитории.

# Fedora KDE → Легковесный хост (Руководство по оптимизации)
«Чистая, минималистичная и контролируемая настройка Fedora KDE для архитектуры с приоритетом контейнеров и изоляцией на базе VM»
---## 📌 Цель
Трансформировать стандартную систему Fedora KDE в:- ⚙️ Легковесный хост.- 🔐 Систему с уменьшенной поверхностью атаки.- 🧩 Базу для контейнеров (Podman / Distrobox).- 🖥 Базу для виртуальных машин (KVM/QEMU).- 🎯 Предсказуемую среду без лишнего «фонового шума».
---## 🧠 Философия архитектуры
**Хост (Fedora KDE)**
├── Минимальные системные службы
├── Чистый KDE (без PIM / индексации)
├── SELinux + firewalld
├── **Podman / Distrobox** (DEV / DIRTY зоны)
└── **VM** (CLEAN зона)
---## 📊 Результат (после оптимизации)

| Метрика | До | После |
| :--- | :--- | :--- |
| RAM (простой) | ~3.4 GB | ~1.8 GB |
| Фоновые службы | Много | Минимум |
| Akonadi / MariaDB | Присутствуют | Удалены |
| Индексация KDE | Включена | Выключена |
---## ⚙️ Этап 1 — Отключение системных служб### ❌ Отключение ABRT (отчеты об ошибках)```bash
sudo systemctl disable --now abrtd.service
sudo systemctl disable --now abrt-journal-core.service
sudo systemctl disable --now abrt-oops.service
sudo systemctl disable --now abrt-xorg.service
sudo systemctl disable --now abrt-vmcore.service

## ❌ Отключение ожидания сети при загрузке

sudo systemctl disable --now NetworkManager-wait-online.service

## ❌ Отключение Avahi (mDNS)

sudo systemctl disable --now avahi-daemon.service
sudo systemctl disable --now avahi-daemon.socket

## ❌ Отключение CUPS (печать)

sudo systemctl disable --now cups.service
sudo systemctl disable --now cups.socket

## ❌ Отключение неиспользуемых служб

sudo systemctl disable --now gssproxy.service
sudo systemctl disable --now tuned.service tuned-ppd.service
sudo systemctl disable --now switcheroo-control.service
sudo systemctl disable --now mcelog.service
sudo systemctl disable --now smartd.service

## ❌ Маскировка автоактивируемых служб

sudo systemctl mask passim.service
sudo systemctl mask fwupd.service

## ❌ Удаление остатков гостевых дополнений VM

sudo systemctl disable --now vboxservice.service
sudo systemctl disable --now vmtoolsd.service
sudo systemctl disable --now vgauthd.service

## ❌ Удаление служб Live-инсталлятора

sudo systemctl disable --now livesys.service livesys-late.service

------------------------------
## 🧠 Этап 2 — Очистка KDE## ❌ Отключение Baloo (индексатор файлов)

systemctl --user stop kde-baloo.service
systemctl --user disable kde-baloo.service
rm -rf ~/.local/share/baloo

## ❌ Отключение KDE Activities

systemctl --user mask plasma-kactivitymanagerd.service

## ❌ Очистка автозагрузки

mkdir -p ~/.config/autostart
for f in \
  org.kde.discover.notifier.desktop \
  org.kde.kalendarac.desktop \
  sealertauto.desktop \
  geoclue-demo-agent.desktopdo
  cp /etc/xdg/autostart/$f ~/.config/autostart/
  echo "Hidden=true" >> ~/.config/autostart/$fdone

------------------------------
## 💣 Этап 3 — Удаление KDE PIM (Akonadi)## ❌ Полное удаление стека PIM

sudo dnf remove akonadi* kdepim* kmail korganizer kontact

🔥 Что будет удалено:

* Сервер Akonadi.
* Почта KDE (KMail).
* Календарь и Контакты.
* Бэкенд MariaDB.
* Сопутствующие фоновые процессы.

📉 Эффект:

* Экономия от 300 до 800 МБ RAM.
* Минус 10+ активных процессов.
* Отсутствие фоновой базы данных.

------------------------------
## 🔧 Этап 4 — Опциональные правки KDE## ❌ Отключение специальных возможностей (Accessibility)

cp /etc/xdg/autostart/kaccess.desktop ~/.config/autostart/
echo "Hidden=true" >> ~/.config/autostart/kaccess.desktop

## ⚠️ Что стоит оставить (на ваше усмотрение)

| Компонент | Решение |
|---|---|
| Bluetooth | Оставить (для ручного использования) |
| KDE Connect | Оставить |
| PipeWire | Оставить |
| firewalld | Оставить |
| SELinux | Оставить |

------------------------------
## 🔐 Базовая безопасность
✔ Включено:

* SELinux (режим enforcing).
* firewalld.
* Минимум активных служб.
* Отсутствие ненужных сетевых демонов.

❗ Удалено:

* Avahi.
* ABRT.
* Службы PIM.
* Службы индексации.

------------------------------
## 🧠 Итоговая роль системы
Задачи хоста:

* ✔ Запуск контейнеров.
* ✔ Запуск виртуальных машин.
* ✔ Минималистичный GUI.
* ✔ Стабильная база.

НЕ используется для:

* ❌ Прямой разработки (используйте контейнеры).
* ❌ Небезопасного серфинга.
* ❌ Тяжелых рабочих нагрузок вне изоляции.

------------------------------
## 🧩 Следующий шаг (Архитектура)
Рекомендуемая схема использования:
Хост (Fedora KDE)
│
├── Distrobox (DEV)
│ └── VS Code
│
├── Podman (DIRTY)
│ └── Браузер
│
└── VM (CLEAN)
└── Конфиденциальные задачи
------------------------------
## ⚠️ Важные примечания

* ❗ Контейнеры ≠ Изоляция уровня VM: Контейнеры используют общее ядро. Для задач с высоким уровнем доверия используйте виртуальные машины.
* ❗ Рабочие столы KDE ≠ Безопасность: Это лишь разделение интерфейса, а не изоляция процессов.

------------------------------
## 🚀 Резюме

* ✔ Система очищена.
* ✔ Потребление RAM снижено.
* ✔ Количество служб минимизировано.
* ✔ KDE оптимизирован.
* ✔ Система готова к работе в качестве модульной архитектуры.

------------------------------

