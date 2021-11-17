## Описание
HASS-конфигуратор - это небольшое веб-приложение (вы получаете к нему доступ через веб-браузер), которое предоставляет файловую систему-браузер и текстовый редактор для изменения файлов на компьютере, на котором запущен конфигуратор. Он был создан для того, чтобы упростить настройку домашнего помощника. Он оснащен редактором Ace, который поддерживает подсветку синтаксиса для различных языков кода/разметки. Файлы YAML (язык по умолчанию для файлов конфигурации Home Assistant) будут автоматически проверены на наличие синтаксических ошибок при редактировании.

ВАЖНО: Конфигуратор извлекает библиотеки JavaScript, CSS и шрифты из CDNS. Следовательно, он не работает, когда ваше клиентское устройство находится в автономном режиме. И он доступен только для Python 3.


## Установка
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

## Справочник
**Не открывается HASS Configurator, ошибка "Не удается получить доступ к сайту"**

> Возможно не запущена служба `hass-configurator`. Запустить службу `hass-configurator`



## Источники
* [HASS Configurator](https://github.com/danielperna84/hass-configurator)
* [HASS Configurator WiKi](https://github.com/danielperna84/hass-configurator/wiki/Installation)
