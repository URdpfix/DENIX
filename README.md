<p align="center">
  <img src="docs/assets/denix.png" width="104" alt="DENIX logo">
</p>
<h1 align="center">DENIX</h1>
<p align="center">Recognize. Listen. Enjoy.</p>
<p align="center">
  <a href="https://github.com/URdpfix/DENIX/releases/latest">Download</a> ·
  <a href="https://urdpfix.github.io/DENIX/">Project website</a> ·
  <a href="#русский">Русский</a>
</p>

## About

DENIX is a music hub for Windows 10 and 11 (x64). Find out what's playing on your computer or nearby, keep the tracks you discover, and listen to your local music in one place.

## Features

- **Music recognition** through your microphone and Windows system audio. Capture starts only when you press the button.
- **Library and history** with search, favorites and playlists.
- **Local player** with a queue, shuffle, repeat and a compact mini-player.
- **Online links** for saving music from the web and opening it in your browser.
- **Themes and languages** including dark and light themes and five interface languages.

## Install

1. Open the [latest release](https://github.com/URdpfix/DENIX/releases/latest).
2. Download `denix.exe` from **Assets** and run it.
3. For a portable copy, download `DENIX.exe` instead.

DENIX stays in the system tray when you close its window. Choose **Exit** from the tray menu to quit.

## Set up recognition

1. Get an API token from the [AudD dashboard](https://dashboard.audd.io/).
2. Open DENIX settings, enter the token and check the connection.
3. Select your audio devices if needed, then press **Find music**.

Audio samples are sent to AudD for recognition. Results depend on the service and your plan. Without a token, capture does not start.

## Build from source

You'll need the .NET 8 SDK. Building the installer also requires Inno Setup 6.

```powershell
dotnet build DENIX.sln -c Release
dotnet run --project tests\DENIX.Smoke -c Release
.\tools\Publish.ps1 -Dotnet dotnet -Iscc "C:\Program Files (x86)\Inno Setup 6\ISCC.exe"
```

The solution uses WPF, NAudio and SQLite. App data and local backups are stored under `%LocalAppData%\DENIX`. Backup and restore are available in settings.

Found a bug or have an idea? [Open an issue](https://github.com/URdpfix/DENIX/issues).

---

## Русский

DENIX — музыкальный центр для Windows 10 и 11 (x64). Он помогает узнать, что играет на компьютере или рядом с тобой, сохранить найденные треки и слушать свою музыку.

### Что умеет

- **Распознавание** через микрофон и системный звук Windows. Запись начинается только после нажатия кнопки.
- **Библиотека и история** с поиском, избранным и плейлистами.
- **Локальный плеер** с очередью, перемешиванием, повтором и мини-плеером.
- **Онлайн-ссылки** для сохранения музыки из интернета и открытия её в браузере.
- **Темы и языки** с тёмным и светлым оформлением и пятью языками интерфейса.

### Установка

1. Открой [последний релиз](https://github.com/URdpfix/DENIX/releases/latest).
2. Скачай `denix.exe` из **Assets** и запусти его.
3. Для portable-версии скачай `DENIX.exe`.

При закрытии окна DENIX остаётся в системном трее. Чтобы выйти полностью, выбери **Выход** в меню значка.

### Настройка распознавания

1. Получи API-токен в [кабинете AudD](https://dashboard.audd.io/).
2. Открой настройки DENIX, введи токен и проверь подключение.
3. При необходимости выбери аудиоустройства и нажми **Найти музыку**.

Фрагменты аудио отправляются в AudD для распознавания. Результат зависит от сервиса и тарифа. Без токена захват не запускается.

### Сборка

Понадобится .NET 8 SDK, а для установщика ещё и Inno Setup 6.

```powershell
dotnet build DENIX.sln -c Release
dotnet run --project tests\DENIX.Smoke -c Release
.\tools\Publish.ps1 -Dotnet dotnet -Iscc "C:\Program Files (x86)\Inno Setup 6\ISCC.exe"
```

Проект использует WPF, NAudio и SQLite. Данные и резервные копии хранятся в `%LocalAppData%\DENIX`. Создать или восстановить копию можно в настройках.

Нашёл баг или есть идея? [Напиши в Issues](https://github.com/URdpfix/DENIX/issues).

**Распознавай. Слушай. Наслаждайся.** 💜
