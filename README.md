# Awesome Copilot Instructions

> Коллекция готовых **`.instructions.md`** файлов для GitHub Copilot Chat в VS Code.

В 2026 VS Code умеет автоматически подгружать `.instructions.md` файлы по `applyTo`-паттерну. Это аналог Cursor Rules, но более гибкий: каждый файл указывает, к каким файлам он применяется.

## Куда класть

| Scope | Путь |
|-------|------|
| Workspace | `.github/instructions/*.instructions.md` |
| User (global) | `~/AppData/Roaming/Code/User/prompts/*.instructions.md` (Windows) |
| User (mac/linux) | `~/.config/Code/User/prompts/*.instructions.md` |

## Формат

```markdown
---
description: "Use when: editing Python files. Conventions for Python code in this workspace."
applyTo: "**/*.py"
---

# Python Conventions

- Type hints обязательны.
- Use `X | None`, not `Optional[X]`.
- f-strings, not `.format()`.
- ...
```

Ключевое:
- `description` — Copilot решает применять или нет.
- `applyTo` — glob, к каким файлам применять (`**` = все).

## Что в репо

```
instructions/
├── python.instructions.md
├── typescript.instructions.md
├── react.instructions.md
├── tailwind.instructions.md
├── sql.instructions.md
├── rust.instructions.md
├── go.instructions.md
├── docker.instructions.md
├── git-commits.instructions.md
├── testing.instructions.md
└── code-review.instructions.md
```

## Установка

### Workspace-level
```bash
git clone https://github.com/setmpp/awesome-copilot-instructions.git
mkdir -p your-project/.github/instructions
cp awesome-copilot-instructions/instructions/python.instructions.md your-project/.github/instructions/
```

### Global (применяется ко всем проектам)
```powershell
# Windows
Copy-Item awesome-copilot-instructions\instructions\*.md $env:APPDATA\Code\User\prompts\
```

## Контрибьютить

PR с новым `*.instructions.md`:
- Чёткий `description` начинается с "Use when: ...".
- `applyTo` — конкретный glob, не "*".
- Сами правила — короткие, императивные.
- Без воды, без объяснений почему — только что делать.

## Лицензия

[MIT](LICENSE)
