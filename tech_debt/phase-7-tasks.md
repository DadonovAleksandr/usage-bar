# Фаза 7 — Полировка и упаковка (детальные задачи)

Ниже — детальный план задач и подзадач для Фазы 7. Каждая подзадача содержит описание и пример (код/конфиг/команда), чтобы было понятно, что именно нужно реализовать.

---

## [ ] Task 1 — Версионирование .NET и метаданные сборки (расширение)
**Цель:** расширить метаданные сборки и настроить CI-интеграцию для версионирования через git теги.

> **Базовая реализация в Фазе 1:** `Directory.Build.props` создан в Task 1 Фазы 1 (Subtask 1.4) с базовыми метаданными. Эта задача **расширяет** его для production-сборок.

### 1.1 Проверить и дополнить `Directory.Build.props`
**Описание:** проверить наличие базового `Directory.Build.props` (созданного в Фазе 1) и при необходимости дополнить production-специфичными метаданными.

**Пример:**
```xml
<Project>
  <PropertyGroup>
    <Version>1.0.0</Version>
    <Authors>UsageBar</Authors>
    <Company>UsageBar</Company>
    <Product>UsageBar</Product>
    <Copyright>Copyright (c) UsageBar</Copyright>
  </PropertyGroup>
</Project>
```

### 1.2 Проброс версии из git тега в CI/CD
**Описание:** при сборке тега передавать `/p:Version`, `/p:AssemblyVersion`, `/p:FileVersion`.

**Пример (GitHub Actions, bash):**
```bash
VERSION="${GITHUB_REF_NAME}"
dotnet build /p:Version="$VERSION" /p:AssemblyVersion="$VERSION" /p:FileVersion="$VERSION"
```

### 1.3 Зафиксировать формат версий `X.Y.Z` и `X.Y.Z.W`
**Описание:** задокументировать правила семантического версионирования (SemVer) и поведение для tag/non-tag сборок.

**Форматы версий:**

| Формат | Пример | Назначение |
|--------|--------|------------|
| `X.Y.Z` | `1.0.0`, `1.2.3` | Основной формат для стабильных релизов |
| `X.Y.Z.W` | `1.2.3.1` | Расширенный формат для hotfix или срочных исправлений |

**Семантика компонентов:**
- **X (Major)** — несовместимые изменения API, breaking changes
- **Y (Minor)** — новая функциональность с обратной совместимостью
- **Z (Patch)** — исправления ошибок с обратной совместимостью
- **W (Hotfix)** — срочные исправления между patch-релизами

**Пример (фрагмент дока):**
```md
- Tag build: version comes from git tag (X.Y.Z or X.Y.Z.W)
- Non-tag build: version uses Directory.Build.props (dev builds)
```

**Пример создания релиза:**
```bash
# Стандартный релиз
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0

# Hotfix релиз
git tag -a v1.0.0.1 -m "Hotfix 1.0.0.1"
git push origin v1.0.0.1
```

---

## [ ] Task 2 — Логирование .NET через NLog (стандартизация)
**Цель:** стандартизировать и расширить логирование для production: platform-specific пути, ротация, фильтрация.

> **Базовая реализация в Фазе 1:** NLog подключён в Task 1 Фазы 1 (Subtask 1.5) с базовым консольным и файловым выводом для отладки MVP. Эта задача **стандартизирует** конфигурацию для production.

### 2.1 Проверить NuGet пакеты NLog
**Описание:** убедиться, что `NLog` и `NLog.Web.AspNetCore` подключены (должны быть из Фазы 1).

**Пример (`UsageBar.Api.csproj`):**
```xml
<ItemGroup>
  <PackageReference Include="NLog" Version="5.*" />
  <PackageReference Include="NLog.Web.AspNetCore" Version="5.*" />
</ItemGroup>
```

### 2.2 Создать `nlog.config` с platform-specific путями
**Описание:** настроить файл-таргет с ротацией и консольный таргет с цветом, задать правила уровней. Путь к логам должен соответствовать архитектуре:
- Linux: `~/.config/usagebar/logs/`
- Windows: `%APPDATA%\UsageBar\logs/`

