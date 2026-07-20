Цель | Описание | Пример
-- | -- | --
help | Справка по всем целям (по умолчанию) | make или make help
dev | Live-сервер с автопересборкой при изменении .adoc | make dev book=embedded-basics
build | Сборка HTML + PDF для одной книги | make build book=embedded-basics
build all | Сборка всех книг из books/ | make build all
clean | Удаление всех артефактов в dist/ | make clean
lint | Проверка синтаксиса AsciiDoc и битых ссылок | make lint
init-book | Интерактивное создание новой книги из _template/ | make init-book
list-books | Список всех книг с заголовками | make list-books
check | Проверка установленного окружения (Ruby, Python, шрифты) | make check
ci-build | Сборка без копирования shared/ (для GitHub Actions) | Используется в CI

# 🔑 Ключевые особенности
1. **{docdir} всегда корректен**<br>
asciidoctor запускается из поддиректории книги (<tt>cd books/$(BOOK)</tt>), но выходной файл указывается как <tt>../../$(DIST_DIR)/...</tt>. Это гарантирует, что относительные пути к <tt>shared/</tt> работают.
1. **Копирование shared/ в dist/**<br>
При локальной сборке (<tt>make build</tt>) общие ресурсы копируются в <tt>dist/shared/</tt>, чтобы GitHub Pages мог отдавать CSS и шрифты по относительным путям. В CI используется <tt>ci-build</tt>, чтобы избежать дублирования.
1. **Фильтрация _template**<br>
<tt>BOOKS := $(filter-out books/_template,$(wildcard books/*)</tt>) — шаблон не считается книгой и не собирается командой <tt>make build all</tt>.
1. **Автоматический slug для init-book**<br>
Название книги автоматически преобразуется в kebab-case: Power Management → power-management.
1. **Тихая установка Bundler**<br>
<tt>bundle install --quiet 2>/dev/null || bundle install</tt> — если <tt>--quiet</tt> не поддерживается, команда выполнится без флага.