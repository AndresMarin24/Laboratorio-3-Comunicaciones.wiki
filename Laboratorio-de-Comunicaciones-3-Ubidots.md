**Elaborado por Sara María Sánchez Rey, Daniel Rodríguez Cuervo, Andres Juan Marin Contreras & Tatiana Valentina Vargas**

# Marco Teórico

* **Bobina de tesla:** Es un dispositivo generador de ondas electromagnéticas que ante las grandes diferencias de potencial a altas frecuencias, logra ionizar el aire y así transmitir energía sin necesidad de conductores. Este tipo de Bobinas tambien son conocidas por ser transformadores resonantes inventados por Nikola Tesla en 1891.

  Por otra parte, este componente se encuentra compuesto por una fuente de alimentación, un condensador eléctrico, un transformador de bobina y un juego de electrodos para que la chispa salte a través del aire, cabe mencionar que para que el aire sea conductor se necesita romper esa barrera de la resistencia y esto se logra con mas de 30.000 voltios.

  En cuanto a su funcionamiento, se observa que la bobina de Tesla funciona de forma tal que, a través de un disyuntor en el circuito de la sección del bobinado primario, permite e impide el paso de la corriente a través de dicho circuito, de tal forma que el condensador se somete a un proceso de carga y descarga permitiendo una corriente variante en el tiempo, de esta forma ante la corriente variante, se genera un campo magnético. Dado a que el número de espiras es mucho mayor en el bobinado secundario que en el primario, se consigue una tensión de la misma frecuencia pero mucho más alta, esto provoca que el aire se ionice y se produzcan las espectaculares descargas que son propias de la bobina de Tesla.[1]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_181203007.png)

  Fig 1. Bobina de Tesla.[2]


* **Campo Magnético:** Un campo magnético es una magnitud vectorial la cual es generada por las corrientes eléctricas (carga puntual en movimiento o por una combinación de cargas en movimiento). El campo magnético crea fuerzas las cuales atraen o repelen, y está determinada por la fuerza ejercida sobre las cargas en movimiento según la ley de fuerza de Lorentz, dicha fuerza se define de la siguiente manera:

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_183955002.png)

  La fuerza de Lorentz está compuesta por una componente de fuerza eléctrica y una componente de una fuerza magnética en donde, al realizar el análisis de dicha fuerza de Lorentz, se sabe que la fuerza eléctrica es perpendicular a la magnética. Por lo tanto, la fuerza resultante es perpendicular al plando que la fuerza magnética y eléctrica forman. Con la regla se la mano derecha podemos conocer su dirección.[3]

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


* **LM35:** Es un sensor de temperatura, el cual se presenta una resistencia variable a partir de la detección de cambio de temperatura por unas platillas de un termistor. En este tipo de sensor se identifica que, al aumentar la temperatura, disminuye la resistencia entre los terminales del termistor. Debido a dicho comportamiento se puede decir que el termistor NTC se comporta como un sensor resistivo cuya curva característica es exponencial, pero con la ventaja que
dicho sensor permite un acondicionamiento optimo usando estrategias como divisores de voltaje, siendo este una opción de potenciómetro, para poder obtener un comportamiento linealizado entre la salida de voltaje y el valor de la resistencia ligado al cambio de temperaturas. Una de las principales desventajas es de la repetitividad de fabricación de estos ya que los parámetros de construcción no serán exactamente los mismos que los observados en el manual de operación(datasheet).[7]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_190320297.png) 

  Fig 4. Sensor de temperatura NTC.[8]

* **Sensor Hall:**  Se dice que es un transductor el cual brinda una salida de voltaje ante la presencia de un campo magnético, el cual a partir de dicha relación es posible determinar la medida de los campos magnéticos con corrientes continuas. Dichos sensores pueden ser de tipo análogo o digital, los primeros mencionados anteriormente son usualmente usados como sensores de proximidad y sensores de corriente, y los otros son usados como interruptores de límite o sensores de contacto. 

  Adicionalmente, otra subdivisión de otros sensores son que se encuentran en lazo cerrado, pues son reconocidos por ser mas costosos pero poseen mayor precisión con una velocidad de respuesta superior. Seguidamente, aparecen los sensores de lazo abierto los cuales tienen mayores capacidades de recibir altas cargas de corriente para su medición y responden a frecuencia de una manera bastante efectiva.[9]

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_191235279.png)
 
  Fig 5. Sensor de efecto Hall KY-003.[10]


* **Internet de las cosas (IoT):** Uno de los grandes sistemas de comunicación que permiten realizar procesos de automatización es el IoT o muy conocido como el internet de las cosas, es referido a los escenarios en los que la conectividad de red y la capacidad de cómputo se extienden a objetos o sensores de uso diario, reduciendo al mínimo la intervención humana. El internet de las cosas permite una conectividad omnipresente, la adopción generalizada de redes basadas en protocolo IP, la miniaturización y el surgimiento de la computación en la nube. Los modelos
IoT utilizan diferentes modelos de conectividad, los cuales son cuatro principales,  Dispositivo- Dispositivo, Dispositivo a la nube, dispositivo a la puerta de enlace y el intercambio de datos al Back-end.[11]

  Se dice que el IoT es un tema importante que poco a poco está tomando fuerza en las implementaciones a nivel industrial de la tecnología, la cual encarna en una amplia gama de productos, sistemas y sensores en red, que aprovechan los avances en la potencia de cálculo, la miniaturización de los componentes electrónicos y las interconexiones de red.

  En la actualidad la idea de IoT está cada vez más cerca, creando la posibilidad de tener una red lo suficientemente amplia, formada por cualquier tipo de objetos, que se comuniquen entre ellos por medio de nodos de control, permitiendo la comunicación entre el usuario de internet y el internet en general, de forma tal que este pueda acceder a estos elementos en cualquier momento y lugar. Dentro del desarrollo de aplicaciones con IoT, estas se pueden clasificar de dos tipos según su retardo de transmisión. Inicialmente en cuanto al primer tipo corresponde a las tolerantes al retardo o DTA(delay-tolerant applications), donde no es crucial una respuesta casi instantánea de la variable a medir, por ejemplo los pronósticos del clima. Por otro lado, el segundo tipo corresponde a las sensibles al retardo o DSA(delay-sensitive applications), donde el tiempo de respuesta debe ser lo más rápido posible, ya que la precisión en las medidas será crucial, como lo es la monitorización en tiempo real de un equipo de atención médica.

  ![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_192350300.png)

  Fig 6. Internet de las cosas (IoT).[13]

