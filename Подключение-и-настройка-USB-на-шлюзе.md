

Подключаем флешку как показано на **Фото 1** +5V берем с БП шлюза (нижняя плата). Замыкаем два нижних пина (0v). Можно подключать обычную флешку через переходник **Фото 2**. Если UART не  нужен не распаиваем. Используем флешку только с USB версии 2.0. Использовать флешку с USB версии 3.0 не желательно из-за высокого потребления. Форматируем флешку Ext4. Вставляем флешку, включаем...

![Фото 1](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/usb%20connection%20and%20configuration%201-2.jpg)


OpenWRT версии 21.02.1 уже содержат нужные kmod.

в терминале
```
block detect > /etc/config/fstab
```

заходим в `/etc/config/fstab` и открываем fstab можно с помощью nano можно winsp...

образец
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

для удобства меняем точку монтирования на USB и разрешаем:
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
перегружаем шлюз
```
reboot
```
**Точку монтирования можно сделать через  LuCI**

![usb mount point](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/usb%20mount%20point.jpg)

Прописываем в `opkg.conf`
```
echo dest usb /usb >> /etc/opkg.conf
```

для запуска программ на usb записываем на usb утилиту opkg-link и делаем доступ:
```
chmod a+x /usb/opkg-link
```

делаем автозагрузку
```
/etc/board.d/   
```

создаем файл 50-autostart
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

перегружаем шлюз
```
reboot
```

### Команды
установка пакета: пример

```
opkg -d usb install nano
```

запуск: пример
```
cd/usb
./opkg-link add nano
```

выходим в корневой каталог `cd` и запускаем `nano`

вынос логов:
```
/etc/init.d/homeassistant----
```

строку procd_set_param command hass....приводим к виду
```
procd_set_param command hass --config /etc/homeassistant --log-file /usb/log/home-assistant.log --log-rotate-days 3
/etc/zigbeemqtt/configuration/---
```
строку log_directory:....приводим к виду
```
log_directory: /usb/log/zigbee2mqtt/%TIMESTAMP%
```

Если в качестве внешнего носителя использовать HDD или SSD то можно разбить его на 3 раздела overlay,data,swap примерно: (1,5Gb,мксимум,0,5Gb, форматы: Ext4,Ext4,linux swap) смонтировать эти разделы
оразец:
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
и перенести `overlay`
```
mount /dev/sda1 /mnt
```
```
tar -C /overlay -cvf - . | tar -C /mnt -xf -
```
```
umount /mnt
```
```
reboot
```

Однако потребуется внешний источник питания...







