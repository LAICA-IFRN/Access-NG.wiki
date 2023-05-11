# Base de conhecimento
Coloque aqui as coisas que vc precisou para descobrir algo

## Desenvolvimento
### Windows + WSL
* Compartilhar a seria para VcCode: https://learn.microsoft.com/pt-br/windows/wsl/connect-usb

## ESP8266
Coisas referentes ao ESP8266

### Mostrando o MAC
```
#include <ESP8266WiFi.h>

void setup(){

   Serial.begin(115200);
   delay(500);

   Serial.println();
   Serial.print("MAC: ");
   Serial.println(WiFi.macAddress());

}

void loop(){}
```


## ESP32