**Пример (`nlog.config`):**
```xml
<?xml version="1.0" encoding="utf-8"?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <!-- Platform-specific log directory -->
  <variable name="logDir" value="${specialfolder:folder=ApplicationData}/UsageBar/logs" />

  <targets>
    <target xsi:type="File" name="file"
            fileName="${logDir}/${shortdate}.log"
            layout="${longdate} | ${level:uppercase=true:padding=-5} | ${message} | ${exception:format=tostring} | ${logger} | ${processid} | ${threadid}" />
    <target xsi:type="ColoredConsole" name="console"
            layout="${longdate} | ${level:uppercase=true:padding=-5} | ${message} | ${exception:format=tostring}">
      <highlight-row condition="level == LogLevel.Error" foregroundColor="Red" />
      <highlight-row condition="level == LogLevel.Warn" foregroundColor="Yellow" />
      <highlight-row condition="level == LogLevel.Info" foregroundColor="White" />
      <highlight-row condition="level == LogLevel.Debug" foregroundColor="Gray" />
    </target>
  </targets>

  <rules>
    <logger name="Microsoft.*" minlevel="Warn" writeTo="file" final="true" />
    <logger name="System.Net.Http.*" minlevel="Warn" writeTo="file" final="true" />
    <logger name="*" minlevel="Info" writeTo="file" />
    <logger name="*" minlevel="Trace" writeTo="console" />
  </rules>
</nlog>
```

**Примечание:** На Linux `ApplicationData` разрешается в `~/.config`, на Windows — в `%APPDATA%`.

### 2.3 Ранняя инициализация NLog в `Program.cs`
**Описание:** логгер должен инициализироваться до `WebApplication.CreateBuilder(...)`, стандартные провайдеры очищаются, в `finally` вызывается `LogManager.Shutdown()`.

**Пример:**
```csharp
using NLog;
using NLog.Web;

var logger = LogManager.Setup()
    .LoadConfigurationFromFile("nlog.config")
    .GetCurrentClassLogger();

try
{
    logger.Info("Starting UsageBar sidecar...");

    var builder = WebApplication.CreateBuilder(args);
    builder.Logging.ClearProviders();
    builder.Host.UseNLog();

    // ... services + app configuration

    app.Run();
}
catch (Exception ex)
{
    logger.Error(ex, "Application stopped because of exception");
    throw;
}
finally
{
    LogManager.Shutdown();
}
```

### 2.4 Убедиться, что директория логов создаётся автоматически
**Описание:** NLog создаёт директорию автоматически, но стоит добавить `createDirs="true"` явно и проверить права на Linux.

**Пример (дополнение к target):**
```xml
<target xsi:type="File" name="file"
        fileName="${logDir}/${shortdate}.log"
        createDirs="true"
        ... />
```

---

## [ ] Task 3 — Self-contained сборка sidecar/CLI (.NET)
**Цель:** получать одиночные self-contained бинарники для win-x64 и linux-x64.

### 3.1 Включить параметры publish в csproj
**Описание:** включить `SelfContained`, `PublishSingleFile`, `IncludeNativeLibrariesForSelfExtract`, и RuntimeIdentifiers.

**Пример (`UsageBar.Api.csproj`):**
```xml
<PropertyGroup>
  <RuntimeIdentifiers>win-x64;linux-x64</RuntimeIdentifiers>
  <SelfContained>true</SelfContained>
  <PublishSingleFile>true</PublishSingleFile>
  <IncludeNativeLibrariesForSelfExtract>true</IncludeNativeLibrariesForSelfExtract>
  <PublishTrimmed>false</PublishTrimmed>
  <EnableCompressionInSingleFile>true</EnableCompressionInSingleFile>
</PropertyGroup>
```

### 3.2 Добавить команды publish для двух платформ
**Описание:** отдельные команды для win-x64 и linux-x64 с единым каталогом артефактов.

**Пример:**
```bash
dotnet publish src/backend/UsageBar.Api/UsageBar.Api.csproj \
  -c Release -r win-x64 -o artifacts/sidecar/win-x64

dotnet publish src/backend/UsageBar.Api/UsageBar.Api.csproj \
  -c Release -r linux-x64 -o artifacts/sidecar/linux-x64
```

