## Вступление

На шлюзе встроенный объем хранилища составляет 256 Мб и этого может быть не достаточно, но если подключить к usb разъему флэшку, тогда количество дополнительных программ будет ограничено только объемом usb накопителя. Для расширения памяти будем использовать монтирование usb флешки.

> **Важно! Использовать только флешку USB версии 2, использовать флешку USB версии 3 не желательно из-за высокого потребления**


## Подготовка
Подключаем флешку как показано на **Фото 1** +5V берем с БП шлюза (нижняя плата). Замыкаем два нижних пина (0v). Можно подключать обычную флешку через переходник **Фото 2**. Если UART не  нужен не распаиваем. Форматируем флешку Ext4. Вставляем флешку, включаем...

![Фото 1](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/usb%20connection%20and%20configuration%201-2.jpg)

## Устанавливаем необходимые пакеты
> **Важно! Данные пакеты и kmodы уже установлены в последней версии `openlumi-21.02.1-imx6-xiaomi_XXXXX-squashfs-sysupgrade.bin`, но если они не стоят, то ниже список необходимых пакетов**

```
opkg update
opkg install block-mount kmod-usb-core kmod-usb2 kmod-usb-ohci kmod-usb-storage kmod-fs-ext4 vsftpd
```

## Подключаем USB хранилище

Настройки fstab в OpenWRT хранятся в файле `/etc/config/fstab`. Для создания файла воспользуемся командой
```
block detect > /etc/config/fstab
```

Открываем fstab, который находится по пути `/etc/config/fstab` и редактируем строку `option target`

Конфигурация до правки. Это базовые настройки
```
config 'global'
	option	anon_swap	'0'
	option	anon_mount	'0'
	option	auto_swap	'1'
	option	auto_mount	'1'
	option	delay_root	'5'
	option	check_fs	'0'

config 'mount'
	option	target	'/mnt/sda1'      
	option	uuid	'f2ffe0c6-d2a3-d701-30a6-e0c6d2a3d701'
	option	enabled	'o'
```

Конфигурация после правки, где добавили в строку `option target` USB
```
config 'global'
	option	anon_swap	'0'
	option	anon_mount	'0'
	option	auto_swap	'1'
	option	auto_mount	'1'
	option	delay_root	'5'
	option	check_fs	'0'

config 'mount'
	option	target	'/usb'      
	option	uuid	'f2ffe0c6-d2a3-d701-30a6-e0c6d2a3d701'
	option	enabled	'1'
```
Перегружаем шлюз
```
reboot
```


***

Для монтирования USB хранилища необходимо установить пакет `block-mount`. Ставим через LuCI. Если пакет `block-mount` установлен, то пропускаем шаг

![block-mount](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/install%20block-mount.JPG)

Заходим в раздел монтирования `System = > Mount Points` и монтируем USB хранилище

![usb mount point](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/usb%20mount%20point.jpg)


***

> **Важно! Если в качестве внешнего носителя использовать HDD или SSD, то необходимо создать три раздела**
* Раздел 1 / тип ext4 / размер 1400 мб — раздел для установки пакетов.
* Раздел 2 / тип ext4 / размер — вся оставшаяся область на диске для прочих файлов
* Раздел 3 / тип swap / размер 500 мб — раздел подкачки

```
config 'global'
	option	anon_swap	'0'
	option	anon_mount	'0'
	option	auto_swap	'1'
	option	auto_mount	'1'
	option	delay_root	'5'
	option	check_fs	'0'

config 'mount'
	option	target	'/overlay'
	option	uuid	'f2ffe0c6-d2a3-d701-30a6-e0c6d2a3d701'
	option	enabled	'1'

config 'mount'
	option	target	'/usb'
	option	uuid	'fa6eddd2-d2a3-d701-b046-dcd2d2a3d701'
	option	enabled	'1'

config 'swap'
	option	device	'/dev/sda6'
	option	enabled	'1'
```

**Подготовка overlay-раздела на USB-диске**

Монтируем раздел во временный каталог
```
mount /dev/sda1 /mnt
```

Переносим содержимое каталога /overlay на подготавливаемый раздел
```
tar -C /overlay -cvf - . | tar -C /mnt -xf -
```

Так как мы создали временный раздел монтирования, то после переноса, убираем за не надобностью
```
umount /mnt
```

Перезагружаем шлюз
```
reboot
```

Однако потребуется внешний источник питания...




***

## Установка программ на USB-накопитель

**Настройка opkg**

Добавим в `opkg.conf` строчку `dest usb /usb` для установки программ на USB хранилище.

