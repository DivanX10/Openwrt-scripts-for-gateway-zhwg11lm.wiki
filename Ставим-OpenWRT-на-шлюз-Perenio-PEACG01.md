# Вступление

![image](https://user-images.githubusercontent.com/64090632/153680808-0c785ec9-a2d3-43dc-babe-204e58c81644.png)

[Шлюз Perenio PEACG01](https://perenio.ru/catalog/tsentr-upravleniya-peacg01-peacg01), который входит в комплект, на него можно установить OpenWRT, что позволит развернуть zigbee2mqtt и добавлять любые zigbee2mqtt устройства. 

> Важно! Проект в зачаточном состоянии и развитие проекта зависит от нашей с вами в нем заинтересованности. Каждый из нас может внести вклад в развитие проекта.


# Инструкция

**1)** Припаиваем к контактам GND, TX, RX провода и подключаем к USB TTL следующим образом

USB TTL  =>    Контакты на шлюзе
* GND    =>    GND
* RXD    =>    TX
* TXD    =>    RX

![Припаиваем провода](https://user-images.githubusercontent.com/64090632/153684422-f507674b-4a71-4f98-a39c-afe6c141f8e5.jpg)

**2)** Вставляем USB TTL в компьютер и в диспетчере задач находим свой USB TTL и смотрим какой у него порт. Шлюз пока не включаем

**3)** Выключенный шлюз(пока  не включаем шлюз) подключаем к ПК напрямую с помощью патч-корда. На ПК, в настройках сетевой карты выставляем IP 192.168.1.10 как на скриншоте

![image](https://user-images.githubusercontent.com/64090632/153685605-f1bd9e45-a0e9-4ff1-b77a-fbad85bc022e.png)


**3)** Запускаем PUTTY и выбираем порт и скорость. В зависимости от того какой чип используется в USB TTL используется разные скорости. Для корректной загрузки u-boot и запуска tftpboot и bootm используем вот такие значения. Все дело в том, что если выбрана не так скорость, то при загрузке, будут сперва видны различные символы, что-то вроде абракадабры, а после пойдет читаемый текст. Если скорость выбрана верно, то при загрузке сразу же будет читаемый текст.

* USB TTL CH304 - скорость 120000
* USB TTL CP2102 - скорость 115200


![image](https://user-images.githubusercontent.com/64090632/153685070-0f64e152-5984-41b8-920f-6a3bb8bd1939.png)

**1)** Сперва нужно установить и настроить tftp сервер. Использовать будем [Tftpd64](https://pjo2.github.io/tftpd64/). Запускаем Tftpd32 или Tftpd64, все зависит от разрядности ОС. В настройках Tftpd сервера указываем путь к папке, это может быть любая папка и находиться может в любом месте. Важно, чтобы в этой папке лежал файлик 0201A8C0.img, который мы позже загрузим на шлюз командой tftpboot. Из списка выбираем IP адрес ПК, где запущена программа Tftpd, но это по сути не так важно, так как файлик может загрузиться, даже, если будет локальный адрес 127.0.0.1

![image](https://user-images.githubusercontent.com/64090632/153683220-9c11c519-3517-4c4b-984c-05d39a097e58.png) 

2)

[![Watch the video](https://user-images.githubusercontent.com/64090632/153683074-6efaccf0-c8b3-456d-9cc4-b6bcc4200725.jpg)](https://user-images.githubusercontent.com/64090632/153681658-25fcfd13-1437-4ffd-8ac6-d77b380a4982.mp4) 





# Источники
* Про [Шлюз Perenio PEACG01 на оф.сайте](https://perenio.ru/catalog/tsentr-upravleniya-peacg01-peacg01)
* Комплект умного дома Perenio PEKIT01 на [Яндекс Маркете](https://market.yandex.ru/product--komplekt-umnogo-doma-perenio-pekit01/484835118?sku=484835118&cpa=1&nid=28973490)
* [Creating LXC package for IoT-Router](https://github.com/iot-router/perenio.elegance/blob/main/docs/Creating_LXC-package_for_IoT-Router.md)