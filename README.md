# flagsmith-slack-notifier

Приймає вебхуки Flagsmith і пересилає зміни флагів у Slack. Одна Netlify-функція, нуль залежностей.

Навіщо: у self-hosted Flagsmith на `flagsmith.velitech.com` audit log порожній (`/api/v1/audit/` віддає `count: 0` навіть для org-адміна), тому organisation webhooks і вбудована Slack-інтеграція не працюють — вони живляться подіями з audit log. Environment webhooks працюють, і це єдиний доступний спосіб бачити, хто і коли міняв флаги.

## Що показує

Кожна зміна feature state прилітає в Slack: назва флага, хто змінив, середовище, перемикач `on/off`, старе і нове значення, і чи це override на сегмент або на конкретного гравця. Довгі JSON-значення (`games`, `wrappers`) обрізаються до 700 символів.

Зміни на проді критичних флагів (`games`, `wrappers`, `cdn_url`, `regional_cdn_url`, `cdn_game_overrides`, `brand_overrides`, `assets_cache_key`, `cms_external_domain`, `sentry`) можна направити в окремий канал — див. `SLACK_WEBHOOK_URL_CRITICAL`. Список редагується в [src/config.js](src/config.js).

## Друга половина: погодинні снапшоти

Environment webhooks шлють тільки `FLAG_UPDATED` — створення й видалення сегментів, зміни їхніх правил і призначення overrides повз них проходять. Це закриває друга функція, [snapshot-cron.mjs](netlify/functions/snapshot-cron.mjs).

Раз на годину вона тягне `environment-document` кожного налаштованого середовища (один запит віддає весь стан: флаги, сегменти з правилами й overrides, identity overrides), зводить його до порівнюваного вигляду, звіряє з попереднім снапшотом у Netlify Blobs і, якщо є різниця, шле її в Slack згрупованою за категоріями:

- **Флаги** — створено, видалено, змінено значення чи перемикач
- **Сегменти** — створено, видалено, перейменовано
- **Умови сегментів** — змінено правила
- **Overrides сегментів** — призначено, змінено, знято
- **Overrides гравців** — те саме для identity

Службові поля документа (`uuid`, `django_id`, `updated_at`) відкидаються, інакше кожен снапшот виглядав би як зміна. Перший запуск нічого не шле — йому нема з чим порівнювати, він лише зберігає базовий стан.

Ціна питання: чотири HTTP-запити на годину і ~70 КБ у Blobs на середовище.

Чого і це не покриє: **хто** зробив зміну. Снапшот бачить лише результат. Автор видно тільки у вебхуках `FLAG_UPDATED`, тож дві функції доповнюють одна одну.

## Деплой без репозиторію (Netlify CLI)

Якщо git-репозиторій заводити не хочеться:

```bash
npm install
npx netlify-cli login
npx netlify-cli deploy --prod
```

Першого разу CLI запитає, створити новий сайт чи прив'язати наявний — обираєте «Create & configure a new site». Далі прописуєте змінні оточення в UI Netlify (див. нижче) і повторюєте `deploy --prod`.

Прапорець `--prod` обов'язковий: погодинна снапшот-функція запускається лише на production-деплої, на превʼю вона мовчить.

Перетягування папки на app.netlify.com/drop **не підійде** — воно не робить `npm install` і не пакує функції, тому `snapshot-cron` впаде на імпорті `@netlify/blobs`. CLI пакує функції локально й заливає готовими.

Мінус варіанту без git — немає автодеплою: кожна правка означає повторний `deploy --prod` руками. Відкат при цьому працює й без git: Netlify → Deploys → Publish deploy на попередній версії.

## Деплой з репозиторію

1. Залити цю папку в окремий git-репозиторій.
2. Netlify → Add new site → Import from Git → вибрати репозиторій. Build command і publish беруться з [netlify.toml](netlify.toml), налаштовувати нічого не треба.
3. Прописати змінні оточення (Site configuration → Environment variables) — див. нижче.
4. Задеплоїти й перевірити, що функція відповідає:

```bash
curl -i -X POST https://<ваш-сайт>.netlify.app/fs/game-client-prod -d '{}'
```

Очікувано `401 invalid signature` — це означає, що функція жива і підпис перевіряється.

