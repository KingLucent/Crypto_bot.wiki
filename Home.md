Welcome to the Crypto_bot wiki!


`import telebot`

`t= open("token.txt","r")`

`if t.mode == 'r':`

    `contents = t.read()`

`TOKEN=contents`

`bot = telebot.TeleBot(TOKEN)`




`keyboard1 = telebot.types.ReplyKeyboardMarkup()`

`keyboard1.row('lection', 'practise')`


`@bot.message_handler(commands=['start'])`

`def start_message(message):`

    `bot.send_message(message.chat.id, 'Welcome dear friend👩‍💻 👨‍💻!\nДля початку натисни🔑 /help \nЯкщо ти знайомий з ботом, то продовжуй', reply_markup=keyboard1)`


`@bot.message_handler(content_types=['text'])`

`def send_text(message):`

    `if message.text.lower() == '/help':`

        `bot.send_message(message.chat.id,'Застряг🤯? Зараз допоможемо🤖. Ознайомся з цим гайдом: 
https://telegra.ph/Korotkij-ekskurs-po-botu-11-04' )`

    `elif message.text.lower() == 'lection':`

        `bot.send_message(message.chat.id,'/l1 - Шифр Цезаря \n /l2- SHifr-Vizhenera\n /l3- Машина Беббіджа  \n /l4- \n /l5-' )   `

    `elif message.text.lower() == '/l1':`

        `bot.send_message(message.chat.id, 'https://telegra.ph/SHifr-Cezarya-11-06')  # 1 lection`

    `elif message.text.lower() == '/l2':`

        `bot.send_message(message.chat.id, 'https://uk.wikipedia.org/wiki/%D0%A8%D0%B8%D1%84%D1%80_%D0%92%D1%96%D0%B6%D0%B5%D0%BD%D0%B5%D1%80%D0%B0')  # 2lection`

    `elif message.text.lower() == '/l3':`

        `bot.send_message(message.chat.id, 'https://telegra.ph/Mashina-Bebb%D1%96dzhaanal%D1%96tichna-mashina--pershij-prototip-suchasnogo-kompyutera-11-07')  # 3lection`

    `elif message.text.lower()== '/l4':`

        `bot.send_message(message.chat.id, 'still nothing')  # 4lection`

    `elif message.text.lower() == '/l5':`

        `bot.sendMessage(message.chat.id, 'we are in progress')  # 5 lection`

    `elif message.text.lower() == 'practise':`

        `bot.send_message(message.chat.id, '/p1 - Ceasar \n /p2 \n /p3  \n /p4 \n /p5')`

    `elif message.text.lower() == 'я тебя не люблю':`

        `bot.send_sticker(message.chat.id, 'CAADAgADZgkAAnlc4gmfCor5YbYYRAI')`

    `print(message.chat.id)`

`@bot.message_handler(content_types=['sticker'])`

`def sticker_id(message):`

    `print(message)`

`print ('Listening ...')`

`bot.polling()`
