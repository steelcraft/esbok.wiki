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
<tt>cp -r {TEMPLATE_DIR} books/<название-книги></tt>
- Или используйте make-цель:<br>
<tt>make init-book</tt>
- Отредактируйте <tt>books/<название-книги>/book.adoc</tt>
- Добавьте книгу в <tt>.github/workflows/ci-build.yml (matrix.book)</tt>

Все пути в <tt>book.adoc</tt> настроены на использование общих ресурсов из <tt>shared/</tt> через <tt>{docdir}/../../shared/</tt>, поэтому шаблон сразу готов к работе в моно-репо.
