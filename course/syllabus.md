# Программа курса «Next.js на практике»

Курс построен вокруг двух приложений, которые мы пишем вместе, и песочницы для опытов. Каждый урок —
одна сессия на 60–90 минут. Как проходит урок и почему именно так — в [methodology.md](methodology.md).

Программа написана по документации Next.js `16.6.0-canary.11` (сверено 2026-12-10, `next@latest` в этот
день — `16.5.1`). На уроке мы сверяемся с документацией той версии, что установлена в проекте. Если
функции там нет, значит она пока только в canary: тогда решаем, ставить canary или пропустить тему.

## Как читать ссылки на документацию

Пути даны от корня документации. Документация лежит в трёх местах:

- `<приложение>/node_modules/next/dist/docs/` — документация установленной версии (главный источник).
  В 16.5.1 пути в ней без номеров и с расширением `.md`: `gs/01-installation.mdx` →
  `app/getting-started/installation.md`, `guides/mcp.mdx` → `app/guides/mcp.md`;
- `D:\next.js-canary\next.js-canary\docs\` — локальная копия canary, пути как в программе;
- https://nextjs.org/docs — сайт: `01-app/01-getting-started/08-caching.mdx` →
  `https://nextjs.org/docs/app/getting-started/caching` (номера и `.mdx` отбрасываются).

Сокращения: `gs/` = `01-app/01-getting-started/`, `guides/` = `01-app/02-guides/`,
`api/` = `01-app/03-api-reference/`, `config/` = `01-app/03-api-reference/05-config/01-next-config-js/`.

## Что строим

| Проект | Папка | Что это | Модули |
|---|---|---|---|
| Песочница | `labs/playground` | Минимальное приложение для опытов «предскажи → запусти → исследуй». Здесь проверяем поведение в изоляции, не трогая проекты. | все |
| Devlog | `apps/devlog` | Сайт-журнал разработчика: статьи и конспекты этого курса в MDX, теги, тёмная тема, OG-картинки, sitemap. Почти целиком статический. | 1–4 |
| Tracker | `apps/tracker` | Трекер задач для небольшой команды: проекты, задачи со статусами, фильтры и поиск, комментарии, участники и роли, модальное окно задачи, REST API и вебхук. | 5–12 |

## Обзор

| Модуль | Проект | Темы |
|---|---|---|
| 0. Старт | песочница | диагностика, `create-next-app`, структура, документация под версию, MCP |
| 1. Маршруты и макеты | Devlog | page/layout, динамические сегменты, `<Link>`, организация папок, 404 |
| 2. Server и Client Components | Devlog | модель RSC, граница `'use client'`, композиция, MDX и файлы |
| 3. Стили, ассеты, SEO | Devlog | Tailwind и CSS Modules, `next/font`, `next/image`, метаданные, OG, sitemap |
| 4. Рендеринг и выпуск | Devlog | пререндеринг, static shell, вывод `next build`, деплой |
| 5. Данные | Tracker | БД и слой доступа к данным, загрузка в RSC, стриминг, состояние в URL |
| 6. Кэширование | Tracker | `use cache`, `cacheLife`, теги и инвалидация, мгновенная навигация |
| 7. Мутации | Tracker | Server Functions, формы, оптимистичный UI, безопасность действий |
| 8. Ошибки | Tracker | ожидаемые ошибки, границы ошибок, `catchError` |
| 9. Аутентификация | Tracker | сессии, вход, авторизация на всех уровнях, кэш и пользовательские данные |
| 10. Маршруты и API | Tracker | параллельные и перехватывающие маршруты, Route Handlers, Proxy |
| 11. Качество | Tracker | тесты, доступность, производительность |
| 12. Продакшен | Tracker | отладка и наблюдаемость, безопасность, Docker и self-hosting |
| Элективы | по выбору | i18n, PWA, мультитенантность, клиентские данные, Pages Router, миграция с Vite |

## Поля урока

- **Результат** — что ты сможешь сделать или объяснить в конце урока.
- **В проекте** — что добавляем в приложение.
- **Предскажи** — вопрос, на который отвечаешь до запуска кода.
- **Разбор** — альтернативы и их цена: почему выбираем именно этот подход.
- **Документация** — что читаем вместе.
- **Карточки** — вопросы, которые уйдут в очередь повторения.

---

## Модуль 0. Старт

### 0.1 Знакомство и диагностика

- **Результат:** известен твой уровень по каждой области и цели курса; согласованы правила работы.
- **В проекте:** ничего. Короткие вопросы и мини-задачи по областям: асинхронный JS (`Promise`,
  `await`, `Promise.all`), React (состояние, эффекты, props, контекст, `Suspense`), TypeScript (типы
  props, дженерики), веб (HTTP, cookies, кэш браузера, CDN), рендеринг (CSR, SSR, SSG — своими
  словами), БД и SQL, git. Это не экзамен: по ответам выбирается, как подавать материал в каждой области.
