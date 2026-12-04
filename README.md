# ЭлектроАтлас MCP

![ЭлектроАтлас MCP](assets/cover.png)

Сравните электромобили и гибриды в России. Проверьте цены в рублях, паспортный и зимний запас хода, продажи, дилеров и сборы при ввозе. Ответы на русском со ссылками на источники и страницы каталога.

**In English.** Compare electric cars and plug-in hybrids in Russia. Look up prices in roubles, rated and winter range, sales, dealers and import fees. Answers are in Russian and link to the catalog with sources. The server is public: no sign-in, no API key, rate-limited per address. Why it matters beyond Russia: Russia is one of the largest markets where Chinese electric car brands (Zeekr, Li Auto, Voyah, Avatr, Moskvich and others) sell side by side through official dealers and parallel import, in a cold climate. The catalog gives analysts, journalists, exporters and agents that compare these models across markets one sourced reference: real retail prices, winter range, sales by month and the import rules that shape them.

- **MCP** `https://electroatlas.ru/mcp` (Streamable HTTP). No sign-in or API key. Some tools submit data, see "What a call sends".
- **MCP Registry** `ru.electroatlas/catalog` · `1.6.0`
- **Навыки** [`buy-electric-car`](skills/buy-electric-car/SKILL.md), [`electroatlas`](skills/electroatlas/SKILL.md)

## Инструменты

| Инструмент | Назначение |
| --- | --- |
| `search` | Поиск по сайту |
| `fetch` | Страница сайта целиком |
| `search_models` | Поиск электромобилей |
| `get_model` | Карточка модели |
| `compare_models` | Сравнение двух моделей |
| `get_sales` | Продажи по моделям |
| `find_dealers` | Где купить: дилеры по городам |
| `get_regulation` | Законы и сборы |
| `calc_import_fees` | Утильсбор и растаможка |
| `get_ranking` | Рейтинг и части балла |
| `get_changes` | Изменения цен, моделей и законов |
| `pick_car` | Подбор машины под поездки |
| `calc_ownership` | Годовые расходы и цена зарядки |
| `find_charging` | Где зарядиться |
| `send_feedback` | Сообщить Электроатласу |

## Tool reference

Generated from the live `tools/list`. `*` marks a required input.

