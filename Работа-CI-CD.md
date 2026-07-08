1. ci-build.yml:
    - Срабатывает на push/PR
    - Определяет, какие книги изменились (git diff --name-only HEAD~1..HEAD | grep books/)
    - Запускает make build book=<name> только для изменённых
    - Запускает линтеры и проверку ссылок
2. deploy-pages.yml:
    - Срабатывает только на push в main
    - Собирает все dist/*/ в один артефакт
    - Деплоит на https://<user>.github.io/esbok/
    - Каждая книга доступна по пути: /embedded-basics/, /rtos-concepts/ и т.д.