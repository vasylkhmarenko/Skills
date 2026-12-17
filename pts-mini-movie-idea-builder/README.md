# PTS Mini Movie Idea Builder

Скіл для ідей, реплік і схеми сцени кіношної мініатюри на 15–30 секунд. Сцена має виглядати як уривок фільму: у перші секунди вже щось стається, кожен біт тягне наступний, у кінці є конкретний фінал. Діалог пишеться живими репліками. Якщо німе кіно не просили, рядки обов'язкові.

Світ за замовчуванням — буденне життя 1990-х і початку 2000-х. Стаціонарний телефон, записка, таксі, газета. Смартфона і соцмереж у кадрі немає. Надприродне сюди не тягнуть, поки про це прямо не попросять.

Інструкція для агента в [SKILL.md](SKILL.md). Поле `name` — `pts-mini-movie-idea-builder`. На «дай ідеї» агент приносить 5 різних концептів. Обраний концепт розвиває. Затверджений розкладає схемою сцени: персонажі, біти, діалог, хто де стоїть. У скілі цей режим називається BLUEPRINT.

Claude Code читає `.claude/skills/pts-mini-movie-idea-builder/SKILL.md` або `~/.claude/skills/pts-mini-movie-idea-builder/SKILL.md` і викликає скіл як `/pts-mini-movie-idea-builder`. Codex читає `.agents/skills/pts-mini-movie-idea-builder/SKILL.md` або `~/.agents/skills/pts-mini-movie-idea-builder/SKILL.md` і викликає його як `$pts-mini-movie-idea-builder` або через `/skills`. Cursor і Grok Bot читають `.cursor/skills/pts-mini-movie-idea-builder/SKILL.md`. Схема для будь-якого скіла є в [кореневому README](../README.md).