| Tool | What it answers | Inputs | Returns | Access |
| --- | --- | --- | --- | --- |
| `search` | Поиск по всему, что опубликовано на Электроатласе: ответы редакции, исследования, законы и сборы, подборки, сравнения, регионы, калькуляторы, глоссарий, карточки моделей и марок. | `query`* (string), `kind` (string), `limit` (integer) | structured: `query`, `total`, `unmatched`, `results`, `terms`; text summary | read-only |
| `fetch` | Страница Электроатласа целиком в markdown по её адресу (id из search, путь «/otvety/...» или полный адрес). | `id`* (string), `part` (integer) | structured: `id`, `url`, `title`, `markdown_url`, `part`, `parts`, `chars`, `text` ...; text summary | read-only |
| `search_models` | Поиск по каталогу электромобилей и гибридов в России: по названию (по-русски или латиницей) и фильтрам - тип, канал поставки, цена, паспортный и зимний запас хода. | `query` (string), `type` (string), `segment` (string), `max_price` (number), `min_winter_range` (number), `min_range` (number), `limit` (integer), `page` (integer) | structured: `total`, `page`, `pages`, `models`, `terms`; text summary | read-only |
| `get_model` | Всё об одной модели: цены по каналам с источником, паспортный и зимний запас хода, батарея и зарядка, оценка по 3 частям (Электроатлас-Индекс: технический профиль, отзывы владельцев, продажи и спрос; канал продаж, цена и город в балл не входят), проблемы, источники, фото с автором и лицензией. | `slug`* (string) | structured: `slug`, `name`, `brand`, `type`, `segment`, `url`, `markdown_url`, `price_rub_min` ...; text summary | read-only |
| `compare_models` | Сравнение двух моделей: ответ первым абзацем, таблица параметров с источниками цен, частые вопросы, фото с автором и лицензией. | `slug_a`* (string), `slug_b`* (string) | structured: `url`, `models`, `terms`; text summary | read-only |
| `get_sales` | Регистрации новых электромобилей и гибридов с розеткой в России по моделям (Автостат, данные АО "ППК"): у каждого числа период, источник и дата публикации. | `model` (string), `powertrain` (string), `limit` (integer) | structured: `url`, `as_of`, `powertrain`, `latest_month`, `model`, `figures`, `terms`; text summary | read-only |
| `find_dealers` | Точки продаж и сервиса марки по городам России, ближайшие к городу или точке (near, lat и lon): название, роль (официальный дилер, параллельный импорт, сервис), адрес, телефон, сайт, источник и дата. | `brand`* (string), `region` (string), `near` (string), `lat` (number), `lon` (number) | structured: `brand`, `regions`, `available_regions`, `near`, `terms`; text summary | read-only |
| `get_regulation` | Законы и сборы РФ для электромобилей: без slug - список правил (утильсбор, НДС, субсидия, импорт) со статусом; со slug - одно правило целиком: ответ с суммами, таблица ставок (у утильсбора - мощность, коэффициент и сумма для новой машины и старше 3 лет), разделы, акты, хронология. | `slug` (string) | structured: `slug`, `title`, `status`, `url`, `markdown_url`, `regulations`, `answer`, `rates` ...; text summary | read-only |
| `calc_import_fees` | Расчёт утильсбора электромобиля по 30-минутной мощности (кВт или л.с.) или по модели из каталога, возрасту (новый или старше 3 лет) и профилю ввоза (физлицо для себя или коммерческий); с таможенной стоимостью - вся растаможка: пошлина 15%, утильсбор, таможенный сбор, СБКТС (допущение 90 000 руб.) и итог без НДС и с НДС 22%. | `power_kw` (number), `power_hp` (number), `used` (boolean), `personal_use` (boolean), `customs_value_rub` (number), `model` (string) | structured: `power_kw`, `power_hp`, `used`, `personal_use`, `privileged`, `power_basis`, `model`, `util_coefficient` ...; text summary | read-only |
| `get_ranking` | Места моделей в Электроатлас-Индексе и объяснение балла. | `slug` (string), `type` (string), `collection` (string), `detail` (boolean), `limit` (integer), `page` (integer) | structured: `url`, `type`, `collection`, `total`, `page`, `pages`, `reason`, `methodology` ...; text summary | read-only |
| `get_changes` | События опубликованной ленты «Свежее» за выбранные даты. | `since`* (string), `until` (string), `kind` (string), `limit` (integer), `page` (integer) | structured: `url`, `since`, `until`, `kind`, `total`, `page`, `pages`, `changes` ...; text summary | read-only |
| `pick_car` | Что подойдёт под ваши поездки: электромобиль, гибрид или бензин. | `region`* (string), `night`* (string), `daily`* (integer), `trips`* (string), `budget` (integer), `pay` (string), `people` (integer), `body` (string), `cond` (string), `tariff_rub_kwh` (number) | structured: `url`, `answers`, `verdict`, `label`, `reasons`, `models`, `total`, `body_relaxed` ...; text summary | read-only |
| `calc_ownership` | Оценка расходов на домашнюю зарядку, ОСАГО и транспортный налог для электромобиля. | `slug`* (string), `region`* (string), `km_per_year` (integer), `winter_months` (integer), `tariff` (string) | structured: `url`, `charge_url`, `model`, `reason`, `terms`, `tariff`, `scenario`, `estimate`; text summary | read-only |
| `find_charging` | Зарядные станции России с карты Электроатласа: ближайшие к городу или точке, одна станция целиком, минуты до 80 % и цена сессии для вашей машины, хватит ли зимнего запаса до города. | `near` (string), `region` (string), `lat` (number), `lon` (number), `to` (string), `model` (string), `station` (string), `limit` (integer), `radius_km` (number), `min_kw` (number) | structured: `mode`, `radius_km`, `min_kw`, `hidden_no_power`, `map_url`, `stations_total`, `car`, `origin` ...; text summary | read-only |
| `send_feedback` | Передать Электроатласу, чего не хватило, где ошибка в данных или о чём попросить. | `kind`* (string), `message`* (string) | structured: `recorded`, `kind`, `url`, `terms`; text summary | sends data |

### What a call sends

Read-only tools send only the question you ask. These tools submit data:

- `send_feedback` - Передать Электроатласу, чего не хватило, где ошибка в данных или о чём попросить. The call sends its inputs (`kind`* (string), `message`* (string)) to https://electroatlas.ru.

## Установка в одно нажатие

[Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=%D0%AD%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%90%D1%82%D0%BB%D0%B0%D1%81&connectorUrl=https%3A%2F%2Felectroatlas.ru%2Fmcp) · [Cursor](https://cursor.com/install-mcp?name=electroatlas&config=eyJ1cmwiOiJodHRwczovL2VsZWN0cm9hdGxhcy5ydS9tY3AifQ%3D%3D) · [VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522electroatlas%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Felectroatlas.ru%252Fmcp%2522%257D) · [Kiro](https://kiro.dev/launch/mcp/add?name=electroatlas&config=%7B%22url%22%3A%22https%3A%2F%2Felectroatlas.ru%2Fmcp%22%7D) · [Goose](goose://extension?url=https%3A%2F%2Felectroatlas.ru%2Fmcp&type=streamable_http&timeout=300&id=electroatlas&name=%D0%AD%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%90%D1%82%D0%BB%D0%B0%D1%81&description=Compare%20EVs%20in%20Russia%20by%20rouble%20price%20and%20winter%20range.%20Look%20up%20dealers%2C%20sales%20and%20import%20rules.) · [Qoder](qoder://aicoding.aicoding-deeplink/mcp/add?name=electroatlas&config=JTdCJTIydXJsJTIyJTNBJTIyaHR0cHMlM0ElMkYlMkZlbGVjdHJvYXRsYXMucnUlMkZtY3AlMjIlN0Q%3D) · [Replit](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6ItCt0LvQtdC60YLRgNC%2B0JDRgtC70LDRgSIsImJhc2VVcmwiOiJodHRwczovL2VsZWN0cm9hdGxhcy5ydS9tY3AifQ%3D%3D) · [LM Studio](lmstudio://add_mcp?name=electroatlas&config=eyJ1cmwiOiJodHRwczovL2VsZWN0cm9hdGxhcy5ydS9tY3AifQ%3D%3D)

GitHub скрывает ссылки на приложения. Скопируйте ссылку в адресную строку браузера:

- Goose - `goose://extension?url=https%3A%2F%2Felectroatlas.ru%2Fmcp&type=streamable_http&timeout=300&id=electroatlas&name=%D0%AD%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%BE%D0%90%D1%82%D0%BB%D0%B0%D1%81&description=Compare%20EVs%20in%20Russia%20by%20rouble%20price%20and%20winter%20range.%20Look%20up%20dealers%2C%20sales%20and%20import%20rules.`
- Qoder - `qoder://aicoding.aicoding-deeplink/mcp/add?name=electroatlas&config=JTdCJTIydXJsJTIyJTNBJTIyaHR0cHMlM0ElMkYlMkZlbGVjdHJvYXRsYXMucnUlMkZtY3AlMjIlN0Q%3D`
- LM Studio - `lmstudio://add_mcp?name=electroatlas&config=eyJ1cmwiOiJodHRwczovL2VsZWN0cm9hdGxhcy5ydS9tY3AifQ%3D%3D`

[Ссылки для сайтов](install-links.json)

```sh
claude mcp add --transport http electroatlas https://electroatlas.ru/mcp
claude plugin install electroatlas --marketplace electroatlas/mcp
codex mcp add electroatlas --url https://electroatlas.ru/mcp
agy plugin install https://github.com/electroatlas/mcp/tree/main/antigravity/electroatlas
gemini extensions install https://github.com/electroatlas/mcp
```

## Форматы пакета

| Клиент | Файл |
| --- | --- |
| Claude | [marketplace.json](.claude-plugin/marketplace.json) |
| ChatGPT / Codex | [plugin.json](openai/electroatlas/plugin.json) · [marketplace.json](.agents/plugins/marketplace.json) |
| Antigravity | [plugin.json](antigravity/electroatlas/plugin.json) |
| Gemini CLI | [gemini-extension.json](gemini-extension.json) · [Навыки](skills/) |
| Cursor | [plugin.json](.cursor-plugin/plugin.json) |
| Kiro | [POWER.md](kiro/electroatlas/POWER.md) |
| Kilo | [MCP.yaml](MCP.yaml) |
| Cline | [entry.json](entry.json) · [llms-install.md](llms-install.md) |
| Devin | [plugin.json](devin/electroatlas/.devin-plugin/plugin.json) |
| Agent Plugins | [plugin.json](plugin.json) |
| MCP Registry | [server.json](server.json) |

## Примеры вопросов

- Сколько проезжает зимой Москвич 3е и откуда эта цифра?
- Сравни Zeekr 001 и Li Auto L7 по цене и запасу хода.
- Где купить Voyah Free в Казани?

## Условия

- [Условия](https://electroatlas.ru/legal/terms)
- [Конфиденциальность](https://electroatlas.ru/legal/privacy)
- Поддержка: info@electroatlas.ru
- [MIT](LICENSE) · [Changelog](CHANGELOG.md)

Лицензия MIT покрывает файлы этого репо (манифесты, текст навыков). Данные и фото, которые отдаёт сервис, - по условиям сайта выше.
