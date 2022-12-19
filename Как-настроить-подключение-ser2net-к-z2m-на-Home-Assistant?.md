1) Обновляем список пакетов
![image](https://user-images.githubusercontent.com/64090632/208482509-33d8366d-c623-42b5-9322-bc49bd8fa196.png)

2) Ставим сперва пакет ser2net, а после luci-app-ser2net
![image](https://user-images.githubusercontent.com/64090632/208482869-20699b52-9a44-4c58-bd14-ae3006b31b71.png)

3) Перезаходим в LuCI, нажимаем на Services => ser2net
![image](https://user-images.githubusercontent.com/64090632/208483240-f7ac3135-a5fb-481b-8b11-b9ae4b45a041.png)

4) В настройках ser2net во вкладке Setting выставляем как на скриншоте 
![image](https://user-images.githubusercontent.com/64090632/208483562-4ef6f15f-bb59-498a-863a-7e45a1f88743.png)

5) В настройках ser2net во вкладке Proxies удаляем все дублирующиеся настройки путем нажатия на Delete и оставляем только это, см. скриншот. Настройки выставляем как на скриншоте
![image](https://user-images.githubusercontent.com/64090632/208484410-c286425e-d58e-47a8-8738-8dfc84255cbb.png)

6) Сохраняем и применяем настройки

7) В Home Assistant открываем настройки аддона zigbee2mqtt и прописываем следующее




