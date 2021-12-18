Смотрим [видеоинструкцию](https://youtu.be/QhVWqDHjWu8)

## Справочная информация

<details>
  <summary><b>Что делать, если шлюз зависает на umount: /mnt/.psplash: not mounted?</b></summary>
  

```
umount: /mnt/.psplash: not mounted
INIT: no more processes left in this runlevel
```
![not mounted](https://user-images.githubusercontent.com/64090632/146650397-bcf1c780-455f-4d13-a9c8-e5e6788dd416.jpg)



Перезагружаем шлюз, снова заходим в загрузчик

Заходим в загрузчик
```
setenv bootargs "${bootargs} single rw init=/bin/bash" && boot
```

Вводим эту команду и после перезагружаем шлюз, просто вынимаем из розетки
```
sed -i "s/#mxc0/mxc0/" /etc/inittab
```

Если успех, то после перезагрузки шлюза должна появиться строка запроса ввести логин

![root](https://user-images.githubusercontent.com/64090632/146650426-ee49cbee-d4ff-4fb6-af4a-de4cc62ac714.jpg)
  
</details>



