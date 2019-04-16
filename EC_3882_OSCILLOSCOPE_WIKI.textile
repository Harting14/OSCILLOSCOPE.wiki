Universidad Simón Bolívar
Departamento de Electrónica y Circuitos
Profesor: Novel Certad
Asignatura: Laboratorio de Proyectos II
Código: EC-3882               
Trimestre: Enero - Marzo 2019

SISTEMA DE ADQUISICIÓN DE DATOS BASADO EN MICROCONTROLADOR DEMOQE

Integrantes del grupo:
Fulvio D’Adazzio         Carnet: 07-40794
Harold Harting           Carnet: 14-10477
Sección: 1               Grupo: 1

INTRODUCCIÓN

ACONDICIONAMIENTO

MICROCONTROLADOR

Software de la Interfaz con AppDesigner en MATLAB R2017

Se decidió emplear el entorno de desarrollo de aplicaciones de AppDesigner, con el objetivo de crear una interfaz que cumpla con las funciones básicas de un osciloscopio, capaz de manejar 4 canales diferentes: 2 análogicos y 2 digitales, observar dichas señales y realizar ajustes de sus amplitudes y en el eje de tiempo para realizar mediciones de las mismas.

En primer lugar, se procedió a diseñar una primera versión demostrativa de la interfaz con AppDesigner. Se realizó la aplicación OSCILLOSCOPE_DEMO, la cual posee un display, perillas de amplitud y de eje frecuencial y botones de activación para cada canal, logrando así cierta semejanza deseada con respecto a un osciloscopio real. Se investigó acerca de cómo graficar con animaciones en tiempo real en MATLAB y, utilizando el comando AnimatedLine dentro de la interfaz, se graficaron 4 señales (seno, coseno y 2 señales cuadradas) acomodándolas de manera similar a cómo se vería en un osciloscopio convencional.



Figura 1: Osciloscopio versión ‘demo’ con señales para 4 canales.

Esta primera versión ya cuenta con las siguientes características:

•Botón de enable: inicialización de variables y de gráficas de los 4 canales.
•Botones de activación de canales: muestran en pantalla la señal correspondiente de cada canal.
•Botones de desactivación de canales: remueven de la pantalla el canal seleccionado.
•Perillas (knobs) de amplitud: encargados de controlar la amplitud de cada señal de los canales.
•Perilla (knob) de eje: gradúa la frecuencia de las señales que se grafican.

Tomando como referencia esta versión, se procedió a desarrollar la interfaz de interés la cual tiene que ser capaz de recibir por puerto serial los datos del microcontrolador para graficar en pantalla y poder observar los 2 canales analógicos junto con los 2 canales digitales.

En esta instancia, es necesario implementar las funcionalidades para lograr los siguientes objetivos: 

•Realizar la lectura del puerto serial proveniente del microcontrolador a la PC.
•Realizar la decodificación de datos provenientes del caudal de bits recibidos por el puerto, de manera de asignarles a 4 variables los datos correspondientes de cada canal y mostrarlos de manera adecuada en la interfaz.
•Realizar los ajustes en los valores de las perillas de amplitud y eje temporal de manera que se adecuen a los valores reales de las señales y poder realizar mediciones en la interfaz.

La lectura del puerto serial se incluyó de la siguiente manera:





Donde 115200 es el mismo BaudRate del microcontrolador y el tamaño del buffer puede ser cualquiera mientras que logre abarcar la trama de bits que son enviados por el puerto a la frecuencia de muestreo 2kHz, esto es (2000/60)*4=133.33 (como mínimo).











La decodificación de la trama se realizó de la siguiente manera:
 
Se lee del puerto “s” los bits que son recibidos. App.x representa la cantidad de datos a leer, en este caso la variable vale 364: 90*4 = 360. (se escogió 90 datos por cada uno de los 4 canales y +4 para tener holgura de un bit en cada canal).

Se empieza a leer cuando se encuentren dos “0” seguidos. Para cada canal analógico se realizar operaciones de AND para extraer los bits correspondientes a cada uno y se asignan en orden a las variables temporales MSB1, LSB1, MSB2, LSB2. Luego se suman y se asignan a las variables a graficar. (En el caso de los canales digitales se asignan directamente a las variables a graficar el resultado de las operaciones). 

Finalmente, para los ajustes en las perillas, se realizaron cambios debido a que en la versión demo no se tuvo en consideración los conceptos de voltios por división y segundos por división manejados por los osciloscopios convencionales. Primeramente, se adecuaron las perillas de amplitud a 0.5 1 y 2 voltios por división respectivamente debido a la simplicidad de los valores al momento de realizar mediciones en el display. 

Luego se procedió a realizar los ajustes de la perilla del eje temporal. Para esto se estableció como base 5ms por división, y se modifica la variable App.Fs encargada se suma al contador que lleva el número de muestras que se grafican en pantalla. Los valores para cada etiqueta de la perilla del eje temporal fueron ajustados y establecidos acorde a los ms por división para que se lograra la coincidencia con la señal enviada. 

 
Figura 2: Osciloscopio serial con señales para 4 canales.