В `opkg.conf` прописываем
```
echo dest usb /usb >> /etc/opkg.conf
```
Конфигурация файла `opkg.conf` до правки
```
dest root /
dest ram /tmp
lists_dir ext /var/opkg-lists
option overlay_root /overlay
option check_signature
```

Конфигурация файлв `opkg.conf` после правки, где в самом низу появилась строка `dest usb /usb`
```
dest root /
dest ram /tmp
lists_dir ext /var/opkg-lists
option overlay_root /overlay
option check_signature
dest usb /usb
```

Установка пакета в хранилище USB
```
opkg -d usb install nano
```


**Линковка файлов**

Зачем это нужно? Это нужно для того, что программы и утилиты ищут свои компоненты и библиотеки по стандартным путям относительно корня файловой системы, а каталоги на внешнем накопителе среди них отсутствуют. Поэтому для запуска программ на usb записывают утилиту `opkg-link`.

Присвоим права для `opkg-link`
```
chmod a+x /usb/opkg-link
```

## Настройка автозагрузки

```
/etc/board.d/
```

Создаем файл 50-autostart
```
#!/bin/sh
# Copyright (C) 2011 OpenWrt.org

blkdev=`dirname $DEVPATH`
if [ `basename $blkdev` != "block" ]
then
	case "$ACTION" in
		add)
			if [ -d /usb/etc/init.d ]
			then
				logger "initiating autorun"
				for SCRIPT in /usb/etc/init.d/*
				do
					if [ -x $SCRIPT ]
					then
						/bin/sh -l -c "$SCRIPT start"
					fi
				done
			fi
			;;
	esac
fi
```

Перегружаем шлюз
```
reboot
```

## Настраиваем  запись логов в USB хранилище

**Настройка записи логов для Home Assistant**

Открываем файл `homeassistant` расположенный по пути `/etc/init.d/homeassistant`

Базовая настройка до правки
```
#!/bin/sh /etc/rc.common

START=99
USE_PROCD=1

start_service()
{
    procd_open_instance
    procd_set_param command hass --config /etc/homeassistant --log-file /var/log/home-assistant.log --log-rotate-days 3
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}
```

Правим строку `procd_set_param command`

```
#!/bin/sh /etc/rc.common

START=99
USE_PROCD=1

start_service()
{
    procd_open_instance
    procd_set_param command hass --config /etc/homeassistant --log-file /usb/log/home-assistant.log --log-rotate-days 3
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}
```

**Настройка записи логов для Zigbee2MQTT**

Открываем файл `configuration.yaml` расположенный по пути `/etc/zigbee2mqtt/configuration.yaml`, находим строку `log_directory: /tmp/log/zigbee2mqtt/%TIMESTAMP%` и заменяем на `log_directory: /usb/log/zigbee2mqtt/%TIMESTAMP%`


Для примера выкладываю конфиг zigbee2mqtt `/etc/zigbee2mqtt/configuration.yaml`. Он может отличаться от вашего, но этот пример нужен для понимания, куда надо добавить строку `log_directory: /usb/log/zigbee2mqtt/%TIMESTAMP%` . Если по какой-то причине у вас нет строки `log_directory: /tmp/log/zigbee2mqtt/%TIMESTAMP%`, то найдите строку `log_level: info` и под этой строки добавьте `log_directory: /usb/log/zigbee2mqtt/%TIMESTAMP%`


```
# Home Assistant integration (MQTT discovery)
homeassistant: true

# allow new devices to join
permit_join: false

# MQTT settings
mqtt:
  # MQTT base topic for zigbee2mqtt MQTT messages
  base_topic: zigbee2mqtt
  # MQTT server URL
  server: 'mqtt://localhost'
  # MQTT server authentication, uncomment if required:
  # user: my_user
  # password: my_password

# Serial settings
serial:
  port: /dev/ttymxc1
  adapter: zigate
advanced:
  baudrate: 1000000
  log_level: info
  log_directory: /usb/log/zigbee2mqtt/%TIMESTAMP%
  # Optional: Log file name, can also contain timestamp, e.g.: zigbee2mqtt_%TIMESTAMP%.log (default: shown below)
  log_file: log.txt
  # Optional: Log rotation (default: shown below)
  log_rotation: true
  # Optional: Output location of the log (default: shown below), leave empty to supress logging (log_output: [])
  # possible options: 'console', 'file', 'syslog'
  log_output:
   # - console
    - file

devices: devices.yaml
groups: groups.yaml

frontend:
  port: 8090
experimental:
  new_api: true
```



## Источники
* [USB Хранилище](https://openwrt.org/ru/doc/howto/usb.storage)
* [OpenWrt: установка программ на USB-накопитель ](https://eximido.livejournal.com/40883.html)