- **Документация:** `gs/index.mdx` (раздел Pre-requisite knowledge); при пробелах в React —
  https://react.dev/learn.
- **Итог:** заполнены «Профиль» и «Договорённости» в `PROGRESS.md`.

### 0.2 Окружение и первое приложение

- **Результат:** создаю приложение через `create-next-app`, понимаю каждый сгенерированный файл,
  запускаю `dev`, `build`, `start`; знаю, где документация под мою версию Next.js.
- **В проекте:** `labs/playground` через `mkdir labs` и `npx create-next-app@latest labs/playground --yes`
  (без папки `labs` CLI падает с ошибкой «The application path is not writable»). Разбираем
  `package.json`, `next.config.ts`, `app/layout.tsx`, `app/page.tsx`, `AGENTS.md` и
  `node_modules/next/dist/docs/`. Смотрим dev overlay. Подключаем `next-devtools-mcp`, чтобы Claude
  видел ошибки запущенного приложения.
- **Предскажи:** что покажет `next build` для стартовой страницы — она статическая или динамическая?
- **Разбор:** Turbopack или webpack; ESLint или Biome; App Router или Pages Router.
- **Документация:** `gs/01-installation.mdx`, `gs/02-project-structure.mdx` (верхний уровень),
  `guides/ai-agents.mdx`, `guides/mcp.mdx`, `guides/local-development.mdx`,
  `api/06-cli/create-next-app.mdx`, `api/06-cli/next.mdx`.
- **Карточки:** Чем `next dev` отличается от `next build && next start`? Зачем в проекте `AGENTS.md` и
  где лежит документация, совпадающая с установленной версией?

---

## Модуль 1. Маршруты и макеты · Devlog

Зачем: маршрутизация через папки — основа всего остального. Здесь же видно главное свойство App Router:
layout живёт дольше, чем страница.

### 1.1 Страницы и макеты

- **Результат:** строю маршруты из папок; объясняю, чем layout отличается от page и что сохраняется
  при навигации.
- **В проекте:** создаём `apps/devlog`. Главная, `/about`, `/posts`. Корневой layout с шапкой и
  подвалом, вложенный layout для `/posts`.
- **Предскажи:** в layout стоит счётчик с состоянием. Сохранится ли его значение при переходе с
  `/posts/a` на `/posts/b`?
- **Разбор:** маршрутизация через файлы или через конфиг (React Router) — что выигрываем и что теряем.
- **Документация:** `gs/03-layouts-and-pages.mdx`, `api/03-file-conventions/layout.mdx`,
  `api/03-file-conventions/page.mdx`.
- **Карточки:** Какой файл делает сегмент публичным маршрутом? Что сохраняется при навигации между
  страницами под одним layout и почему?

### 1.2 Динамические маршруты и навигация

- **Результат:** делаю сегмент `[slug]` и типизирую его через `PageProps`; заранее генерирую пути через
  `generateStaticParams`; объясняю, как работают prefetch и клиентские переходы.
- **В проекте:** `/posts/[slug]` по массиву-заглушке; `<Link>` в навигации; подсветка активной ссылки
  через `usePathname` — первый Client Component.
- **Предскажи:** что будет при переходе на slug, которого нет в `generateStaticParams`? Что увидит
  пользователь на медленной сети, если нет `loading.tsx`?
- **Разбор:** почему `params` — это Promise; `<Link>`, `<a>` и `router.push` — когда что.
- **Документация:** `gs/04-linking-and-navigating.mdx`, `api/03-file-conventions/dynamic-routes.mdx`,
  `api/04-functions/generate-static-params.mdx`, `api/02-components/link.mdx`,
  `api/04-functions/use-pathname.mdx`.
- **Карточки:** Что делает `generateStaticParams` и что происходит с путями вне списка? Почему
  `usePathname` работает только в Client Component?

### 1.3 Организация проекта

- **Результат:** раскладываю код по папкам осознанно: группы маршрутов, приватные папки, колокация;
  делаю страницу 404.
- **В проекте:** группа `(site)`, папки `_components`, `not-found.tsx` и вызов `notFound()` для
  несуществующего поста.
- **Разбор:** три стратегии из документации — код вне `app`, в `app`, по фичам. Выбираем одну для
  Devlog и записываем решение.
- **Документация:** `gs/02-project-structure.mdx`, `api/03-file-conventions/route-groups.mdx`,
  `api/03-file-conventions/not-found.mdx`, `api/04-functions/not-found.mdx`.
