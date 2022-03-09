**1)** Необходимо проверить параметры в файле wireless, возможно там выключен WiFi**

```
cat /etc/config/wireless
```

**2)** Если увидите такие параметры как ниже, где `option disabled '1'`, значит WiFi выключен и его необходимо включить, для этого нужно указать 0 - `option disabled '0'`

```
config wifi-device 'radio0'
        option type 'mac80211'
        option channel '11'
        option hwmode '11g'
        option path 'platform/ahb/18100000.wmac'
        option htmode 'HT20'
        option disabled '1'

config wifi-iface 'default_radio0'
        option device 'radio0'
        option network 'lan'
        option mode 'ap'
        option ssid 'OpenWrt'
        option encryption 'none'
``` 

**3)** Выполняем команды поочерёдно
```
uci set wireless.radio0.disabled='0'
uci commit wireless
wifi reload
```

**4)** Повторно проверяем параметры в файле wireless, где в строке option disabled должен стоять 0 - `option disabled '0'`

```
cat /etc/config/wireless
```

Выглядеть должно примерно так
```
config wifi-device 'radio0'
        option type 'mac80211'
        option channel '11'
        option hwmode '11g'
        option path 'platform/ahb/18100000.wmac'
        option htmode 'HT20'
        option disabled '0'

config wifi-iface 'default_radio0'
        option device 'radio0'
        option network 'lan'
        option mode 'ap'
        option ssid 'OpenWrt'
        option encryption 'none'
``` 

**5)** Ждем когда появится точка доступа OpenWRT