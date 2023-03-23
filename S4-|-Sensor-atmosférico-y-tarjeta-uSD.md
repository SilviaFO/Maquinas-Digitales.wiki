# Protocolo SPI e I2C

1. Foto de la conexión del sensor atmosférico

![image](https://user-images.githubusercontent.com/76855650/227342343-53a15951-7d05-463b-8b62-b2e5d3a27bfb.png)


2. Foto de la conexión del lector de tarjetas uSD.

![image](https://user-images.githubusercontent.com/76855650/227342384-45fa9607-524d-4aeb-beb7-9266507c60a6.png)

3. ¿Por qué es adecuada la decisión de usar el protocolo I2C  para comunicar al sensor atmosférico y el protocolo SPI para comunicar al lector de tarjetas uSD?
Como se menciono, el protocolo SPI es el mas rapido al enviar bits si se quiere una mayor rapidez en comunicar al lector de tarjetas uSD

# Sensor atmosférico

1. Captura del monitor serie mostrando la dirección del sensor atmosférico y explicar a alto nivel cómo funciona ese programa.. Se usa el ejemplo "Wire Scan".

![image](https://user-images.githubusercontent.com/76855650/227347616-f1be8fcb-e152-4abf-ae71-884d70ad04df.png)


2. Captura/Video del monitor serie y serial plotter con las lecturas de temperatura y presión. Los datos deben almacenarse en una variable llamada "payload", construida con la función "sprintf".

https://user-images.githubusercontent.com/76855650/227346882-2a7c5072-9edd-4e57-918a-9278c645eac3.mp4


3. El monitor serie debe mostrar los valores a dos columnas para que puedan interpretarse correctamente por el serial plotter.

![image](https://user-images.githubusercontent.com/76855650/227345356-5a756341-7e80-4cd3-aa3c-4b54e2270cf3.png)


4. Push con el del sketch "sensor_atmosférico" que haga lo del punto anterior.
![image](https://user-images.githubusercontent.com/76855650/227349141-d1c389ab-11fd-49bb-a0eb-ef0f07b2c875.png)


# Lector de tarjetas

1. Captura del resultado de la prueba con el programa "SD_Test", que muestre que el micro puede crear, leer y borrar objetos en la tarjeta uSD.

![image](https://user-images.githubusercontent.com/76855650/227350819-4826119c-3c46-4ac5-8e76-76fc3527a221.png)


2. Video con el micro encendiendo un LED cada que guarda una lectura en la tarjeta.

https://user-images.githubusercontent.com/76855650/227358276-16497cc5-7c4c-412c-b87d-d9c144badba9.mp4



3. Captura de la hoja en Excel/Google Sheets con los valores y gráficas individuales de las lecturas del sensor atmosférico y el LDR, las cuales se guardaron en la tarjeta SD en un archivo .csv.

![image](https://user-images.githubusercontent.com/76855650/227359744-05e4e125-814a-400c-82e5-cd35a7a426b8.png)


4. Push con el programa "data_logger_sd" que haga lo que se pide en los dos puntos anteriores.

![image](https://user-images.githubusercontent.com/76855650/227358033-88d19024-bb3c-4ca3-a631-87a7fe5a77b9.png)

