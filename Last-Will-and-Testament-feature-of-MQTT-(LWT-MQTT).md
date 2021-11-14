## Вступление
Last Will and Testament feature of MQTT, что в переводе "Последняя воля и завещание". Для чего это нужно? Данная функция нужна для уведомления других клиентов о том, что клиент отключен. Причина может быть любая: выключен MQTT брокер, девайс отвалился от сети, у шлюза отвалился WiFi. Благодаря такой функции LWT вы можете знать текущее состояние устройства или MQTT брокера.




## Практическое пособие

Опытным путем выявлено, что MQTT мост может передавать актуальные статусы offline\online `(zigbee2mqtt/bridge/state = offline\online)` только в том случае, если шлюз включен, а также может передавать актуальные статусы девайсов `(zigbee2mqtt/FRIENDLY_NAME/availability = offline\online)`, когда шлюз работает и MQTT брокер запущен.

Если шлюз будет обесточен, то MQTT мост не сможет передать актуальный статус offline\online `(zigbee2mqtt/bridge/state = offline\online)`, а также не передаст текущий статус девайсов `(zigbee2mqtt/FRIENDLY_NAME/availability = offline\online)`

В таком случае есть специальная служебная информация `(SYS/broker/connection/#)`, которая следит за состоянием соединения. Если значение темы равно 1, соединение активно, если 0, то оно неактивно.

Если у вас есть платформа умного дома и вам важно отслеживать состояние MQTT брокера на шлюзе, то можно создать сенсор, который будет отслеживать состояние подключения к MQTT брокера.

В моем варианте выступает Home Assistant, где я буду использовать два сенсора: RestFull и mqtt сенсор `(SYS/broker/connection/#)`. Зачем два сенсора? Все дело в том, что если на шлюзе MQTT брокер будет выключен, то статусы MQTT моста offline\online `(zigbee2mqtt/bridge/state = offline\online)` прилетят на второй MQTT и Home Assistant отобразит, что девайсы не доступны, но если шлюз полностью обесточен, то статусы MQTT моста offline\online `(zigbee2mqtt/bridge/state = offline\online)` не прилетят на второй MQTT брокер и второй MQTT брокер не будет знать, что первый MQTT брокер (шлюз) выключены, он покажет статус online. Чтобы решить данную проблему, необходимо задействовать RestFull, который будет следить за состоянием любого сенсора и который выберем мы для отслеживания. Если SYS/broker/connection = 0 и RestFull сенсор будет недоступным, то сработает автоматизация, которая пошлет топик zigbee2mqtt/bridge/state = offline, тогда Home Assistant отобразит, что девайсы не доступны  





## Литература
* [Mosquitto](https://mosquitto.org/man/mosquitto-8.html)
* [Last Will and Testament - MQTT](https://www.hivemq.com/blog/mqtt-essentials-part-9-last-will-and-testament/)
* [Mosquitto MQTT Bridge -Usage and Configuration](http://www.steves-internet-guide.com/mosquitto-bridge-configuration/)
* [RESTful Sensor](https://www.home-assistant.io/integrations/sensor.rest)
* [Резервируем серверы Home Assistant](https://zen.yandex.ru/media/id/5f5bea45267c75477b342dab/rezerviruem-servery-home-assistant-6037f38bd4391d5d927ee7d5)



