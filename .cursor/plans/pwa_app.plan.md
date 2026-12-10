---
name: PWA installable web app
overview: "Kaneo Web уже устанавливается как PWA (manifest, vite-plugin-pwa, регистрация SW, тесты лежат в main). План доводит реализацию до рабочего состояния: возвращает потерянную CI-проверку, урезает precache (сейчас ~23 МБ), чинит устаревание кэша SW после смены KANEO_API_URL, задаёт заголовки кэширования в nginx и документирует поведение для self-hosting. Каждый этап — один PR от origin/main."
todos:
  - id: baseline
    content: "База уже в main: manifest, иконки, мета-теги, VitePWA, register-sw с i18n-тостами, unit-тесты (коммиты 09569e18, 72cbd01b, 8f997638, c4ad4012)"
    status: completed
  - id: stage-01-pwa-ci-check
    content: "Этап 01 (stage/01-pwa-ci-check): вернуть проверку PWA-артефактов в CI (шаг в job build), проверять dist, а не исходники; тест на скрипт"
    status: pending
  - id: stage-02-lean-precache
    content: "Этап 02 (stage/02-lean-precache): precache только app shell с бюджетом в verify-pwa, runtime-кэш только same-origin статики, dev SW по opt-in"
    status: pending
  - id: stage-03-sw-runtime-config
    content: "Этап 03 (stage/03-sw-runtime-config): env.sh обновляет ревизии precache для чанков с runtime-конфигом, чтобы смена KANEO_API_URL доходила до клиентов"
    status: pending
  - id: stage-04-sw-cache-headers
    content: "Этап 04 (stage/04-sw-cache-headers): no-cache для sw.js, index.html, site.webmanifest в nginx.conf и nginx.kaneo.conf с сохранением security-заголовков; проверка в CI"
    status: pending
  - id: stage-05-pwa-docs
    content: "Этап 05 (stage/05-pwa-docs): документация установки и требований к reverse proxy; список fork-only PWA-файлов для upstream sync"
    status: pending
  - id: status-sync
    content: "Последний todo автопилота: сверить статусы всех этапов с PR (completed — смержен, in_progress — PR открыт) и закоммитить правку плана"
    status: pending
  - id: owner-staging-install
    content: "Владелец: ручная проверка установки и тоста обновления на HTTPS-стенде (Chrome/Edge desktop, Chrome Android, Safari iOS)"
    status: pending
  - id: owner-config-change
    content: "Владелец: на стенде сменить KANEO_API_URL, перезапустить контейнер, убедиться, что установленный клиент получил новый конфиг"
    status: pending
  - id: owner-release
    content: "Владелец: релиз через Release workflow из main и выкладка на прод"
    status: pending
isProject: false
---

# План: довести PWA Kaneo Web до рабочего состояния

Разбор исходного плана и причины изменений — в `docs/plan-review.md`.

## Состояние на `origin/main` (c863a9e9)

Уже сделано и проверено (`vp test` по `src/lib/pwa` и `src/manifest.test.ts`: 5/5):

- `apps/web/public/site.webmanifest`: `id`, `start_url`, `scope`, `description`, иконки 192/512 `any` + `maskable`.
- `apps/web/index.html`: `theme-color`, `mobile-web-app-capable`, Apple-мета-теги.
- `apps/web/vite.config.ts`: `VitePWA` (`registerType: "prompt"`, `manifest: false`, `injectRegister: false`, `devOptions.enabled: true`).
- `apps/web/src/lib/pwa/register-sw.ts` + тест, вызов из `main.tsx`, ключи `pwa.*` во всех локалях.
- `apps/web/scripts/generate-pwa-icons.mjs`, `apps/web/scripts/verify-pwa.mjs`.

Проблемы, которые закрывает план:

