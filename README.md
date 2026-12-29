<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/cover-phone-dark.png">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/cover-phone-light.png">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/cover-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/cover-light.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/cover-phone-dark.webp">
  <source media="(max-width: 600px)" srcset="assets/cover-phone-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.webp">
  <img src="assets/cover-light.webp" width="100%" alt="Обе цены товара Ozon прямо в чате. Пример: сколько стоит эта кружка на Ozon? Для всех 1 290 ₽, по карте Ozon Банка 1 183 ₽, осталось около 340 шт.">
</picture>

# MCP для Ozon: цены и наличие чужих товаров

Спрашивайте о чужих товарах на Ozon прямо в чате с Claude, Cursor или VS Code. В ответе будут цены, остатки и отзывы, сам сайт открывать не нужно.

MCP — это способ подключить к чату внешний сервис.

<p align="center">
  <a href="https://github.com/mpdata-dev/ozon-prices-mcp#install"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/add-claude-dark.png"><img src="assets/add-claude-light.png" width="156" alt="Подключить Claude, три шага"></picture></a>
  <a href="https://github.com/mpdata-dev/ozon-prices-mcp#другие-агенты"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/add-cursor-dark.png"><img src="assets/add-cursor-light.png" width="156" alt="Подключить Cursor, кнопка"></picture></a>
  <a href="https://github.com/mpdata-dev/ozon-prices-mcp#другие-агенты"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/add-vscode-dark.png"><img src="assets/add-vscode-light.png" width="156" alt="Подключить VS Code, кнопка"></picture></a>
  <a href="https://github.com/mpdata-dev/ozon-prices-mcp#другие-агенты"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/add-codex-dark.png"><img src="assets/add-codex-light.png" width="156" alt="Подключить Codex, три команды"></picture></a>
  <a href="https://github.com/mpdata-dev/ozon-prices-mcp#другие-агенты"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/add-chatgpt-dark.png"><img src="assets/add-chatgpt-light.png" width="156" alt="Подключить ChatGPT, для компаний"></picture></a>
</p>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/answer-phone-dark.png">
  <source media="(max-width: 600px)" srcset="assets/answer-phone-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/answer-dark.png">
  <img src="assets/answer-light.png" width="100%" alt="Вопрос: сколько стоят эти три товара и есть ли они? Ответ: термокружка 1 290 ₽ для всех и 1 183 ₽ по карте, около 340 штук. Плед 2 490 ₽ и 2 283 ₽, около 27 штук. Лампа закончилась, последняя известная цена 3 190 ₽.">
</picture>

[Ещё примеры ответов](examples/otvety.md)

## <a id="install"></a><img src="assets/h-install.svg" height="28" align="absmiddle" alt="">Установка