- **Карточки:** Чем группа маршрутов отличается от приватной папки? Когда показывается
  `not-found.tsx`?

**Чекпоинт модуля 1.** Без подсказок: раздел `/tags/[tag]` со списком постов тега, своим layout и 404
для неизвестного тега.

---

## Модуль 2. Server и Client Components · Devlog

Зачем: самая важная идея App Router. Почти каждая ошибка новичка в Next.js — это непонимание, где
выполняется код.

### 2.1 Модель Server Components

- **Результат:** объясняю, где выполняется каждый компонент, что такое RSC Payload и гидрация, и почему
  `'use client'` — это граница, а не пометка одного компонента.
- **В песочнице:** `console.log` в Server и Client Component — где появится лог; импорт серверного
  модуля в клиентский; размер клиентского бандла до и после.
- **Предскажи:** где появится `console.log` из Server Component? Что попадёт в JS-бандл, если поставить
  `'use client'` в корневой layout?
- **Разбор:** RSC, классический SSR с гидрацией всей страницы, SPA — чем платим в каждом случае.
- **Документация:** `gs/05-server-and-client-components.mdx`, `guides/server-and-client-boundary.mdx`,
  `api/01-directives/use-client.mdx`, `01-app/04-glossary.mdx`.
- **Карточки:** Что такое RSC Payload и как он используется при первой загрузке и при навигации? Какие
  props можно передать из Server Component в Client Component?

### 2.2 Композиция компонентов

- **Результат:** держу клиентские «островки» маленькими; передаю Server Components через `children`;
  подключаю провайдеры контекста; защищаю серверный код пакетом `server-only`.
- **В проекте:** переключатель темы и его провайдер; кнопка «копировать» в блоке кода; модуль с
  секретом под `server-only`.
- **Предскажи:** что будет, если импортировать модуль, читающий `process.env.SECRET`, в Client
  Component?
- **Разбор:** где ставить границу `'use client'` — у листьев дерева или у целых разделов; цена ошибки.
- **Документация:** `gs/05-server-and-client-components.mdx` (Interleaving, Context providers,
  Third-party components, Preventing environment poisoning), `guides/environment-variables.mdx`.
- **Карточки:** Как отрендерить Server Component внутри Client Component? Зачем нужен пакет
  `server-only`?

### 2.3 Контент из файлов и MDX

- **Результат:** подключаю MDX; читаю посты из файлов; объясняю, почему при Cache Components чтение
  файла внутри компонента требует решения.
- **В проекте:** посты в `content/`, список и страница поста, свои компоненты в `mdx-components.tsx`.
  Первые посты — твои конспекты уроков этого курса.
- **Предскажи:** что скажет dev overlay, если вызвать `await readFile()` в странице без `use cache` и
  без `<Suspense>`?
- **Разбор:** `@next/mdx`, `next-mdx-remote` или CMS; контент в репозитории или в БД.
- **Документация:** `guides/mdx.mdx`, `api/03-file-conventions/mdx-components.mdx`,
  `gs/08-caching.mdx` (Predictable values).
- **Карточки:** Почему `readFileSync` и `await readFile` по-разному ведут себя при пререндеринге? Где
  подключаются свои компоненты для MDX?

**Чекпоинт модуля 2.** Без подсказок: интерактивное оглавление поста с подсветкой текущего раздела.
Клиентский JS добавляется только для оглавления; объясни, где прошла граница и почему там.

---

## Модуль 3. Стили, ассеты, SEO · Devlog

### 3.1 CSS

- **Результат:** стилизую через Tailwind и CSS Modules; понимаю, в каком порядке собирается CSS.
- **В проекте:** типографика постов, тёмная тема (продолжение 2.2), CSS Module для одного компонента.
- **Разбор:** Tailwind, CSS Modules, CSS-in-JS — почему CSS-in-JS со стилями в рантайме плохо сочетается
  с Server Components.
- **Документация:** `gs/11-css.mdx`, `guides/css-in-js.mdx`; Tailwind CSS v4 — через Context7.
- **Карточки:** Как CSS Modules защищают от конфликта имён классов? Почему CSS-in-JS со стилями в
  рантайме требует Client Components?

### 3.2 Шрифты и изображения

- **Результат:** подключаю шрифты через `next/font` без сдвига вёрстки; оптимизирую изображения через
  `next/image`: размеры, `sizes`, `preload` для LCP.
- **В проекте:** шрифт сайта; обложки постов — локальные и удалённые (`images.remotePatterns`).
- **Предскажи:** что будет с CLS, если не указать размеры удалённой картинки?
- **Документация:** `gs/12-images.mdx`, `gs/13-fonts.mdx`, `api/02-components/image.mdx`,
  `api/02-components/font.mdx`, `config/images.mdx`.
