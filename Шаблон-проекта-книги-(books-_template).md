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

Новую книгу можно создать двумя способами:

- Вручную:
```
cp -r books/_template books/my-new-book
# отредактировать books/my-new-book/book.adoc
# добавить книгу в .github/workflows/ci-build.yml
```
- Через Makefile:
```
make init-book
# интерактивно ввести название книги
```

Все пути в <tt>book.adoc</tt> настроены на использование общих ресурсов из <tt>shared/</tt> через <tt>{docdir}/../../shared/</tt>, поэтому шаблон сразу готов к работе в моно-репо.
