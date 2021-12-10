**1)** Скачать нужную прошивку

* Если планируете прошить чип zigbee для использования zigbee2mqtt, то скачиваем прошивку [здесь](https://github.com/openlumi/JN-ZigbeeNodeControlBridge-firmware/releases)

* Если планируете прошить чип zigbee для использования ZHA, то скачиваем прошивку [здесь](https://github.com/openlumi/ZiGate/releases)

Обратите внимание на именование прошивок, где

* **f0dd** - версия прошивки
* **JN5168\JN5169** - версия чипа zigbee
* **COORDINATOR** - работа шлюза в режиме координатора
* **115200\1000000** - скорость передачи в бодах (baudrate)

**Например разберем прошивку ZigbeeNodeControlBridge_f0dd_JN5168_COORDINATOR_1000000.bin**
Прошивка версии f0dd для чипа с версией JN5168. Шлюз будет работать в режиме координатора. Скорость передачи 1000000

**Например разберем прошивку ZigbeeNodeControlBridge_f0dd_JN5169_COORDINATOR_115200.bin**
Прошивка версии f0dd для чипа с версией JN5169. Шлюз будет работать в режиме координатора. Скорость передачи 115200

**Например разберем прошивку ZigbeeNodeControlBridge_f0dd_JN5169_COORDINATOR_1000000_DEBUG_LOG.bin**
Прошивка версии f0dd для чипа с версией JN5169. Шлюз будет работать в режиме координатора. Скорость передачи 1000000. Ведет журналирование отладочной информации


***

**2)** Открываем в LuCI страницу Zigbee Tools. System => Zigbee Tools

Порядок действии перед прошивкой чипа Zigbee:
* Остановить службу zigbee2mqtt (если служба zigbee2mqtt запущена, то запущенная служба zigbee2mqtt не даст перепрошить чип zigbee )
* Стереть данные чипа Zigbee, нажимаем на ErasePDM
* Выбрать нужный baudrate для прошивки
* Загрузить прошивку


![image](https://user-images.githubusercontent.com/64090632/145588430-f65c3ff8-66db-4090-81e6-6b8efbb4330e.png)


***
### Примеры команд
**Просмотреть полный список команд**
```
/etc/init.d/zigbee2mqtt
```
**Остановить службу zigbee2mqtt**
```
/etc/init.d/zigbee2mqtt stop
```
**Запустить службу zigbee2mqtt**
```
/etc/init.d/zigbee2mqtt start
```

**Перезагрузить службу zigbee2mqtt**
```
/etc/init.d/zigbee2mqtt restart
```