### 3.3 Проверить размер артефактов
**Описание:** self-contained .NET может быть 60-100+ MB. Проверить размер и при необходимости оптимизировать (trim, compression).

**Пример (скрипт проверки размера):**
```bash
echo "Windows sidecar size:"
du -h artifacts/sidecar/win-x64/UsageBar.Api.exe

echo "Linux sidecar size:"
du -h artifacts/sidecar/linux-x64/UsageBar.Api

# Ожидаемый размер: < 80 MB (желательно < 50 MB)
```

**Оптимизации при необходимости:**
```xml
<PropertyGroup>
  <!-- Попробовать trimming (требует тестирования!) -->
  <PublishTrimmed>true</PublishTrimmed>
  <TrimMode>partial</TrimMode>
</PropertyGroup>
```

### 3.4 Подготовить sidecar для Tauri bundling
**Описание:** Tauri v2 требует бинарники с target-triple суффиксом. Переименовать артефакты согласно конвенции Tauri.

**Пример (скрипт подготовки):**
```bash
# Создать директорию для бинарников Tauri
mkdir -p src/frontend/src-tauri/binaries

# Windows (x86_64-pc-windows-msvc)
cp artifacts/sidecar/win-x64/UsageBar.Api.exe \
   src/frontend/src-tauri/binaries/usagebar-sidecar-x86_64-pc-windows-msvc.exe

# Linux (x86_64-unknown-linux-gnu)
cp artifacts/sidecar/linux-x64/UsageBar.Api \
   src/frontend/src-tauri/binaries/usagebar-sidecar-x86_64-unknown-linux-gnu
chmod +x src/frontend/src-tauri/binaries/usagebar-sidecar-x86_64-unknown-linux-gnu
```

**Target triples для Tauri:**
| Платформа | Target Triple |
|-----------|---------------|
| Windows x64 | `x86_64-pc-windows-msvc` |
| Linux x64 | `x86_64-unknown-linux-gnu` |
| macOS x64 | `x86_64-apple-darwin` |
| macOS ARM | `aarch64-apple-darwin` |

---

## [ ] Task 4 — Конфигурация Tauri v2 для sidecar и бандлинга
**Цель:** обеспечить корректное включение sidecar и метаданных приложения в сборки.

### 4.1 Настроить `tauri.conf.json` (Tauri v2 формат)
**Описание:** задать identifier, product name, версию и подключение sidecar. **Важно:** формат конфигурации Tauri v2 отличается от v1.

**Пример (`src/frontend/src-tauri/tauri.conf.json`):**
```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "UsageBar",
  "version": "1.0.0",
  "identifier": "com.usagebar.app",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  },
  "bundle": {
    "active": true,
    "targets": ["appimage", "deb", "msi", "nsis"],
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ],
    "externalBin": ["binaries/usagebar-sidecar"]
  },
  "app": {
    "withGlobalTauri": false,
    "windows": [
      {
        "title": "UsageBar",
        "width": 380,
        "height": 500,
        "visible": false,
        "resizable": false,
        "decorations": false
      }
    ],
    "trayIcon": {
      "iconPath": "icons/tray-icon.png",
      "iconAsTemplate": true
    }
  }
}
```

**Примечание:** `externalBin` указывает базовое имя без суффикса — Tauri автоматически добавляет target-triple и расширение.

### 4.2 Создать иконки приложения
**Описание:** подготовить иконки для tray и bundle в требуемых форматах и размерах.

**🎨 Использовать:** `frontend-design` skill

**Структура директории иконок:**
```
src/frontend/src-tauri/icons/
├── 32x32.png          # Для tray и мелких контекстов
├── 128x128.png        # Стандартный размер
├── 128x128@2x.png     # Retina/HiDPI (256x256)
├── icon.ico           # Windows (256x256, multi-size)
├── icon.icns          # macOS (если понадобится)
├── icon.png           # Linux (512x512)
├── tray-icon.png      # Иконка для tray (32x32 или 22x22)
├── tray-icon-warning.png  # Жёлтая иконка (warning state)
└── tray-icon-critical.png # Красная иконка (critical state)
```

