# Config file / Конфиг файл

```json
{
	"statusUpdateTime" : 120,
	"ownerID" : "684002980665089486",

	"instances": [
		{
			"discordBotToken" : "token",
			"serverStatusChannelID" : "350783466498180918",

			"timezone" : "Europe/Kiev",
			
			"server_type" : "garrysmod",
			"server_host" : "123.45.67.89",
			"server_port" : "27012",
			"server_join" : "",
			
			"server_title" : "Server Title",
			"server_name" : "Server Name as in servers list",
			"server_logo" : "https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/Font_Awesome_5_solid_chess-board.svg/1024px-Font_Awesome_5_solid_chess-board.svg.png",
			"server_url" : "http://example.com/",
			"server_color" : "#00FF00",
			"server_gamemode": "DarkRP",
			 
			"steam_connect_button" : false,
			"minimal" : false,
			"server_playerlist" : "1",
			"server_enable_graph" : true,
			"server_enable_numbers" : false
		}
	]
}
```

## Global / Глобальные

### "statusUpdateTime" _(seconds)_
How often will bot by itself update status message. Recommended 120/180, values below 30 may result in being limited by Discord API.  
Как часто бот будет обновлять информацию о сервере. Рекомендуется выставить значение 120/180, значения ниже 30 могут привести к блокировке со стороны Discord API.

### "ownerID" _(user ID)_
Bot's owner's ID for accessing special commands. Has little effect on bot's functioning.  
ID владельца бота для доступа к специальным коммандам. Не обязателен.

## Instances / Серверные

### "discordBotToken" _(bot's token)_
Each instance can have same bot for displaying status message or different. Get bot token at [https://discord.com/developers/applications](https://discord.com/developers/applications)  
Каждая копия может иметь одного бота для тображения сообщения статуса на разных серверах, либо иметь разных ботов для этого. Сзделайте бота и получите токен на [https://discord.com/developers/applications](https://discord.com/developers/applications)

### "serverStatusChannelID" _(channel ID)_
Enter channel ID, where status message will be posted. Bot must have access to it (Read and Write).  
Введите ID канала, куда будет отправляться сообщение статуса. У бота должен быть доступ (чтение и отправка).

### "timezone" _(Zone ID)_
Server's timezone. Choose from [https://nodatime.org/TimeZones](https://nodatime.org/TimeZones)  
Часовой пояс сервера. Выберите с [https://nodatime.org/TimeZones](https://nodatime.org/TimeZones)

### "server_type" _(Server game)_
Game which is used by server. Choose from [https://github.com/gamedig/node-gamedig#games-list](https://github.com/gamedig/node-gamedig#games-list)  
Игра используемая сервером. Выберите с [https://github.com/gamedig/node-gamedig#games-list](https://github.com/gamedig/node-gamedig#games-list)

### "server_host" _(Server IP)_
Server IP / IP сервера

### "server_port" _(Server port)_
Server port / Порт сервера

### "server_join" _(URL)_
Direct URL for connecting to the server. CURRENTLY UNUSED, ignore  
Прямая ссылка подключения к сервера. СЕЙЧАС НЕ ИСПОЛЬЗУЕТСЯ, игнорировать

### "server_title" _(string)_
Server title, short name for server.  
Заголовок сервера, желательно короткое название.

### "server_name" _(string)_
Server name as in Servers browser. What server is actually called.  
Название сервера как в поисковике/списке серверов.

### "server_logo" _(URL image .png)
Link to server logo. Should be .png format.  
Ссылка на логотип сервера. Желательно .png формат.

### "server_url" _(URL)_
Link to server website or other. Connected to "server_title" above.  
Ссылка на веб-страницу или другое сервера. Связано с "server_title" выше.

### "server_color" _(hex color)_
Color of message and graph. Example where to choose [Hex Color picker](https://colors-picker.com/hex-color-picker/)  
Цвет сообщения и графика. Пример где взять [Hex Color picker](https://colors-picker.com/hex-color-picker/)

### "server_gamemode" _(string)_
Server's game mode, category in which server is located. For gmod ex. DarkRP, MilitaryRP...  
Игровой режим сервера, категория в которой сервер находиться. Пример для gmod - DarkRP или MilitaryRP.

### "steam_connect_button"/"minimal"/"server_enable_playerlist"/"server_enable_graph"/"server_enable_numbers" _(true/false)_
Described in [Examples page](https://github.com/FileEditor97/Nohi-bot-server-status/wiki/Examples)  
Описано на [странице Примеры](https://github.com/FileEditor97/Nohi-bot-server-status/wiki/Examples)