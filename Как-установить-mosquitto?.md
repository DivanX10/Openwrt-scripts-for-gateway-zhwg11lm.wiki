## Как установить и настроить mosquitto на OpenWRT? Зачем это нужно?

Установить пакет mosquitto через LuCI. Делаем как на скриншоте.

1. Обновить список пакетов
1. В поиске ввести mosquitto
1. Установить на выбор найденный пакет mosquitto
>   * mosquitto-nossl (без поддержки SSL)
>   * mosquitto-ssl (обеспечивает поддержку SSL для зашифрованных сетевых подключений и аутентификации. Требуется использовать сертификат). Подробнее про mosquitto-ssl читаем [здесь](https://mosquitto.org/man/mosquitto-tls-7.html)

![mosquitto](https://github.com/DivanX10/Openwrt-scripts-for-gateway-zhwg11lm/blob/main/image/install%20mosquitto%20red.jpg)