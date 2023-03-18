# Json Parser y SPIFFS

1. Captura de la prueba exitosa del sistema de archivos SPIFFS.
![image](https://user-images.githubusercontent.com/76855650/226047117-15b68109-a177-4d3d-aabc-5046d1d9f6c2.png)

2. ¿Para qué queremos un sistema de archivos como SPIFFS? Da un ejemplo de uso.
Para poder escribir y crear archivos que se guarden en la memoria RAM de la ESP32. Por ejemplo, podemos guardar archivos html o CSS

3. Captura de la extensión "ESP32 Sketch Data upload" instalada en Arduino IDE V1
![image](https://user-images.githubusercontent.com/76855650/226047976-af39b4ec-d897-4239-87de-a137fd8abc12.png)


4. ¿Por qué no podemos instalar Sketch Data Upload en Arduino IDE V2?
Porque al ser una nueva version, no lo tiene actualizado

5. Captura de las lecturas de los sensores imprimiéndose en el monitor serie con formato json, usando el programa "json_serializer"
![image](https://user-images.githubusercontent.com/76855650/226074858-f3136192-76dc-46c7-9190-c132bca2b738.png)


6. Push con el programa "json_serializer", el cual serialice las lecturas de los sensores en formato json y los imprima en el monitor serie.

![image](https://user-images.githubusercontent.com/76855650/226075515-81786bca-d7a3-4a7d-a20e-96c4d2e00d76.png)


# Modulo RF

1. Video en donde se vea que el celular envíe y reciba caracteres desde y hacia el ESP, usando el programa de ejemplo de Bluetooth que usamos en clase. Se tiene que ver simultáneamente el uso de la app "Terminal Bluetooth" y el monitor serial de Arduino.

https://user-images.githubusercontent.com/76855650/226075547-eb40af16-3045-4e03-9f6b-588829042cb4.mp4


2. Captura de pantalla de la recepción de lecturas de los sensores en la Terminal Bluetooth del celular.
![image](https://user-images.githubusercontent.com/76855650/226068148-f2daf6ea-b9c9-4562-9421-7736197f176c.png)

3. Captura de la conexión al WiFi local con ESP32. Debe mostrarse el SSID y la IP asignada al ESP.
![image](https://user-images.githubusercontent.com/76855650/226070416-a89982fc-9d2d-440f-907c-964a456fa066.png)

4. Captura de la prueba de Ping al ESP32 desde la terminal de la PC.
![image](https://user-images.githubusercontent.com/76855650/226070643-93c140a9-fd4d-4641-b923-17b9968acea4.png)

5. Captura del archivo "Credentials.h"
![image](https://user-images.githubusercontent.com/76855650/226073976-81d82be7-0287-4ef2-9df0-8e9c5394f09e.png)

6. ¿Podemos usar simultáneamente WiFi y Bluetooth con ESP32?
No, porque solo tiene un modulo de comunicacion serial

7. ¿Por qué creamos Credentials.h?
Para que no harcodear mis credeciales y contraseñas, es mejor guardarlo en una carpeta que este en nuestro disco local o tu computadora

8. Push con los programas "Bluetooth_logger" y "Conexion_WiFi". Advertencia: Si hay claves hardcodeadas, hay tabla.
![image](https://user-images.githubusercontent.com/76855650/226076191-26649b16-6603-4843-bf67-64d40fc793c5.png)
![image](https://user-images.githubusercontent.com/76855650/226076307-921349ad-d652-4474-ac44-b734ca1c1f14.png)


