Можете посмотреть [видеомануал](https://youtu.be/ur4laA1UsbI) на моем канале "Умный дом с Диваном"

Установить пакет mpd-full через LuCI. Делаем как на скриншоте.
1. Обновить список пакетов
1. В поиске ввести mpd-full
1. Установить найденный пакет mpd-full 

![MPD](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/install%20full-mpd.jpg)

Конфигурационный файлик mpd.conf, который находится по пути /etc привести в такой вид.

```
state_file			"/etc/mpd.state" # Читаем примечание внизу "Как настроить MPD, чтобы сохранял уровень громкости?"
music_directory			"/mpd/music" # Указываем путь к папке music, в моем случае папка mpd находится в корне
playlist_directory		"/mpd/playlists" # Указываем путь к папке playlists, в моем случае папка mpd находится в корне
db_file 			"/mpd/database" # Указываем путь к базе database, в моем случае папка mpd находится в корне
#log_file			"/mpd/log" # Раскомментировать строку, если хотите писать в лог
#log_level			"default" # Раскомментировать строку, если хотите писать в лог
bind_to_address			"any"
port				"6600"
user				"root"
group				"root"
auto_update			"yes"
auto_update_depth		"3"
filesystem_charset		"UTF-8"
id3v1_encoding			"UTF-8"
audio_output {
  type				"alsa"
  name				"My ALSA Device"
  device			"hw:0,0"
  mixer_type			"software"
  mixer_control			"Master"
  mixer_device			"default"
}

```

## Справочная информация

### Можно ли указать другие пути?
> Можно. Все зависит от того, где у вас расположена папка mpd. Вы можете создать папку mpd в любом месте, тогда нужно указать полный путь к папке. Например вы решили создать папку mpd в папке homeassistant, тогда указываем путь таким образом 

```
music_directory			"/etc/homeassistant/mpd/music" 
playlist_directory		"/etc/homeassistant/mpd/playlists" 
db_file 			"/etc/homeassistant/mpd/database"
log_file			"/etc/homeassistant/mpd/log"
```

### Как настроить MPD, чтобы сохранял уровень громкости?
> Создать файлик mpd.state через консоль, командой и потом добавить в конфиг такую строчку state_file "/etc/mpd.state" (пример конфига выше)

```
touch /etc/mpd.state
```

В конфиг mpd.conf добавить строчку state_file "/etc/mpd.state"

### Как открыть микшер MPD?
> Вызвать микшер MPD через консоль, командой

```
alsamixer
```

### Где взять базу database?
> Базу database создаем вручную

```
touch /mpd/database
```
### Нет файлика log
> * Раскомментировать строки #log_file и #log_level
> * Если файлик log не создался после расскоментирования строки, то создаем вручную командой

```
touch /mpd/log
```
