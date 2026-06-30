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

.github/workflows/deploy.yml
```
name: Build & Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: '3.3'
          bundler-cache: true
      - run: bundle install
      - name: Build HTML
        run: |
          # Одностраничная версия (быстро, удобна для поиска)
          bundle exec asciidoctor -b html5 -d book -o dist/index.html book.adoc
          
          # Или многостраничная (если подключён asciidoctor-multipage)
          # bundle exec asciidoctor-multipage -b html5 book.adoc -o dist/
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist

  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

# Настройка GitHub Pages

1. Перейдите в репозитории → Settings → Pages
1. В разделе Build and deployment выберите:
    * Source: GitHub Actions
1. Сохраните. После первого пуша в main сайт автоматически опубликуется по адресу https://<username>.github.io/<repo>/