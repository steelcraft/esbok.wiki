# Архитектура решения

```
repo/
├── book.adoc              # точка входа (мета-данные, toc, подключение глав)
├── chapters/*.adoc        # главы
├── assets/                # изображения, доп. стили
├── Gemfile                # зависимости Ruby
└── .github/workflows/
    └── deploy.yml         # сборка HTML → деплой на GitHub Pages
```

Поток: push → GitHub Actions → asciidoctor → dist/ → автоматический деплой → https://username.github.io/repo/

Gemfile
```
source 'https://rubygems.org'
gem 'asciidoctor'
gem 'rouge'                 # подсветка кода
gem 'asciidoctor-multipage' # разбивка книги на отдельные HTML-страницы (опционально)
```

book.adoc
```
= Учебник по Embedded-системам
:doctype: book
:toc: left
:toclevels: 3
:sectnums:
:icons: font
:source-highlighter: rouge
:stem: latexmath
:pdf-theme: default
:page-layout: book

ifdef::env-github[]
:imagesdir: assets
endif::[]

include::chapters/ch01.adoc[]
include::chapters/ch02.adoc[]
// ...
```