1. CI-проверки PWA нет: job `pwa-audit` потерян при upstream sync (`ecfc6251`), `verify-pwa.mjs` никто не вызывает.
2. Precache: 777 файлов, ~23 МБ (шрифты подсветки shiki, mermaid/elk, cytoscape). Каждый новый клиент качает всё это при первом визите.
3. `env.sh` переписывает `*.js` при старте контейнера, а у хэшированных чанков в precache `revision: null`. После смены `KANEO_API_URL` без пересборки SW продолжает отдавать старые чанки (4 чанка содержат плейсхолдер).
4. nginx не задаёт `Cache-Control` для `sw.js`, `index.html`, `site.webmanifest`.
5. Runtime-кэш ловит любые `*.js`/`*.css`/картинки с любых origin; правило `NetworkOnly` для API завязано на путь `/api/`.
6. Документации по установке и требованиям к прокси нет.

## Правила для каждого этапа

- Один этап = один PR. Ветка от свежего `origin/main`:

```bash
git fetch origin
git switch -c stage/NN-<slug> origin/main
```

- Этап начинается только после того, как все его зависимости смержены в `main`. Мержит владелец; автопилот не мержит и ждёт.
- В том же PR перевести свой todo в `status: completed` во frontmatter этого файла. Менять только свою строку `status`, чтобы параллельные PR не конфликтовали.
- Локальные проверки перед push (минимум; этап может добавить свои):

```bash
pnpm --filter @kaneo/web test
pnpm --filter @kaneo/web typecheck
pnpm --filter @kaneo/web build && node apps/web/scripts/verify-pwa.mjs
pnpm lint
```

- Завершение:

```bash
git push -u origin stage/NN-<slug>
gh pr create --base main --head stage/NN-<slug> --title "<type>(<scope>): <subject>" --body-file <body-file>
```

- Заголовок PR — Conventional Commits (проверяет `pr-title.yml` через commitlint), subject со строчной буквы. Описание — по `.github/PULL_REQUEST_TEMPLATE.md`, на русском.
- Замечания Bugbot и ревьюеров исправляются новыми коммитами в той же ветке, без нового PR. Force-push только `--force-with-lease`.
- Секреты не коммитить. `secret-scan` (TruffleHog) в CI должен оставаться зелёным.

## Зависимости и параллельность

```mermaid
flowchart LR
    S1[01 pwa-ci-check] --> S2[02 lean-precache]
    S2 --> S3[03 sw-runtime-config]
    S4[04 sw-cache-headers]
    S3 --> S5[05 pwa-docs]
    S4 --> S5
    S5 --> SYNC[status-sync]
    SYNC --> OWN[owner steps]
```

- 01 и 04 можно делать параллельно: оба трогают `.github/workflows/ci.yml`, но разные job (`build` и `docker-build`).
- 02 зависит от 01 (бюджет precache добавляется в `verify-pwa.mjs`).
- 03 зависит от 02 (оба меняют опции workbox; 03 опирается на итоговый состав precache).
- 05 ждёт 03 и 04, чтобы описывать реальное поведение.

## Этап 01 — CI-проверка PWA-артефактов

Ветка `stage/01-pwa-ci-check`. Зависимости: нет. Параллельно с: 04.

Объём:

- `apps/web/scripts/verify-pwa.mjs`: пути от `import.meta.dirname`, а не от `process.cwd()`; проверять только `dist/` (`dist/sw.js`, `dist/site.webmanifest`, `dist/index.html`, наличие файлов иконок из манифеста); убрать fallback на исходный `index.html`; каталог сборки можно передать аргументом (для теста).
- `apps/web/scripts/verify-pwa.test.mjs` (`node:test`): валидная фикстура проходит; без `sw.js`, без иконки `any` 512, с битым JSON — падает с понятной ошибкой.
- `.github/workflows/ci.yml`: в job `build` после `pnpm build` шаги `node --test apps/web/scripts/verify-pwa.test.mjs` и `node apps/web/scripts/verify-pwa.mjs`. Отдельный job не заводить: список обязательных job зашит в `scripts/ci/pr-change-classification.mjs` (`required`).

Не входит: Lighthouse CI (категория PWA удалена в Lighthouse 12).

Критерии приёмки:

- Job `build` зелёный на PR и падает, если в `dist` нет `sw.js` (подтверждено тестом).
- `actionlint` и `zizmor` в job `workflows` зелёные.

