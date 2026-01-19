# Решение проблем на Linux

## Tray-иконка

### GNOME: иконка не отображается

**Проблема:** GNOME по умолчанию не поддерживает системный трей (AppIndicator/StatusNotifier).

**Решение 1: Установить расширение AppIndicator**

```bash
# Через браузер
# Откройте: https://extensions.gnome.org/extension/615/appindicator-support/
# Нажмите переключатель для установки

# Или через CLI (Fedora/Ubuntu)
sudo dnf install gnome-shell-extension-appindicator  # Fedora
sudo apt install gnome-shell-extension-appindicator  # Ubuntu

# Включить расширение
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com

# Перезапустить GNOME Shell (Alt+F2, затем 'r' и Enter)
```

**Решение 2: Использовать альтернативы**

```bash
# CLI команда
usagebar status

# Настроить хоткей в config.json
{
  "system": {
    "hotkey": "Ctrl+Shift+U"
  }
}

# Интеграция с waybar
usagebar status --waybar
```

### KDE Plasma: иконка слишком маленькая / большая

**Проблема:** Неправильный размер иконки в системном трее.

**Решение:**
1. Правый клик на системном трее → "Configure System Tray"
2. Найдите UsageBar в списке
3. Настройте размер или видимость

### i3/Sway: нет системного трея

**Проблема:** Минималистичные WM не имеют встроенного трея.

**Решение для i3:**

```bash
# Установить trayer
sudo apt install trayer  # Debian/Ubuntu
sudo pacman -S trayer    # Arch

# Добавить в ~/.config/i3/config
exec --no-startup-id trayer --edge top --align right --widthtype request --transparent true --tint 0x000000

# Или использовать polybar с модулем tray
```

**Решение для Sway:**

```bash
# Установить waybar
sudo apt install waybar  # Debian/Ubuntu
sudo pacman -S waybar    # Arch

# Добавить в ~/.config/waybar/config
{
  "modules-right": ["tray", ...],
  "tray": {
    "spacing": 10
  }
}
```

### Wayland: иконка не кликабельна

**Проблема:** Некоторые Wayland композиторы не полностью поддерживают XDG StatusNotifier.

**Решение:**
1. Используйте контекстное меню (правый клик)
2. Добавьте пункт "Open Dashboard" в меню
3. Используйте CLI: `usagebar --show`

## CLI провайдеры

### Claude Code: CLI команды не работают

**Проблема:** UsageBar не может выполнить команды Claude Code CLI.

**Диагностика:**
```bash
# Проверить наличие бинарника в PATH
which claude

# Попробовать выполнить команду вручную
claude usage --json
claude usage

# Запустить диагностику
usagebar doctor
```

**Решения:**

1. **Бинарник не в PATH:**
   ```json
   {
     "providers": {
       "claudeCode": {
         "binaryPath": "/custom/path/to/claude"
       }
     }
   }
   ```

2. **Нет прав на выполнение:**
   ```bash
   chmod +x $(which claude)
   ```

3. **Claude Code не установлен:**
   - Установите Claude Code CLI
   - Проверьте версию: `claude --version`
   - Убедитесь, что используете Claude Code (CLI), а не Claude.ai (веб)

### Codex CLI: CLI команды не работают

**Диагностика:**
```bash
# Проверить наличие бинарника
which codex

# Попробовать выполнить команду
codex usage --json
codex usage
```

**Решение:** Аналогично Claude Code — укажите путь к бинарнику вручную или проверьте права на выполнение.

## Производительность

### Высокое потребление CPU

**Проблема:** UsageBar использует много CPU.

**Диагностика:**
```bash
# Проверить процессы
htop -p $(pgrep -f usagebar)

# Проверить логи
tail -f ~/.config/usagebar/logs/*.log
```

**Решения:**

1. **Увеличить интервал polling:**
   ```json
   {
     "polling": {
       "intervalSeconds": 120,
       "minIntervalSeconds": 60
     }
   }
   ```

2. **Отключить адаптивный polling:**
   ```json
   {
     "polling": {
       "adaptiveEnabled": false
     }
   }
   ```

3. **Уменьшить количество провайдеров:**
   ```json
   {
     "providers": {
       "codexCli": { "enabled": false }
     }
   }
   ```

### Утечка памяти

**Проблема:** Память постоянно растёт.

**Решение:**
1. Обновите до последней версии
2. Создайте issue с логами и выводом:
   ```bash
   usagebar doctor
   cat /proc/$(pgrep -f usagebar-sidecar)/status | grep -E 'VmRSS|VmSize'
   ```

## Уведомления

### Уведомления не показываются

**Проблема:** Desktop notifications не работают.

**Диагностика:**
```bash
# Проверить notification daemon
notify-send "Test" "Test notification"
```

**Решения:**

1. **Установить notification daemon:**
   ```bash
   # GNOME/Ubuntu
   sudo apt install gnome-shell

   # KDE
   # Встроен в Plasma

   # i3/Sway
   sudo apt install dunst  # или mako для Sway
   ```

2. **Запустить daemon:**
   ```bash
   # dunst
   dunst &

   # mako
   mako &
   ```

3. **Проверить D-Bus:**
   ```bash
   dbus-send --print-reply --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.ListNames | grep -i notif
   ```

## Автозапуск

### systemd сервис не запускается

**Диагностика:**
```bash
systemctl --user status usagebar
journalctl --user -u usagebar -f
```

**Решения:**

1. **Проверить путь к бинарнику:**
   ```bash
   which usagebar
   # Обновить ExecStart в usagebar.service
   ```

2. **Проверить графическую сессию:**
   ```bash
   # Убедиться что запускается после graphical-session.target
   systemctl --user list-dependencies usagebar
   ```

3. **Запустить вручную для отладки:**
   ```bash
   systemctl --user stop usagebar
   /usr/bin/usagebar serve 2>&1 | tee /tmp/usagebar-debug.log
   ```

## Сбор информации для отчёта

При создании issue включите:

```bash
# Версия и окружение
usagebar --version
uname -a
echo $XDG_CURRENT_DESKTOP
echo $WAYLAND_DISPLAY

# Диагностика
usagebar doctor

# Логи (последние 100 строк)
tail -100 ~/.config/usagebar/logs/*.log

# Конфигурация (без токенов!)
cat ~/.config/usagebar/config.json | grep -v -E 'token|Token'
```