- **Карточки:** Как `next/font` обходится без запроса к Google в браузере пользователя? Когда ставить
  `preload` у `<Image>`?

### 3.3 Метаданные и SEO

- **Результат:** задаю статические и вычисляемые метаданные, OG-картинки, sitemap, robots и JSON-LD.
- **В проекте:** `generateMetadata` для поста, `opengraph-image.tsx` через `ImageResponse`,
  `sitemap.ts`, `robots.ts`, JSON-LD статьи.
- **Разбор:** файловые соглашения метаданных или объект `metadata`; стриминг метаданных и боты.
- **Документация:** `gs/14-metadata-and-og-images.mdx`, `api/03-file-conventions/01-metadata/`,
  `api/04-functions/generate-metadata.mdx`, `api/04-functions/image-response.mdx`, `guides/json-ld.mdx`,
  `gs/08-caching.mdx` (Bots and crawlers).
- **Карточки:** Как не запрашивать одни и те же данные дважды — в `generateMetadata` и в странице?
  Почему некоторым ботам страница отдаётся без static shell?

**Чекпоинт модуля 3.** Без подсказок: страница тега с собственными метаданными и OG-картинкой.

---

## Модуль 4. Рендеринг и выпуск · Devlog

### 4.1 Пререндеринг и static shell

- **Результат:** читаю вывод `next build`; объясняю, что попадает в static shell и где проходит граница
  статики и динамики при Cache Components (Partial Prerendering).
- **В проекте:** приветствие по cookie в шапке — видим, как оно стримится, а остальная страница
  остаётся статической.
- **В песочнице:** `Date.now()` в компоненте → подсказка blocking-prerender в dev overlay → два
  исправления: `connection()` + `<Suspense>` и `use cache`.
- **Предскажи:** для каждого компонента страницы — попадёт он в static shell или будет стримиться?
- **Разбор:** статика и динамика как спектр на уровне компонента против прежней модели, где одно
  чтение cookie делало динамической всю страницу.
- **Документация:** `gs/08-caching.mdx` (Prerendering, Random values and timestamps, Maximizing the
  static shell), `guides/rendering-philosophy.mdx`, `config/cacheComponents.mdx`,
  `api/04-functions/connection.mdx`.
- **Карточки:** Что такое static shell и из чего он состоит? Два способа обработать `Math.random()` при
  Cache Components — в чём разница для пользователя?

### 4.2 Выпуск Devlog

- **Результат:** собираю и запускаю продакшен-сборку; выбираю способ деплоя и знаю его ограничения.
- **В проекте:** `next build && next start`, проверка Lighthouse, деплой. Сравниваем Vercel и
  статический экспорт (`output: 'export'`) на GitHub Pages: что теряем при экспорте.
- **Документация:** `gs/17-deploying.mdx`, `guides/static-exports.mdx`, `guides/production-checklist.mdx`.
- **Карточки:** Какие возможности недоступны при `output: 'export'` и почему?

**Веха 1.** Devlog опубликован. Для каждого маршрута объясни, что показал `next build` и почему.

---

## Модуль 5. Данные · Tracker

Зачем: с этого модуля приложение становится full-stack. Решения о слое данных потом влияют на
кэширование, мутации и безопасность.

### 5.1 База данных и слой доступа к данным

- **Результат:** проектирую схему; подключаю БД через ORM; держу доступ к данным в одном слое (DAL);
  работаю с переменными окружения.
- **В проекте:** создаём `apps/tracker`. Вместе выбираем БД (Postgres в Docker, Neon или SQLite) и ORM
  (Drizzle или Prisma) и записываем решение. Схема: пользователи, проекты, задачи, комментарии;
  миграции; тестовые данные.
- **Разбор:** ORM, построитель запросов или чистый SQL; DAL или запросы прямо в компонентах.
- **Документация:** `guides/environment-variables.mdx`, `guides/data-security.mdx` (Data fetching
  approaches); выбранные ORM и драйвер — через Context7.
- **Карточки:** Почему переменная без префикса `NEXT_PUBLIC_` недоступна в браузере? Что такое Data
  Access Layer и от чего он защищает?

### 5.2 Загрузка данных в Server Components

- **Результат:** загружаю данные прямо в async-компонентах; отличаю последовательные запросы от
  параллельных; убираю повторные запросы через `React.cache`.
- **В проекте:** дашборд проекта: счётчики задач, последние задачи, участники — параллельно.
- **Предскажи:** сколько будет грузиться страница с тремя последовательными запросами по секунде? А с
  `Promise.all`?