## Этап 02 — компактный precache и узкий runtime-кэш

Ветка `stage/02-lean-precache`. Зависимости: 01.

Объём:

- Вынести опции `VitePWA` из `apps/web/vite.config.ts` в отдельный чистый модуль (например `apps/web/pwa-options.ts`), подключить его в `tsconfig.node.json`; тест рядом, в зоне `include` vitest.
- Precache — только app shell: `index.html`, CSS, entry-чанк, иконки и шрифты. Тяжёлые лениво загружаемые чанки (shiki-грамматики, mermaid/elk, cytoscape и т. п.) исключить через `globPatterns`/`globIgnores`; снизить `maximumFileSizeToCacheInBytes`.
- `runtimeCaching` только для same-origin: `/assets/*.js|css` — `StaleWhileRevalidate` (не `CacheFirst`: `env.sh` меняет содержимое под тем же URL), same-origin картинки — `CacheFirst` с лимитом. Убрать регэкспы с произвольным origin. Запросы к API (same-origin `/api/` и внешний `KANEO_API_URL`) не кэшируются; `navigateFallbackDenylist` дополнить `/.well-known/`.
- `devOptions.enabled` только при `KANEO_PWA_DEV=true`.
- `verify-pwa.mjs`: посчитать суммарный размер precache из `dist/sw.js` и падать при превышении бюджета (по умолчанию 3 МБ, см. открытые вопросы); вывести число записей и размер.

Критерии приёмки:

- Размер precache в отчёте `verify-pwa.mjs` не больше бюджета; в описании PR — замеры до/после.
- Существующие тесты `register-sw`, `manifest` зелёные; новый тест опций проверяет: нет правил для чужих origin, API не кэшируется, dev SW выключен без переменной.
- Job `smoke` и `docker-build` (браузерные проверки) зелёные.

## Этап 03 — смена runtime-конфига доходит до клиентов с SW

Ветка `stage/03-sw-runtime-config`. Зависимости: 02.

Проблема: `env.sh` переписывает плейсхолдеры `KANEO_API_URL`, `KANEO_CLIENT_URL`, `KANEO_TURNSTILE_SITE_KEY` во всех `*.js` при старте контейнера. Precache хэшированных чанков хранится по URL (`revision: null`), поэтому после смены переменных и рестарта `sw.js` байт в байт тот же, браузер не обновляет SW, клиенты остаются со старым конфигом.

Объём (рекомендуемый способ, финальный выбор — в PR с обоснованием):

- В опциях workbox `manifestTransforms`: для записей, чей файл в `dist` содержит плейсхолдер, ставить ревизию-плейсхолдер `KANEO_SW_REVISION` вместо `null`.
- `apps/web/env.sh` вычисляет `KANEO_SW_REVISION` как sha256 от трёх публичных значений и экспортирует его; `apps/web/env.awk` добавляет этот ключ в белый список подстановки. Значение не читается из пользовательского окружения напрямую и не содержит секретов.
- Оба образа (`apps/web/Dockerfile`, `Dockerfile.kaneo`) используют один и тот же `env.sh`/`env.awk` — отдельных правок не требуется; проверить.

Тесты:

- `scripts/security/web-runtime-env.test.mjs`: два рендера с разными `KANEO_API_URL` дают разный `sw.js`; ревизии меняются только у записей с плейсхолдером; в результате не остаётся сырого `KANEO_SW_REVISION`; враждебные значения из существующих сценариев не попадают в `sw.js` как код.
- Unit-тест `manifestTransforms` на фикстуре.

Критерии приёмки:

- `unit` (включая `scripts/security/*.test.mjs`) и `docker-build` зелёные.
- В описании PR — ручной сценарий: собрать образ, запустить с двумя разными `KANEO_API_URL`, сравнить `sw.js`.

## Этап 04 — заголовки кэширования для SW в nginx

Ветка `stage/04-sw-cache-headers`. Зависимости: нет. Параллельно с: 01, 02, 03.

Объём:

