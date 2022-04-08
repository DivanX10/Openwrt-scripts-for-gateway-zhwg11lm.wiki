В шлюзе Perenio PEACG01 мало памяти, всего 56 мб, а после установки OpenWRT на шлюз, свободной памяти остается менее 20 мб. Если собрать пакет zigbee2mqtt для Perenio PEACG01, то после установки, это съест все свободное место на шлюзе. Поэтому на шлюзе Perenio PEACG01 используется ser2net, что позволяет подключить к шлюзу ZHA и zigbee2mqtt. Шлюз подключить к роутеру c помощью LAN, это обеспечит надежное подключение и управление устройствами 

**1)** Ставим [аддон zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt). Добавляем в магазин URL для репозитория. 

```
https://github.com/zigbee2mqtt/hassio-zigbee2mqtt
```


***


**2)** В конфигурации аддона указываем конфиг ниже. Там, где есть коммент "#указываем свое", укажите свои параметры. В строке `serial` мы указываем IP адрес шлюза Perenio PEACG01 и порт 5000.

> Важно! Для работы аддона zigbee2mqtt с ser2net, нужно указывать baudrate 115200, но так как в аддоне zigbee2mqtt по умолчанию используется baudrate 115200, то можно это не указывать, но вы можете указать его принудительно в настройках веб интерфейса zigbee2mqtt: Настройки => Последовательный порт => Baudrate


<details>
  <summary><b>1) Конфиг актуален до версии аддона zigbee2mqtt 1.25.0-1</b></summary>
  

```
data_path: /config/zigbee2mqtt
external_converters: []
devices: devices.yaml
groups: groups.yaml
homeassistant: true
permit_join: false
mqtt:
  base_topic: zigbee2mqtt_gateperenio #указываем свое
  server: mqtt://homeassistant:1883 #указываем свое
  user: MQTT #указываем свое
  password: MQTT #указываем свое
  client_id: GatePerenio #указываем свое
  keepalive: 60
  version: 4
  reject_unauthorized: false
serial:
  port: tcp://192.168.1.20:5000 #указываем свое
  adapter: ezsp
advanced:
  log_level: warn
  pan_id: 6754
  channel: 11
  network_key:
    - 1
    - 3
    - 5
    - 7
    - 9
    - 11
    - 13
    - 15
    - 0
    - 2
    - 4
    - 6
    - 8
    - 10
    - 12
    - 13
  availability_blocklist: []
  availability_passlist: []
  last_seen: ISO_8601_local
device_options: {}
blocklist: []
passlist: []
queue: {}
frontend:
  port: 8099
experimental: {}
availability: false
socat:
  enabled: false
  master: pty,raw,echo=0,link=/tmp/ttyZ2M,mode=777
  slave: tcp-listen:8485,keepalive,nodelay,reuseaddr,keepidle=1,keepintvl=1,keepcnt=5
  options: '-d -d'
  log: false

``` 
  
</details>

<details>
  <summary><b>2) Начиная с версии аддона zigbee2mqtt 1.25.0-1 конфиг изменился</b></summary>

В аддоне zigbee2mqtt 1.25.0-1 версии упросили конфиг. Теперь конфиг выглядит вот так. Если у вас остался старый конфиг, то справа, где 3 точки, нажмите на Настройки по умолчанию, а после добавьте mqtt и serial
```
data_path: /config/zigbee2mqtt
socat:
  enabled: false
  master: pty,raw,echo=0,link=/tmp/ttyZ2M,mode=777
  slave: tcp-listen:8485,keepalive,nodelay,reuseaddr,keepidle=1,keepintvl=1,keepcnt=5
  options: '-d -d'
  log: false
mqtt:
  server: mqtt://homeassistant:1883
  user: логин
  password: пароль
serial:
  port: tcp://IP шлюза:5000
  adapter: ezsp
```  
</details>


**Для понимания, где взяли порт 5000? В службе ser2net указан порт 5000**

![image](https://user-images.githubusercontent.com/64090632/153722980-9173d9fb-5e5d-4e47-8d2a-d0f867638a99.png)


***


**3)** Запускаем аддон zigbee2mqtt и заглядываем в журнал. Там должно быть как  ниже, где не будет никаких ошибок и должна открыться веб-страница zigbee2mqtt. Если есть ошибки, значит анализируем проблему, возможно неверно указали IP адрес шлюза или порт? или неправильно настроили доступ к MQTT или служба ser2net кем-то занята. Ser2net не может одновременно работать как с zigbee2mqtt и с ZHA. Если запущена интеграция ZHA и она смотрит на ser2net, значит интеграцию ZHA нужно деактивировать, тогда вы сможете запустить аддон zigbee2mqtt


```
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] socat.sh: executing... 
[18:57:10] INFO: Socat not enabled, marking service as down
[cont-init.d] socat.sh: exited 0.
[cont-init.d] zigbee2mqtt.sh: executing... 
[18:57:10] INFO: MQTT available, fetching server detail ...
[18:57:10] INFO: Previous config file found, checking backup
[18:57:10] INFO: Creating backup config in '/config/zigbee2mqtt/.configuration.yaml.bk'
[18:57:10] INFO: Adjusting Zigbee2mqtt core yaml config with add-on quirks ...
[cont-init.d] zigbee2mqtt.sh: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
[18:57:11] INFO: Handing over control to Zigbee2mqtt Core ...
> zigbee2mqtt@1.23.0 start
> node index.js
```

**Веб страница zigbee2mqtt**

![image](https://user-images.githubusercontent.com/64090632/153723334-f3d24d74-0d75-4ebb-aae3-99c151034b64.png)