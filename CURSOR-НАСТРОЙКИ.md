# Настройки Cursor

## Подсказки везде

В `settings.json` уже включено:

- **Инлайн-подсказки** — `editor.inlineSuggest.enabled: true` (в т.ч. Cursor Tab).
- **Tab для принятия** — `editor.tabCompletion: "on"`.
- **Подсказки в редакторе** — `editor.quickSuggestions`, `editor.suggestOnTriggerCharacters`, `editor.suggest.preview`, `editor.suggest.showKeywords`, `editor.suggest.showSnippets`, `editor.suggestSelection: "first"`.
- **Подсказки в терминале** — `terminal.integrated.suggest.enabled: true`.

При необходимости Cursor Tab / inline completion включается в **Cursor Settings** (отдельный переключатель).

## Режим без подтверждений (Auto-run)

В `settings.json` ключа для Auto-run нет — настраивается только через интерфейс.

1. Открыть настройки Cursor: **Ctrl+Shift+J** (или Cursor Settings в меню).
2. Перейти в раздел **Agent**.
3. Включить **Auto-run mode** — агент будет применять изменения и запускать разрешённые команды без запроса подтверждения.
4. В поле **Allowlist** (разрешённые команды) указать на естественном языке, например:
   - тесты: `npm test`, `pytest`, `cargo test`, `go test`, `jest`, `vitest`;
   - сборки: `npm run build`, `tsc`, `vite build`, `cargo build`;
   - установка зависимостей: `npm install`, `yarn add`, `pip install`;
   - линтинг/форматирование: `eslint`, `prettier`, `ruff`, `clippy`;
   - операции с файлами: `mkdir`, `touch`, копирование, перемещение (без удаления всего);
   - git только чтение: `git status`, `git diff`, `git log`, `git branch`.

⚠️ **Предупреждение:** команды вроде `git push`, `git reset --hard`, `rm -rf`, деплой в прод и опасные операции с БД лучше не добавлять в allowlist — их агент должен запрашивать.

## Claude Code

Установлено:

- **CLI** — `claude` 2.1.143 (через `winget install Anthropic.ClaudeCode`)
- **Расширение в Cursor** — `anthropic.claude-code`

### Первый запуск

1. Перезапустите Cursor (или откройте новый терминал), чтобы подхватился `claude` в PATH.
2. В Cursor: **Ctrl+Shift+X** → «Claude Code» → откройте панель (иконка ✱ в Activity Bar или в правом верхнем углу редактора).
3. Нажмите **Sign in** и войдите в аккаунт Claude (Pro/Max/Team/Enterprise или Console).
4. Либо в терминале проекта: `claude` → `/login`.

### Связка CLI ↔ Cursor

- В терминале Cursor: `claude --ide` — подключение к открытому Cursor.
- Или в сессии Claude Code: `/ide`.

### Терминал (без панели расширения)

```powershell
cd c:\Users\joker\codex
claude
```

## Правила и AGENTS.md

В проекте есть правило в `.cursor/rules/` и `AGENTS.md`, чтобы агент предлагал лучший вариант и выполнял без лишних вопросов.
