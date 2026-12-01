# LocalSTT для macOS

[English version](README.md)

Нажмите сочетание клавиш и произнесите фразу. LocalSTT вставит текст туда, где стоит курсор. Приложение живёт в строке меню macOS, использует Whisper с ускорением Metal и работает офлайн с первого запуска.

**[Скачать LocalSTT 1.0.1 для Apple Silicon (.dmg)](https://github.com/918Ross/localSTT-macOS/releases/download/macos-v1.0.1/LocalSTT-v1.0.1-macos-arm64.dmg)** · [Описание релиза и контрольная сумма](https://github.com/918Ross/localSTT-macOS/releases/tag/macos-v1.0.1)

![Диктовка в LocalSTT на macOS](docs/images/macos/dictation.png)

_Рядом с окном редактора показано меню LocalSTT. В поле ввода — расшифровка английской тестовой записи._

## Установка

Нужен Mac с Apple Silicon и macOS 14 или новее. Сборку проверяли на M1 Pro с 16 ГБ оперативной памяти под macOS 26.5.1.

1. Если LocalSTT уже запущен, выберите **Quit LocalSTT** в меню приложения. Откройте DMG, перетащите **LocalSTT** в папку **Программы**, извлеките образ и запустите установленную копию.
2. Нажмите значок микрофона и выберите **Settings… → Diagnostics**. Для записи разрешите **Microphone** («Микрофон»), а для автоматического ввода — **Accessibility** («Универсальный доступ»). Для клавиши F5 с микрофоном, сочетаний из одних модификаторов и сочетаний с общим префиксом понадобится **Input Monitoring** («Мониторинг ввода»).

Проверка контрольной суммы и действия при предупреждении Gatekeeper описаны в [инструкции по установке](macos/README.md#установка-на-macos).

## Попробуйте диктовку

Поставьте курсор в пустом документе TextEdit. Удерживая **Control–Option–Пробел**, произнесите фразу ниже, затем отпустите клавиши. Можно также нажать сочетание один раз для начала записи и ещё раз для её завершения.

> Please leave the message in the chat until tomorrow morning.

| Сочетание по умолчанию | Действие |
| --- | --- |
| **Control–Option–Пробел** | Диктовка |
| **Control–Option–Return** | Диктовка с обработкой текста через Ollama |
| **Control–Option–C** | Выполнение настроенной голосовой команды |
| **Escape** | Отмена текущей сессии |

## Настройки

В **Settings → General → Interface Language** выберите **English** или **Русский** и нажмите **Save**. Язык интерфейса меняется независимо от языка распознавания речи. В **Hotkeys** можно переназначить сочетания, а в **Text Input** — выбрать способ ввода расшифровки.

![Настройки горячих клавиш LocalSTT на macOS](docs/images/macos/settings.png)

[Настройки приложения и диагностика](macos/app/README.md#настройки) · [Сборка из исходников](macos/README.md#сборка-из-исходников)

## Авторы и лицензия

[iFrosta](https://github.com/iFrosta) создал [оригинальный LocalSTT для Windows](https://github.com/iFrosta/localSTT/blob/main/README.ru.md). [918Ross](https://github.com/918Ross) разработал и поддерживает порт для macOS. [Лицензия MIT](LICENSE)
