# Beginner Coding Mentor

Beginner Coding Mentor is a free Codex skill and skills-only plugin for people who build software with AI but do not yet feel comfortable with code.

It completes development work while explaining important choices in plain language, defining unfamiliar terms, and adapting to the explanation styles that help each user most.

## What it does

- Activates automatically for coding, debugging, testing, configuration, code review, and technical planning tasks.
- Explains significant decisions without narrating every line or command.
- Offers an optional active learning mode once per coding conversation.
- Keeps a compact, private learning profile on the user's own computer.
- Uses the language of the current conversation.

## Install in Codex

Ask Codex:

```text
Use $skill-installer to install the beginner-coding-mentor skill from https://github.com/katya-grayads/beginner-coding-mentor/tree/main/skills/beginner-coding-mentor
```

Codex normally detects a newly installed skill automatically. If it does not appear, restart Codex. You can invoke it explicitly with `$beginner-coding-mentor`; implicit invocation is enabled for software-development tasks.

For manual installation, copy `skills/beginner-coding-mentor` to `~/.agents/skills/beginner-coding-mentor`.

## Privacy

The repository contains no user learning history. On first use, the skill creates a private profile at:

```text
~/.codex/learning-profiles/beginner-coding-mentor.md
```

The profile stores compact learning preferences and concept summaries. It must not contain full dialogue, credentials, personal identifiers, project names, repository names, local paths, or proprietary code. It is never uploaded by this plugin.

## Update or remove

Ask `$skill-installer` to update the skill from the same GitHub URL. To remove a manual installation, delete only the `~/.agents/skills/beginner-coding-mentor` folder. The private learning profile is separate and remains until the user explicitly deletes it.

## Plugin package

This repository is also a valid skills-only plugin package. Its manifest is in `.codex-plugin/plugin.json`, and the reusable skill is under `skills/`.

## License

MIT — see [LICENSE](LICENSE).

---

# Beginner Coding Mentor — русский

Beginner Coding Mentor — бесплатный навык и skills-only плагин для Codex. Он предназначен для людей, которые создают программы с помощью ИИ, но пока не чувствуют себя уверенно в коде.

Навык выполняет задачи разработки и одновременно простыми словами объясняет важные решения, раскрывает незнакомые термины и постепенно подстраивается под удобный пользователю стиль обучения.

## Возможности

- Автоматически подключается к написанию и разбору кода, исправлению ошибок, тестам, настройке проектов и техническому планированию.
- Объясняет значимые решения, не комментируя каждую строку и команду.
- Один раз в начале задачи предлагает активный режим обучения.
- Хранит сжатый личный учебный профиль только на компьютере пользователя.
- Говорит на языке текущего диалога.

## Установка в Codex

Попросите Codex:

```text
Используй $skill-installer и установи навык beginner-coding-mentor из https://github.com/katya-grayads/beginner-coding-mentor/tree/main/skills/beginner-coding-mentor
```

Обычно Codex обнаруживает новый навык автоматически. Если он не появился, перезапустите Codex. Ручной запуск: `$beginner-coding-mentor`.

Для ручной установки скопируйте `skills/beginner-coding-mentor` в `~/.agents/skills/beginner-coding-mentor`.

## Конфиденциальность

Учебная история пользователя не входит в репозиторий. При первом использовании локальный профиль создаётся по адресу `~/.codex/learning-profiles/beginner-coding-mentor.md`. Профиль не загружается этим плагином в интернет и не должен содержать переписку целиком, пароли, личные данные, названия проектов, локальные пути или закрытый код.

## Лицензия

MIT — текст находится в файле [LICENSE](LICENSE).