## Змінні оточення

| Змінна | Обов'язкова | Що це |
|---|---|---|
| `SLACK_WEBHOOK_URL` | так | Slack Incoming Webhook основного каналу |
| `SLACK_WEBHOOK_URL_CRITICAL` | ні | окремий канал для критичних флагів на проді; без неї все йде в основний |
| `FLAGSMITH_SECRET_GAME_HOST_STAGE` | для цього середовища | secret вебхука |
| `FLAGSMITH_SECRET_GAME_HOST_PROD` | -//- | |
| `FLAGSMITH_SECRET_GAME_CLIENT_STAGE` | -//- | |
| `FLAGSMITH_SECRET_GAME_CLIENT_PROD` | -//- | |
| `FLAGSMITH_SERVER_KEY_GAME_HOST_STAGE` | для снапшотів | server-side ключ (`ser.…`) |
| `FLAGSMITH_SERVER_KEY_GAME_HOST_PROD` | -//- | |
| `FLAGSMITH_SERVER_KEY_GAME_CLIENT_STAGE` | -//- | |
| `FLAGSMITH_SERVER_KEY_GAME_CLIENT_PROD` | -//- | |

Середовище без свого `FLAGSMITH_SERVER_KEY_*` просто пропускається в снапшотах — можна вмикати їх поступово.

Server-side ключі: Flagsmith UI → Environment → Settings → SDK Keys, або через API:

```bash
curl -s "https://flagsmith.velitech.com/api/v1/environments/<ENV_KEY>/api-keys/" -H "authorization: Token <TOKEN>"
```

Secret — це будь-який довгий випадковий рядок, який ви задаєте самі й вписуєте однаково в Netlify і в Flagsmith. Згенерувати:

```bash
openssl rand -hex 24
```

Slack Incoming Webhook береться так: https://api.slack.com/apps → Create New App → From scratch → Incoming Webhooks → Activate → Add New Webhook to Workspace → вибрати канал.

## Реєстрація вебхуків у Flagsmith

Через UI: Project → Environment → Integrations → Webhooks → Create webhook. URL і secret з таблиці нижче.

Через API (`<TOKEN>` — ваш ключ з Account Settings → Keys, `<SECRET>` — той самий, що в Netlify):

```bash
curl -X POST "https://flagsmith.velitech.com/api/v1/environments/<ENV_KEY>/webhooks/" -H "authorization: Token <TOKEN>" -H "content-type: application/json" -d '{"url":"https://<ваш-сайт>.netlify.app/fs/<LABEL>","enabled":true,"secret":"<SECRET>"}'
```

| LABEL | ENV_KEY | що це |
|---|---|---|
| `game-host-stage` | `h2mNockvp8KaJoAWCVWhQh` | game-host Staging |
| `game-host-prod` | `dd9APJLJ2RpJWx8s5ReKaj` | game-host Production |
| `game-client-stage` | `7RniYDx78NZ76nMXsaLsaZ` | game-client Staging |
| `game-client-prod` | `WtVVoXiaUTJKtmodLLV6Vr` | game-client Production |

Найважливіші тут два останніх: у проєкті `game-client` (124 флаги, 189 продових segment-overrides) зараз немає жодного вебхука, тобто всі зміни відбуваються безслідно.

На середовищах `game-host` уже висять вебхуки на `crashgames-*` — вони застосовують конфіг у самому game-host. Новий вебхук їм не заважає: Flagsmith шле подію всім зареєстрованим URL незалежно один від одного.

## Тести

```bash
npm test
```

Використовується вбудований `node --test`, залежностей нема.

## Локальна перевірка форматування

Щоб побачити, як виглядатиме повідомлення, не деплоячи:

```bash
node -e "import('./src/format.js').then(async m=>{const {ENVIRONMENTS}=await import('./src/config.js');console.log(JSON.stringify(m.formatFlagUpdate({event_type:'FLAG_UPDATED',data:{changed_by:'me',new_state:{feature:{name:'games'},enabled:true,feature_state_value:'{}'},previous_state:{enabled:true,feature_state_value:'{\"a\":1}'}}},ENVIRONMENTS['game-host-prod'],'game-host-prod'),null,2))})"
```
