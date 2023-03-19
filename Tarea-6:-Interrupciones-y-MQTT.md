# Interrupciones

1. Video del monitor serie mostrando el conteo de veces que se ha presionado el botón, usando el programa "IntButton". Se tiene que ver que se está presionando el botón.

https://user-images.githubusercontent.com/76855650/226138906-eb313fad-59da-4884-99ae-b8611c29f5e4.mp4

2. ¿Qué ventaja tienen las interrupciones contra el polling? ¿Por qué es más adecuado usarlas  para leer un botón?
Las interrupciones dejan de hacer lo que estaban haciendo hasta acabar y luego siguen, mientras que el polling nos da una ventaja en que no importa que se este haciendo, sigue el programa una y otra vez. Para leer un boton es mas adecuado pues tarda menos tiempo en realizar la accion

3. Explicar qué es el rebote del botón (bouncig) y explicar sus técnicas de mitigación: Por software y por hardware.
Un botno al ser mecanico tiene fluctuaciones y no sube de manera uniforme, sino que oscila hasta establecerse
delay
medir la cantidad de tiempo que ha pasado desde una medicion a otra y saltarnos ese tiemp
un capacitor actua como un filtro pasa altas o pasa bajas
 
4.¿Cuál es la duración máxima default de una función que se invoca por interrupción en ESP32? ¿Se puede usar un Serial.println() dentro de un ISR?

5. Push del programa "IntButton"
![image](https://user-images.githubusercontent.com/76855650/226139519-2d42f2f7-5ba9-4333-a586-939e6e8f6c4c.png)


# MQTT
1. Captura con las pruebas de alcance del endpoint del servidor MQTT (Broker MQTT) de Amazon y explica cuál es el propósito de cada una.Las pruebas se hacen desde la terminal del sistema operativo: 
1) ping: nos sirve para que el servidor nos de una direccion IP
![image](https://user-images.githubusercontent.com/76855650/226144503-853dd28a-5b83-402f-891d-826d36ca3c72.png)

2) tracert(Windows): nos dice cuales son los servidores  y routers que hay entre mi consola y ese servidor
![image](https://user-images.githubusercontent.com/76855650/226149074-c9db6e28-e25a-4496-a30d-d3d0a0314f72.png)

3) telnet: te permite conocer el puerto del servidor
![image](https://user-images.githubusercontent.com/76855650/226149300-827306a7-ef65-413f-b7e9-e6756eb4936f.png)

2. Captura del objeto Axolote_{tu_nombre} en la consola de administración de IoT Core.
![image](https://user-images.githubusercontent.com/76855650/226149990-15e233cd-f32d-4ab3-9e1d-3ca2a56072a7.png)

3. Captura de la terminal serie donde se muestre que el ESP envía lecturas al servidor MQTT.

4. Captura del cliente de prueba de IoT Core leyendo los mensajes que llegan al servidor MQTT.

5. Video que muestre que se envía un mensaje desde el cliente de prueba hacia el tópico al que está suscrito el ESP. En la terminal serial debe verse que el ESP recibe el mensaje y lo despliega.
Push con el programa "aws_mqtt".
