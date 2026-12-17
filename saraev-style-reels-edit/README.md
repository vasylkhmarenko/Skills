# Монтаж Reels у стилі Nick Saraev

Скіл для агента, який монтує talking-head Reel про AI-інструменти або складає план такого монтажу до зйомки. Орієнтир — ролики @nick_saraev від 17.11.2026: спліт 9:16, плаваючі вікна на полотні, субтитри по 1–3 слова на шві, пробивки спікера, тиха музика і SFX на кожну графіку. Ролик триває 25–50 секунд. CTA стоїть на весь екран і обривається одразу після слова-тригера.

Інструкція для агента в [SKILL.md](SKILL.md). Там формула хука, макет кадру, ритм, субтитри, графіка, звук, вимоги до зйомки і чекліст. Хуки переносять формулою. Текст Saraev дослівно не копіюють. Англійські назви інструментів у субтитрах лишають як є.

Поле `name` у шапці — `saraev-style-reels-edit`, як і назва теки.

Claude Code читає `.claude/skills/saraev-style-reels-edit/SKILL.md` або `~/.claude/skills/saraev-style-reels-edit/SKILL.md` і викликає скіл як `/saraev-style-reels-edit`. Codex читає `.agents/skills/saraev-style-reels-edit/SKILL.md` або `~/.agents/skills/saraev-style-reels-edit/SKILL.md` і викликає його як `$saraev-style-reels-edit` або через `/skills`. Cursor і Grok Bot читають `.cursor/skills/saraev-style-reels-edit/SKILL.md`. Схема для будь-якого скіла є в [кореневому README](../README.md).
