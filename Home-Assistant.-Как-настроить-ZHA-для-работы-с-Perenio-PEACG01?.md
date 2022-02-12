**1)** Ставим интеграцию Zigbee Home Automation через GUI

![image](https://user-images.githubusercontent.com/64090632/153723507-a5456262-58cf-4247-b666-34ae1e5ea552.png)

**2)** Выбираем EZSP = Silicon Labs EmberZNet protocol: Elelabs, HUSBZB-1, Telegesis

![image](https://user-images.githubusercontent.com/64090632/153723595-4af0a2fc-5b41-40c5-9ec7-cb43cc9818f8.png)

**3)** В настройках порта указываем IP адрес шлюза и порт ser2net. 

* Путь к устройству: socket://192.168.1.40:5000
* Скорость порта: 115200
* Управление: software

![image](https://user-images.githubusercontent.com/64090632/153723625-78ca8d50-f05a-409f-b664-d3db258346fd.png)

**4)** Подтверждаем. Если будет ошибка, типа не удалось запустить, значит ваша служба ser2net кем-то занята. ser2net не может одновременно работать как с zigbee2mqtt и с ZHA. Если запущен аддон zigbee2mqtt и он смотрит на ser2net, значит аддон zigbee2mqtt нужно выключить, тогда вы сможете добавить ZHA