**Генерация иконок (пример с ImageMagick):**
```bash
# Из исходного SVG или большого PNG
convert icon-source.png -resize 32x32 icons/32x32.png
convert icon-source.png -resize 128x128 icons/128x128.png
convert icon-source.png -resize 256x256 icons/128x128@2x.png
convert icon-source.png -resize 512x512 icons/icon.png

# Windows ICO (multi-size)
convert icon-source.png -define icon:auto-resize=256,128,64,48,32,16 icons/icon.ico
```

### 4.3 Проверить права/пути sidecar на Linux
**Описание:** убедиться, что бинарник исполняемый и попадает в bundle.

**Пример:**
```bash
chmod +x src/frontend/src-tauri/binaries/usagebar-sidecar-x86_64-unknown-linux-gnu

# Проверка
ls -la src/frontend/src-tauri/binaries/
```

### 4.4 Настроить capabilities для sidecar (Tauri v2)
**Описание:** в Tauri v2 нужно явно разрешить shell:execute для запуска sidecar.

**Пример (`src/frontend/src-tauri/capabilities/default.json`):**
```json
{
  "$schema": "https://schema.tauri.app/config/2/capability",
  "identifier": "default",
  "description": "Default capabilities for UsageBar",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "shell:allow-execute",
    "shell:allow-spawn",
    "shell:allow-stdin-write",
    "notification:default",
    "tray:default"
  ]
}
```

---

## [ ] Task 5 — CI/CD пайплайн сборки и артефактов
**Цель:** автоматизировать сборку backend + frontend и публикацию артефактов на win-x64 и linux-x64.

### 5.1 Создать GitHub Actions workflow
**Описание:** зафиксировать провайдера CI/CD и задать корректную матрицу платформ (без лишних комбинаций).

> **⚠️ Стратегия веток:**
> - **CI запускается на:** `main`/`master` branches + PR в них + tags `v*`
> - **Ветка `develop`** (или feature branches) используется для локальной разработки — CI не запускается автоматически
> - **Релизный workflow:** `develop` → PR в `master` → CI проверяет → merge → tag `vX.Y.Z` → релиз
>
> Если нужен CI для develop-ветки (например, для ранней валидации), добавить `develop` в список branches. Но это увеличит нагрузку на CI и расход минут GitHub Actions.

**Пример (`.github/workflows/build.yml`):**
```yaml
name: Build UsageBar

on:
  push:
    branches: [main, master]
    tags: ['v*']
  pull_request:
    branches: [main, master]

jobs:
  build:
    strategy:
      matrix:
        include:
          - os: windows-latest
            runtime: win-x64
            target-triple: x86_64-pc-windows-msvc
          - os: ubuntu-latest
            runtime: linux-x64
            target-triple: x86_64-unknown-linux-gnu

    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: src/frontend/package-lock.json

      - name: Setup Rust
        uses: dtolnay/rust-action@stable

      - name: Install Linux dependencies
        if: matrix.os == 'ubuntu-latest'
        run: |
          sudo apt-get update
          sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev

      - name: Determine version
        id: version
        run: |
          if [[ "$GITHUB_REF" == refs/tags/v* ]]; then
            echo "VERSION=${GITHUB_REF_NAME#v}" >> $GITHUB_OUTPUT
          else
            echo "VERSION=1.0.0-dev" >> $GITHUB_OUTPUT
          fi
        shell: bash

      - name: Build sidecar
        run: |
          dotnet publish src/backend/UsageBar.Api/UsageBar.Api.csproj \
            -c Release \
            -r ${{ matrix.runtime }} \
            -o artifacts/sidecar/${{ matrix.runtime }} \
            /p:Version=${{ steps.version.outputs.VERSION }}

      - name: Prepare sidecar for Tauri
        run: |
          mkdir -p src/frontend/src-tauri/binaries
          cp artifacts/sidecar/${{ matrix.runtime }}/UsageBar.Api* \
             src/frontend/src-tauri/binaries/usagebar-sidecar-${{ matrix.target-triple }}${{ matrix.os == 'windows-latest' && '.exe' || '' }}
        shell: bash

      - name: Build Tauri
        run: |
          cd src/frontend
          npm ci
          npm run tauri build

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: usagebar-${{ matrix.runtime }}-${{ steps.version.outputs.VERSION }}
          path: |
            src/frontend/src-tauri/target/release/bundle/**/*.msi
            src/frontend/src-tauri/target/release/bundle/**/*.exe
            src/frontend/src-tauri/target/release/bundle/**/*.AppImage
            src/frontend/src-tauri/target/release/bundle/**/*.deb
```

