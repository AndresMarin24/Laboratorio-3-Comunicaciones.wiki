**Elaborado por Sara María Sánchez Rey, Daniel Rodríguez Cuervo, Andres Juan Marin Contreras & Tatiana Valentina Vargas**

# Marco Teórico

* **Bobina de Tesla:** Es un dispositivo generador de ondas electromagnéticas que ante las grandes diferencias de potencial a altas frecuencias, logra ionizar el aire y así transmitir energía sin necesidad de conductores. Este tipo de Bobinas tambien son conocidas por ser transformadores resonantes inventados por Nikola Tesla en 1891.

  Por otra parte, este componente se encuentra compuesto por una fuente de alimentación, un condensador eléctrico, un transformador de bobina y un juego de electrodos para que la chispa salte a través del aire, cabe mencionar que para que el aire sea conductor se necesita romper esa barrera de la resistencia y esto se logra con más de 30.000 voltios.

  En cuanto a su funcionamiento, se observa que la bobina de Tesla funciona de forma tal que, a través de un disyuntor en el circuito de la sección del bobinado primario, permite e impide el paso de la corriente a través de dicho circuito, de tal forma que el condensador se somete a un proceso de carga y descarga permitiendo una corriente variante en el tiempo, de esta forma ante la corriente variante, se genera un campo magnético. Dado a que el número de espiras es mucho mayor en el bobinado secundario que en el primario, se consigue una tensión de la misma frecuencia pero mucho más alta, esto provoca que el aire se ionice y se produzcan las espectaculares descargas que son propias de la bobina de Tesla.[1]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_181203007.png)

  Fig 1. Bobina de Tesla.[2]


* **Campo Magnético:** Un campo magnético es una magnitud vectorial la cual es generada por las corrientes eléctricas (carga puntual en movimiento o por una combinación de cargas en movimiento). El campo magnético crea fuerzas las cuales atraen o repelen, y está determinada por la fuerza ejercida sobre las cargas en movimiento según la ley de fuerza de Lorentz, dicha fuerza se define de la siguiente manera:

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_183955002.png)

  La fuerza de Lorentz está compuesta por una componente de fuerza eléctrica y una componente de una fuerza magnética en donde, al realizar el análisis de dicha fuerza de Lorentz, se sabe que la fuerza eléctrica es perpendicular a la magnética. Por lo tanto, la fuerza resultante es perpendicular al plano que la fuerza magnética y eléctrica forman. Con la regla se la mano derecha podemos conocer su dirección.[3]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_184304520.png)

  Fig 2. Regla de la mano derecha para dirección de la Fuerza de Lorentz.[4]

  Por otra parte, simbólicamente el campo magnético se denota por la letra 𝐵⃗ indicando su característica de vector, en donde se emplea la siguiente fórmula para determinar su comportamiento:

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_184701380.png)

  En donde:
  * 𝑞 es la carga creadora del campo
  * 𝑣⃗ es la velocidad de dicha carga
  * 𝑟 es la distancia desde el punto donde se encuentra la carga hasta el punto P donde se está calculando el campo
  * 𝑢⃗𝑟 es un vector unitario que va desde el punto donde se encuentra la carga hacia el punto donde se calcula el campo
  *𝜇0 es una constante denominada permeabilidad del espacio libre. Su valor en el Sistema Internacional es μ0 = 4π 10-7 T m/A

  Dicha magnitud vectorial presenta una dirección la cual debe de cumplir con la regla de la mano derecha dependiendo de las cantidades vectoriales que lo componen. Su unidad en el sistema internacional es el Tesla (T), sin embargo, como tesla es una unidad demasiado grande, en muchas ocasiones se usa el Gauss, donde T=10.000Gauss.[5]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_185713599.png)

  Fig 3. Campo magnético.[6]


* **LM35:** Es un sensor de temperatura que cuenta con una salida analógica donde con su lectura de voltaje se puede conocer la medición de esta variable ya que tiene una resolución de 10mV/°C. Es un sensor completamente lineal que puede utilizarse con un microcontrolador o con un multímetro para conocer el valor de su lectura. No necesita una calibración previa ni valor de offset, por lo tanto si se mide su voltaje de salida y se divide entre los 10mV que tiene de resolución, se podrá obtener el valor de la temperatura medida. [7] 

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen1.jpg) 

  Fig 4. Sensor de temperatura LM35.[8]

