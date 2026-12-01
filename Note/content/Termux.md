---
created: 2025-10-08T18:56:06+03:00
---

# Termux

Приложение для [[Android]], эмулятор [[Linux]] терминала. Скачать можно в FDroid.

Мои скрипты лежат в `Note/scripts/termux-scripts`.

После скачивания нужно обновить все пакеты.
```bash
pkg update && pkg upgrade
```

>[!note]+ Установка [[Git]]
> ```bash
> pkg install git
> ```

> [!note]- Перейти во внутреннее хранилище
> ```bash
> cd /storage/emulated/0/
> ```

> [!note]- Перейти во флешку
> ```bash
> cd /storage/48AE-10F5/
> ```

> [!note]- Перейти в Note
> ```bash
> cd /storage/48AE-10F5/_Adam/Text/Note/
> ```

> [!note]- Перейти в Art
> ```bash
> cd /storage/48AE-10F5/_Adam/Text/Art/
> ```

> [!note]- [[git-pull.sh]]
> ```bash
> bash /storage/48AE-10F5/_Adam/Text/Note/scripts/termux-scripts/git-pull.sh
> ```

> [!note]- [[git-sync.sh]]
> ```bash
> bash /storage/48AE-10F5/_Adam/Text/Note/scripts/termux-scripts/git-sync.sh
> ```

## Установленные пакеты

> [!note]- diffhub
> Позволяет смотреть все диффы на локальном сайте. Выполнять команду надо в папке с инициализированным [[Git]].
> http://localhost:2047

