Структура директории:

```
shared/
├── themes/
│   ├── pdf-theme.yml          # Тема печати (PT Serif + Fira Code, колонтитулы)
│   └── web.css                # Адаптивные стили для GitHub Pages
├── fonts/
│   ├── pt-serif/.gitkeep      # ⬅️ Сюда положите .ttf файлы PT Serif
│   └── fira-code/.gitkeep     # ⬅️ Сюда положите .ttf файлы Fira Code
├── scripts/
│   ├── dev-server.sh          # Live-reload сервер (исполняемый)
│   └── build-utils.sh         # Вспомогательные функции (исполняемый)
├── diagrams/.gitkeep          # Общие Mermaid/PlantUML исходники
└── vendor/.gitkeep            # Оффлайн JS/CSS (MathJax, Highlight.js)
```

📋 Следующие шаги:
- Положите шрифты PT Serif в shared/fonts/pt-serif/<br>
      Файлы:
    - PT_Serif-Regular.ttf,
    - PT_Serif-Bold.ttf,
    - PT_Serif-Italic.ttf,
    - PT_Serif-BoldItalic.ttf
- Положите шрифты Fira Code в shared/fonts/fira-code/<br>
      Файлы:
    - FiraCode-Regular.ttf,
    - FiraCode-Bold.ttf
- Скачайте шрифты:
  - PT Serif:    https://google-webfonts.txt/
  - Fira Code:   https://github.com/tonsky/FiraCode/releases
- Проверьте сборку:<br>
<tt>make build book=embedded-basics</tt>

🔤 Откуда взять шрифты
- PT Serif (кириллический, для основного текста PDF):
```
# Вариант 1: через системный пакет (Ubuntu/Debian)
sudo apt install fonts-pt-serif
cp /usr/share/fonts/truetype/pt-serif/*.ttf shared/fonts/pt-serif/

# Вариант 2: скачать вручную
wget https://fonts.google.com/download?family=PT%20Serif -O pt-serif.zip
unzip pt-serif.zip -d shared/fonts/pt-serif/
```
- Fira Code (моноширинный с лигатурами, для кода):
```
# Вариант 1: через системный пакет
sudo apt install fonts-firacode
cp /usr/share/fonts/truetype/firacode/*.ttf shared/fonts/fira-code/

# Вариант 2: скачать с GitHub
wget https://github.com/tonsky/FiraCode/releases/latest/download/Fira_Code_v6.2.zip
unzip Fira_Code_v6.2.zip -d shared/fonts/fira-code/
```

✅ Проверка после создания
```
# Убедитесь, что скрипты исполняемые
ls -la shared/scripts/
# должно быть: -rwxr-xr-x для .sh файлов

# Проверьте сборку
make build book=embedded-basics
# должен собраться dist/embedded-basics/index.html и book.pdf
```