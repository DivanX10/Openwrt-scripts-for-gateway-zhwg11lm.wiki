## Описание
Шлюз xiaomi\aqara не имеют часов реального времени, в тоже время шлюз Perenio имеет часы реального времени, что позволяет быть независимым от внешних серверов времени NTP. Отсутствие интернета лишает возможности шлюза xiaomi\aqara получать актуальное время от внешних серверов NTP. Правильное время очень важно для корректной работы Home Assistant на шлюзе. Если время будет некорректным, то автоматизация в Home Assistant будет работать неправильно.


## Настройка
**1)** Перейдем во вкладку "Синхронизация времени". Вкладка "Синхронизация времени" находится: Система => Система => Синхронизация времени.

![image](https://user-images.githubusercontent.com/64090632/156752312-253f6db6-7175-44f0-a6c1-278eb20eb03a.png)

**2)** Ставим галочку "Включить NTP-сервер" и нажимаем на "Применить"

![image](https://user-images.githubusercontent.com/64090632/156752604-c89cb9ff-32f1-4387-a098-90fdf92b5e86.png)

**3)** На шлюзе xiaomi\aqara, ставим пакет ntpdate (утилита синхронизации времени)

```
opkg update && opkg install ntpdate
```

**4)** На шлюзе xiaomi\aqara через консоль проверяем состояние синхронизации сервера NTP на шлюзе Perenio 

```
ntpdate -q ip адрес шлюза Perenio
```

Должны получить от Perenio ответ

![image](https://user-images.githubusercontent.com/64090632/156754566-7cda511c-d7a0-4267-81b1-5ed8a9f61192.png)

**5)** На шлюзе xiaomi\aqara во вкладке "Time Synchronization" добавляем IP адрес шлюза Perenio где запущен NTP сервер и нажимаем "Сохранить и применить".

![image](https://user-images.githubusercontent.com/64090632/156785649-eecd6333-7c81-4256-8c80-8ba48e82c1ee.png)



***


## Проверка работы синхронизации времени в локальной сети

**1)** Нам нужно запретить шлюзу получать актуальное время и есть два варианта заблокировать обновление времени. 

1. На роутере блокируем интернет для шлюза, чтобы время не могло просинхрониться
1. Удаляем адреса и оставляем только IP адрес шлюза Perenio

```
0.openwrt.pool.ntp.org
1.openwrt.pool.ntp.org
2.openwrt.pool.ntp.org
3.openwrt.pool.ntp.org
```

![image](https://user-images.githubusercontent.com/64090632/156789335-5e150e24-0ce3-4d75-95d6-0cf68bb3a274.png)

**2)** На шлюзе Perenio выключите сервер NTP, сняв галочку "Включить NTP-сервер". Это нужно для того, чтобы наш xiaomi\aqara не смог получить актуальное время и время после включения шлюза было не корректным. Если этого не сделать, то при включении шлюза подтянется актуальное время и мы не сможем проверить работает или нет локальная синхронизация времени.

![image](https://user-images.githubusercontent.com/64090632/156764723-3cc1f8fc-bbf1-47fa-a7eb-53a2c32350eb.png)

**3)** В консоли шлюза xiaomi\aqara введите команду ntpdate -q ip адрес шлюза Perenio, где мы должны получить сообщение, что наш локальный NTP сервер недоступен
 
![image](https://user-images.githubusercontent.com/64090632/156766287-9b38a9c1-01c5-454d-aad4-2e5fee291d5e.png)

**4)** Выключите шлюз xiaomi\aqara на несколько минут, чтобы время отставало на несколько минут

**5)** Включите шлюз xiaomi\aqara и смотрим во вкладе, время должно отставать на несколько минут

![image](https://user-images.githubusercontent.com/64090632/156767875-6a28b883-c6da-4b42-8091-847d0bb9e515.png)

**6)** На шлюзе Perenio включите сервер NTP, поставив галочку "Включить NTP-сервер"

![image](https://user-images.githubusercontent.com/64090632/156768928-3aad1dd3-d7ca-45de-afae-98b0f96efb7b.png)

**7)** В консоли шлюза xiaomi\aqara введите команду ntpdate -q ip адрес шлюза Perenio, где мы должны получить сообщение, что наш локальный NTP сервер доступен

![image](https://user-images.githubusercontent.com/64090632/156768536-05ad14f6-a582-407f-b9d3-1ccab6d3d77d.png)

**8)** На шлюзе xiaomi\aqara во вкладке "General Settings" нажимаем на "Sync with NTP-Server" и время должно синхронизироваться со шлюзом Perenio
![image](https://user-images.githubusercontent.com/64090632/156768642-deb9c855-54b9-4516-90e2-11de6a6659f3.png)


## Источники
* [OpenWrt NTP](https://openwrt.org/docs/guide-user/advanced/ntp_configuration)
* [OpenWrt NTP client / NTP server](https://openwrt.org/docs/guide-user/services/ntp/client-server)




