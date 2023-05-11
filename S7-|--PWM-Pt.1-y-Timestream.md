# PWM

1. Video en el que se controle el brillo del LED con el potenciómetro.


2. Video en el que se controle el brillo del LED con el fotoresistor.


3. Emitir una señal PWM suena complejo. ¿Por qué simplemente no variamos el voltaje de entrada de un LED para controlar su brillo?

Porque el PWM nos sirve ver como es la velocidad del motor pues si esto no sucede no se podria controlar y solo dependeria de la corriente que se le aplique al motor, siendo que tambien es una señal mas rapida a diferencia de variar el voltaje, sirve mucho para robótica

4. Explicar los siguientes conceptos y señalarlos en un esquema:
 
a) Ciclo de trabajo

Hace referencia a la relacion en procentaje que hay del tiempo entre que recibe la señal (un pulso o encendido) y cuando no la esta recibiendo (apagado)

b) Frecuencia de PWM.

Se refiere a la cantidad de pulsos o señales que hay en un segundo


5. Hace unas semanas utilizamos la función analogRead(), la cual convierte las señales analógicas en digitales. Responder: ¿Por qué analogWrite() no hace la operación inversa de analogRead() y en su lugar emite una señal PWM? ¿Cuál es la función opuesta a analogRead(), es decir, la que ocupa el DAC del microcontrolador para emitir señales analógicas? Apóyate en la documentación de Arduino y ESP32 Arduino core.

La funcion analogWrite() es para pines analogicos de salida, lo que hace que se mande pulsos que es la señal PWM, mientras que analogRead(), para los pines analogicos de entrada, se encarga de leer y convertir voltaje. La funcion opuesta mas bien seria digitalRead() que es para los pines digitales de entrada pues el DAC los transforma y emite señales analogicas.


(Opcional) ¿Cuál es la frecuencia de la señal PWM que emite analogWrite()?¿Ves alguna potencial desventaja en que analogWrite() no tenga una opción para modificar la frecuencia de PWM o la resolución del ciclo de trabajo?
Push con el programa "led_pwm"


# Timestream

1. Captura de la tabla "Axolote_{tu_nombre}" en Timestream.
<img width="915" alt="image" src="https://github.com/SilviaFO/Maquinas-Digitales/assets/76855650/7d3b5097-b451-4ef2-8931-102fe690c6cf">

2. Captura de la regla de redireccionamiento  de mensajes MQTT "Axolote{tu_nombre}" en la consola de administración de AWS.


3. Explicar la función de los elementos de las declaraciones SQL: 

a) SELECT 

b)FROM 

c) WHERE.


4. ¿Qué función tiene el "Rol" que se asocia a la regla de redireccionamiento?


5. Previsualización de los datos meteorológicos en tu tabla de Timestream.


6. Explicar brevemente qué es Timestream y menciona dos características que la distingan de otras bases de datos. ¿Para qué otros aplicaciones se sugiere?


7.Captura que pruebe que ya tienes una cuenta en Grafana.