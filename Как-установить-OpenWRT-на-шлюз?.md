Смотрим [видеоинструкцию](https://youtu.be/QhVWqDHjWu8)

## Справочная информация

Что делать, если шлюз зависает на этом этапе?
```
umount: /mnt/.psplash: not mounted
INIT: no more processes left in this runlevel
```

Перезагружаем шлюз, снова заходим в загрузчик

Заходим в загрузчик
```
setenv bootargs "${bootargs} single rw init=/bin/bash" && boot
```

Вводим эту команду и после перезагружаем шлюз, просто вынимаем из розетки
```
sed -i "s/#mxc0/mxc0/" /etc/inittab
```