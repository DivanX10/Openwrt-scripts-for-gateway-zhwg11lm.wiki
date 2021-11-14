## Как установить и настроить mosquitto на OpenWRT? Зачем это нужно?

Установить пакет mosquitto через LuCI. Делаем как на скриншоте.

1. Обновить список пакетов
1. В поиске ввести mosquitto
1. Установить на выбор найденный пакет mosquitto
>   * mosquitto-nossl (без поддержки SSL)
>   * mosquitto-ssl (обеспечивает поддержку SSL для зашифрованных сетевых подключений и аутентификации. Требуется использовать сертификат). Подробнее про mosquitto-ssl читаем [здесь](https://mosquitto.org/man/mosquitto-tls-7.html)

![mosquitto](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/install%20mosquitto%20red.jpg)

После установки mosquitto, в папке /etc появится папка mosquitto, где есть конфигурационный файлик mosquitto.conf. 

По умолчанию доступ к MQTT будет закрыт из соображении безопасности. Вот что пишется в [официальной документации](https://mosquitto.org/documentation/authentication-methods/)
> В Mosquito 2.0 и выше теперь нужно настраивать параметры аутентификации, прежде чем клиенты смогут подключиться. В более ранних версиях по умолчанию клиентам разрешалось подключаться без проверки подлинности.

Чтобы получить доступ к MQTT, необходимо добавить две строчки. Добавить можно в самом верху. 
```
listener 1883
allow_anonymous true
```

