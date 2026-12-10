# Ревью плана PWA (`.cursor/plans/pwa_app.plan.md`)

Проверено на `origin/main` (c863a9e9), 2026-12-10. Других планов реализации для этого репозитория нет: `docs/mcp-audit.md` — аудит, а не план; `docforge-mcp/` — отдельный неотслеживаемый репозиторий.

## Что было не так

| Проблема | Факт | Что изменено |
| --- | --- | --- |
| План устарел | TODO 1–7 уже в `main` (коммиты 09569e18, 72cbd01b, 8f997638, c4ad4012), но в frontmatter стояли `pending`/`in_progress`. | Сделанное вынесено в todo `baseline: completed`; новые этапы описывают только оставшуюся работу. |
| CI-проверка потеряна | Job `pwa-audit` удалён при upstream sync (`ecfc6251`, 2026-11-05); `apps/web/scripts/verify-pwa.mjs` никто не вызывает. | Этап 01 возвращает проверку шагом в job `build`. |
| Lighthouse `categories:pwa` | Категория PWA удалена в Lighthouse 12.0.0 (2024-04-22); утверждение по ней падает с ошибкой `auditRan`. Ранее это уже заменили детерминированным скриптом (c4ad4012). | Lighthouse из плана убран. |
| «SW с fetch-хендлером обязателен для иконки установки» | Неверно с Chrome 108 (Android) / 112 (desktop): см. [Chrome blog](https://developer.chrome.com/blog/update-install-criteria), [web.dev install criteria](https://web.dev/articles/install-criteria). | SW оставлен ради обновлений и быстрых повторных загрузок; вопрос вынесен владельцу. |
| Огромный precache | Локальная сборка: 777 записей, ~23 МБ (shiki-грамматики, mermaid/elk, cytoscape). Противоречит правилу «boards fast». | Этап 02: precache только app shell + бюджет в CI. |
| Устаревший конфиг после рестарта | `apps/web/env.sh` переписывает `*.js` при старте контейнера; у хэшированных чанков в precache `revision: null` (772 записи), 4 чанка содержат `KANEO_API_URL`. Смена переменной без пересборки не меняет `sw.js`, клиенты остаются со старым адресом API. | Этап 03: ревизия-плейсхолдер, которую подставляет `env.sh`. |
| Нет заголовков кэширования | nginx не задаёт `Cache-Control` для `sw.js`, `index.html`, `site.webmanifest`. При добавлении `add_header` в `location` теряются security-заголовки уровня `server` (наследование nginx). `/assets/` нельзя делать `immutable` из-за `env.sh`. | Этап 04 с проверкой в CI. |
| Слишком широкий runtime-кэш | Правила `StaleWhileRevalidate`/`CacheFirst` срабатывают на любой origin; `NetworkOnly` для API завязан на путь `/api/`, а `KANEO_API_URL` может быть отдельным хостом. | Этап 02: только same-origin статика, API не кэшируется. |
| Dev SW включён всегда | `devOptions.enabled: true` даёт кэширование в `pnpm dev` у всех разработчиков. | Этап 02: opt-in через `KANEO_PWA_DEV=true`. |
| Устаревший CI-шаблон | В плане Node 20, pnpm 10, непиннутые `actions/*@v6`. В CI сейчас Node 24.22.2, pnpm 12.15.0, actions пиннутся по SHA, работает `zizmor`. Новый job ещё и требует правки зашитого списка `required` в `scripts/ci/pr-change-classification.mjs`. | Проверка — шагом в существующий job `build`. |
| Мёртвая ссылка | Ссылка на skill `c:\repos\kaneo-first\.claude\skills\verify\SKILL.md` — локальный путь Windows, такого skill в репозитории нет. | Ручная проверка вынесена в шаги владельца. |
| Нет документации и защиты от sync | Ни установка, ни требования к прокси не описаны; fork-only изменения уже один раз потерялись при sync. | Этап 05. |
| Формат | Не было разбиения на PR, зависимостей, критериев приёмки, шагов владельца, правил веток и заголовков (commitlint). | План переписан в формат автопилота. |

## Что проверено

- `vp test run` для `src/lib/pwa` и `src/manifest.test.ts`: 5/5 зелёные.
- `node apps/web/scripts/verify-pwa.mjs` на локальной сборке: проходит, но читает исходный манифест, а не `dist` (этап 01 это исправляет).
- `vite-plugin-pwa` 1.3.0 объявляет peer `vite` ^3–^8; в репозитории `vite` = `@voidzero-dev/vite-plus-core` 1.4.0, и сборка генерирует `dist/sw.js`.
- Секретов в плане и в этом PR нет.

## Риски, оставленные открытыми

- Точный размер app shell неизвестен до этапа 02; бюджет 3 МБ — стартовое значение.
- Этап 03 трогает код подстановки runtime-конфига (security-чувствительный `env.awk`); нужны тесты на враждебные значения, которые уже есть в `scripts/security/web-runtime-env.test.mjs`.
- В `AGENTS.md` есть правило про создание файла `i-didnt-check-my-work.md` для внешних контрибьюторов; для автопилота это ловушка. Рекомендация владельцу — удалить или уточнить.
