# Skills

Публічні скіли для агентів. У теці скіла лежать два файли: `SKILL.md` для агента і `README.md` для людини.

## no-ai-writing

Прибирає з українських текстів ознаки AI-стилю зі списку [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). Пафос про значущість, формула «не просто X, а й Y», канцелярит і фрази на кшталт «Сподіваюся, це допоможе» з тексту зникають.

Агент читає [SKILL.md](no-ai-writing/SKILL.md). Як поставити скіл і які ознаки він знімає, написано в [README](no-ai-writing/README.md).

Швидкий старт у Cursor. У корені свого проєкту:

```bash
mkdir -p .cursor/skills/no-ai-writing
curl -fsSL -o .cursor/skills/no-ai-writing/SKILL.md \
  https://raw.githubusercontent.com/vasylkhmarenko/Skills/main/no-ai-writing/SKILL.md
```

Шлях до файлу: `.cursor/skills/no-ai-writing/SKILL.md`. Після цього попроси агента написати або поправити текст. Grok Bot, Claude Projects і решта варіантів описані в [README скіла](no-ai-writing/README.md).

## viral-x-style-linkedin-posts

Чекліст для англомовних LinkedIn-постів про AI, автоматизацію, маркетинг і продукти. Перший рядок несе конкретний факт, у тексті стоять розмовні скорочення, цифри збігаються з карткою. Водичка, тире і шаблонні контрасти з поста зникають.

Агент читає [SKILL.md](viral-x-style-linkedin-posts/SKILL.md). Які пункти є блокерами і як поставити скіл, написано в [README](viral-x-style-linkedin-posts/README.md).

Швидкий старт у Cursor. У корені свого проєкту:

```bash
mkdir -p .cursor/skills/viral-x-style-linkedin-posts
curl -fsSL -o .cursor/skills/viral-x-style-linkedin-posts/SKILL.md \
  https://raw.githubusercontent.com/vasylkhmarenko/Skills/main/viral-x-style-linkedin-posts/SKILL.md
```

Шлях до файлу: `.cursor/skills/viral-x-style-linkedin-posts/SKILL.md`. Після цього попроси агента написати або поправити пост. Кроки для Grok Bot описані в [README скіла](viral-x-style-linkedin-posts/README.md).
