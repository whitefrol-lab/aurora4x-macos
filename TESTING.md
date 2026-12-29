# Tested scope / Проверенные сценарии

Apple Silicon, ARM64 Mono 6.14.1, XQuartz 2.8.8.

- Original Aurora 3.3.1 executable and database copied from the full official game archive.
- Successful startup without an error dialog; original system map and English interface rendered.
- Opened Events; moved and resized it; closed it and returned to the map.
- Separate synthetic UI and window-manager tests: non-selectable list data binding, modal/secondary windows, resizing/closing/switching, zoom rate filter.
- Separate import test: validated file set, SQLite integrity check, retained previous game data, verified binary manifest.
- Runtime isolation test: access outside the designated data folder and TCP connections are blocked.

This is not a full gameplay certification.

## Русский

- Проверены оригинальная английская Aurora 3.3.1 и русская сборка RU v1.2 из предоставленных пользователем архивов.
- Запуск без блокирующего сообщения об ошибке, звёздная карта, окно событий, закрытие и переключение.
- Отдельные тесты списков WinForms, вкладок, перемещения и размеров окон, фильтра зума.
- Импорт на отдельной копии: проверка SQLite, сохранение прежней папки игры, контроль целостности.
- Изоляция: чтение и запись за пределами выделенных директорий и TCP-соединения блокируются.

Полный игровой цикл пока не сертифицирован.
