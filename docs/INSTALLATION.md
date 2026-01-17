# Установка UsageBar

## Системные требования

### Windows
- Windows 10 (1809) или новее
- x64 архитектура
- ~100 MB свободного места

### Linux
- Ubuntu 22.04+ / Fedora 38+ / Arch Linux
- x64 архитектура
- GTK 3.24+ и WebKitGTK 4.1+
- ~100 MB свободного места

## Установка из релизов

### Windows

1. Скачайте `UsageBar-x.x.x-win-x64.msi` со страницы [Releases](https://github.com/DadonovAleksandr/usage-bar/releases)
2. Запустите установщик
3. Следуйте инструкциям мастера установки
4. UsageBar появится в системном трее после установки

**Портативная версия:**
1. Скачайте `UsageBar-x.x.x-win-x64.zip`
2. Распакуйте в любую папку
3. Запустите `UsageBar.exe`

### Linux

#### AppImage (универсальный)

```bash
# Скачать
wget https://github.com/DadonovAleksandr/usage-bar/releases/download/vX.X.X/UsageBar-x.x.x-linux-x64.AppImage

# Сделать исполняемым
chmod +x UsageBar-x.x.x-linux-x64.AppImage

# Запустить
./UsageBar-x.x.x-linux-x64.AppImage
```

#### Debian/Ubuntu (.deb)

```bash
# Скачать
wget https://github.com/DadonovAleksandr/usage-bar/releases/download/vX.X.X/UsageBar-x.x.x-linux-x64.deb

# Установить
sudo dpkg -i UsageBar-x.x.x-linux-x64.deb

# Если есть проблемы с зависимостями
sudo apt-get install -f
```

#### Arch Linux (AUR)

```bash
# С помощью yay
yay -S usagebar-bin

# Или paru
paru -S usagebar-bin
```

## Настройка Desktop Environment (Linux)

### GNOME

GNOME по умолчанию не поддерживает tray-иконки. Установите расширение:

1. Откройте https://extensions.gnome.org/extension/615/appindicator-support/
2. Установите расширение AppIndicator
3. Перезапустите UsageBar

**Альтернатива без расширения:**
- Используйте CLI: `usagebar status`
- Или хоткей (настраивается в конфигурации)

### KDE Plasma / XFCE / Cinnamon / MATE

Работает из коробки.

### i3 / Sway

Убедитесь, что запущен системный трей:
- **i3**: добавьте в конфиг `exec --no-startup-id /usr/lib/xfce4/panel/wrapper-2.0 --plugin indicator-plugin`
- **Sway**: используйте `waybar` с модулем `tray`

## Автозапуск

### Windows

1. Откройте настройки UsageBar
2. Включите "Запускать при старте системы"

Или вручную добавьте ярлык в `shell:startup`.

### Linux

#### systemd (рекомендуется)

```bash
# Создать файл сервиса
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/usagebar.service << EOF
[Unit]
Description=UsageBar - AI Usage Monitor
After=graphical-session.target

[Service]
ExecStart=/usr/bin/usagebar
Restart=on-failure

[Install]
WantedBy=graphical-session.target
EOF

# Включить и запустить
systemctl --user enable usagebar
systemctl --user start usagebar
```

#### XDG Autostart

```bash
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/usagebar.desktop << EOF
[Desktop Entry]
Type=Application
Name=UsageBar
Exec=/usr/bin/usagebar
Icon=usagebar
Comment=AI Usage Monitor
Categories=Utility;
StartupNotify=false
EOF
```

## Сборка из исходников

См. [CONTRIBUTING.md](../CONTRIBUTING.md) для инструкций по сборке.

## Удаление

### Windows

1. Откройте "Установка и удаление программ"
2. Найдите UsageBar
3. Нажмите "Удалить"

Для полного удаления данных удалите папку `%APPDATA%\UsageBar`.

### Linux

```bash
# Для .deb
sudo dpkg -r usagebar

# Удалить данные
rm -rf ~/.config/usagebar
```

## Проверка установки

```bash
# Проверить версию
usagebar --version

# Проверить статус
usagebar status

# Диагностика (после MVP)
usagebar doctor
```
