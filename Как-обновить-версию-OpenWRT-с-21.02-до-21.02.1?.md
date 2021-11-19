> **Важно! Сброс перед обновлением делать не нужно, так как сброс можно сделать во время обновления xxxx-squashfs-sysupgrade.bin. Где у вас спросят, сохранить ли настройки или все сбросить. Если выберите не сохранять ничего, то произойдет полный сброс. Обязательно сделайте перед обновлением xxxx-squashfs-sysupgrade.bin бэкап.**

***

[Скачиваем образ](https://openlumi.github.io/releases/21.02.1/targets/imx6/generic/) xxxx-squashfs-sysupgrade.bin для своего шлюза (смотрим на название файла) и обновить через LuCI. Во время обновления прошивки галочки не ставим, нам не надо сохранять все предыдущие настройки и все настройки будут стерты. После перезагрузки поднимется точка доступа OpenWRT

***

> **Важно! Смотрите на название файла xxxx-squashfs-sysupgrade.bin. Ниже пояснение для какого шлюза эти файлы**

* Для шлюза Aqara ZHWG11LM 
`openlumi-21.02.1-imx6-aqara_zhwg11lm-squashfs-sysupgrade.bin`
* Для шлюза Xiaomi DGNWG05LM 
`openlumi-21.02.1-imx6-xiaomi_dgnwg05lm-squashfs-sysupgrade.bin`

![image](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/squashfs-sysupgrade.bin.jpg)

System => Backup/Flash Firmware
![image](https://user-images.githubusercontent.com/64090632/141359903-58c2f4ac-5078-4927-86e1-619a49d883fd.png)