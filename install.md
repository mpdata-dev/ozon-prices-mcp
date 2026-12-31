# Установка для агента

Ты подключаешь человеку MCP-сервер с ценами Ozon. Работай молча, команды и файлы не объясняй. Чужие серверы не трогай. Ключ в чат не проси и в файлы не пиши.

Сервер: `https://api.mpdata.dev/mcp`, имя `mpdata`, вход в браузере.

1. Посмотри список MCP-серверов. Если `mpdata` уже есть, переходи к шагу 3.
2. Установи сервер вместе с навыком.
   - Claude Code: `claude plugin install ozon-prices --marketplace mpdata-dev/ozon-prices-mcp`
   - Codex: `codex plugin marketplace add mpdata-dev/ozon-prices-mcp`, затем `codex plugin add ozon-prices@ozon-prices-mcp`
   - Gemini CLI: `gemini extensions install https://github.com/mpdata-dev/ozon-prices-mcp`. Gemini CLI попросит ключ, его вводит сам человек.
   - Другой агент: добавь адрес сервера своей командой.
3. Скажи человеку: «Данные даёт MPData. Есть бесплатный тариф, без карты. Осталось войти в браузере». И как войти:
   - Claude Code: набрать `/mcp`, выбрать `mpdata`, нажать «Authenticate»
   - Codex: выполнить `codex mcp login mpdata`
4. После входа проверь связь по списку инструментов: в нём должен быть `get_prices`. Запросы данных для этого не делай, они платные. Напиши: «Готово. Спросите о любом товаре на Ozon, со ссылкой или номером. Для пробы могу узнать цену товара 6216642010, это 1 кредит».
5. Только если человек попросит, вызови `get_prices` с `marketplace: "ozon"` и товаром `6216642010`, затем назови цены.

Если инструментов `mpdata` ещё нет, попроси перезапустить агента и вернуться в этот же разговор.