# Esquema
![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/9a10de9c-8d1e-40eb-9576-34279dd2da8e.jpg)

Fig 7. Esquema de conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_195053178.png)

Fig 8. Tabla de materiales.

# Propuesta
Se desea implementar el monitoreo de una planta eléctrica que genera un campo magnético a través de una bobina de tesla, pues este sistema es de cuidado puesto que se trabaja con alto voltaje y amperaje, alrededor de 50 voltios a la entrada y alrededor de 30.000 voltios a la salida de la bobina de tesla que se ve reflejado cuando el aire se convierte conductor y se observa un pequeño rayo de plasma, es por ello se pretende monitorear la temperatura a través de una NTC.

Por otro lado, se adhiere un sensor de efecto hall para determinar si el circuito se encuentra realmente encendido y se esta generando un campo magnético. Esto debido a que el campo magnético en exceso afecta a los seres humanos estimulando los nervios y músculos o afectar los procesos biológicos, por tanto es necesario determinar la intensidad del campo magnético a través de la medición de Teslas o Gauss y poder tener control tipo on-off de la planta. 

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_193410171.png)

Fig 9. Montaje de la bobina de tesla.

Finalmente, se pretende hacer una conexión IoT con ayuda de la plataforma Ubidots, para ello se utiliza la ESP32 Con módulo WIFI para así conectarse a través de wifi a Ubidots y poder enviar los datos allí, de esta manera se pretende lograr una comunicación estable y una versatilidad al poder controlar y monitorear la planta eléctrica a distancia. 

![](https://github.com/AndresMarin24/Laboratorio-3-Comunicaciones/blob/main/Imagenes/imagen_2022-10-10_193740708.png)

Fig 10. Información mostrada en Ubidots.

# Referencias
[1]. UCM. "Bobina de Tesla". Universidad Complutense de Madrid. https://www.ucm.es/data/cont/docs/76-2013-07-11-29_Tesla_coil.pdf.

[2]. E. F. Cedeno Chala. "Bobina de Tesla". Vistronica. https://www.vistronica.com/blog/post/la-bobina-de-tesla-.html.

[3]. M. O. R Nave. "Campo Magnético". Hyperphysics. http://hyperphysics.phy-astr.gsu.edu/hbasees/magnetic/magfie.html#:~:text=La%20unidad%20SI%20para%20el,de%20.

[4]. S. Paredes. "La regla de la mano derecha". CLUSTER - divulgación científica. https://cluster-divulgacioncientifica.blogspot.com/2010/03/la-regla-de-la-mano-derecha.html.

[5]. T. Martin Blas y A. Serrano Fernandez. "Campo magnético". Montes.upm. https://www2.montes.upm.es/dptos/digfa/cfisica/magnet/campomag.html.

[6]. Significados. "Significado de Campo magnético". Significados. https://www.significados.com/campo-magnetico/.

[7].E. Gomez. "Cómo usar un Termistor NTC - Rincón Ingenieril". Rincón Ingenieril. https://www.rinconingenieril.es/como-usar-un-termistor-ntc/.

[8]. Ingenieria Mecafenix. "Termistor sensor de temperatura (NTC Y PTC)". Ingeniería Mecafenix. https://www.ingmecafenix.com/automatizacion/termistor-sensor-temperatura/.

[9]. Siriored. "Sensores efecto hall Colombia". Siriored - Soluciones de medición y control eléctrico. https://www.siriored.com/efecto-hall.html.

[10]. Electronilab. "Sensor de Efecto Hall Magnético KY-003". Electronilab. https://electronilab.co/tienda/sensor-de-efecto-hall-magnetico-ky-003/.

[11]. B. G. Prescornitoiu Dragos, "https://e-archivo.uc3m.es/bitstream/handle/10016/29810/TFG_Bogdan-Gheorghe_Prescornitoiu_Dragos_2019.pdf?sequence=1&isAllowed=y", 2018, Estudio y diseño de constelaciones de nanosatélites en el marco de las comunicaciones IoT, Madrid, España. [En línea]. Disponible: https://e-archivo.uc3m.es/bitstream/handle/10016/29810/TFG_Bogdan-Gheorghe_Prescornitoiu_Dragos_2019.pdf?sequence=1&amp;isAllowed=y

[12]. K. Rose, S. Eldridge y L. Chapin, "LA INTERNET DE LAS COSAS— UNA BREVE RESEÑA", octubre de 2015, Internet Society (ISOC). [En línea]. Disponible: https://www.internetsociety.org/wp-content/uploads/2017/09/report-InternetOfThings-20160817-es-1.pdf

[13]. Huawei. "IoT y el Impacto de la Transformación Digital - Comunidad Huawei Enterprise". Comunidad Huawei Enterprise. [https://forum.huawei.com/enterprise/es/iot-y-el-impacto-de-la-transformación-digital/thread/886273-100761](https://forum.huawei.com/enterprise/es/iot-y-el-impacto-de-la-transformaci%C3%B3n-digital/thread/886273-100761).



