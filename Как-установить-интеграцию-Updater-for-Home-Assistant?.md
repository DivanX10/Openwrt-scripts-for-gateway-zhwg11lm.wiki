Данная интеграция позволит загрузить отсутствующую интеграцию или обновлять установленные интеграции что указано в файлике updater.txt

Создаем в `configuration.yaml`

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