* **Sensor de Efecto Hall:**  Es un transductor el cual brinda una salida de voltaje ante la presencia de un campo magnético, donde a partir de dicha relación es posible determinar la medida de los campos magnéticos con corrientes continuas. Dichos sensores pueden ser de tipo análogo o digital, los primeros mencionados anteriormente son usualmente utilizados como sensores de proximidad y sensores de corriente, y los otros son usados como interruptores de límite o sensores de contacto. 

  Adicionalmente, otra subdivisión de estos sensores son los que se encuentran en lazo cerrado, pues son reconocidos por ser más costosos pero poseen mayor precisión con una velocidad de respuesta superior. Seguidamente, aparecen los sensores de lazo abierto los cuales tienen mayores capacidades de recibir altas cargas de corriente para su medición y responden a frecuencia de una manera bastante efectiva.[9]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_191235279.png)
 
  Fig 5. Sensor de Efecto Hall KY-003.[10]


* **Internet de las cosas (IoT):** Uno de los grandes sistemas de comunicación que permiten realizar procesos de automatización es el IoT o muy conocido como el internet de las cosas, es referido a los escenarios en los que la conectividad de red y la capacidad de cómputo se extienden a objetos o sensores de uso diario, reduciendo al mínimo la intervención humana. El internet de las cosas permite una conectividad omnipresente, la adopción generalizada de redes basadas en protocolo IP, la miniaturización y el surgimiento de la computación en la nube. Los modelos IoT utilizan diferentes modelos de conectividad, los cuales son cuatro principales,  Dispositivo- Dispositivo, Dispositivo a la nube, Dispositivo a la puerta de enlace y el intercambio de datos al Back-end.[11]

  Se dice que el IoT es un tema importante que poco a poco está tomando fuerza en las implementaciones a nivel industrial de la tecnología, la cual encarna en una amplia gama de productos, sistemas y sensores en red, que aprovechan los avances en la potencia de cálculo, la miniaturización de los componentes electrónicos y las interconexiones de red.

  En la actualidad la idea de IoT está cada vez más cerca, creando la posibilidad de tener una red lo suficientemente amplia, formada por cualquier tipo de objetos, que se comuniquen entre ellos por medio de nodos de control, permitiendo la comunicación entre el usuario de internet y el internet en general, de forma tal que este pueda acceder a estos elementos en cualquier momento y lugar. Dentro del desarrollo de aplicaciones con IoT, estas se pueden clasificar de dos tipos según su retardo de transmisión. Inicialmente en cuanto al primer tipo corresponde a las tolerantes al retardo o DTA(delay-tolerant applications), donde no es crucial una respuesta casi instantánea de la variable a medir, por ejemplo los pronósticos del clima. Por otro lado, el segundo tipo corresponde a las sensibles al retardo o DSA(delay-sensitive applications), donde el tiempo de respuesta debe ser lo más rápido posible, ya que la precisión en las medidas será crucial, como lo es la monitorización en tiempo real de un equipo de atención médica.

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_192350300.png)

  Fig 6. Internet de las cosas (IoT).[13]

# Esquema
![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen2.jpg)

Fig 7. Esquema de conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen4.png)

Fig 8. Tabla de Materiales.

# Propuesta
Se desea implementar el monitoreo de una planta eléctrica que genera un campo magnético a través de una Bobina de Tesla, pues este sistema es de cuidado puesto que se trabaja con alto voltaje y amperaje, alrededor de 50 voltios a la entrada y alrededor de 30.000 voltios a la salida de la Bobina de Tesla, que se ve reflejado cuando el aire se convierte conductor y se observa un pequeño rayo de plasma, es por esto que se pretende monitorear la temperatura a través de un sensor de temperatura LM35.

Por otro lado, se adhiere un sensor de efecto hall para determinar si el circuito se encuentra realmente encendido y se esta generando un campo magnético. Esto debido a que el campo magnético en exceso afecta a los seres humanos estimulando los nervios y músculos o afecta los procesos biológicos, por tanto es necesario determinar la intensidad del campo magnético a través de la medición de Teslas o Gauss y poder tener control tipo on-off de la planta. 

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_193410171.png)

Fig 9. Montaje de la bobina de tesla.

Finalmente, se pretende hacer una conexión IoT con ayuda de la plataforma Ubidots, para ello se utiliza la ESP32 con módulo WIFI para así conectarse a través de wifi a Ubidots y poder enviar los datos allí, de esta manera se pretende lograr una comunicación estable y una versatilidad al poder controlar y monitorear la planta eléctrica a distancia. Se van a poder visualizar los valores de la magnitud del campo eléctrico, la temperatura de la planta, y el tiempo que ha transcurrido desde que se encendió la bobina.

