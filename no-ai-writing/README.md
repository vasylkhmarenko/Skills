# No AI writing

Скіл для агента, який пише або править український текст: пост, лист, статтю, відповідь у чаті. Він прибирає ознаки AI-стилю зі списку [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) і лишає живу мову з фактами та простими дієсловами.

Інструкція для агента лежить у [SKILL.md](SKILL.md). Копіюй її як є, разом із YAML на початку. Нижче самі розділи Wikipedia, які цей файл закриває. Після них написано, куди класти файл.

Назви розділів англійською, як на самій сторінці.

## Зміст і тон

Пафос про «поворотні моменти», «спадщину», «ширші тренди» і «вплив на дискусію» зникає, коли під нього немає фактів. Це [Undue emphasis on significance, legacy, and broader trends](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Undue_emphasis_on_significance,_legacy,_and_broader_trends) і підрозділ [Claims that a topic has influenced discussions about related topics](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Claims_that_a_topic_has_influenced_discussions_about_related_topics).

Порожні хвостики в кінці речень скіл зрізає. У [Superficial analyses](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Superficial_analyses) це «підкреслюючи важливість…», «демонструючи потенціал…», «що свідчить про…».

«Експерти», «критики» і «дослідження» в тексті йдуть з ім'ям і джерелом. Розділ називається [Vague attributions and overgeneralization of opinions](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Vague_attributions_and_overgeneralization_of_opinions).

Фінальний блок про «виклики та перспективи майбутнього» скіл вирізає. На Wikipedia це [Outline-like conclusions about challenges and future prospects](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Outline-like_conclusions_about_challenges_and_future_prospects).

## Мова і синтаксис

Формули «не просто X, а й Y», «не X, а Y» і «Y, а не X» прибираються. Речення каже прямо, чим річ є. У джерелі це [Negative parallelisms](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Negative_parallelisms) з підрозділами [Not just X, but also Y](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Not_just_X,_but_also_Y), [Not X, but Y](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Not_X,_but_Y) і [Y rather than X](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Y_rather_than_X).

Постійне групування прикметників, прикладів або аргументів трійками скіл прибирає. Розділ: [Rule of three](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Rule_of_three).

У тексті стоять прості дієслова: «є», «має», «робить», «працює». Канцелярські заміни «слугує інструментом», «виступає платформою», «демонструє», «пропонує», «може похвалитися» зникають. Це [Avoidance of basic copulatives ("is"/"are" phrases)](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Avoidance_of_basic_copulatives_(%22is%22/%22are%22_phrases)).

Скупчення типової AI-лексики і українських кальок скіл теж прибирає: delve («зануритися»), crucial і pivotal («ключовий», «вирішальний»), robust, landscape («ландшафт»), tapestry («мозаїка», «полотно»), testament («свідчення»), underscore («підкреслювати»), showcase («демонструвати»), foster («сприяти»), vibrant («яскравий», «динамічний»), intricate («складний», «витончений»), multifaceted («багатогранний»), leverage, additionally («додатково»). Розділ: [High density of "AI vocabulary" words](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#High_density_of_%22AI_vocabulary%22_words).

## Форматування і сліди чатбота

З тексту зникають вертикальні списки з жирним міні-заголовком і двокрапкою, жирне виділення через фразу, емодзі перед заголовками й пунктами і заголовки в Title Case. Про це [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Style).

Службові фрази чату знімаються теж: «Звісно!», «Сподіваюся, це допоможе», «Дайте знати, якщо…». Їхній розділ називається [Collaborative communication](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Collaborative_communication).

Заглушки на кшталт `[Your Name]` описані в [Phrasal templates and placeholder text](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Phrasal_templates_and_placeholder_text). Скіл їх прибирає.

Зайвий Markdown із чернетки скіл прибирає. Ознака в джерелі: [Markup irregularities](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#Markup_irregularities).

Параметр `utm_source=` у посиланнях скіл вирізає. Розділ: [utm_source=](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing#utm_source=).

Перед віддачею тексту агент перечитує його і знімає будь-який із цих маркерів. Речення різної довжини. Початок одразу з суті, далі факти.

## Grok Bot

Приватний скіл один на всі боти акаунта. У [документації Grok Bot](https://docs.grok.com/grok-bot/skills-routines-and-automations) скіл зберігають проханням у чаті. Якщо бот його не знаходить, скіл вмикають у Connect apps.

1. Відкрий [SKILL.md](SKILL.md) і скопіюй файл цілком, від першого `---` до останнього рядка.
2. В особистий чат із ботом надішли прохання нижче, а під ним весь скопійований файл.

```text
Збережи текст нижче як приватний скіл.
Поле name і description лиши як у тексті.
Потім напиши назву скіла і його опис одним рядком.
```

3. Звір відповідь із шапкою файлу. Назва має бути `No AI writing`, опис українською про написання й редагування текстів.
4. Якщо бот скіл не бачить, відкрий Connect apps на бічній панелі, натисни лічильник підключень біля заголовка і ввімкни скіл у розділі Private skills.
5. Далі проси звичайну роботу і назви скіл: «За скілом No AI writing напиши пост» або «Поправ цей лист».

## Cursor

Поклади файл сюди:

```text
.cursor/skills/no-ai-writing/SKILL.md
```

У корені свого проєкту:

```bash
mkdir -p .cursor/skills/no-ai-writing
curl -fsSL -o .cursor/skills/no-ai-writing/SKILL.md \
  https://raw.githubusercontent.com/vasylkhmarenko/Skills/main/no-ai-writing/SKILL.md
```

Для всіх локальних проєктів той самий шлях від домашньої теки: `~/.cursor/skills/no-ai-writing/SKILL.md`.

Cursor підхоплює теку скілів на старті. У чаті агента набери `/` і вибери скіл, або одразу попроси написати чи поправити текст. Опис у шапці файлу каже вмикати його на написання і редагування. У теку скіла клади лише `SKILL.md`.

Поле `name` у файлі — `No AI writing`, тека — `no-ai-writing`. Файл і шапку YAML копіюй без правок.

## Claude Projects і custom instructions

У Claude Project відкрий налаштування проєкту, поле custom instructions, і встав туди весь [SKILL.md](SKILL.md). Інструкції проєкту діють на кожен чат у ньому. Будь-який текст у цьому проєкті йде за ними.

Claude Code читає скіл із файлу. У репозиторії він лежить тут:

```text
.claude/skills/no-ai-writing/SKILL.md
```

Особиста копія для локальних проєктів: `~/.claude/skills/no-ai-writing/SKILL.md`.

Завантажувач скілів на claude.ai інколи звіряє `name` з назвою теки. У цьому файлі `name` лишається `No AI writing`. Якщо завантаження через це відхиляють, файл лишай як є і встав той самий текст у custom instructions проєкту.

## Інші агенти

Агент, який читає [Agent Skills](https://agentskills.io), бере той самий файл звідси:

```text
.agents/skills/no-ai-writing/SKILL.md
```

Глобально: `~/.agents/skills/no-ai-writing/SKILL.md`.

Якщо в програми немає теки скілів, встав вміст `SKILL.md` у системний промпт або в custom instructions. YAML на початку можна лишити: з `description` видно, що правила вмикаються на написання і редагування тексту.

## Швидка перевірка

Дай агенту абзац із «поворотним моментом», формулою «не просто X, а й Y», фразою «експерти вважають» без імені і закриттям «Сподіваюся, це допоможе». Попроси переписати його за скілом No AI writing.

Переписаний абзац починається з суті. Дієслова в ньому прості, речення різної довжини. Ці чотири формули з відповіді зникли.
