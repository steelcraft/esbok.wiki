Структура директории:

```
books/_template/
├── book.adoc              # Точка входа с подключёнными shared-ресурсами
├── docinfo.html           # MathJax + Mermaid + web.css
├── Gemfile                # Ruby-зависимости
├── assets/
│   ├── .gitkeep
│   ├── images/.gitkeep
│   └── code/.gitkeep
└── chapters/
    └── ch01.adoc          # Заготовка первой главы
```

📋 Следующие шаги:
- Скопируйте шаблон для новой книги:<br>
cp -r {TEMPLATE_DIR} books/<название-книги>
- Или используйте make-цель:<br>
make init-book
- Отредактируйте books/<название-книги>/book.adoc
- Добавьте книгу в .github/workflows/ci-build.yml (matrix.book)

Все пути в <tt>book.adoc</tt> настроены на использование общих ресурсов из <tt>shared/</tt> через <tt>{docdir}/../../shared/</tt>, поэтому шаблон сразу готов к работе в моно-репо.