También se va a realizar la conexión desde una ESP32 a un bot de Telegram, para que así, el bot envié la notificación a los que circulen la zona, para avisar que el campo magnético se encuentra en altos niveles, y por lo tanto es peligroso circular por la zona. 

Para utilizar Ubidots como plataforma que envía valores a la ESP para tomar decisiones, se va controlar un semáforo desde Ubidots para indicar con el color verde, si el dueño de la planta permite que sea circulada, amarillo si es solo para personal autorizado, y rojo para que nadie circule, este indicador va permite desde la distancia enviar una alerta para conocer que tan peligroso es el campo magnético de la bobina.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_193740708.png)

Fig 10. Información mostrada en Ubidots.

# Resultados

En esta práctica de laboratorio en primer lugar se logró desarrollar una Bobina de Tesla, la cual funciona correctamente generando un campo magnético a su al rededor. Se pudo comprobar la presencia de este al encenderla y acercar un bombillo al campo magnético, donde se podía ver que este se encendía sin necesidad de conectarse. Al ser de bajo consumo este bombillo, cuando se acercaba al campo magnético, este se encendía. Otra forma en la que se comprobó esta presencia de campo fue al encender el osciloscopio y acercarlo a la bobina, ya que este arrojaba una señal con la presencia de campo magnético. Igualmente con el sensor de Efecto Hall se midió este campo, el cual se podía percibir aproximadamente a un radio de 15cm. También se pudo observar que al acercar un objeto metálico a la bobina se obtenía un rayo, lo cual indica que el aire se ioniza y por lo tanto se llega a un voltaje superior a los 30.000 Voltios, que es el momento en el cual se puede percibir este fenómeno. 

Para encender y apagar esta planta se conectó un relé el cual se controla con el pin 2 de la tarjeta ESP32. Se apaga y se prende cada cierto tiempo para evitar que se caliente demasiado y también para tener un control del campo magnético. Este control de la planta se realiza por código desde el microcontrolador.

El microcontrolador utilizado también recibe la señal del campo magnético con el sensor de efecto hall, y se mide la temperatura con un LM35. Ambos sensores tienen salida analógica, por lo tanto, su medición se recibe como una variación de voltaje que posteriormente se traduce a las unidades correspondientes. Para la lectura de los ADC hay que saber que esta tarjeta trabaja con una resolución de 12 bits, igualmente su voltaje máximo de lectura es de 3.3V. Sabiendo esto se procede evaluar la lectura de los ADC para saber la magnitud leída de los sensores. 

Para el LM35 se sabe que la medición es de 10mV/°C, por lo tanto con el valor del ADC se convierte a una lectura de voltaje multiplicando su lectura por 3.3V y dividiéndolo entre 4095 que es la resolución del ADC. Con el valor en voltaje se puede dividir entre 10mV para así obtener la cantidad de grados centígrados. Al dividir sobre 10mV es como multiplicar este valor por 100. La ecuación utilizada se muestra a continuación.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/IM3.jpg)

Fig 11. Ecuación LM35

Para la caracterización del sensor de Efecto Hall se toma la siguiente gráfica del datasheet, con la cual se encuentra la ecuación característica en función del voltaje para hallar la magnitud del campo magnético.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/WhatsApp%20Image%202022-10-16%20at%2011.29.12%20AM.jpeg)

Fig 12. Regresión Sensor de Efecto Hall. [14] 

A partir de esta gráfica se toman 3 puntos y se grafican en Excel para así tener la ecuación que describe su comportamiento. Esta ecuación obtenida se usa a partir de la lectura en voltaje obtenida por el ADC del sensor. Por lo tanto se aplica después de convertir el valor entregado por el ADC a voltios.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen6.png)

Fig 13. Ecuación Sensor de Efecto Hall.

Una vez se tienen los sensores caracterizados, se procede a realizar la conexión de la tarjeta ESP32 con Ubidots. Para esto lo primero que se realizó fue la descarga de una librería para realizar el enlace llamada "UbidotsEsp32Mqtt.h". Posteriormente se debe realizar la creación de un tablero en Ubidots para así obtener el token y el nombre del archivo. Con esto se procede a conectar la tarjeta al WIFI y se declaran la variables que se van a utilizar. Tenemos 6 variables, las cuales 3 son para el envió de datos desde la tarjeta a Ubidots, y las otras 3 son para la recepción de datos. 

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen7.png)