- `apps/web/nginx.conf` и `apps/web/nginx.kaneo.conf`: `location = /sw.js`, `location = /index.html`, `location = /site.webmanifest` с `Cache-Control: no-cache`. `add_header` внутри `location` отменяет наследование заголовков с уровня `server`, поэтому security-заголовки (`X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`) повторить в этих блоках (лучше через общий `include`, если оба образа его копируют).
- `/assets/` не помечать `immutable`: `env.sh` меняет содержимое этих файлов под тем же URL.
- `scripts/ci/pwa-headers.mjs` + шаг в job `docker-build` после старта бандл-образа: проверить `Cache-Control` и наличие security-заголовков у `/sw.js` и `/`. Для standalone-образа — проверка в `scripts/security/web-runtime-env.test.mjs` (он уже поднимает `nginx.conf`).

Критерии приёмки:

- `docker-build`, `split-images`, `unit` зелёные; новая проверка падает, если убрать `no-cache` или security-заголовок.

## Этап 05 — документация

Ветка `stage/05-pwa-docs`. Зависимости: 03, 04.

Объём:

- Новая страница в `apps/docs` (например `core/functional/install-as-app.mdx`) + запись в `apps/docs/docs.json`: как установить, нужен HTTPS, как работает тост обновления, что офлайн-работы с данными нет.
- `apps/docs/core/reverse-proxy/nginx.mdx`: для собственного прокси не кэшировать `sw.js`, `index.html`, `site.webmanifest`; не ставить `immutable` на `/assets/`.
- `docs/fork-only-changes.md` (или раздел в существующем документе по sync): список fork-only PWA-файлов и CI-шагов, которые нельзя терять при upstream sync.

Критерии приёмки:

- `quality` и `build` зелёные; `build` включает `pnpm --filter @kaneo/site seo:check` (сайт хостит docs и проверяет внутренние ссылки).

## status-sync — последний todo автопилота

Ветка `stage/06-plan-status-sync` (только если статусы расходятся). Сверить каждый todo этапа с PR: смержен — `completed`, PR открыт — `in_progress`, не начат — `pending`. Owner-todo не трогать. После этого автопилот останавливается.

## Шаги владельца (автопилот до них не доходит)

1. `owner-staging-install`: на HTTPS-стенде из `main` проверить в DevTools → Application манифест и SW; установить приложение в Chrome и Edge (desktop), Chrome Android, «На экран Домой» в Safari iOS; передеплоить и убедиться, что появляется тост обновления и кнопка работает.
2. `owner-config-change`: на стенде сменить `KANEO_API_URL`, перезапустить контейнер, открыть уже установленное приложение — запросы идут на новый адрес не позже второй загрузки.
3. `owner-release`: запустить Release workflow из `main`, выложить на прод, проверить установку на проде.

## Открытые вопросы (рекомендация по умолчанию)

1. Оставлять ли service worker? Chrome 112+ не требует SW для установки. По умолчанию: оставить, но компактным (тост обновления, быстрые повторные загрузки, офлайн-страница shell).
2. Бюджет precache. По умолчанию: 3 МБ; в этапе 02 замерить реальный shell и выставить «замер + 25%», если он больше.
3. Dev SW. По умолчанию: выключен, включается `KANEO_PWA_DEV=true`.
4. Стратегия обновления. По умолчанию: оставить `prompt` с тостом (не перезагружать вкладку с несохранённым вводом).
5. Lighthouse CI. По умолчанию: не возвращать; хватает детерминированного `verify-pwa.mjs` и ручной проверки владельца.
6. Очистка кэшей SW при выходе из аккаунта. По умолчанию: не делать — после этапа 02 кэшируется только same-origin статика без данных воркспейса.
7. Fork-only или upstream. По умолчанию: fork-only, защищённый списком из этапа 05; предлагать upstream позже отдельно.
8. Правило в `AGENTS.md` про файл `i-didnt-check-my-work.md` для внешних контрибьюторов. По умолчанию: автопилот его не исполняет; владельцу — удалить или уточнить формулировку.