- **Разбор:** водопады запросов; запрос в RSC, через свой API или с клиента.
- **Документация:** `gs/06-fetching-data.mdx`.
- **Карточки:** Откуда берётся водопад запросов и как его убрать? Что делает `React.cache` и сколько
  живёт его кэш?

### 5.3 Стриминг

- **Результат:** показываю страницу частями: границы `<Suspense>`, `loading.tsx`, скелетоны; передаю
  промис в Client Component и читаю его через `use()`.
- **В проекте:** скелетоны дашборда; искусственная задержка, чтобы увидеть стриминг глазами; список,
  который читает промис на клиенте.
- **Предскажи:** что даст лучший UX — одна граница `<Suspense>` на страницу или своя на каждую
  карточку?
- **Документация:** `gs/06-fetching-data.mdx` (Streaming), `guides/streaming.mdx`,
  `api/03-file-conventions/loading.mdx`.
- **Карточки:** Чем `loading.tsx` отличается от своего `<Suspense>`? Что попадает в первый HTML при
  стриминге?

### 5.4 Поиск, фильтры и пагинация

- **Результат:** храню состояние фильтров в URL; читаю `searchParams` на сервере; обновляю URL с
  клиента без лишних запросов.
- **В проекте:** список задач с поиском (с задержкой ввода), фильтром по статусу и пагинацией.
- **Разбор:** URL как источник состояния или `useState`; `searchParams` страницы или
  `useSearchParams`; компонент `<Form>` из `next/form`.
- **Документация:** `gs/03-layouts-and-pages.mdx` (Rendering with search params),
  `api/03-file-conventions/page.mdx`, `api/04-functions/use-search-params.mdx`,
  `api/04-functions/use-router.mdx`, `api/02-components/form.mdx`.
- **Карточки:** Почему фильтры лучше хранить в URL? Когда читать `searchParams` страницы, а когда —
  `useSearchParams`?

**Чекпоинт модуля 5.** Без подсказок: страница «Мои задачи» с фильтром по исполнителю в URL, скелетоном
и параллельной загрузкой.

---

## Модуль 6. Кэширование · Tracker

Зачем: самая новая и самая сложная часть Next.js 16. Ошибка здесь — это либо медленное приложение, либо
чужие данные на экране.

### 6.1 `use cache` и `cacheLife`

- **Результат:** кэширую данные и UI через `'use cache'`; задаю время жизни; понимаю, из чего состоит
  ключ кэша и что можно кэшировать; совмещаю кэш с runtime API.
- **В проекте:** кэш справочников (участники, проекты) и сводки. Выбранный проект хранится в cookie:
  читаем её снаружи кэша, значение передаём аргументом.
- **Предскажи:** что войдёт в ключ кэша функции, которая использует переменную из замыкания? Что будет,
  если вызвать `cookies()` внутри `'use cache'`?
- **Разбор:** кэш данных или кэш UI; кэш в памяти или удалённый; что кэшировать не надо.
- **Документация:** `gs/08-caching.mdx`, `api/01-directives/use-cache.mdx`,
  `api/04-functions/cacheLife.mdx`, `config/cacheLife.mdx`.
- **Карточки:** Из чего состоит ключ кэша у `'use cache'`? Почему `cookies()` нельзя вызвать внутри
  `'use cache'` и как обойтись без этого?

### 6.2 Инвалидация

- **Результат:** помечаю кэш тегами и сбрасываю его точечно; выбираю между `revalidateTag`,
  `updateTag`, `revalidatePath` и `refresh`.
- **В проекте:** теги для проекта и его задач; временный Server Action, который меняет данные, —
  подготовка к модулю 7.
- **Предскажи:** пользователь создал задачу. Увидит ли он её сразу, если сбросить кэш через
  `revalidateTag`? А через `updateTag`?
- **Документация:** `gs/09-revalidating.mdx`, `guides/how-revalidation-works.mdx`,
  `api/04-functions/cacheTag.mdx`, `api/04-functions/revalidateTag.mdx`,
  `api/04-functions/updateTag.mdx`, `api/04-functions/revalidatePath.mdx`,
  `api/04-functions/refresh.mdx`.
- **Карточки:** Чем `updateTag` отличается от `revalidateTag` и где можно вызывать каждый? Когда хватает
  `cacheLife` и не нужны теги?

### 6.3 Мгновенная навигация и предзагрузка

- **Результат:** строю маршруты так, чтобы навигация была мгновенной; объясняю App Shell, Partial
  Prefetching, `prefetch={true}` и `'use cache: private'`.
- **В проекте:** страница задачи. `params` передаются вниз по дереву промисом;
  `generateStaticParams` для активных проектов (ISR); проверка мгновенной навигации в Next.js DevTools.
