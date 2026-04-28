---
description: "Use when: writing git commit messages. Enforces Conventional Commits."
applyTo: "**"
---

# Git Commit Messages

Use Conventional Commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

## Types
- `feat`: новая фича для пользователя
- `fix`: бага исправление
- `docs`: только документация
- `refactor`: рефакторинг без изменения поведения
- `perf`: улучшение производительности
- `test`: добавление/исправление тестов
- `build`: build system, deps
- `ci`: CI конфиги
- `chore`: рутина, не влияет на src/test
- `revert`: revert предыдущего коммита

## Subject
- Imperative mood: "add", не "added" / "adds".
- Lowercase первое слово.
- Без точки в конце.
- Max 72 символа.

## Body (опционально)
- Объяснить **зачем** и **почему**, а не **что** (что видно из diff).
- Перенос на 72 символа.
- Пустая строка между subject и body.

## Footer (опционально)
- `BREAKING CHANGE: ...` для breaking.
- `Closes #123`, `Refs #456`.

## Примеры

```
feat(auth): add password reset flow

Sends reset link via email with 1h expiry. Token stored hashed in DB.
Existing sessions invalidated on password change.

Closes #234
```

```
fix(orders): prevent double-charge on retry

Idempotency key was not propagated to payment provider on retry,
causing second charge. Now passed via X-Idempotency-Key header.

Refs #567
```

## Avoid
- "WIP", "fix stuff", "update".
- Множественные несвязанные изменения в одном коммите.
- Push без локального тестирования.
