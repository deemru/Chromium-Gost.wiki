## mini_installer

Установщик `chromium-gost-<версия>-windows-<архитектура>-installer.exe` — это mini_installer проекта Chromium, он принимает его ключи командной строки.

Наиболее используемые сочетания:
- Установить для всех: `installer.exe --system-level --install`
- Удалить для всех: `installer.exe --system-level --uninstall --force-uninstall`

Описание установщика и полный список ключей:
- https://chromium.googlesource.com/chromium/src/+/HEAD/chrome/installer/mini_installer/README.md

## MSI

Для типичной установки в Windows используйте MSI версию установщика: `chromium-gost-<версия>-windows-<архитектура>.msi`: он запускает тот же установщик с ключами `--system-level --install`, а при удалении — с `--system-level --uninstall --force-uninstall` ([chromium-gost.wxs](https://github.com/deemru/Chromium-Gost/blob/master/build_windows/wix/chromium-gost.wxs)).