Данная интеграция позволит загрузить отсутствующую интеграцию или обновлять установленные интеграции что указано в файлике updater.txt

1) Создаем в `configuration.yaml` или, если у вас настроен packages, то просто закидываем в packages. Про удобную конфигурацию читаем [здесь](https://sprut.ai/client/blog/3180)

```
switch:
  - platform: command_line
    switches:
      updater:
        friendly_name: Updater
        command_on: python /etc/homeassistant/updater.py update
        command_off: python /etc/homeassistant/updater.py
        command_state: |
          python -B -c "exec('''try: import updater\nexcept ModuleNotFoundError: from urllib.request import urlretrieve; urlretrieve('https://raw.github.com/AlexxIT/Updater/master/updater.py', '/etc/homeassistant/updater.py'); import updater'''); updater.run(interval=3600)"
        command_timeout: 1800
```

2) Файлик updater.txt создать вручную и закинуть в /etc/homeassistant/
3) В файлик добавляем ссылки на интеграции, которые желаем загрузить в папку `custom_components` или обновить установленные интеграции в папке `custom_components`

Пример файлика updater.txt
```
https://github.com/AlexxIT/YandexStation
https://github.com/dmitry-k/yandex_smart_home (пока данная интеграция не загружается)
https://github.com/ollo69/ha-smartthinq-sensors
https://github.com/dext0r/ha-yandex-station-intents
```

4) Перезагружаем Home Assistant
5) Выводим в lovelace выключатель и включаем его
6) Если все сделано правильно, то в папке `custom_components` должны появиться интеграции, которые мы указали в файлике `updater.txt` и в /etc/homeassistant/ появятся два файлика
> * updater.json
> * updater.py

## Источники
* [Интеграция Updater](https://github.com/AlexxIT/Updater)
* [Удобная настройка (конфигурация) Home Assistant](https://sprut.ai/client/blog/3180)