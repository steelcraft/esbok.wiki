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