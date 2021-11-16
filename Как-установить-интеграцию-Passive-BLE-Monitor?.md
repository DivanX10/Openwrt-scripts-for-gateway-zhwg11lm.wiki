### Интеграция [Passive BLE Monitor](https://github.com/custom-components/ble_monitor) будет работать только на шлюзе Xiaomi DGNWG05LM!

***

**Как установить интеграцию [Passive BLE Monitor](https://github.com/custom-components/ble_monitor)?**

1) Остановить службу Home Assistant через System => Startup

2) Ставим пакеты через LuCI
 * python3-base
 * python3-light

3) Скачать [Passive BLE Monitor](https://github.com/custom-components/ble_monitor) и скопировать в custom_components
4) Открыть manifest.json. Файл manifest.json находится в /custom-components/ble_monitor
5) В manifest.json удалить строку pycryptodomex>=3.11.0, должно получиться вот так

```
{
  "domain": "ble_monitor",
  "name": "Passive BLE monitor",
  "config_flow": true,
  "documentation": "https://github.com/custom-components/ble_monitor",
  "issue_tracker": "https://github.com/custom-components/ble_monitor/issues",
  "requirements": [
    "janus>=0.6.2",
    "aioblescan>=0.2.9"
  ],
  "dependencies": [],
  "codeowners": ["@Ernst79", "@Magalex2x14", "@Thrilleratplay"],
  "version": "5.9.1",
  "iot_class": "local_polling"
}
```
6) В configuration.yaml (Home Assistant) добавить строчку ble_monitor:
7) Через консоль ставим пакеты
```
pip install janus==0.6.2 aioblescan==0.2.9
```
8) Проверяем версии установленных пакетов. Версии пакетов должны совпадать, как указано в manifest.json
```
pip show janus aioblescan
```
* janus==0.6.2 
* aioblescan==0.2.9

9) Перезагружаем шлюз командой
```
reboot
```
10) Ждем загрузки Home Assistant и заходим в интеграции, там должна появиться интеграция Passive BLE Monitor

## Литература
[Passive BLE Monitor integration](https://custom-components.github.io/ble_monitor/)



