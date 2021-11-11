## Если установили zigbee2mqtt и веб страница zigbee2mqtt не открывается, то возможно проблема в следующем

* Не запущена служба zigbee2mqtt. Надо запустить службу, либо через консоль командой /etc/init.d/zigbee2mqtt/start, либо через LuCI System => Startup

* Прошивка с baudrate 115200, а в конфигурации zigbee2mqtt указан baudrate 1000000, необходимо в конфигурации zigbee2mqtt указать верный baudrate и перезапустить службу zigbee2mqtt

Просмотреть полный список команд /etc/init.d/zigbee2mqtt
