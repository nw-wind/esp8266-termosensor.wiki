1. Иди на сайт https://nodemcu-build.com/index.php
1. Выбирай DS18B20, DHT, BIT, HTTP, NET, GPIO, END USER SETUP, TIMER, WIFI.
1. Получив прошивку заливай командой 
`esptool.py --port <serial-port-of-ESP8266> write_flash -fm qio 0x00000 <nodemcu-firmware>.bin`