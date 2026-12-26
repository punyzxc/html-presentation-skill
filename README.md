<p><img src=".github/cover.svg" width="100%" alt="HTML Slides: презентация по одной просьбе"></p>

# HTML Presentation Skill

<p>
  <a href="LICENSE"><img src=".github/badges/license.svg" height="32" alt="license: MIT"></a>
  <a href="SKILL.md"><img src=".github/badges/spark.svg" height="32" alt="skill: Copilot CLI"></a>
</p>

Навык для GitHub Copilot CLI. Вы называете тему, он собирает презентацию: один HTML-файл с анимациями и навигацией, который открывается в любом браузере и работает без интернета.

## Установка

Для всех проектов сразу:

```sh
git clone https://github.com/punyzxc/html-presentation-skill.git ~/.copilot/skills/html-presentation
```

Только для одного проекта, из его папки:

```sh
git clone https://github.com/punyzxc/html-presentation-skill.git .github/skills/html-presentation
```

## Как пользоваться

Попросите обычными словами:

> Создай презентацию на тему «Искусственный интеллект»

> Нужны слайды на тему экологии, 10 штук

> Make a presentation about UX design

Готовый файл листается стрелками, пробелом и щелчком по точкам. Сверху видно, сколько осталось.

## Цветовые темы

Навык подбирает тему по содержанию.

| Палитра | Для чего |
|---|---|
| Purple-Cyan | технологии, ИИ, психология |
| Blue-Teal | бизнес, наука, медицина |
| Pink-Purple | дизайн, маркетинг, мода |
| Green-Cyan | экология, здоровье |
| Orange-Red | спорт, мотивация |
| Warm Academic | образование, история |
| Indigo-Slate | право, философия, официальное |

## Главное правило

Текст не лежит на слайде сам по себе. Он всегда в подходящем блоке: карточка, сетка, шкала времени, цитата или выделенный вывод. Поэтому слайды выглядят собранными, даже когда текста много.

## Что где лежит

| Файл | Что в нём |
|---|---|
| [SKILL.md](SKILL.md) | инструкция, которую читает агент |
| [full-template.md](full-template.md) | полный шаблон CSS и JavaScript |
| [STYLES_GALLERY.html](STYLES_GALLERY.html) | галерея стилей, откройте в браузере |
| [Examples](Examples) | готовые презентации |
| [Приёмы оформления](docs/ADVANCED_DESIGN_PATTERNS.md) | все типы блоков с примерами |
| [Значки](docs/SVG_ICONS_GUIDE.md) | готовые SVG вместо эмодзи |
| [Советы](docs/BEST_PRACTICES.md) | чек-лист хорошего слайда и частые ошибки |

## Лицензия

[MIT](LICENSE)
