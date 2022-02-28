## Вступление

Допустим у вас на серверной машине установлен только один Home Assistant, а шлюзов Perenio несколько и хочется все эти шлюзы добавить в Home Assistant и чтобы все девайсы были в аддоне zigbee2mqtt, но ведь аддон zigbee2mqtt стоит один. Решение есть. Можно установить столько аддонов zigbee2mqtt, сколько нужно для каждого шлюза

## Инструкция

**1)** Для понимания смотрим видео от автора Alex Kvazis, как установить несколько аддонов zigbee2mqtt. Чтобы добавить еще один аддон zigbee2mqtt в магазин аддонов, то при добавлении аддона в репозитории в конце можно поставить слеш

```
https://github.com/zigbee2mqtt/hassio-zigbee2mqtt/
```

[![Как установить несколько аддонов zigbee2mqtt смотрим видео на канале Alex Kvazis](https://user-images.githubusercontent.com/64090632/155989776-bee7dcc3-bad7-476d-ad8b-8dbdf96835dd.jpg)](https://youtu.be/KBEaVZyvSgY?list=PLZvsB-7Kz3obh7F-dMS40Y378Jue7O9Si&t=615)



**2)** В конфигурации для каждого аддона zigbee2mqtt мы меняем только эти строки и меняем порт аддона zigbee2mqtt, все эти параметры не должны совпадать. Если в конфигурации аддона zigbee2mqtt параметры будут одинаковыми, то в логах будут ошибки и аддон zigbee2mqtt не будет работать

* data_path: /config/zigbee2mqtt/GateServerPerenio
* base_topic: zigbee2mqtt_gateserverperenio
* client_id: GateServerPerenio
* pan_id: 6754


## Ниже приведены мои примеры для двух аддонов zigbee2mqtt
<details>
  <summary><b>Конфигурация для первого аддона zigbee2mqtt</b></summary>

  
```
data_path: /config/zigbee2mqtt/GateServerPerenio
external_converters: []
devices: devices.yaml
groups: groups.yaml
homeassistant: true
permit_join: false
mqtt:
  base_topic: zigbee2mqtt_gateserverperenio
  server: mqtt://homeassistant:2525
  user: MQTT
  password: MQTT
  client_id: GateServerPerenio
  keepalive: 60
  version: 4
  reject_unauthorized: false
serial:
  port: tcp://192.168.1.21:5000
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
  
</details>

<details>
  <summary><b>Конфигурация для второго аддона zigbee2mqtt</b></summary>
  

```
data_path: /config/zigbee2mqtt/GateWardrobePerenio
external_converters: []
devices: devices.yaml
groups: groups.yaml
homeassistant: true
permit_join: false
mqtt:
  base_topic: zigbee2mqtt_gatewardrobeperenio
  server: mqtt://homeassistant:2525
  user: MQTT
  password: MQTT
  client_id: GateWardrobePerenio
  keepalive: 60
  version: 4
  reject_unauthorized: false
serial:
  port: tcp://192.168.1.21:5000
  adapter: ezsp
advanced:
  log_level: warn
  pan_id: 6505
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
  
</details>