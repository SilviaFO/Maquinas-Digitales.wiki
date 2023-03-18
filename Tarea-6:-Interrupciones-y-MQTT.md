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
