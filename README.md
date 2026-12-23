# Skills

Публічні скіли для агентів за [Agent Skills](https://agentskills.io). У теці скіла лежать два файли: `SKILL.md` для агента і `README.md` для людини. У шапці `SKILL.md` поле `name` збігається з назвою теки: малі літери, слова через дефіс. Опис у `description` каже, що скіл робить і коли його вмикати.

## Куди класти теку

Скопіюй теку `<skill-name>` так, щоб шлях закінчувався на `<skill-name>/SKILL.md`. `<skill-name>` — назва теки в цьому репозиторії. Агенту достатньо `SKILL.md`.

### Claude Code

Файл у репозиторії проєкту:

```text
.claude/skills/<skill-name>/SKILL.md
```

Особиста копія на всі локальні проєкти: `~/.claude/skills/<skill-name>/SKILL.md`. У чаті скіл викликають як `/<skill-name>`.

### OpenAI Codex

Файл у репозиторії проєкту:

```text
.agents/skills/<skill-name>/SKILL.md
```

Особиста копія: `~/.agents/skills/<skill-name>/SKILL.md`. У чаті скіл викликають як `$<skill-name>` або через `/skills`.

### Cursor і Grok Bot

Файл у репозиторії проєкту:

```text
.cursor/skills/<skill-name>/SKILL.md
```

Особиста копія для Cursor: `~/.cursor/skills/<skill-name>/SKILL.md`. У чаті набери `/` і вибери скіл.

З кореня свого проєкту підстав назву теки:

```bash
mkdir -p .cursor/skills/<skill-name>
curl -fsSL -o .cursor/skills/<skill-name>/SKILL.md \
  https://raw.githubusercontent.com/vasylkhmarenko/Skills/main/<skill-name>/SKILL.md
```

Для Claude Code у цих командах `.cursor` заміни на `.claude`. Для Codex заміни на `.agents`.

Grok Bot читає той самий шлях `.cursor/skills/<skill-name>/SKILL.md`. Якщо скіл зберігають повідомленням у чат, встав туди весь `SKILL.md`. Для `no-ai-writing`, `viral-x-style-linkedin-posts`, `llm-council` і `agent-rsi` ці кроки вже розписані в README скіла.

## no-ai-writing

Прибирає з українських текстів ознаки AI-стилю. Пафос про значущість, формула «не просто X, а й Y», канцелярит і фрази на кшталт «Сподіваюся, це допоможе» з тексту зникають.

Агент читає [SKILL.md](no-ai-writing/SKILL.md). Які ознаки він знімає, написано в [README](no-ai-writing/README.md).

## viral-x-style-linkedin-posts

Чекліст для англомовних LinkedIn-постів про AI, автоматизацію, маркетинг і продукти. Перший рядок несе конкретний факт, у тексті стоять розмовні скорочення, цифри збігаються з карткою. Водичка, тире і шаблонні контрасти з поста зникають.

Агент читає [SKILL.md](viral-x-style-linkedin-posts/SKILL.md). Які пункти є блокерами, написано в [README](viral-x-style-linkedin-posts/README.md).

## llm-council

Збирає раду моделей на складне питання, стратегію чи рішення. ChatGPT, Claude, Gemini, Perplexity і Grok відповідають окремо, потім анонімно рецензують одне одного кожен зі своєї ролі. Голова зводить фінальне рішення. Принцип узято з [karpathy/llm-council](https://github.com/karpathy/llm-council).

Агент читає [SKILL.md](llm-council/SKILL.md). Як скликати раду і куди класти файл, написано в [README](llm-council/README.md).

## saraev-style-reels-edit

План монтажу talking-head Reel про AI-інструменти в стилі Nick Saraev: спліт 9:16, плаваючі вікна, субтитри по 1–3 слова на шві, пробивки і SFX. Ролик 25–50 секунд, CTA «коментуй СЛОВО» на весь екран.

Агент читає [SKILL.md](saraev-style-reels-edit/SKILL.md). Формула сценарію, макет і чекліст зібрані в [README](saraev-style-reels-edit/README.md).

## pts-mini-movie-idea-builder

Ідеї, репліки і схема сцени для кіношної мініатюри на 15–30 секунд. У перші секунди вже щось стається, сцена доходить до конкретного фіналу. За замовчуванням це звичайне життя 1990-х і початку 2000-х.

Агент читає [SKILL.md](pts-mini-movie-idea-builder/SKILL.md). Режими ідей, розробки і схеми сцени описані в [README](pts-mini-movie-idea-builder/README.md).

## agent-rsi

Універсальний цикл самовдосконалення агента: одна зовнішня метрика, зафіксований baseline, одна зміна на цикл, quality floor і журнал експериментів. Після кожного звіту агент порівнює цифри, ставить Keep / Scale / Rollback / Hold і записує експеримент. Інструкція англійською.

Агент читає [SKILL.md](agent-rsi/SKILL.md). Як увімкнути цикл і куди класти файл, написано в [README](agent-rsi/README.md).
