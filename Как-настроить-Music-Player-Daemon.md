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
#log_file			"/mpd/log" # Указываем путь к файлу log, в моем случае папка mpd находится в корне
#log_level			"default"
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

### Как настроить MPD, чтобы сохранял уровень громкости?
* Создать файлик mpd.state через консоль, командой 

```
touch /etc/mpd.state
```

* В конфиг mpd.conf добавить строчку state_file "/etc/mpd.state"

### Как Вызвать микшер MPD?
* Вызвать микшер MPD через консоль, командой

```
alsamixer
```

### Где взять базу database?
* Базу database создаем вручную

```
touch /mpd/database
```
### Нет файлика log
* Файлик log создаем вручную

```
touch /mpd/log
```