Fig 14. Configuración Ubidots ESP32.

Para el envió de datos, en Ubidots se deben crear las variables y luego se deben asignar a la ventana donde se quieren mostrar. Este mismo nombre de las variables es el cual se pone en su configuración de la tarjeta. Luego al tener los valores a enviar, se asignan desde el microcontrolador a cada variable donde se publican en Ubidots como se muestra a continuación:

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen8.png)

Fig 15. Enviar Datos a Ubidots.

En la siguiente figura se puede ver como se mandan los valores a Ubidots correctamente. También se puede ver que Ubidots permite modificar la forma de visualizar los datos según las variables, por ejemplo para mostrar la temperatura, se muestra un termómetro y su valor correspondiente. 

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen9.png)

Fig 16. Interfaz Ubidots.

Se pudo evidenciar que los datos se envían correctamente, pero que se debe medir la temperatura cuando el campo magnético está desactivado, ya que este campo afecta su medición. Por esta razón apenas se apaga la planta se toma la medición y no simultáneamente.

Para el envió de datos desde Ubidots al microcontrolador se utilizan tres botones, los cuales son utilizados para encender y apagar tres leds que corresponden a un semáforo. Así la persona encargada de la planta, puede encender estos bombillos y alertar a los trabajadores de la planta. Se crearon 3 botones en Ubidots a los cuales se les asignan las variables y los datos que deben enviar si están encendidos o apagados. Para cada estado de los botones se debe utilizar un número diferente entre botones también, ya que la tarjeta solo recibe valores, más no direcciona a donde van, debido a que funciona como un puerto serial. Por lo tanto, se utilizan números impares para apagar y números pares para encender. En el código de la ESP se configura la acción deseada con la recepción de cada dígito. 

Para la recepción de datos en el microcontrolador se utiliza la siguiente función, la cual permite realizar una interrupción cada vez que se recibe un dato.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/Imagen10.png)

Finalmente se realiza una comunicación a Telegram. Para esto se utiliza otra ESP32 la cual se conecta de la misma forma a internet para el envió de mensajes a un chat de Telegram. Los mensajes se envían cada vez que el campo magnético supera la medición de 600 Gauss. El mensaje que se envía es el siguiente: "¡ALERTA!, campo electromagnético elevado, por favor aléjese de la zona. CORRIENDO".

Este se envía cada vez que se manda un 1 digital desde un pin de la ESP conectada a Ubidots a esta segunda tarjeta, la cual realiza la lectura de un pin, así que cuando este está en alto, es por que se supera el campo permitido y se envía el mensaje. Para realizar esta comunicación entre Telegram y ESP se crea un bot con BotFather y se utiliza la librería <UniversalTelegramBot.h>. También para que el bot envié los mensajes debe conocer el ID del chat de Telegram. 

En la siguiente figura se puede ver los mensajes enviados desde este bot a un usuario.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/WhatsApp%20Image%202022-10-17%20at%2011.54.44%20AM.jpeg)

Fig 17. Mensajes Telegram.


# Conclusiones

En conclusión se puede ver que se logra el desarrollo de una planta con una bobina de Tesla la cual genera un campo magnético que permite encender un bombillo al estar cerca de esta. Se comprueba que al tener la presencia del rayo, tenemos más de 30 mil voltios y que se logra ionizar el aire obteniendo el efecto que Tesla deseaba para tener energía de forma inalámbrica.

Por otro lado se puede ver que se realiza la correcta caracterización de los sensores, para que estos muestren el valor adecuado de su lectura. Aunque no podemos decir que estos valores son exactos, debido a que no se realizan mediciones con dispositivos calibrados y certificados para confirmar estas magnitudes, pero si podemos decir que están las lecturas en el rango esperado. 

También se logró la correcta conexión a Ubidots para recibir y enviar datos. En cuanto al envió de datos desde el microcontrolador, se evidencia que llegan a Ubidots y se muestran correctamente en sus ventanas correspondientes. Igualmente para los botones se evidencia que con estos se puede controlar el encendido y apagado de cada una de los leds del semáforo. Esto lo puede realizar el usuario de la planta estando en cualquier lugar, ya que con solo entrar a Ubidots con la cuenta y al tablero indicado, se puede acceder tanto a la visualización de mediciones como al control de los botones. 