- **Документация:** `gs/08-caching.mdx` (Instant navigation, Prefetching, Incremental Static
  Regeneration), `guides/instant-navigation.mdx`, `guides/optimizing-the-static-shell.mdx`,
  `guides/optimizing-prefetching.mdx`, `guides/prefetching.mdx`, `guides/adopting-partial-prefetching.mdx`,
  `guides/incremental-static-regeneration-cache-components.mdx`,
  `api/01-directives/use-cache-private.mdx`, `api/01-directives/use-cache-remote.mdx`.
- **Карточки:** Что такое App Shell и что в него входит? Зачем передавать `params` промисом вниз, а не
  ждать их через `await` в layout?

**Чекпоинт модуля 6.** Без подсказок: после переименования проекта обновляются только связанные с ним
части страниц. Объясни, почему выбраны именно эти теги и функции сброса.

---

## Модуль 7. Мутации · Tracker

### 7.1 Server Functions и формы

- **Результат:** создаю и вызываю Server Functions из форм; валидирую данные на сервере; показываю
  ошибки и состояние отправки; перенаправляю после мутации.
- **В проекте:** создание и редактирование задачи: `<form action>`, Zod, `useActionState`,
  `useFormStatus`, сброс кэша, `redirect`.
- **Предскажи:** будет ли форма работать, если в браузере отключён JavaScript?
- **Разбор:** Server Actions, Route Handler с `fetch` или библиотека форм на клиенте — когда что.
- **Документация:** `gs/07-mutating-data.mdx`, `guides/forms.mdx`, `api/01-directives/use-server.mdx`,
  `guides/server-actions.mdx`; Zod и хуки React — через Context7.
- **Карточки:** Что получает Server Action, вызванный из `<form action>`? Почему проверка на клиенте не
  заменяет проверку на сервере?

### 7.2 Отзывчивый интерфейс

- **Результат:** делаю интерфейс отзывчивым: оптимистичные обновления, transitions, вызов Server
  Function из обработчика события.
- **В проекте:** смена статуса задачи одним кликом через `useOptimistic`; удаление с подтверждением;
  индикаторы ожидания.
- **Документация:** `guides/interactive-apps.mdx`, `guides/forms.mdx` (Pending states, Optimistic
  updates), `gs/07-mutating-data.mdx` (Event Handlers); `useOptimistic` и `useTransition` — через
  Context7.
- **Карточки:** Что станет с оптимистичным состоянием, если Server Action упадёт с ошибкой?

### 7.3 Безопасность мутаций

- **Результат:** отношусь к каждой Server Action как к публичному эндпоинту: проверяю права внутри,
  держу минимум данных в замыканиях, не допускаю утечек.
- **В проекте:** аудит всех действий трекера; заготовка проверок прав (полностью — в модуле 9);
  `taint` для секретных полей.
- **Предскажи:** можно ли вызвать Server Action, не открывая страницу с формой?
- **Документация:** `guides/data-security.mdx` (Mutating Data, Auditing), `guides/server-actions.mdx`,
  `config/serverActions.mdx`, `config/taint.mdx`.
- **Карточки:** Почему права нельзя проверять только в интерфейсе или только в Proxy?

**Чекпоинт модуля 7.** Без подсказок: форма комментария к задаче с проверкой на сервере, состоянием
отправки и оптимистичным добавлением.

---

## Модуль 8. Ошибки · Tracker

### 8.1 Ожидаемые ошибки

- **Результат:** возвращаю ожидаемые ошибки из Server Actions как данные, а не исключения; показываю
  404 для отсутствующих сущностей.
- **В проекте:** ошибки проверки и конфликтов в формах задачи; 404 для удалённой задачи.
- **Документация:** `gs/10-error-handling.mdx` (Handling expected errors), `api/04-functions/not-found.mdx`.
- **Карточки:** Почему ожидаемую ошибку лучше вернуть из действия, а не бросить исключение?

### 8.2 Необработанные исключения

- **Результат:** ставлю границы ошибок на нужном уровне: `error.tsx`, `global-error.tsx`,
  `catchError`; не ломаю `redirect` и `notFound` внутри `try/catch`.
- **В проекте:** границы ошибок для разделов дашборда, кнопка «повторить».
- **Документация:** `gs/10-error-handling.mdx`, `api/03-file-conventions/error.mdx`,
  `api/04-functions/catchError.mdx`, `api/04-functions/unstable_rethrow.mdx`. Функции `forbidden` и
  `unauthorized` — экспериментальные (`config/authInterrupts.mdx`), их берём в модуле 9 только если
  согласимся на экспериментальный флаг.
- **Карточки:** Почему `redirect()` внутри `try/catch` может «потеряться»? Чем `error.tsx` отличается
  от `global-error.tsx`?

