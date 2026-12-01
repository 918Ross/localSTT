# LocalSTT menu bar app

[Install from the DMG](../README.md#install-on-macos) · [Build from source](../README.md#build-from-source) · [Настройки на русском](#настройки)

## Settings

Click the microphone icon in the menu bar and choose **Settings…**. Click **Save** to apply edits across sections. The start-at-login switch and actions that open or edit files take effect immediately.

- **General → Interface Language** switches the app between **English** and **Русский**. Speech recognition has its own language setting. [Show the language selector](../../docs/images/macos/interface-language.png)
- **Audio** selects the microphone and controls input normalization.
- **Hotkeys** lets you rebind dictation, cleanup, voice commands, and cancellation.
- **Text Input** controls how the app inserts the final transcript. Choose character-by-character typing, paste with **⌘V**, or **Accessibility (AX)**. Typing adds a 0.001-second pause between characters by default. Set the interval to 0 for no added pause. Paste has its own clipboard restore delay. If you choose to restore the previous clipboard, LocalSTT restores it only if another app has left it alone.
- **Text Input** also has an option to insert confirmed words while you speak. Live dictation needs access to the original text field through Accessibility and requires you to release the shortcut modifiers. If the editor rejects input or focus moves, the final transcript is available on the clipboard.
- **AI Cleanup** configures the optional local Ollama pass. **Voice Commands** uses the configured actions in `commands.json`.
- **Advanced** selects Metal or CPU and lets you point LocalSTT at a different recognizer or model. The Whisper model file determines its quantization.
- **History** enables full transcript history, which is off by default. LocalSTT saves the latest completed transcript to `~/Library/Application Support/LocalSTT/last-transcript.txt`. If you enable history, `history.jsonl` is saved in the same folder.

## Shortcuts and permissions

| Default shortcut | Action |
| --- | --- |
| **Control–Option–Space** | Dictate |
| **Control–Option–Return** | Dictate with Ollama cleanup |
| **Control–Option–C** | Run a configured voice command |
| **Escape** | Cancel the active session |

Tap once to start and again to finish. Hold for at least 0.45 seconds and release to finish. You can also use **Start recording** and **Stop and transcribe** in the microphone menu.

Open **Settings… → Diagnostics** to check **Microphone** for recording and **Accessibility** for automatic text entry. macOS requires **Input Monitoring** for the optional F5 microphone key, modifier-only shortcuts, and overlapping shortcuts. If F5 also starts Apple Dictation, change its shortcut in **System Settings → Keyboard**, or choose a different LocalSTT shortcut in **Hotkeys**.

If LocalSTT only copies text to the clipboard and **Diagnostics** shows that Accessibility is unavailable, remove the old LocalSTT entry from **System Settings → Privacy & Security → Accessibility**. Add the copy you actually run, enable it, and restart LocalSTT. Use `/Applications/LocalSTT.app` for the DMG install or `~/Library/Application Support/LocalSTT Prototype/LocalSTT.app` for a developer build.

## Настройки

Выберите **Settings…** в меню микрофона. Чтобы применить изменения, нажмите **Save**. Переключатель автозапуска и действия с файлами срабатывают сразу.

- В **General → Interface Language** выберите **English** или **Русский**. Язык распознавания речи задаётся отдельно.
- В **Audio** выберите микрофон и настройте нормализацию громкости. В **Hotkeys** можно переназначить все четыре сочетания из таблицы выше.
- В **Text Input** выберите посимвольную печать, вставку через **⌘V** или **Accessibility (AX)**. По умолчанию между символами проходит 0,001 с. Ноль убирает паузу. Для вставки через **⌘V** задержка восстановления буфера задаётся отдельно. LocalSTT восстанавливает прежнее содержимое, если за это время его никто не заменил.
- В **Text Input** также можно включить ввод подтверждённых слов во время записи. Для этого LocalSTT нужен доступ к исходному полю через Accessibility, а клавиши-модификаторы нужно отпустить. Если поле отклонит ввод или фокус сменится, итоговая расшифровка будет доступна в буфере обмена.
- В **AI Cleanup** можно настроить обработку текста через локальный Ollama. **Voice Commands** использует действия из `commands.json`. В **Advanced** можно выбрать Metal или CPU и указать пути к движку и модели.
- В **History** можно включить полную историю. По умолчанию она выключена. Последняя завершённая диктовка сохраняется в `~/Library/Application Support/LocalSTT/last-transcript.txt`. При включённой истории в той же папке создаётся `history.jsonl`.

## Клавиши и разрешения

**Control–Option–Space** запускает диктовку, **Control–Option–Return** — диктовку с обработкой через Ollama, **Control–Option–C** — распознавание настроенной голосовой команды, а **Escape** отменяет текущую сессию. Нажмите сочетание один раз, чтобы начать запись, и ещё раз, чтобы закончить. Если удерживать сочетание не менее 0,45 с, запись завершится при отпускании. Проверить запись можно и через пункты **Start recording** и **Stop and transcribe** в меню микрофона.

В **Settings… → Diagnostics** проверьте разрешения **Microphone** для записи и **Accessibility** для автоматического ввода. **Input Monitoring** нужен для клавиши F5 с микрофоном, сочетаний из одних модификаторов и сочетаний с общим префиксом. Если F5 запускает и системную диктовку, измените её сочетание в **Системных настройках → Клавиатура** или выберите другое сочетание в **Hotkeys**.

Если текст попадает только в буфер, а в **Diagnostics** нет доступа **Accessibility**, удалите старую запись LocalSTT из списка **Системные настройки → Конфиденциальность и безопасность → Универсальный доступ**. Добавьте запускаемую копию, включите переключатель и перезапустите приложение. Для установки из DMG путь к приложению — `/Applications/LocalSTT.app`, для сборки разработчика — `~/Library/Application Support/LocalSTT Prototype/LocalSTT.app`.

## Local API / Локальный API

The **API** section sets the address and port, which take effect after restart. The default is `127.0.0.1:7777`. In addition to the endpoints below, `GET /metrics` reports performance data.

В разделе **API** задаются адрес и порт. Изменения вступают в силу после перезапуска. Адрес по умолчанию — `127.0.0.1:7777`. Показатели производительности доступны через `GET /metrics`.

```sh
curl -fsS http://127.0.0.1:7777/health
curl -fsS http://127.0.0.1:7777/v1/audio/transcriptions -F file=@speech.wav -F response_format=text
```

## Developer checks / Проверка сборки

Run from the repository root. To exercise the real recognizer, pass paths to the CLI, model, and a sample WAV. For a manual test, use a TextEdit document or a Telegram draft. Check tap, hold, and cancel, then move focus before ending a recording to test what happens to the transcript.

Запустите из корня репозитория. Чтобы проверить реальное распознавание, передайте пути к CLI, модели и контрольному WAV. Для ручной проверки подойдёт документ TextEdit или черновик в Telegram. Проверьте короткое нажатие, удержание и отмену, затем смените поле перед окончанием записи и проверьте, где окажется расшифровка.

```sh
macos/app/test.sh
macos/app/test.sh /absolute/path/whisper-cli /absolute/path/ggml-model.bin /absolute/path/speech.wav
```

To reuse a signing identity across developer builds, set `LOCALSTT_SIGN_IDENTITY` when running `macos/app/build.sh`. List available identities with `security find-identity -v -p codesigning`. With ad-hoc signing, macOS may ask for permissions again after a rebuild.
