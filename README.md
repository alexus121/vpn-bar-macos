# VPN Bar 1.3.2

**Включайте и выключайте VPN одним кликом в строке меню macOS.** Цветной значок показывает, что VPN подключён. Правый клик открывает список профилей и настройки.

**Toggle your VPN with one click in the macOS menu bar.** A colored icon shows a connected VPN. Right-click for profiles and settings.

## Download

[Установщик / Installer (.pkg)](https://github.com/alexus121/vpn-bar-macos/raw/refs/heads/main/downloads/VPN-Bar-1.3.2-Installer.pkg) · [Приложение / App (.zip)](https://github.com/alexus121/vpn-bar-macos/raw/refs/heads/main/downloads/VPN-Bar-1.3.2.app.zip) · [Полный проект / Full project (.zip)](https://github.com/alexus121/vpn-bar-macos/raw/refs/heads/main/VPN%20Bar%20Project.zip) · [Releases](https://github.com/alexus121/vpn-bar-macos/releases)

macOS 13+ · Apple silicon & Intel · Русский / English

## Русский

В версии 1.3.2 окно закреплено под значком в строке меню и остаётся у верхнего края при изменении размера.

Сначала добавьте VPN в системных настройках macOS или через приложение провайдера. VPN Bar управляет системными профилями. Подключения, доступные только внутри приложения провайдера, могут не появиться. При обновлении закройте VPN Bar и запустите установщик или перенесите приложение из ZIP в «Программы». У сборки нет сертификата Developer ID и нотариализации Apple. macOS может показать предупреждение.

- **Левый клик** отключает активное подключение или включает последний выбранный профиль. **Правый клик** открывает меню. Щелчок снаружи или Esc закрывает его.
- При наведении видны имя, статус и время подключения. Если macOS не сообщает время начала, отсчёт идёт с момента обнаружения подключения. Белый значок означает отключение, системный акцентный цвет — подключение. Кольцо показывает переход, «!» означает неизвестный статус. Это данные профиля, без проверки внешнего IP.
- Нажмите звезду для добавления в избранное. Другие профили прокручиваются отдельно. При неудачной смене VPN Bar по умолчанию пробует вернуть предыдущий профиль. Между подключениями возможен перерыв.
- Для подключённого профиля доступен таймер на 15, 30 или 60 минут. Таймер действует до выхода из программы или смены подключения. Если Mac спит, отключение выполняется после пробуждения.
- Нажмите шестерёнку, чтобы назначить горячую клавишу (например, ⌥V), сменить значок, включить запуск при входе или уведомления об обрыве. Выбор значка доступен и по правому клику на карточке.
- Восстановление активного VPN после сна или обрыва и подключение при появлении любой сети Wi-Fi включаются отдельно. Ручное отключение в VPN Bar приостанавливает оба правила до следующего включения. Отключение в стороннем клиенте иногда выглядит для системы как обрыв.
- **Диагностика** показывает сводку и последние 15 событий без имён и адресов. **Проверить обновления** по запросу получает номер версии с GitHub. Загрузка и установка выполняются вручную.
- Интерфейс на русском, если основной язык macOS русский. Для остальных языков используется английский.

## English

In 1.3.2 the menu stays anchored directly below its menu bar icon as its contents resize.

Add a VPN in System Settings or your provider’s app first. VPN Bar controls macOS profiles. Tunnels available only inside a provider’s app may not appear. Quit VPN Bar before updating, then run the installer or move the unzipped app to Applications. This build has no Developer ID signature or Apple notarization. macOS may show a warning.

- **Left-click** to stop the active connection or start the last selected profile. **Right-click** to open the menu. Click outside or press Esc to dismiss.
- Hover for the name, status and elapsed time. If macOS provides no start time, the clock starts at detection. Standard icons are white when off and use the system accent when connected. A ring shows transitions. “!” means unknown. Status reflects the profile, with no external IP check.
- Star favorites to put them first. Only the list of other profiles scrolls. A failed switch triggers an optional attempt to restore the previous connection, enabled by default. Switching can interrupt connectivity.
- Schedule disconnection after 15, 30 or 60 minutes. The timer ends on quit or connection change. If the Mac sleeps past the deadline, disconnection is attempted on wake.
- Use the gear to set a global shortcut (such as ⌥V), choose an icon, launch at login or enable drop alerts. Right-click a connection card to change the icon directly.
- Restoring an active VPN after sleep or a drop and connecting on any Wi-Fi are separate options. Disconnecting manually in VPN Bar pauses both until you reconnect. Disconnecting in another client may look like a network drop.
- **Diagnostics** shows a summary and the last 15 events without names or addresses. **Check for updates** fetches a version number from GitHub on demand. Download and installation are manual.
- Russian is used when it is the primary language in macOS. All other languages default to English.

## Сборка / Build

`bash Scripts/build-and-package.sh` · macOS, Xcode. Готовые файлы находятся в папке `dist`. The app and installer are written to `dist`.

*Скриншоты предыдущей версии. В 1.3.1 меню обновлено. / Screenshots show an earlier version. The menu changed in 1.3.1.*

## Реальные скриншоты / Screenshots from macOS

### Статус сразу виден в строке меню / VPN status at a glance

![VPN Bar status icon in the top-right macOS menu bar, visible without opening the VPN provider app](vpn-menubar-full.png)

Значок VPN Bar находится справа в строке меню macOS и сразу показывает состояние VPN. Он не занимает место на рабочем столе и позволяет проверить подключение, не открывая приложение VPN-провайдера. / The VPN Bar icon sits in the top-right macOS menu bar and shows the VPN status at a glance. It stays out of the way and lets you check the connection without opening your VPN provider’s app.

### VPN подключён, меню открыто / VPN connected, menu open

![VPN Bar connected: open lock, active VPN profile, and icon picker](vpn-connected-menu.png)

### VPN отключён / VPN disconnected

![VPN Bar disconnected: white lock in the macOS menu bar](vpn-disconnected-menubar.png)

*Это скриншоты приложения в macOS: синий открытый замок показывает подключённое состояние, белый замок — отключённое. / These are screenshots of the app on macOS: the blue open lock indicates a connected VPN, and the white lock indicates it is disconnected.*