**Чекпоинт модуля 8.** Без подсказок: ошибка загрузки комментариев не роняет страницу задачи, кнопка
«повторить» работает.

---

## Модуль 9. Аутентификация · Tracker

### 9.1 Вход и сессии

- **Результат:** делаю регистрацию, вход и выход; храню сессию в защищённой cookie; понимаю разницу
  между сессией без состояния и сессией в БД.
- **В проекте:** сравниваем Auth.js, Better Auth и свои сессии на `jose`, записываем решение;
  регистрация, вход, выход.
- **Документация:** `guides/authentication.mdx` (Authentication, Session Management),
  `api/04-functions/cookies.mdx`; выбранная библиотека — через Context7.
- **Карточки:** Чем сессия без состояния отличается от сессии в БД? Какие флаги нужны cookie с сессией
  и зачем каждый?

### 9.2 Авторизация

- **Результат:** проверяю доступ на каждом уровне: Proxy — для быстрых перенаправлений, DAL — для
  данных, каждое действие — для мутаций; роли.
- **В проекте:** роли владелец, участник, наблюдатель; закрытые маршруты; проверки в DAL и действиях;
  данные пользователя не попадают в общий кэш.
- **Предскажи:** что увидит пользователь B, если данные, зависящие от сессии пользователя A, закэшировать
  через `'use cache'` без аргумента?
- **Документация:** `guides/authentication.mdx` (Authorization),
  `guides/authentication-with-cache-components.mdx`, `guides/data-security.mdx`, `gs/16-proxy.mdx`,
  `api/03-file-conventions/proxy.mdx`.
- **Карточки:** Почему Proxy не может быть единственной проверкой доступа? Как кэшировать данные,
  зависящие от пользователя, без утечки?

**Чекпоинт модуля 9.** Без подсказок: наблюдатель не может менять задачи. Покажи, что это проверено на
всех уровнях, в том числе при прямом вызове действия.

---

## Модуль 10. Маршруты и API · Tracker

### 10.1 Параллельные и перехватывающие маршруты

- **Результат:** делаю модальное окно, которое открывается поверх списка, а по прямой ссылке
  показывает полную страницу.
- **В проекте:** окно задачи через `@modal` и `(.)tasks/[id]`; `default.tsx`.
- **Предскажи:** что увидит пользователь, если обновить страницу с открытым окном?
- **Документация:** `api/03-file-conventions/parallel-routes.mdx`,
  `api/03-file-conventions/intercepting-routes.mdx`, `api/03-file-conventions/default.mdx`,
  `api/03-file-conventions/template.mdx`.
- **Карточки:** Зачем параллельному маршруту `default.tsx`? Когда срабатывает перехват маршрута, а
  когда нет?

### 10.2 Route Handlers и Backend for Frontend

- **Результат:** пишу HTTP-эндпоинты; принимаю вебхуки с проверкой подписи; запускаю фоновую работу
  после ответа через `after()`.
- **В проекте:** REST API задач (GET, POST); вебхук с проверкой подписи; запись в журнал через
  `after()`.
- **Разбор:** Route Handler или Server Action — когда что.
- **Документация:** `gs/15-route-handlers.mdx`, `guides/backend-for-frontend.mdx`,
  `api/03-file-conventions/route.mdx`, `api/04-functions/after.mdx`,
  `api/04-functions/next-request.mdx`, `api/04-functions/next-response.mdx`.
- **Карточки:** Когда нужен Route Handler, если есть Server Actions? Что делает `after()` и чем это
  лучше, чем не ждать промис?

### 10.3 Proxy и перенаправления

- **Результат:** настраиваю перенаправления, перезаписи и заголовки; пишу `proxy.ts` с `matcher`;
  знаю ограничения Proxy.
- **В проекте:** перенаправление со старых URL; заголовки; Proxy для неавторизованных пользователей.
- **Документация:** `gs/16-proxy.mdx`, `api/03-file-conventions/proxy.mdx`, `guides/redirecting.mdx`,
  `config/redirects.mdx`, `config/rewrites.mdx`, `config/headers.mdx`.
- **Карточки:** Чем `redirects` в конфиге отличаются от перенаправления в Proxy? Что не стоит делать в
  Proxy и почему?

**Чекпоинт модуля 10.** Без подсказок: публичный API только для чтения
`/api/projects/[id]/tasks` с доступом по токену.

---

## Модуль 11. Качество · Tracker

### 11.1 Тестирование

- **Результат:** покрываю утилиты и Client Components юнит-тестами, а ключевые сценарии — e2e; знаю,
  почему async Server Components проверяют через e2e.
