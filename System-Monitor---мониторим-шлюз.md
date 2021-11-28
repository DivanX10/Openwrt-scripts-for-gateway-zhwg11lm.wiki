С помощью интеграции System Monitor мы можем мониторить шлюз, знать его текущее состояние, нагрузку на процессор, свободный объем памяти, сколько места осталось на шлюзе и т.д. более подробнее читаем про интеграцию System Monitor [здесь](https://www.home-assistant.io/integrations/systemmonitor/)

![System Monitor](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/system%20monitor.JPG)

Для работы данной интеграции необходимо установить пакет `python3-psutil`. Данный пакет ставим через LuCI

![python3-psutil](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/install%20python3-psutil.jpg)

Находим в папке components интеграцию `systemmonitor` и копируем в /usr/lib/python3.9/site-packages/homeassistant-2021.11.2-py3.9.egg/homeassistant/components, где homeassistant-2021.11.2-py3.9.egg это версия вашего Home Assistant

Более подробнее читаем статью [Как установить недостающий компонент для интеграции Home Assistant?](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/wiki/Как-установить-недостающий-компонент-для-интеграции-Home-Assistant%3F)


В `configuration.yaml` /etc/homeassistant/configuration.yaml добавляем строки
```
# Отображение системных данных: загрузка процессора, занято место на диске, свободно ОЗУ, последняя загрузка.
sensor:
  - platform: systemmonitor
    resources:
      - type: disk_use_percent
        arg: /
      - type: disk_free
        arg: /
      - type: memory_free
      - type: memory_use_percent
      - type: processor_use
      - type: last_boot     
      - type: ipv4_address
        arg: wlan0
      - type: load_1m
```