### 5.2 Добавить job для релизов
**Описание:** при пуше тега автоматически создавать GitHub Release с артефактами.

**Пример (дополнение к workflow):**
```yaml
  release:
    needs: build
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest

    steps:
      - name: Download all artifacts
        uses: actions/download-artifact@v4
        with:
          path: artifacts

      - name: Create Release
        uses: softprops/action-gh-release@v1
        with:
          files: artifacts/**/*
          generate_release_notes: true
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 5.3 Добавить проверку размера артефактов в CI
**Описание:** выводить размер собранных артефактов для мониторинга.

**Пример (шаг в workflow):**
```yaml
- name: Check artifact sizes
  run: |
    echo "=== Sidecar size ==="
    du -h artifacts/sidecar/${{ matrix.runtime }}/*

    echo "=== Bundle size ==="
    find src/frontend/src-tauri/target/release/bundle -type f \
      -exec du -h {} \; 2>/dev/null || true
  shell: bash
```

---

## [ ] Task 6 — Упаковка и выпуск артефактов
**Цель:** получать установщики Windows и пакеты Linux.

### 6.1 Windows: MSI/NSIS через Tauri bundler
**Описание:** включить целевые форматы Windows; проверить, что sidecar включен.

**Пример (команда):**
```bash
cd src/frontend
npm run tauri build -- --target x86_64-pc-windows-msvc
```

**Ожидаемые артефакты:**
- `UsageBar_1.0.0_x64-setup.exe` (NSIS installer)
- `UsageBar_1.0.0_x64_en-US.msi` (MSI installer)

### 6.2 Linux: AppImage и .deb
**Описание:** убедиться, что целевые типы включены в `tauri.conf.json`.

**Пример (команда):**
```bash
cd src/frontend
npm run tauri build -- --target x86_64-unknown-linux-gnu
```

**Ожидаемые артефакты:**
- `usagebar_1.0.0_amd64.AppImage`
- `usagebar_1.0.0_amd64.deb`

### 6.3 Проверка имен артефактов
**Описание:** соответствие формату `UsageBar-<version>-<platform>.*`.

**Пример (скрипт проверки):**
```bash
echo "=== Windows artifacts ==="
ls -la src/frontend/src-tauri/target/release/bundle/msi/ 2>/dev/null || echo "No MSI"
ls -la src/frontend/src-tauri/target/release/bundle/nsis/ 2>/dev/null || echo "No NSIS"

echo "=== Linux artifacts ==="
ls -la src/frontend/src-tauri/target/release/bundle/appimage/ 2>/dev/null || echo "No AppImage"
ls -la src/frontend/src-tauri/target/release/bundle/deb/ 2>/dev/null || echo "No DEB"
```

---

## [ ] Task 7 — Обновление документации
**Цель:** обновить README, инструкции установки и troubleshooting для Linux DE.

### 7.1 README: установка и запуск
**Описание:** добавить инструкции по установке, запуску, CLI-командам.

**Пример (фрагмент README):**
```md
## Installation

### Windows
Download and run `UsageBar-x.x.x-win-x64-setup.exe` from [Releases](releases).

### Linux
Download `.AppImage` or `.deb` from [Releases](releases):
```bash
# AppImage
chmod +x UsageBar-x.x.x-linux-x64.AppImage
./UsageBar-x.x.x-linux-x64.AppImage

# Debian/Ubuntu
sudo dpkg -i usagebar_x.x.x_amd64.deb
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `usagebar status` | Show usage status for all providers |
| `usagebar status --json` | Output status as JSON |
| `usagebar refresh` | Force refresh usage data |
| `usagebar serve` | Start HTTP API server (used by UI) |
| `usagebar --show` | Open popup window (Linux fallback) |
```

### 7.2 Troubleshooting для Linux DE
**Описание:** описать, что делать при отсутствии клика по tray (GNOME, i3).

**Пример (фрагмент дока):**
```md
## Linux Troubleshooting

### Tray icon not visible or click not working

| Desktop Environment | Status | Solution |
|---------------------|--------|----------|
| KDE Plasma | ✅ Works | - |
| XFCE | ✅ Works | - |
| Cinnamon | ✅ Works | - |
| MATE | ✅ Works | - |
| GNOME | ⚠️ Limited | Install AppIndicator extension |
| i3/Sway | ⚠️ Varies | Configure systray in bar |

### Workarounds for GNOME/i3/Sway

1. **Use tray context menu**: Right-click → "Open Dashboard"
2. **Use CLI command**: `usagebar --show`
3. **Configure global hotkey**: Add keyboard shortcut for `usagebar --show`

### GNOME: Install AppIndicator extension

```bash
# Ubuntu/Fedora
sudo apt install gnome-shell-extension-appindicator
# or
sudo dnf install gnome-shell-extension-appindicator

# Then enable in GNOME Extensions app
```
```

### 7.3 Документировать версионирование
**Описание:** добавить раздел о версионировании в CONTRIBUTING или README.

**Пример:**
```md
## Versioning

UsageBar follows [Semantic Versioning](https://semver.org/):

- **Tag builds**: Version comes from git tag (`v1.2.3` → version `1.2.3`)
- **Development builds**: Use version from `Directory.Build.props` with `-dev` suffix
- **Hotfix format**: `X.Y.Z.W` for urgent patches (e.g., `1.2.3.1`)

### Creating a release

```bash
git tag v1.2.3
git push origin v1.2.3
# CI will automatically build and create GitHub Release
```
```

---

## [ ] Task 8 — Финальная проверка и чек-лист релиза
**Цель:** убедиться, что сборки воспроизводимы и основные требования соблюдены.

### 8.1 Smoke-check на Windows
**Описание:** проверить запуск приложения, работу tray/popup и sidecar lifecycle.

**Чек-лист:**
```text
[ ] App starts without errors
[ ] Tray icon appears in system tray
[ ] Left-click on tray opens popup
[ ] Right-click on tray shows context menu
[ ] Popup closes on blur/Escape
[ ] Sidecar starts automatically (check Task Manager)
[ ] API responds: curl http://localhost:<port>/health
[ ] Logs written to %APPDATA%\UsageBar\logs\<date>.log
[ ] App closes cleanly (sidecar terminates)
```

### 8.2 Smoke-check на Linux
**Описание:** проверить запуск на Ubuntu/Fedora и проблемных DE.

**Чек-лист:**
```text
[ ] AppImage starts without errors
[ ] .deb installs correctly
[ ] Tray icon appears (test on KDE/XFCE)
[ ] Popup opens and closes correctly
[ ] Sidecar starts (check: ps aux | grep usagebar)
[ ] API responds: curl http://localhost:<port>/health
[ ] Logs written to ~/.config/usagebar/logs/<date>.log
[ ] CLI works: usagebar status
[ ] Fallback works: usagebar --show (test on GNOME)
```

### 8.3 Проверка логов и версии
**Описание:** убедиться, что версия соответствует тегу, а логи пишутся и фильтруются правильно.

**Пример (команды проверки):**
```bash
# Проверка версии
usagebar --version
# Ожидается: UsageBar 1.2.3

# Проверка логов (Linux)
cat ~/.config/usagebar/logs/$(date +%F).log | head -n 10

# Проверка логов (Windows PowerShell)
Get-Content "$env:APPDATA\UsageBar\logs\$(Get-Date -Format 'yyyy-MM-dd').log" | Select-Object -First 10

# Убедиться, что Microsoft.* логи только Warning+
grep -i "microsoft" ~/.config/usagebar/logs/*.log | grep -v "Warn\|Error"
# Должно быть пусто
```

### 8.4 Проверка размера и производительности
**Описание:** убедиться, что размер артефактов приемлемый и приложение не потребляет много ресурсов.

**Чек-лист:**
```text
[ ] Windows installer size < 100 MB
[ ] Linux AppImage size < 100 MB
[ ] Sidecar memory usage < 100 MB (idle)
[ ] Sidecar CPU usage < 1% (idle)
[ ] Startup time < 3 seconds
```

---

## [ ] Task 9 — Централизованное логирование клиентской части

**Цель:** реализовать систему сбора логов из frontend-приложения (SPA) на backend-сервер для централизованного хранения и анализа.

### 9.1 Backend: создать `LoggingController` с эндпоинтом

**Описание:** создать контроллер для приёма логов от frontend с валидацией, авторизацией и защитой от спама.

**Endpoint:**
- `POST /api/clientlog/logging`
- Принимает JSON: `{ "level": "info|warn|error|debug|trace", "message": "текст" }`
- Оба поля обязательны, уровня по умолчанию нет
- Возвращает 200 OK при успехе, 400 BadRequest при ошибке валидации, 429 Too Many Requests при превышении лимита

**Поддерживаемые уровни:**
- trace, debug, info, warn/warning, error/fatal/critical

**⚠️ Безопасность:**
1. **Bearer-токен авторизация**: использовать тот же токен сессии, что и для остальных `/api/*` endpoints (генерируется при запуске sidecar)
2. **Rate limiting**: ограничить частоту запросов для защиты от спама:
   - Лимит: 100 запросов в минуту (на сессию)
   - При превышении: 429 Too Many Requests с заголовком `Retry-After`
3. **Ограничение размера message**: максимум 4KB (предотвращение DoS через большие payload)

**Примечание:** endpoint защищён токеном сессии, который известен только Tauri-приложению. Внешние клиенты не смогут отправлять логи без токена.

**Пример модели (`ClientLogMessage.cs`):**
```csharp
public class ClientLogMessage
{
    [Required]
    public string Level { get; set; } = string.Empty;

    [Required]
    [MaxLength(4096)] // 4KB limit
    public string Message { get; set; } = string.Empty;
}
```

**Пример контроллера (`LoggingController.cs`):**
```csharp
[ApiController]
[Route("api/clientlog")]
public class LoggingController : ControllerBase
{
    private readonly ILogger<LoggingController> _logger;

    public LoggingController(ILogger<LoggingController> logger)
    {
        _logger = logger;
    }

    [HttpPost("logging")]
    public IActionResult Log([FromBody] ClientLogMessage message)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var logLevel = ParseLogLevel(message.Level);
        _logger.Log(logLevel, "[CLIENT] {Message}", message.Message);

        return Ok();
    }

    private static LogLevel ParseLogLevel(string level) => level.ToLowerInvariant() switch
    {
        "trace" => LogLevel.Trace,
        "debug" => LogLevel.Debug,
        "info" => LogLevel.Information,
        "warn" or "warning" => LogLevel.Warning,
        "error" or "fatal" or "critical" => LogLevel.Error,
        _ => LogLevel.Information
    };
}
```

### 9.2 Frontend: создать модуль `logger.ts`

**Описание:** создать TypeScript модуль с классом Logger для отправки логов на сервер.

**🎨 Использовать:** `frontend-design` skill

**Требования:**
- Singleton-экспорт для удобства использования
- Методы: `trace()`, `debug()`, `info()`, `warn()`, `error()`, `exception()`
- Поддержка контекста (дополнительные данные в виде объекта)
- Глобальный контекст (`userId`, `appVersion` и т.д.)

**Конфигурация:**
- `endpoint`: URL API (по умолчанию `/api/clientlog/logging`)
- `consoleLog`: дублировать в console (по умолчанию `true` в dev)
- `disabled`: отключить отправку на сервер (для тестов)
- `globalContext`: объект с данными для всех логов

**Пример (`logger.ts`):**
```typescript
type LogLevel = 'trace' | 'debug' | 'info' | 'warn' | 'error';

interface LoggerConfig {
  endpoint?: string;
  consoleLog?: boolean;
  disabled?: boolean;
  globalContext?: Record<string, unknown>;
}

interface LogContext {
  [key: string]: unknown;
}

class Logger {
  private config: Required<LoggerConfig> = {
    endpoint: '/api/clientlog/logging',
    consoleLog: import.meta.env.DEV,
    disabled: false,
    globalContext: {}
  };

  configure(config: LoggerConfig): void {
    this.config = { ...this.config, ...config };
  }

  setGlobalContext(context: Record<string, unknown>): void {
    this.config.globalContext = { ...this.config.globalContext, ...context };
  }

  trace(message: string, context?: LogContext): void {
    this.log('trace', message, context);
  }

  debug(message: string, context?: LogContext): void {
    this.log('debug', message, context);
  }

  info(message: string, context?: LogContext): void {
    this.log('info', message, context);
  }

  warn(message: string, context?: LogContext): void {
    this.log('warn', message, context);
  }

  error(message: string, context?: LogContext): void {
    this.log('error', message, context);
  }

  exception(error: Error, message: string, context?: LogContext): void {
    const errorContext = {
      ...context,
      errorName: error.name,
      errorMessage: error.message,
      errorStack: error.stack
    };
    this.log('error', message, errorContext);
  }

  private log(level: LogLevel, message: string, context?: LogContext): void {
    const fullContext = { ...this.config.globalContext, ...context };
    const formattedMessage = this.formatMessage(message, fullContext);

    // Console output
    if (this.config.consoleLog) {
      const consoleFn = level === 'trace' ? console.debug : console[level];
      consoleFn(`[${level.toUpperCase()}]`, formattedMessage);
    }

    // Server output
    if (!this.config.disabled) {
      this.sendToServer(level, formattedMessage);
    }
  }

  private formatMessage(message: string, context: LogContext): string {
    if (Object.keys(context).length === 0) {
      return message;
    }
    return `${message} | ${JSON.stringify(context)}`;
  }

  private async sendToServer(level: LogLevel, message: string): Promise<void> {
    try {
      await fetch(this.config.endpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ level, message })
      });
    } catch (error) {
      // Ignore AbortError (page closing) and network errors
      if (error instanceof Error && error.name !== 'AbortError') {
        console.warn('[Logger] Failed to send log to server:', error.message);
      }
    }
  }
}

export const logger = new Logger();
export type { LoggerConfig, LogContext };
```

### 9.3 Интеграция и экспорт

**Описание:** добавить logger в shared модуль приложения.

**Пример (`src/shared/index.ts`):**
```typescript
export { logger } from './logger';
export type { LoggerConfig, LogContext } from './logger';
```

**Пример инициализации в `main.ts`:**
```typescript
import { logger } from '@app/shared';

// Настройка глобального контекста
logger.setGlobalContext({
  appVersion: __APP_VERSION__,
  platform: navigator.platform
});

// Логирование старта приложения
logger.info('Application started');
```

### 9.4 Примеры использования

**Описание:** документировать типовые сценарии использования.

**Примеры:**
```typescript
import { logger } from '@app/shared';

// Простое логирование
logger.info('Страница загружена');
logger.warn('Кэш устарел');
logger.error('Не удалось загрузить данные');

// С контекстом
logger.info('Пользователь вошёл', { userId: 123, role: 'admin' });
logger.error('Ошибка API', { endpoint: '/users', status: 500 });

// Логирование исключений
try {
  await fetchData();
} catch (e) {
  logger.exception(e as Error, 'Ошибка загрузки данных', { retry: 3 });
}

// Глобальный контекст (устанавливается один раз)
logger.setGlobalContext({ userId: currentUser.id, version: '1.2.3' });
```

### 9.5 Результат

**Ожидаемый результат:**
- Все логи клиента сохраняются в серверных лог-файлах (через NLog)
- Единая точка анализа ошибок (не нужен доступ к браузеру пользователя)
- Возможность фильтрации по уровню через конфигурацию NLog
- История логов сохраняется даже после закрытия браузера
- Graceful handling ошибок сети (приложение не падает если сервер недоступен)

---

## Зафиксированные решения
- CI/CD: GitHub Actions.
- Подпись артефактов на Фазе 7: не требуется (можно добавить позже).
- Релизы: публикация в GitHub Releases.
- Target platforms: win-x64, linux-x64 (macOS — вне scope).
- Tauri version: v2 (не v1).
