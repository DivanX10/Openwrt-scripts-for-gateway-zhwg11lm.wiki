### Где взять прошивки для модуля zigbee?

Все прошивки для модуля zigbee находятся [здесь](https://github.com/openlumi/JN-ZigbeeNodeControlBridge-firmware/releases)

***

### Если сбросил шлюз к заводским настройкам, нужно ли делать Erase PDM?
**Erase PDM делается только в исключительных случаях**

* Делали множественный сброс шлюза к заводским настройкам и после чего новые девайсы стали джойниться с проблемами или подключенные девайсы престали слать данные, пытаетесь переподключить девайсы, они не джойнятся
* Перепрошили модуль zigbee другой прошивкой

**Что будет, если я нажму на Erase PDM?**

Erase PDM стирает флэш-память модуля zigbee, после чистки модуля zigbee, вы не сможете восстановить настройки и базу из бэкапа, придется джойнить по новой.


***

### При установке базовых пакетов возникают ошибки
**Почему у меня при установки базовых пакетов возникают такие ошибки?**

Collected errors:
 * opkg_install_cmd: Cannot install package lumimqtt.
 * opkg_install_cmd: Cannot install package node.
 * opkg_install_cmd: Cannot install package node-zigbee2mqtt.

**Ответ:** Не настроены на шлюзе фиды. Проверьте, добавлены ли фиды в OpenWRT. Зайдите в LuCI, далее System => Software => Configure opkg . Проверьте, есть ли в списке программ, к примеру эти пакеты lumimqtt, node, node-zigbee2mqtt. Если этих пакетов у вас нет, значит фиды не настроены.
![image](https://user-images.githubusercontent.com/64090632/141359466-bca6fe6e-901b-4f9a-a272-569678b7585b.png)

Вы можете скачать файл [openlumi-21.02.1-imx6-aqara_zhwg11lm-squashfs-sysupgrade.bin](https://openlumi.github.io/releases/21.02.1/targets/imx6/generic/) c добавленными фидами и обновить через LuCI. Во время обновления прошивки галочки не ставим, нам не надо сохранять все предыдущие настройки и все настройки будут стерты. После перезагрузки поднимется точка доступа OpenWRT.
![image](https://user-images.githubusercontent.com/64090632/141359741-7ba0419c-db05-492b-b105-f9d059a3d7a9.png)

System => Backup/Flash Firmware
![image](https://user-images.githubusercontent.com/64090632/141359903-58c2f4ac-5078-4927-86e1-619a49d883fd.png)






