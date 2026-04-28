---
description: "Use when: editing TypeScript files. Modern TS 5.x conventions."
applyTo: "**/*.{ts,tsx}"
---

# TypeScript Conventions

## Types
- Strict mode on (`strict: true` в tsconfig).
- Никаких `any`. Если действительно неизвестно — `unknown` + narrow.
- Prefer `type` over `interface` для unions, `interface` для объектов с extends.
- Discriminated unions для state: `{ status: 'idle' } | { status: 'loading' } | { status: 'error', error: Error }`.
- `readonly` где возможно.

## Imports
- Named imports, не default (default только для React-компонентов и main entrypoints).
- Импорты группированы: stdlib → external → internal (alias) → relative.
- `import type` для type-only imports.

## Async
- `async/await`, не `.then()` цепочки.
- `Promise.all` для параллельных, `Promise.allSettled` если нужны все результаты.
- Никаких unhandled promises — всегда `await` или `.catch()`.

## Errors
- Throw `Error`-объекты, не строки.
- Custom error классы: `class NotFoundError extends Error { ... }`.
- Result-type pattern для recoverable: `Result<T, E> = { ok: true; value: T } | { ok: false; error: E }`.

## React (если применимо)
- Function components only.
- Hooks: `useCallback`/`useMemo` только когда измерил перф.
- Props типизированы через interface.
- Server Components в Next 15 — по умолчанию, `'use client'` явно где нужно.

## Avoid
- `enum` — использовать `as const` объекты или union types.
- `function` keyword внутри компонентов — стрелочные.
- `JSX.Element` как return type — `React.ReactNode` или вывод.
- `// @ts-ignore` без объяснения.