- **В проекте:** Vitest для логики и форм; Playwright: вход, создание задачи, мгновенная навигация.
- **Документация:** `guides/testing/index.mdx`, `guides/testing/vitest.mdx`,
  `guides/testing/playwright.mdx`, `guides/instant-navigation.mdx` (Prevent regressions with e2e
  tests); Vitest и Playwright — через Context7.
- **Карточки:** Почему async Server Components плохо тестируются юнит-тестами?

### 11.2 Доступность и UX

- **Результат:** делаю формы и ошибки доступными для экранных дикторов; управляю фокусом; сохраняю
  состояние интерфейса при навигации; добавляю view transitions.
- **В проекте:** `aria`-атрибуты для ошибок форм; сохранение фильтров и прокрутки; анимация переходов.
- **Документация:** `03-architecture/accessibility.mdx`, `guides/preserving-ui-state.mdx`,
  `guides/view-transitions.mdx`.
- **Карточки:** Как Next.js сохраняет состояние интерфейса при навигации и как его сбросить?

### 11.3 Производительность

- **Результат:** нахожу тяжёлые модули в бандле и уменьшаю его; откладываю загрузку кода; собираю Web
  Vitals; включаю React Compiler осознанно.
- **В проекте:** отчёт Bundle Analyzer до и после; `next/dynamic` для тяжёлого компонента;
  `useReportWebVitals`.
- **Документация:** `guides/package-bundling.mdx`, `guides/lazy-loading.mdx`,
  `api/04-functions/use-report-web-vitals.mdx`, `config/reactCompiler.mdx`,
  `config/optimizePackageImports.mdx`.
- **Карточки:** Как найти, почему модуль попал в клиентский бандл?

**Чекпоинт модуля 11.** Без подсказок: e2e-тест сценария «наблюдатель не может изменить задачу» и отчёт
бандла с одним найденным и исправленным лишним модулем.

---

## Модуль 12. Продакшен · Tracker

### 12.1 Отладка и наблюдаемость

- **Результат:** отлаживаю серверный код; подключаю `instrumentation.ts` и OpenTelemetry; настраиваю
  логирование.
- **Документация:** `guides/debugging.mdx`, `guides/instrumentation.mdx`, `guides/open-telemetry.mdx`,
  `api/03-file-conventions/instrumentation.mdx`, `guides/memory-usage.mdx`.
- **Карточки:** Когда выполняется `register()` из `instrumentation.ts`?

### 12.2 Безопасность и конфигурация

- **Результат:** настраиваю CSP с nonce и заголовки безопасности; разделяю переменные окружения по
  средам; прохожу чек-лист продакшена.
- **Документация:** `guides/content-security-policy.mdx`, `guides/production-checklist.mdx`,
  `guides/environment-variables.mdx`.
- **Карточки:** Как CSP с nonce влияет на пререндеринг страницы?

### 12.3 Деплой и self-hosting

- **Результат:** собираю Docker-образ (`output: 'standalone'`); понимаю, где живёт кэш и ISR на своём
  сервере; знаю, что такое адаптеры и cache handlers.
- **В проекте:** Docker-образ трекера, запуск с БД через Docker Compose, деплой.
- **Документация:** `gs/17-deploying.mdx`, `guides/self-hosting.mdx`, `guides/deploying-to-platforms.mdx`,
  `config/output.mdx`, `config/cacheHandlers.mdx`, `api/07-adapters/index.mdx`.
- **Карточки:** Что теряется в кэше при новом деплое и почему? Зачем нужен cache handler, если
  запущено несколько экземпляров?

**Веха 2.** Tracker работает в продакшене, чек-лист пройден.

---

## Элективы

Берём по желанию после модуля 12 или вместо отдельных уроков, если тема важнее для работы. Каждый
электив — 1–2 урока в том же цикле.

| ID | Тема | Проект | Документация |
|---|---|---|---|
| Э1 | Интернационализация | Devlog | `guides/internationalization.mdx`, `api/04-functions/next-root-params.mdx` |
| Э2 | PWA и офлайн | Tracker | `guides/progressive-web-apps.mdx`, `guides/offline-support.mdx`, `api/04-functions/use-offline.mdx` (экспериментальный) |
| Э3 | Мультитенантность и multi-zones | Tracker | `guides/multi-tenant.mdx`, `guides/multi-zones.mdx` |
| Э4 | Данные на клиенте: SWR и TanStack Query | Tracker | `guides/client-side-data-fetching/` |
| Э5 | Pages Router и миграция на App Router | песочница | `02-pages/`, `guides/migrating/app-router-migration.mdx` |
| Э6 | Перенос SPA на Vite в Next.js | песочница | `guides/migrating/from-vite.mdx`, `guides/single-page-applications.mdx` |
| Э7 | Draft Mode и headless CMS | Devlog | `guides/draft-mode.mdx` |
