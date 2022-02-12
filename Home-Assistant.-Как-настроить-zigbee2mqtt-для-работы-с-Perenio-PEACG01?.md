В шлюзе Perenio PEACG01 мало памяти, всего 56 мб, а после установки OpenWRT на шлюз, свободной памяти остается менее 20 мб. Если собрать пакет zigbee2mqtt для Perenio PEACG01, то после установки, это съест все свободное место на шлюзе. Поэтому на шлюзе Perenio PEACG01 используется ser2net, что позволяет подключить к шлюзу ZHA и zigbee2mqtt. Шлюз подключить к роутеру c помощью LAN, это обеспечит надежное подключение и управление устройствами 

**1)** Ставим [аддон zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt). Добавляем в магазин URL для репозитория. 

```
https://github.com/zigbee2mqtt/hassio-zigbee2mqtt
```

**2)** Ставим аддон zigbee2mqtt

**3)** В конфигурации аддона указываем конфиг ниже. Так, где есть коммент "#указываем свое", укажите свои параметры. В строке `serial` мы указываем IP адрес шлюза Perenio PEACG01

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