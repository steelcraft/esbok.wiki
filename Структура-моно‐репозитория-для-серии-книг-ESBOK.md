Спроектирована под масштабируемость, изоляцию книг, общие ресурсы и автоматизацию CI/CD.

```
esbok/
├── 📄 README.md
├── 📄 CONTRIBUTING.md
├── 📄 LICENSE
├── 📄 .gitignore
├── 📄 .editorconfig
├── 📁 .github/
│   └── 📁 workflows/
│       ├── 📄 ci-build.yml          # Валидация + сборка HTML/PDF на PR/push
│       └── 📄 deploy-pages.yml      # Публикация на GitHub Pages
├── 📁 shared/                       # Ресурсы, переиспользуемые всеми книгами
│   ├── 📁 themes/
│   │   ├── 📄 pdf-theme.yml         # Тема печати (шрифты, отступы, колонтитулы)
│   │   └── 📄 web.css               # Адаптивные стили для браузера
│   ├── 📁 fonts/                    # Кириллические шрифты для детерминированной сборки
│   │   ├── 📁 pt-serif/
│   │   └── 📁 fira-code/
│   ├── 📁 scripts/
│   │   ├── 📄 dev-server.sh         # Live-reload сервер
│   │   └── 📄 build-utils.sh        # Вспомогательные функции сборки
│   ├── 📁 diagrams/                 # Общие исходники Mermaid/PlantUML
│   └── 📁 vendor/                   # Оффлайн JS/CSS (MathJax, Mermaid, Highlight.js)
├── 📁 books/                        # Каждая книга изолирована, но использует shared/
│   ├── 📁 embedded-basics/          # Книга 1
│   │   ├── 📄 book.adoc
│   │   ├── 📄 docinfo.html
│   │   ├── 📄 Gemfile
│   │   ├── 📁 assets/
│   │   │   ├── 📁 images/
│   │   │   └── 📁 code/
│   │   └── 📁 chapters/
│   │       ├── 📄 ch01-intro.adoc
│   │       └── 📄 ch02-gpio.adoc
│   ├── 📁 rtos-concepts/            # Книга 2 (будущая)
│   └── 📁 _template/                # Скелет для быстрого старта новых книг
│       ├── 📄 book.adoc
│       ├── 📄 docinfo.html
│       ├── 📄 Gemfile
│       ├── 📁 assets/
│       └── 📁 chapters/
├── 📁 tools/                        # Линтеры, валидаторы, конвертеры
│   ├── 📄 check-links.sh
│   └── 📄 validate-syntax.sh
├── 📁 dist/                         # ⛔ Gitignored. Вывод сборки: dist/<book>/
└── 📄 Makefile                      # Единый интерфейс: make dev, make build, make clean
```

Преимущества такой структуры:

- 📖 Масштабируемость: добавление новой книги = копирование _template/ + регистрация в CI
- 🌐 Независимость веб-версий: каждая книга собирается в отдельную подпапку dist/<name>/
- 🖨 Детерминированный PDF: шрифты хранятся в shared/fonts/, тема одна на все книги
- 🔍 Единый поиск: GitHub Pages индексирует всё дерево dist/, работает навигация по книге
- 🛠 Локальная разработка: make dev даёт live-reload, make lint ловит битые ссылки до пуша