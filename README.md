# Моя библиотека · демонстрационный каталог

Четыре издания и десять произведений. Нажмите на обложку, чтобы открыть заметку: в ней есть корешок, задняя обложка, описание и ссылки на произведения. Иллюстрации подготовлены для примера.

| Льюис Кэрролл | Николай Гоголь | Марк Твен | Герберт Уэллс |
| --- | --- | --- | --- |
| [![Алиса в Стране чудес. Алиса в Зазеркалье](data/books/carroll/front.webp)](vault/Media/Books/%D0%98%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F/%D0%90%D0%BB%D0%B8%D1%81%D0%B0%20%D0%B2%20%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B5%20%D1%87%D1%83%D0%B4%D0%B5%D1%81.%20%D0%90%D0%BB%D0%B8%D1%81%D0%B0%20%D0%B2%20%D0%97%D0%B0%D0%B7%D0%B5%D1%80%D0%BA%D0%B0%D0%BB%D1%8C%D0%B5.md) | [![Тарас Бульба](data/books/gogol/front.webp)](vault/Media/Books/%D0%98%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F/%D0%A2%D0%B0%D1%80%D0%B0%D1%81%20%D0%91%D1%83%D0%BB%D1%8C%D0%B1%D0%B0.md) | [![Приключения Тома Сойера и Гекльберри Финна](data/books/twain/front.webp)](vault/Media/Books/%D0%98%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F/%D0%9F%D1%80%D0%B8%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F%20%D0%A2%D0%BE%D0%BC%D0%B0%20%D0%A1%D0%BE%D0%B9%D0%B5%D1%80%D0%B0%20%D0%B8%20%D0%93%D0%B5%D0%BA%D0%BB%D1%8C%D0%B1%D0%B5%D1%80%D1%80%D0%B8%20%D0%A4%D0%B8%D0%BD%D0%BD%D0%B0.md) | [![Человек-невидимка. Война миров](data/books/wells/front.webp)](vault/Media/Books/%D0%98%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D1%8F/%D0%A7%D0%B5%D0%BB%D0%BE%D0%B2%D0%B5%D0%BA-%D0%BD%D0%B5%D0%B2%D0%B8%D0%B4%D0%B8%D0%BC%D0%BA%D0%B0.%20%D0%92%D0%BE%D0%B9%D0%BD%D0%B0%20%D0%BC%D0%B8%D1%80%D0%BE%D0%B2.md) |

## Открыть полки в Obsidian

1. Скачайте [Demo-Obsidian-1.0.zip](https://github.com/White-Tiger-PX/my-library-obsidian/releases/download/1.0.0/Demo-Obsidian-1.0.zip) и распакуйте архив.
2. В Obsidian выберите **Открыть папку как хранилище** и укажите `My-Library-Demo-Vault`.
3. Включите **Мою библиотеку** в **Настройки → Сторонние плагины**, если Obsidian попросит. Запустите команду **Открыть библиотеку**. В демо уже расставлены два листа, **Издания** и **Произведения**.

Папку `vault/Media` из этого репозитория можно скопировать и в своё тестовое хранилище. Заметки открываются в обычном режиме чтения Obsidian. Папка `Media/Books/_assets` содержит изображения, на которые они ссылаются.

## Пересобрать заметки из JSON

Скачайте [инструменты каталога](https://github.com/White-Tiger-PX/my-library-tools) и из их папки запустите команду. Папка `../my-library-demo/vault` уже существует. Для отдельного результата замените её на путь к своему тестовому хранилищу.

```powershell
py -3.14 .\create_book_notes.py --data-dir ..\my-library-demo\data --vault ..\my-library-demo\vault
```

| Папка или файл | Содержимое |
| --- | --- |
| `data/book_catalog.json` | Издания, произведения, описания, размеры и пути к обложкам |
| `data/book_views.json` | `defaults.portable_notes` включает обычные Markdown-ссылки и изображения |
| `data/books.json`, `data/current_books.json` | Пустые журналы чтения |
| `data/books/<издание>/` | Три исходных изображения издания |
| `vault/Media/Books/` | Готовые заметки и изображения для Obsidian |

[Скриншоты плагина](https://github.com/White-Tiger-PX/my-library-obsidian#моя-библиотека) · [PSD-шаблон корешков](https://github.com/White-Tiger-PX/azbuka-world-classics-spines)