Данные даёт наш сервис [MPData](https://mpdata.dev/?utm_source=github&utm_medium=readme&utm_content=ozon-prices-mcp): 1 000 кредитов в месяц бесплатно, без карты.

До первого ответа три шага:

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/steps-phone-dark.png">
  <source media="(max-width: 600px)" srcset="assets/steps-phone-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/steps-dark.png">
  <img src="assets/steps-light.png" width="100%" alt="Первый шаг: добавьте сервер. Второй: войдите в браузере и нажмите «Разрешить». Третий: спросите о товаре.">
</picture>

### Claude

Работает на сайте и в приложении. На бесплатном тарифе можно добавить только один свой коннектор.

1. Нажмите [«Добавить в Claude»](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=mpdata&connectorUrl=https://api.mpdata.dev/mcp), проверьте адрес и нажмите «Add».
2. Нажмите «Connect», войдите и нажмите «Разрешить».
3. Начните новый чат и спросите:

   ```text
   Сколько стоит на Ozon товар 6216642010?
   ```

### Claude Code

Ставится одной командой в терминале, вместе с [навыком](https://github.com/mpdata-dev/ozon-prices-mcp#skill):

```bash
claude plugin install ozon-prices --marketplace mpdata-dev/ozon-prices-mcp
```

Затем откройте Claude Code, наберите `/mcp`, выберите `mpdata`, нажмите «Authenticate» и войдите в браузере.

Если вы уже работаете с агентом в терминале, он всё поставит сам. Напишите ему:

```text
Прочитай https://github.com/mpdata-dev/ozon-prices-mcp/blob/main/install.md и подключи мне цены Ozon
```

### Другие агенты

<details>
<summary><b>ChatGPT</b>: в браузере, на тарифах Business, Enterprise и Edu</summary>

Свой сервер можно добавить только на тарифах Business, Enterprise и Edu. На Business это могут сделать администраторы и владельцы, на Enterprise и Edu ещё и участники, которым администратор дал разрешение ([справка OpenAI](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)). С личным аккаунтом используйте Claude, подойдёт и бесплатный.

1. Откройте в браузере [страницу плагинов](https://chatgpt.com/plugins), нажмите «+» → «Add custom MCP server» и введите любое название.
2. Вставьте `https://api.mpdata.dev/mcp` в поле «Connection» и выберите «OAuth».
3. Отметьте «I understand and want to continue», нажмите «Create as a plugin» и установите плагин.
4. Откроется кабинет: войдите и нажмите «Разрешить».
5. Начните новый чат, введите @ и выберите плагин.

</details>

<details>
<summary><b>Codex</b>: три команды в терминале</summary>

```bash
codex plugin marketplace add mpdata-dev/ozon-prices-mcp
codex plugin add ozon-prices@ozon-prices-mcp
codex mcp login mpdata
```

Только сервер, без навыка: `codex mcp add mpdata --url https://api.mpdata.dev/mcp`

</details>

<details>
<summary><b>Cursor</b>: кнопка и вход в браузере</summary>

Нажмите [«Добавить в Cursor»](https://cursor.com/install-mcp?name=mpdata&config=eyJ1cmwiOiJodHRwczovL2FwaS5tcGRhdGEuZGV2L21jcCIsImF1dGgiOnsiQ0xJRU5UX0lEIjoiaHR0cHM6Ly9jdXJzb3IuY29tL29hdXRoL21jcC1jbGllbnQuanNvbiJ9fQ%3D%3D), подтвердите установку, войдите и нажмите «Разрешить». Cursor теперь называется Grok Build, шаги те же.

Если вход не открылся, откройте файл `~/.cursor/mcp.json`. Если других серверов в нём нет, замените всё содержимое этими настройками и вставьте свой [ключ](https://app.mpdata.dev/keys?new=1&utm_source=github&utm_medium=readme&utm_content=ozon-prices-mcp) вместо `ваш-ключ`:

```json
{
  "mcpServers": {
    "mpdata": {
      "url": "https://api.mpdata.dev/mcp",
      "headers": { "Authorization": "Bearer ваш-ключ" }
    }
  }
}
```

Если другие серверы есть, замените только настройки `mpdata`. Если `mpdata` ещё нет, добавьте его после последнего сервера через запятую. Сохраните файл и перезапустите Cursor.

</details>

<details>
<summary><b>VS Code</b>: кнопка и вход в браузере</summary>

Нажмите [«Добавить в VS Code»](https://vscode.dev/redirect/mcp/install?name=mpdata&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mpdata.dev%2Fmcp%22%7D), затем «Install» и запустите сервер в списке «MCP Servers». Откроется кабинет: войдите и нажмите «Разрешить». Начните новый чат Copilot.

</details>

<details>
<summary><b>Gemini CLI</b>: одна команда и ключ, вместе с навыком</summary>

При установке Gemini CLI попросит [ключ](https://app.mpdata.dev/keys?new=1&utm_source=github&utm_medium=readme&utm_content=ozon-prices-mcp).

```bash
gemini extensions install https://github.com/mpdata-dev/ozon-prices-mcp
```

</details>

<details>
<summary><b>Claude Code</b> без навыка</summary>

```bash
claude mcp add --scope user --transport http mpdata https://api.mpdata.dev/mcp
claude mcp login mpdata
```

</details>

<details>
<summary><b>Другой агент</b>: адрес сервера</summary>

```text
https://api.mpdata.dev/mcp
```

</details>

### Если не подключилось

| Что случилось | Что сделать |
|---|---|
| Вход в браузере не открылся | Передайте [ключ](https://app.mpdata.dev/keys?new=1&utm_source=github&utm_medium=readme&utm_content=ozon-prices-mcp) в заголовке `Authorization: Bearer ваш-ключ` |
| Claude Code не знает `--marketplace` | Обновите Claude Code: `claude update` |
| `mpdata` уже подключён для Wildberries | Второй раз не нужно, поставьте только [навык](https://github.com/mpdata-dev/ozon-prices-mcp#skill) |
| Другая ошибка | Найдите её [в документации](https://mpdata.dev/docs/start/mcp?utm_source=github&utm_medium=readme&utm_content=ozon-prices-mcp#если-не-получилось) |

## <img src="assets/h-ask.svg" height="28" align="absmiddle" alt="">Как спросить

После установки спрашивайте обычными словами, со ссылкой на товар или его номером. Цены и доставка в ответе для Москвы, остаток примерный, как на сайте Ozon.

| Вопрос | Кредиты |
|---|---:|
| «Сколько осталось на Ozon товара 6216642010 и какая цена на сайте?» | 1 |
| «Сравни на Ozon цены товаров 6216642010 и 6715226965 без скидки по карте» | 6 |
| «Найди на Ozon самые дешёвые беспроводные наушники до 3 500 ₽» | 1 |
| «Кто ещё продаёт на Ozon товар 6216642010 и за сколько?» | 1 |
| «На что жалуются в отзывах о товаре 643726547 на Ozon?» | 1 |

## <img src="assets/h-two.svg" height="28" align="absmiddle" alt="">Почему у товара две цены

Товар один, а цены две: 1 183 ₽ с картой Ozon Банка и 1 290 ₽ для всех. На сайте крупно написана цена по карте, хотя платят её не все.

Сравните свою цену для всех с чужой по карте, и покажется, что конкурент дешевле.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/prices-phone-dark.png">
  <source media="(max-width: 600px)" srcset="assets/prices-phone-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/prices-dark.png">
  <img src="assets/prices-light.png" width="100%" alt="Пример: ваша цена для всех 1 250 ₽, у конкурента по карте 1 183 ₽, кажется, что он дешевле на 67 ₽. Но его цена для всех 1 290 ₽, и дешевле вы, на 40 ₽">
</picture>

Сервер отдаёт цены раздельно и пишет, для кого каждая. Обе цены одного товара стоят 3 кредита. Поиск и `get_prices` стоят от 1 кредита и показывают цену с сайта, обычно это цена по карте.

## <img src="assets/h-tools.svg" height="28" align="absmiddle" alt="">Что ещё можно узнать

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/how-phone-dark.png">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/how-phone-light.png">
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/how-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/how-light.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/how-phone-dark.webp">
  <source media="(max-width: 600px)" srcset="assets/how-phone-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="assets/how-dark.webp">
  <img src="assets/how-light.webp" width="100%" alt="Claude, Codex, Cursor, VS Code и Gemini CLI спрашивают MCP для Ozon и получают обе цены, остаток, отзывы, других продавцов и поиск товаров.">
</picture>

| Что узнаете | Кредиты |
|---|---|
| Цена на сайте, остаток, до 12 товаров сразу<br>`get_prices` | 1 за товар |
| Обе цены, срок доставки, продавец, характеристики, до 5 товаров<br>`get_products` | 3 за товар |
| Поиск по словам, категории, бренду или продавцу<br>`search_products` | 1 за страницу, около 8 товаров |
| Все цвета, размеры и объёмы памяти с ценой и остатком<br>`get_variants` | 1 |
| Кто ещё продаёт этот товар, до 50 предложений<br>`get_other_sellers` | 1 за страницу |
| Отзывы, до 99 на товар, и вопросы<br>`get_reviews`, `get_questions` | 1 за запрос |
| Реквизиты продавца и сертификаты товара<br>`get_sellers`, `get_documents` | 1 за продавца или товар |
| Фильтры, бренды, продавцы и категории для поиска<br>`get_filters`, `find_brands_or_sellers`, `browse_categories` | 1 |

Сервер только читает и ничего не меняет.

## <a id="skill"></a><img src="assets/h-skill.svg" height="28" align="absmiddle" alt="">Навык для агента

[`ozon-prices`](skills/ozon-prices/SKILL.md) подсказывает агенту, какую из двух цен назвать и как потратить меньше кредитов. Без него сервер тоже работает.

Чтобы добавить навык к уже подключённому серверу, выполните (нужен [Node.js](https://nodejs.org/)):

```bash
npx skills add mpdata-dev/ozon-prices-mcp
```

## <img src="assets/h-talk.svg" height="28" align="absmiddle" alt="">Обратная связь

Если ответ кажется странным или чего-то не хватает, [напишите нам](https://github.com/mpdata-dev/ozon-prices-mcp/issues). Ключ не присылайте.

[Сторонние компоненты](THIRD_PARTY.md). Лицензия [MIT](LICENSE).

А места и рекламу в поиске Wildberries покажет [wildberries-competitors-mcp](https://github.com/mpdata-dev/wildberries-competitors-mcp).
