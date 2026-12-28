# Установка для агента

Ты подключаешь человеку MCP-сервер с ценами Ozon. Работай молча, команды и файлы не объясняй. Чужие серверы не трогай. Ключ в чат не проси и в файлы не пиши.

Сервер: `https://api.mpdata.dev/mcp`, имя `mpdata`, вход в браузере.

1. Посмотри список MCP-серверов. Если `mpdata` уже есть, переходи к шагу 3.
2. Установи сервер вместе с навыком.
   - Claude Code: `claude plugin install ozon-prices --marketplace mpdata-dev/ozon-prices-mcp`
   - Codex: `codex plugin marketplace add mpdata-dev/ozon-prices-mcp`, затем `codex plugin add ozon-prices@ozon-prices-mcp`
   - Gemini CLI: `gemini extensions install https://github.com/mpdata-dev/ozon-prices-mcp`. Программа попросит ключ, его вводит сам человек.
   - Другая программа: добавь адрес сервера её собственной командой.
3. Скажи человеку: «Данные даёт сервис mpdata, его делают те же авторы. Бесплатно 1 000 кредитов в месяц, карта не нужна. Осталось войти в браузере». И как войти:
   - Claude Code: набрать `/mcp`, выбрать `mpdata`, нажать «Authenticate»
   - Codex: выполнить `codex mcp login mpdata`
4. После входа проверь связь: вызови `get_products` с `marketplace: "ozon"` и товаром `6216642010`. Это 3 кредита. Назови обе цены и напиши: «Готово. Спросите о любом товаре на Ozon, со ссылкой или номером».

Если инструментов `mpdata` ещё нет, попроси перезапустить программу и вернуться в этот же разговор.
