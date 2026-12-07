# goit-markup-hw-02

Домашнє завдання 2 курсу «HTML and CSS Fundamentals»: розмітка і стилізація
(кольори, шрифти) сторінки Web Studio за макетом Figma «Web Studio (Version
5.1)», сторінка Homework #2-3.

- Жива сторінка: https://adomashova.github.io/goit-markup-hw-02/

## Що зроблено

- Додано секцію **Our Portfolio** (`#portfolio`) з 6 проєктами
- Шрифти Raleway (лого) і Roboto (основний) підключено одним посиланням Google
  Fonts
- Підключено мініфікований modern-normalize
- Стилі розбито по файлах у папці `css`, `index.html` підключає тільки
  `main.css`, який містить лише `@import`
- Кольори винесено в CSS-змінні в `common.css`
- Ховер і фокус: навігація, контакти, кнопка Order Service

## Структура

```
goit-markup-hw-02/
├── css/
│   ├── common.css
│   ├── features.css
│   ├── footer.css
│   ├── header.css
│   ├── hero.css
│   ├── main.css
│   ├── portfolio.css
│   └── team.css
├── images/
│   ├── portfolio-1.jpg … portfolio-6.jpg
│   └── team-1.jpg … team-4.jpg
├── .gitignore
├── .prettierrc
├── index.html
└── README.md
```
