# Interrupciones

1. Video del monitor serie mostrando el conteo de veces que se ha presionado el botón, usando el programa "IntButton". Se tiene que ver que se está presionando el botón.

https://user-images.githubusercontent.com/76855650/226138906-eb313fad-59da-4884-99ae-b8611c29f5e4.mp4

2. ¿Qué ventaja tienen las interrupciones contra el polling? ¿Por qué es más adecuado usarlas  para leer un botón?

Las interrupciones dejan en pausa los procesos que se estan haciendo hasta acabar, para despues seguir con lo que ya estaban. Mientras que el polling sigue el programa una y otra vez continuamente checando que no haya cambios y cuando detecta uno lo hace y regresa. En el caso de un boton que manda cambios al programa, las interrupciones serian un metodo más rapido de hacer este cambio pues puede que cunado en el polling se revise todo, no se haya oprimido el boton y tarde en verlo de nuevo siguiendo todo el proceso.

3. Explicar qué es el rebote del botón (bouncig) y explicar sus técnicas de mitigación: Por software y por hardware.

El bouncing es cuand un boton, al ser mecanico, tiene fluctuaciones y no sube de manera uniforme, sino que oscila hasta establecerse.
Por un lado, una de sus tecnicas de mitigacion es por software y hace referencia a que, en el mismo programa, cambias algo para que no tome en cuenta estas oscilaciones. Por ejemplo, puede ser desde un delay(), hasta medir la cantidad de tiempo que ha pasado desde una medicion a otra y saltarnos ese intervalo con millis().

Por el otro lado tenemos la mitigacion por hardware, que se refiere a que conectamos dispositivos externos que ayuden a estabilizarso. Por ejemplo, podemos tener un capacitor que actue como un filtro pasa altas o pasa bajas
 
4. ¿Cuál es la duración máxima default de una función que se invoca por interrupción en ESP32? ¿Se puede usar un Serial.println() dentro de un ISR?

Si esta entre los $230 ms$, la ESP32 ignorara la interrupción e inmediantamente ira atras a seguir con lo que ya hacia y no se puede usar porque al requerir que sean acciones muy rapidas, Serial.pritnln() no pertenece a ISR

Fuentes: https://lastminuteengineers.com/handling-esp32-gpio-interrupts-tutorial/#:~:text=If%20it%20is%20within%20250ms,to%20what%20it%20was%20doing. 

5. Push del programa "IntButton"
![image](https://user-images.githubusercontent.com/76855650/226139519-2d42f2f7-5ba9-4333-a586-939e6e8f6c4c.png)


# MQTT

1. Captura con las pruebas de alcance del endpoint del servidor MQTT (Broker MQTT) de Amazon y explica cuál es el propósito de cada una.Las pruebas se hacen desde la terminal del sistema operativo: 

- ping: nos sirve para que el servidor nos de una direccion IP
![image](https://user-images.githubusercontent.com/76855650/226144503-853dd28a-5b83-402f-891d-826d36ca3c72.png)

- tracert(Windows): nos dice cuales son los servidores  y routers que hay entre mi consola y ese servidor
![image](https://user-images.githubusercontent.com/76855650/226149074-c9db6e28-e25a-4496-a30d-d3d0a0314f72.png)

- telnet: te permite conocer el puerto del servidor
![image](https://user-images.githubusercontent.com/76855650/226149300-827306a7-ef65-413f-b7e9-e6756eb4936f.png)

2. Captura del objeto Axolote_{tu_nombre} en la consola de administración de IoT Core.
![image](https://user-images.githubusercontent.com/76855650/226149990-15e233cd-f32d-4ab3-9e1d-3ca2a56072a7.png)

3. Captura de la terminal serie donde se muestre que el ESP envía lecturas al servidor MQTT.
![image](https://user-images.githubusercontent.com/76855650/226152094-592e7e7d-d606-4955-8675-cf6ee7c8f8d0.png)

4. Captura del cliente de prueba de IoT Core leyendo los mensajes que llegan al servidor MQTT.
![image](https://user-images.githubusercontent.com/76855650/226152362-fb9d82bb-5b3e-40cb-9edb-14811695e584.png)

5. Video que muestre que se envía un mensaje desde el cliente de prueba hacia el tópico al que está suscrito el ESP. En la terminal serial debe verse que el ESP recibe el mensaje y lo despliega.
https://user-images.githubusercontent.com/76855650/226152805-89385124-7648-4908-b6f2-b33b0fcd0672.MOV

6. Push con el programa "aws_mqtt".
![image](https://user-images.githubusercontent.com/76855650/226155660-a4065b6b-8eac-4920-ba20-4150d73c7068.png)
