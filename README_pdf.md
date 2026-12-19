# Инструкция по сборке документа в формате .pdf из исходных файлов .md и изображений .png 
## Инструменты для сборки

Для сборки pdf-файла из исходников требуется установить два компонента:

| Компонент | Назначение | Установка |
|---|---|---|
| Pandoc | конвертирует `dia-guide.md` в HTML-файл | `dnf install pandoc` |
| WeasyPrint | Python-библиотека. Обрабатывает HTML + CSS и генерирует PDF | `pip3 install weasyprint` |

### Установка инструментов в РЕД ОС

```bash
sudo dnf install -y pandoc fonts-dejavu-core fontconfig cairo-devel pango-devel freetype-devel
pip3 install weasyprint
fc-cache -fv
```

`fc-cache -fv` обновляет кэш шрифтов в системе, чтобы приложения (в том числе WeasyPrint) "увидели" установленные шрифты.

## Сборка PDF

Находясь в папке с файлами `dia-guide.md` и `style.css`, выполните:


```bash
pandoc dia-guide.md -f markdown --pdf-engine=weasyprint --css=style.css -V lang=ru --toc --toc-depth=3 -o dia-guide.pdf
```
Разбор скрипта:
`-f markdown` - формат входа
`--pdf-engine=weasyprint` - команда "создай PDF через WeasyPrint"
`-css=style.css` - подключение файла стилей
`-V lang=ru` - задает язык документа
`--toc` - генерация оглавления
`--toc-depth=3` - включение в оглавление заголовков 1,2 и 3 уровней
`-o dia-guide.pdf` - имя итогового файла PDF


## Файл стилей style.css

Файл с оописанием стилей добавлен в репозиторий со следующей целью: в нем описано, как в связке Markdown - Pandoc - WeasyPrint конвертированный HTML-ддокумент преобразуется в готовый PDF-файл с точки зрения оформления заголовков, подписей к рисункам, шрифтов, полей страниц, титульного листа, оглавления и других настроек.


