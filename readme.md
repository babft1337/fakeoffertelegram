# Telegram Offer Bot

Bot for creating, sending, and automatically maintaining fake offers in Telegram Business chats. This tool is intended for scams — specifically for sending fake offers on NFT gifts to mislead the recipient and obtain profit. The author is not responsible for the use of this tool. Use at your own risk.

## Purpose

The bot automates the distribution of fake offers in Business chats, tracks their expiration with a timer, updates the text in real time, and handles the recipient's reaction (accept/decline). The functionality is oriented toward fraud scenarios involving NFT gifts.

## Features

- Step-by-step offer creation (/new) or quick command (h <link> <amount> <time> [emoji]).
- Supported currencies: Telegram Stars and Gram.
- Card languages: Russian and English.
- Automatic extraction of gift data from a link like https://t.me/nft/<slug>.
- Sending the card to a Business chat via of <code> (or of <code>! for forced resend).
- Automatic update of the remaining offer time (ticker every 20 seconds).
- Deactivation of the card after expiration and handling of the "Decline" button.
- Extending the offer (/extend <id> <time>) and early termination (/kill <id> / /kill <id>!).
- Storing offers and settings in SQLite (offers.db).
- Error logging to errors.log and viewing recent failures via /errors.
- Diagnostics of message sending to a Business chat (/diag).
- Protection against running two instances simultaneously (Windows, msvcrt).

## Requirements

- Python 3.10+
- aiogram 3.x
- SQLite (included in the Python standard library)

## Installation

1. Clone the repository and navigate to the project directory.
2. Install dependencies:

pip install aiogram

3. Create a config.py file based on the example:

BOT_TOKEN = "YOUR_BOT_TOKEN"
ADMIN_ID = 1234567890
ADMIN_USERNAME = "your_username_without_@"
TO = "gift_recipient_without_@"

4. Run the bot:

python bot.py

## Commands

/start — Control panel and help
/new — Create an offer step by step
h <link> <amount> <time> [emoji] — Quick offer creation
of <code> — Send the offer to a Business chat
of <code>! — Force resend the offer
/settings — Currency and language settings
/list — List active and draft offers
/kill <id> — Terminate an offer
/kill <id>! — Terminate and delete the card from the chat
/extend <id> <time> — Extend the offer duration
/diag — Test message sending to a Business chat
/errors — Recent errors from errors.log
/whoami — Current user info and permissions
/cancel — Cancel the current input

## Time Format

Supported values: 2 (hours), 0.5 (30 minutes), 90m, 3h. A value of 0 sets the default duration — 6 hours.

## Project Structure

- bot.py — core bot logic: routers, FSM, database handling, sending and updating cards.
- config.py — configuration (token, administrator, recipient).
- offers.db — SQLite database (created automatically).
- errors.log — error log (created automatically).

---

# Telegram Offer Bot (RU)

Бот для создания, отправки и автоматического сопровождения фейковых офферов (предложений обмена) в Telegram Business-чатах. Инструмент предназначен для скама — в частности, для отправки фейковых офферов по NFT-подаркам с целью введения получателя в заблуждение и получения выгоды. Автор не несёт ответственности за использование инструмента. Используйте на свой страх и риск.

## Назначение

Бот автоматизирует рассылку фейковых офферов в Business-чатах, сопровождает их таймером действия, обновляет текст в реальном времени и обрабатывает реакцию получателя (принятие/отклонение). Функциональность ориентирована на сценарии мошенничества с NFT-подарками.

## Возможности

- Создание оффера по шагам (/new) или быстрой командой (h <ссылка> <сумма> <время> [эмодзи]).
- Поддержка валют: Telegram Stars и Gram.
- Поддержка языков карточки: русский и английский.
- Автоматическое извлечение данных о подарке из ссылки вида https://t.me/nft/<slug>.
- Отправка карточки в Business-чат командой of <код> (или of <код>! для принудительной повторной отправки).
- Автоматическое обновление оставшегося времени действия оффера (тикер раз в 20 секунд).
- Деактивация карточки по истечении срока и обработка кнопки «Отклонить».
- Продление срока действия (/extend <id> <время>) и досрочное погашение (/kill <id> / /kill <id>!).
- Хранение офферов и настроек в SQLite (offers.db).
- Логирование ошибок в errors.log и просмотр последних сбоев через /errors.
- Диагностика отправки сообщений в Business-чат (/diag).
- Защита от одновременного запуска двух экземпляров (Windows, msvcrt).

## Требования

- Python 3.10+
- aiogram 3.x
- SQLite (входит в стандартную библиотеку Python)

## Установка

1. Клонируйте репозиторий и перейдите в каталог проекта.
2. Установите зависимости:

pip install aiogram

3. Создайте файл config.py на основе примера:

BOT_TOKEN = "ВАШ_ТОКЕН_БОТА"
ADMIN_ID = 1234567890
ADMIN_USERNAME = "ваш_ник_без_@"
TO = "получатель_подарка_без_@"

4. Запустите бота:

python bot.py

## Команды

/start — Панель управления и справка
/new — Создать оффер по шагам
h <ссылка> <сумма> <время> [эмодзи] — Быстрое создание оффера
of <код> — Отправить оффер в Business-чат
of <код>! — Принудительно отправить оффер повторно
/settings — Настройки валюты и языка
/list — Список активных и черновых офферов
/kill <id> — Погасить оффер
/kill <id>! — Погасить и удалить карточку из чата
/extend <id> <время> — Продлить срок действия оффера
/diag — Проверка отправки сообщений в Business-чат
/errors — Последние ошибки из errors.log
/whoami — Информация о текущем пользователе и правах
/cancel — Отменить текущий ввод

## Формат времени

Поддерживаются значения вида 2 (часа), 0.5 (30 минут), 90м, 3ч. Значение 0 устанавливает срок по умолчанию — 6 часов.

## Структура проекта

- bot.py — основная логика бота: роутеры, FSM, работа с БД, отправка и обновление карточек.
- config.py — конфигурация (токен, администратор, получатель).
- offers.db — база данных SQLite (создаётся автоматически).
- errors.log — журнал ошибок (создаётся автоматически).