Para la conexión a Ubidots se logra conectar correctamente la ESP32 a la red WIFI para poder realizar el envió y recepción de los datos. Pudimos observar y realizar el control de una planta de energía utilizando el internet de las cosas, donde únicamente con el acceso a WIFI desde un dispositivo, se puede obtener el estado de la planta. Esto permite evidenciar que el internet de las cosas puede ser de gran utilidad debido al fácil acceso para los usuarios. Dando un panoráma bastante amplio para la aplicación de esta nueva tecnología.

También se logra el envió de datos desde un microcontrolador a un chat de Telegram para así notificar a las personas que se encuentran cerca sobre el estado de la planta y si es peligroso estar cerca de esta. Esto permite tener una conexión directa, ya sea con los visitantes o trabajadores de la planta, siendo una comunicación masiva y bastante utilizada en la actualidad.

Con este proyecto se logra aplicar desde una conexión a una plataforma como Ubidots, hasta el envió de mensajes por Telegram, evidenciando el alcance del Internet de las Cosas, y como este puede ser aplicado en diversas áreas. Se logra un proyecto bastante completo cumpliendo con todos los objetivos de la práctica. 


# Referencias
[1]. UCM. "Bobina de Tesla". Universidad Complutense de Madrid. https://www.ucm.es/data/cont/docs/76-2013-07-11-29_Tesla_coil.pdf.

[2]. E. F. Cedeno Chala. "Bobina de Tesla". Vistronica. https://www.vistronica.com/blog/post/la-bobina-de-tesla-.html.

[3]. M. O. R Nave. "Campo Magnético". Hyperphysics. http://hyperphysics.phy-astr.gsu.edu/hbasees/magnetic/magfie.html#:~:text=La%20unidad%20SI%20para%20el,de%20.

[4]. S. Paredes. "La regla de la mano derecha". CLUSTER - divulgación científica. https://cluster-divulgacioncientifica.blogspot.com/2010/03/la-regla-de-la-mano-derecha.html.

[5]. T. Martin Blas y A. Serrano Fernandez. "Campo magnético". Montes.upm. https://www2.montes.upm.es/dptos/digfa/cfisica/magnet/campomag.html.

[6]. Significados. "Significado de Campo magnético". Significados. https://www.significados.com/campo-magnetico/.

[7]. Hetpro Store. "LM35 – El sensor de temperatura más popular". Hepro-Store. https://hetpro-store.com/TUTORIALES/lm35/.

[8]. BigTronica. "Sensor de Temperatura Análogo LM35". BigTronica. https://www.bigtronica.com/sensores/temperatura/359-sensor-de-temperatura-analogo-lm35-5053212003593.html.

[9]. Siriored. "Sensores efecto hall Colombia". Siriored - Soluciones de medición y control eléctrico. https://www.siriored.com/efecto-hall.html.

[10]. Electronilab. "Sensor de Efecto Hall Magnético KY-003". Electronilab. https://electronilab.co/tienda/sensor-de-efecto-hall-magnetico-ky-003/.

[11]. B. G. Prescornitoiu Dragos, "https://e-archivo.uc3m.es/bitstream/handle/10016/29810/TFG_Bogdan-Gheorghe_Prescornitoiu_Dragos_2019.pdf?sequence=1&isAllowed=y", 2018, Estudio y diseño de constelaciones de nanosatélites en el marco de las comunicaciones IoT, Madrid, España. [En línea]. Disponible: https://e-archivo.uc3m.es/bitstream/handle/10016/29810/TFG_Bogdan-Gheorghe_Prescornitoiu_Dragos_2019.pdf?sequence=1&amp;isAllowed=y

[12]. K. Rose, S. Eldridge y L. Chapin, "LA INTERNET DE LAS COSAS— UNA BREVE RESEÑA", octubre de 2015, Internet Society (ISOC). [En línea]. Disponible: https://www.internetsociety.org/wp-content/uploads/2017/09/report-InternetOfThings-20160817-es-1.pdf

[13]. Huawei. "IoT y el Impacto de la Transformación Digital - Comunidad Huawei Enterprise". Comunidad Huawei Enterprise. [https://forum.huawei.com/enterprise/es/iot-y-el-impacto-de-la-transformación-digital/thread/886273-100761](https://forum.huawei.com/enterprise/es/iot-y-el-impacto-de-la-transformaci%C3%B3n-digital/thread/886273-100761).

[14] BCD. AH49E Datasheet (PDF) - BCD Semiconductor Manufacturing Limited. 2008. https://pdf1.alldatasheet.com/datasheet-pdf/view/240494/BCDSEMI/AH49E.html

