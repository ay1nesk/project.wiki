# Публикация документации на GitHub Pages

Сайт документации для пользователей:
https://ay1nesk.github.io/project/

Документация ведётся в папке docs/ репозитория и публикуется автоматически после каждого изменения в ветке main. Внутренние материалы проекта (требования, архитектура, WBS, оценки, бюджет) остаются в Wiki и на сайт не попадают.

## Страницы документации

| Файл | Страница на сайте | Назначение |
|---|---|---|
| docs/index.md | https://ay1nesk.github.io/project/ | Главная: что делает бот, для кого он, ссылки на разделы, что нового |
| docs/quick-start.md | https://ay1nesk.github.io/project/quick-start.html | Быстрый старт: как найти бота, выбрать часовой пояс и создать первую привычку |
| docs/user-guide.md | https://ay1nesk.github.io/project/user-guide.html | Руководство пользователя: команды, привычки, напоминания, отметки, статистика, настройки, Pro |
| docs/faq.md | https://ay1nesk.github.io/project/faq.html | Вопросы и ответы: типичные проблемы и их решения |

Файл docs/_config.yml задаёт название сайта и исключает из публикации схемы db-schema.png, db-schema.puml и hld.puml. Они лежат в docs/ для страниц Database и Architecture в Wiki.

## Зелёный прогона

Deploy docs to GitHub Pages #2, запущен автоматически после изменения docs/index.md, статус Success:
https://github.com/ay1nesk/project/actions/runs/47631682865
