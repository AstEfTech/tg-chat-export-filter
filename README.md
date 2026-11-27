# Telegram Export Filter

[English](#english) · [Русский](#русский)

## English

A single-page tool that copies the media you need from a Telegram Desktop chat export, without thumbnails and forwarded posts. Everything runs locally in the browser, so nothing is uploaded.

### Features

- Works with both JSON (`result.json`) and HTML (`messages.html`) exports
- Filter by type: photos, videos, GIFs, video notes, voice, audio, documents, stickers
- Optionally keep forwarded posts, `*_thumb.jpg` thumbnails and files no message refers to
- Keep the export's folder structure or put everything in one folder (duplicate names get a number)
- Writes a `_report.txt` listing what was copied, what was excluded and any errors
- UI in Russian and English

### Usage

1. Open `tg-export-filter.html` directly in **Microsoft Edge** or **Google Chrome**. No install or server is needed.
2. Pick or drop the export folder (usually `ChatExport_…`).
3. Choose what to copy.
4. Choose where to save and click **Create copy**.

### Browser support

The tool needs the File System Access API. Edge and Chrome support it out of the box. In Brave, enable `File System Access API` in `brave://flags`. Firefox and Safari do not support it. Editor preview panes usually block folder access, so open the file in a normal browser tab.

---

## Русский

Одностраничный инструмент, который копирует нужные файлы из экспорта чата Telegram Desktop без миниатюр и пересланных постов. Всё работает локально в браузере, ничего никуда не загружается.

### Возможности

- Поддерживает экспорт в JSON (`result.json`) и HTML (`messages.html`)
- Фильтр по типам: фото, видео, GIF, кружки, голосовые, аудио, документы, стикеры
- По желанию оставляет пересланные посты, миниатюры `*_thumb.jpg` и файлы, на которые не ссылается ни одно сообщение
- Сохраняет структуру папок экспорта или складывает всё в одну папку (у повторяющихся имён появляется номер)
- Создаёт `_report.txt` со списком скопированных и исключённых файлов и ошибок
- Интерфейс на русском и английском

### Как пользоваться

1. Откройте `tg-export-filter.html` прямо в **Microsoft Edge** или **Google Chrome**. Установка и сервер не нужны.
2. Выберите или перетащите папку экспорта (обычно `ChatExport_…`).
3. Отметьте, что копировать.
4. Выберите, куда сохранить, и нажмите **Создать копию**.

### Браузеры

Нужен File System Access API. В Edge и Chrome он работает сразу. В Brave его нужно включить: `File System Access API` в `brave://flags`. Firefox и Safari его не поддерживают. Превью в редакторах обычно блокирует доступ к папкам, поэтому открывайте файл в обычной вкладке браузера.
