```
BOOK ?= embedded-basics
BOOK_DIR := books/$(BOOK)
DIST_DIR := dist/$(BOOK)

.PHONY: dev build clean lint

dev:
	@echo "🚀 Запуск live-сервера для $(BOOK)..."
	@bash shared/scripts/dev-server.sh "$(BOOK_DIR)" 8080

build:
	@echo "📦 Сборка $(BOOK) → $(DIST_DIR)"
	@mkdir -p $(DIST_DIR)
	@cd $(BOOK_DIR) && bundle install --quiet
	@cd $(BOOK_DIR) && bundle exec asciidoctor -b html5 -d book -o ../../$(DIST_DIR)/index.html book.adoc
	@cd $(BOOK_DIR) && bundle exec asciidoctor-pdf -o ../../$(DIST_DIR)/book.pdf book.adoc

clean:
	@rm -rf dist/*

lint:
	@bash tools/validate-syntax.sh
	@bash tools/check-links.sh dist/$(BOOK)
```