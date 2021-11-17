1) Установить пакет `hass-configurator` через консоль и перезагрузить шлюз. В LuCI должна появиться служба hass-configurator
```
pip install hass-configurator
```

2) Скопировать в папку `components` интеграцию `panel_iframe`. Если не знаете как это сделать, то читаем [Как установить недостающий компонент для интеграции Home Assistant?](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/wiki/Как-установить-недостающий-компонент-для-интеграции-Home-Assistant%3F)

3) В configuration.yaml добавить

```
panel_iframe:
  configurator:
    title: Configurator
    icon: mdi:square-edit-outline
    url: http://ip:3218 # указываем IP адрес своего Home Assistant
```

4) Перезагружаем Home Assistant



## Источники
* [HASS Configurator](https://github.com/danielperna84/hass-configurator)
* [HASS Configurator WiKi](https://github.com/danielperna84/hass-configurator/wiki/Installation)
