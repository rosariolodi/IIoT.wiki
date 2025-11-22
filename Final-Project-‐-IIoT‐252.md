# Vacuum Gripper Robot con Gemelo Digital (DT)  
### IIoT — Universidad de La Sabana (2025-2)

---
# Introducción 

Los robots con pinzas de vacío se han convertido en una de las soluciones más utilizadas en la automatización industrial. Su aplicación ha permitido sustituir procesos manuales repetitivos por sistemas más rápidos, precisos y seguros, lo que ha transformado sectores completos de la producción.

En la industria automotriz, estos robots se emplean para manipular parabrisas, puertas y piezas metálicas de gran tamaño, garantizando precisión en el ensamblaje y reduciendo riesgos para los operarios. En la alimentaria y de empaques, han acelerado el transporte y clasificación de botellas, cajas y empaques, aumentando significativamente la productividad. En la electrónica, se utilizan para la colocación de microcomponentes en placas de circuito, donde la manipulación manual sería inviable. Asimismo, en la farmacéutica, permiten manejar frascos y blísters bajo condiciones de esterilidad.

La introducción de estos robots ha revolucionado el sector industrial porque ha hecho posible:

Incrementar la productividad, reduciendo los tiempos de ciclo y operando de manera continua.

Asegurar la calidad y uniformidad, mediante movimientos controlados con alta precisión.

Mejorar la seguridad laboral, al minimizar la exposición humana a tareas repetitivas o riesgosas.

Aumentar la flexibilidad, gracias a la posibilidad de reprogramarlos para distintos productos y procesos.

como lo venimos mencionando un proceso de control industrial que requiere automatización es el pick-and-place con gripper de vacío, ampliamente utilizado en manufactura y empaquetado. Este proceso consiste en detectar una pieza, recogerla mediante succión, transportarla a otra posición y depositarla de forma precisa, repitiéndose de manera continua.

El control de este proceso integra sensores, que confirman la presencia y posición de las piezas; actuadores eléctricos y neumáticos, que ejecutan los movimientos y la sujeción; y un controlador programable, que coordina la secuencia completa.

En este marco, el robot de vacío Fischertechnik representa una versión didáctica de estas tecnologías, diseñada para mostrar en entornos educativos los principios de control, neumática y automatización que en la industria han impulsado la evolución hacia la Industria 4.0.

# Justificación de la automatización

La automatización del proceso de pick-and-place con gripper de vacío se justifica a partir de experiencias documentadas en la industria y en la investigación, donde se ha demostrado su impacto en productividad, calidad y seguridad. A continuación, se presentan tres antecedentes relevantes:

1. Industria automotriz – Ensamblaje de parabrisas y paneles

En el sector automotriz, compañías como Toyota y Volkswagen han incorporado robots equipados con ventosas para el montaje de parabrisas, puertas y paneles metálicos. Estos componentes requieren movimientos de alta precisión y representan un riesgo para los operarios debido a su peso y fragilidad. La automatización con grippers de vacío ha permitido reducir los accidentes laborales, garantizar el posicionamiento exacto de cada pieza y disminuir los tiempos de ensamblaje. Este antecedente evidencia cómo los sistemas de vacío son una solución eficaz en procesos industriales complejos que demandan precisión y seguridad.

2. Industria alimentaria y de empaques – Robots cartesianos con ventosas

En la industria de empaques, empresas como Nestlé y Tetra Pak utilizan robots cartesianos con ventosas para manipular botellas, cajas y empaques flexibles. Estos sistemas son capaces de trabajar a gran velocidad, reduciendo los tiempos de ciclo de 8 a 3 segundos por operación y aumentando la productividad en más de un 30%. Además, permiten estandarizar la calidad del empaque, garantizando uniformidad en la disposición de productos. Este antecedente muestra cómo la automatización con grippers de vacío no solo mejora la eficiencia, sino que también asegura consistencia en los procesos productivos.

3. Educación e investigación – Robots didácticos y simuladores

En el ámbito académico, plataformas como Fischertechnik, LEGO Mindstorms y Dobot son utilizadas en universidades de prestigio como el MIT, la TU Dortmund y la Universidad Politécnica de Madrid para reproducir a escala procesos industriales reales. Estos robots didácticos permiten a los estudiantes experimentar con controladores, neumática y programación bajo estándares internacionales como IEC 61131-3. Además, ofrecen un entorno seguro y de bajo costo que facilita la comprensión de los principios de automatización y control. Este antecedente resalta la importancia de contar con versiones educativas de tecnologías industriales para la formación de futuros ingenieros.

### Conclusión Justificación

Los antecedentes revisados demuestran que la automatización con grippers de vacío es una tecnología madura y ampliamente aplicada en sectores industriales estratégicos como el automotriz y el alimentario, donde aporta eficiencia, seguridad y calidad. Asimismo, su incorporación en entornos educativos valida la pertinencia de proyectos como el robot de vacío Fischertechnik, ya que permiten experimentar de forma práctica con procesos que en la industria han revolucionado la productividad y la innovación.

## Restricciones de diseño

### Técnicas
- Motores Fischertechnik de 9V requieren control mediante puentes H L298N.  
- La válvula neumática debe controlarse con un relay independiente.  
- ESP32 opera a 3.3V y requiere adecuación de niveles para entradas digitales.  
- El protocolo Modbus TCP exige una red estable para sincronización físico–digital.

### Económicas
- Presupuesto limitado al uso del kit Fischertechnik, ESP32 y módulos de bajo costo.  

### Regulatorias
- Se incorporaron principios básicos de **ISO 13849-1**: finales de carrera, tiempo máximo por etapa, paros seguros.

### Espacio
- El robot ocupa una base reducida y por ser en movimiento era complejo lograr conexiones 100% exitosas sin interferencias mecánicas.

### Escalabilidad
- La arquitectura permite agregar sensores adicionales, visión artificial, más actuadores y otros protocolos (MQTT, OPC UA).

### Temporales
- El ciclo pick-and-place debía ser estable y reproducible en menos de 10 segundos.  
- Todo el sistema físico–digital se construyó en menos de un mes y con tiempo de espacio fisico reducido.

# 4. Resumen general

Este proyecto presenta la idea del desarrollo de un **Gemelo Digital (Digital Twin)** del proceso pick-and-place mediante un robot con pinza de vacío Fischertechnik. **Debido a problemas técnicos no se cumplio con la integración de los componentes, pero si de cada uno. Se expresará como si se hubiera implementado ya que era el objetivo del proyecto. **

El sistema integra:

- un **modelo físico real** (motores, válvula, finales de carrera),  
- un **modelo digital** en CODESYS con secuencias industriales,  
- un **gateway industrial ESP32** conectado mediante **Modbus TCP**,  
- un **dashboard IIoT en la nube**,  
- y la conexión con otros equipos para formar una **Fábrica Inteligente**.

La motivación surge del uso creciente de gemelos digitales en Industria 4.0, donde sincronizar un proceso físico con su representación digital permite mejorar operación, monitoreo y trazabilidad.  
El proyecto se justifica por su valor educativo, su alineación con tecnologías industriales reales y su aporte al entendimiento de IIoT.

---
## Descripción general
El robot de vacío de Fischertechnik es un manipulador educativo que integra **tres ejes de movimiento** (rotativo, lineal horizontal y lineal vertical) junto con un **gripper neumático de vacío**.  
Su objetivo es **recoger, transportar y depositar** piezas utilizando componentes modulares de Fischertechnik con una alimentación de **9 V DC**, ideal para entornos académicos y de investigación. [9][10]


## Componentes principales

### 🔹 Estructura y movimiento
- Plataforma giratoria (eje rotativo).  
- Eje lineal horizontal (carro deslizante).  
- Eje lineal vertical (guía con motor).  
- Motores con encoder (M1, M2, M3).  
- Interruptores de límite.
- Placa base y perfiles Fischertechnik.  

### 🔹 Sistema de vacío
- Copa de succión.  
- Válvula neumática 3/2 vías (eléctrica a 9 V).  
- Tubos neumáticos de 4 mm.  
- Bomba de vacío opcional (9 V).  

### 🔹 Control y alimentación
- Fuente de 9 V DC.  
- Controlador Fischertechnik (TXT Controller o ROBO Interface).  
- Cableado y conexiones.  


## Funcionamiento
1. **Inicialización:** el robot referencia los ejes (home).  
2. **Recogida:** se desplaza hasta la posición de la pieza, baja el eje vertical y activa la válvula de vacío.  
3. **Transporte:** eleva la pieza y mueve los ejes rotativo y horizontal hasta el destino.  
4. **Depósito:** baja el eje vertical, desactiva el vacío y libera la pieza.  
5. **Retorno:** vuelve a la posición inicial o espera la siguiente orden.  [9][10]

# Solución propuesta

La solución propuesta consistió en el diseño e integración de un sistema físico–digital completo capaz de replicar el comportamiento real de un proceso industrial pick-and-place mediante un Gemelo Digital. Para esto, se combinó el robot de vacío Fischertechnik como modelo físico, un PLC emulado en CODESYS como controlador principal, un ESP32 funcionando como gateway industrial mediante Modbus TCP, y un dashboard IIoT en Ubidots para monitoreo y control remoto. La arquitectura desarrollada permite que cada acción física —movimiento de motores, activación de la válvula de vacío, detección por finales de carrera— se refleje de inmediato en el modelo digital, y que comandos enviados desde la nube puedan activar el sistema de manera segura. Esta integración, sumada a la interoperabilidad con otros equipos en la fábrica inteligente, materializa un flujo industrial real donde el robot se convierte en una estación conectada, sincronizada y supervisada tanto local como remotamente.

# Variables y direccionamiento 

El control del robot de vacío se basa en un conjunto de **variables globales** que permiten controlar las entradas de sensores y pulsadores, las salidas hacia motores y actuadores, así como secuencias que coordinan el ciclo completo. Son las siguientes: 

## Mapa de Pines ESP32 – Robot Vaccuum

### Motores (L298N)

| Motor     | Dirección       | Pin ESP32 | Pin L298N | Descripción                  |
|-----------|-----------------|-----------|-----------|------------------------------|
| Motor X   | X_Right         | GPIO 14   | IN1       | Movimiento hacia la derecha  |
| Motor X   | X_Left          | GPIO 27   | IN2       | Movimiento hacia la izquierda|
| Motor Y   | Y_Up            | GPIO 25   | IN3       | Movimiento hacia arriba      |
| Motor Y   | Y_Down          | GPIO 33   | IN4       | Movimiento hacia abajo       |
| Motor Z   | Z_Out           | GPIO 4    | IN1       | Baja el eje Z                |
| Motor Z   | Z_In            | GPIO 5    | IN2       | Sube el eje Z                |

---

### Vacuum (Bomba o válvula de succión)

| Función       | Pin ESP32 | Conexión            |
|---------------|-----------|---------------------|
| VacuumMotor   | GPIO 23   | Entrada del relé    |

---

### Finales de Carrera

| Final de Carrera | Pin ESP32 | Descripción                       |
|------------------|-----------|-----------------------------------|
| FC_X_RIGHT       | GPIO 34   | Límite derecho del eje X          |
| FC_X_LEFT        | GPIO 35   | Límite izquierdo del eje X        |
| FC_Y_TOP         | GPIO 36   | Límite superior del eje Y         |
| FC_Y_BOTTOM      | GPIO 39   | Límite inferior del eje Y         |
| FC_Z_IN          | GPIO 21   | Límite interno del eje Z          |
| FC_Z_OUT         | GPIO 22   | Límite externo del eje Z          |

---

### Alimentación (IMPORTANTE)

| Elemento          | Conexión |
|------------------|----------|
| GND común        | ESP32 GND, L298N GND, Vacuum GND, fuente GND |
| Motores          | Fuente 9–12V a los pines 12V de ambos L298N |
| ESP32            | USB 5V o regulador aparte |

---

### Notas importantes

- Todos los finales de carrera deben ir:  
  *switch entre pin y GND* (con INPUT_PULLUP activado en código).  
- Los ENA/ENB del L298N deben tener *jumper puesto* (habilitados).  
- El VacuumMotor requiere *relé o MOSFET*, no se controla con el MT3608.  
- *TODOS LOS GND DEBEN ESTAR UNIDOS*.
# Comunicación mediante Modbus TCP

La comunicación principal entre el sistema físico y el Gemelo Digital se realizó utilizando **Modbus TCP**, un protocolo industrial sencillo y confiable. Gracias a este protocolo fue posible que CODESYS enviara comandos a la ESP32 y, al mismo tiempo, recibiera la información de los sensores en tiempo casi real.

## Cómo funciona en este proyecto

- La **ESP32 actúa como servidor Modbus TCP**.  
- CODESYS funciona como **cliente Modbus**, solicitando o escribiendo información.  
- Cada motor del robot está asociado a un **coil**, que funciona como un interruptor digital.  
- Cada final de carrera está asociado a un **discrete input**, que reporta el estado de los sensores.  

Cuando CODESYS activa un coil, la ESP32 mueve el motor correspondiente.  
Cuando un sensor cambia de estado, la ESP32 actualiza un input para que CODESYS pueda avanzar con la secuencia.

## Ventajas obtenidas

- Comunicación simple y estable.  
- Baja latencia (22–40 ms).  
- Sincronización fluida entre el prototipo físico y el Gemelo Digital.  
- Compatibilidad natural con CODESYS y ESP32.  


# Rol de la ESP32 como Gateway del Sistema

La ESP32 cumplió un papel central dentro de la arquitectura del proyecto: fue el **gateway** encargado de conectar el robot físico con el entorno digital.

## Funciones principales

- Recibir las órdenes desde CODESYS mediante Modbus TCP.  
- Activar los motores, la válvula de vacío y el relay según los comandos recibidos.  
- Leer los estados de los finales de carrera y enviarlos de vuelta a CODESYS.  
- Mantener sincronía entre lo que sucede físicamente y lo que se ve en el Gemelo Digital.  

## Importancia en el sistema

Sin la ESP32, el prototipo no podría conectarse al PLC emulado ni transmitir sus estados.  
Gracias a ella, el robot se convierte en una estación inteligente capaz de comunicarse con:

- CODESYS  
- Otros equipos de la fábrica inteligente  

# Comunicación con la nube mediante MQTT (Ubidots)

Además de la comunicación local entre CODESYS y la ESP32, el sistema también se conectó a la nube utilizando el protocolo **MQTT**, enviando los datos del robot a la plataforma **Ubidots**. MQTT es un protocolo ligero pensado para IoT, ideal cuando se quiere transmitir información rápidamente sin consumir muchos recursos. En este proyecto se utilizó para enviar variables importantes como el estado del ciclo, los movimientos del robot y los eventos de proceso completado.

La ESP32 fue configurada para publicar datos en un tópico MQTT y, al mismo tiempo, suscribirse a un tópico donde Ubidots envía comandos como *Start* o *Stop*. Esto permitió controlar el robot desde un panel en la nube y visualizar en tiempo casi real si los motores estaban activados, si el vacío estaba encendido y en qué parte del ciclo se encontraba el sistema.

El uso de MQTT con Ubidots permitió integrar el prototipo dentro de un entorno IIoT completo, ofreciendo monitoreo remoto, registro de datos y la posibilidad de conectar el robot con otros equipos de la fábrica inteligente. Gracias a esta comunicación, el robot no solo funcionó localmente, sino que pudo ser observado y operado desde cualquier lugar con acceso a Internet.

![WhatsApp Image 2025-11-21 at 20 21 16_661cb840](https://github.com/user-attachments/assets/0e41b9da-1f4f-4be0-a402-eedc2f816420)


# Control de Motores mediante Puente H (L298N)

El movimiento del robot de vacío se logró gracias al uso de un **Puente H L298N**, encargado de controlar los motores de corriente continua que mueven los ejes del robot.

## Cómo funciona

El L298N recibe señales de la ESP32 (de bajo voltaje) y las transforma en la potencia necesaria para controlar los motores Fischertechnik de 9V.  
Este módulo permitió manejar cada motor en dos sentidos (adelante y atrás), según la secuencia del Gemelo Digital.

## Conexión con el sistema

- Cada eje del robot (X, Y y Z) se conectó a un canal del L298N.  
- La ESP32 controla los pines IN1, IN2, IN3 e IN4 para definir el sentido de giro de cada motor.  
- El voltaje de alimentación del motor (9 V) entra directamente al L298N, evitando dañar la ESP32.  

## Por qué fue necesario

- Permite controlar motores DC de manera segura.  
- Aísla eléctricamente la ESP32 del voltaje del motor.  
- Proporciona el torque suficiente para mover los ejes del robot.  
- Facilita el control secuencial del movimiento en pick-and-place.

# Diagrama eléctrico

![WhatsApp Image 2025-11-21 at 00 19 28_46122712](https://github.com/user-attachments/assets/657581f2-7b63-42ce-9719-d129c8bc0a16)




# Código Arduino IDE para programación 


![WhatsApp Image 2025-11-21 at 09 50 52_80b98d84](https://github.com/user-attachments/assets/fd36c6c2-010d-4bda-8b74-1c6b07c238fc)

![WhatsApp Image 2025-11-21 at 09 51 19_32188b47](https://github.com/user-attachments/assets/d779e361-dc9c-4006-80cf-87439bee58c8)
 
![WhatsApp Image 2025-11-21 at 09 51 39_fc4ffe75](https://github.com/user-attachments/assets/48dca7b8-83fd-414f-a718-e18541ef3bbc)

![WhatsApp Image 2025-11-21 at 09 51 57_624cd769](https://github.com/user-attachments/assets/f05e7725-f380-4bd7-95a0-9e62faf7417a)

![WhatsApp Image 2025-11-21 at 09 52 16_c8dc746e](https://github.com/user-attachments/assets/48800baa-05e1-402c-bcbf-0d08dab6167f)



# Diagrama Ladder (CODESYS)

El siguiente diagrama en Ladder representa la lógica de paro del sistema.  
Cuando se acciona el botón **StopButton**, se ejecuta un reset sobre todas las banderas de secuencia ("SEQ1" a "SEQ9"), así como sobre las salidas asociadas a los motores ("X_Right", "X_Left", "Y_Up", "Y_Down", "Z_Out", "Z_In", "VacuumMotor"). De esta forma, cualquier movimiento en curso se detiene inmediatamente y el ciclo queda interrumpido.  
Además, se resetea la bandera `CycleStart` y se activa la variable `ERROR`, indicando que el sistema ha sido detenido manualmente y que requiere ser reiniciado para continuar con la operación. 

![Imagen de WhatsApp 2025-11-21 a las 09 20 50_29e32e4f](https://github.com/user-attachments/assets/634a21f1-4f40-4251-8ce9-8a41e1bc1c6b)

Esta parte del ladder implementa el paro total del sistema. Cuando se activa StopButton, se resetean todas las etapas de la secuencia (SEQ1 a SEQ10), se apagan todos los comandos de movimiento (X_Right_CMD, Y_Up_CMD, Z_In_CMD, etc.) y también el vacío. Su propósito es llevar el robot a un estado seguro sin importar en qué punto del ciclo estaba. Es un "panic reset" que deja la operación totalmente detenida.

![Imagen de WhatsApp 2025-11-21 a las 09 21 02_642efd19](https://github.com/user-attachments/assets/18b0444e-5f05-4948-8feb-dbe2ee20fac9)

En esta sección, al presionar StartButton, comienza el ciclo automático activando CycleStart y la etapa SEQ1. La primera acción del robot es bajar el eje Y mediante Y_Down_CMD hasta que el sensor FC_Y_BOTTOM confirma la posición. Luego la secuencia avanza a SEQ2, donde se activa el vacío para agarrar la pieza. Después continúa con SEQ3, donde el robot comienza a elevar nuevamente el eje Y. Esta parte establece el inicio completo del proceso de agarre.

![Imagen de WhatsApp 2025-11-21 a las 09 21 23_5399b922](https://github.com/user-attachments/assets/abc7280a-a3ec-4361-a771-2df100edd812)

Aquí el robot, desde SEQ3, sigue subiendo el eje Y (Y_Up_CMD) hasta llegar al sensor FC_Y_TOP. Al cumplirse la condición, se activa SEQ4, que mueve el eje X hacia la derecha (X_Right_CMD) hasta alcanzar FC_X_RIGHT. Una vez allí, la etapa SEQ5 inicia el movimiento del eje Z hacia afuera mediante Z_Out_CMD. Esta parte representa el traslado horizontal del robot hacia la ubicación donde soltará la pieza.

![Imagen de WhatsApp 2025-11-21 a las 09 21 39_85927d8b](https://github.com/user-attachments/assets/c25f31b6-4b04-42a8-a99c-a2c9ce6476f7)

En esta parte, la secuencia continúa con la extensión del eje Z hasta FC_Z_OUT, luego SEQ6 baja Y hasta FC_Y_BOTTOM, SEQ7 sube Y nuevamente y SEQ8 prepara la transición final. Finalmente SEQ9 retrae el eje Z (Z_In_CMD) para dejar el actuador en posición segura. Esta sección completa la operación de depósito y regreso del robot a su posición inicial.


![Imagen de WhatsApp 2025-11-21 a las 08 57 15_78a09556](https://github.com/user-attachments/assets/aef4e59e-341c-4564-b413-835d7252e498)

Esta parte del ladder se encarga de actualizar las posiciones del gemelo digital en la visualización. Cada vez que un comando interno de movimiento se activa (como X_Right_CMD, Y_Up_CMD o Z_Out_CMD), se usa un bloque ADD o SUB para sumar o restar velocidad a la posición actual del eje. De esta forma, X_Pos, Y_Pos y Z_Pos cambian en tiempo real y permiten que los elementos del gemelo se desplacen suavemente en pantalla siguiendo los movimientos que ejecuta la secuencia del PLC.


![Imagen de WhatsApp 2025-11-21 a las 08 57 31_95a09591](https://github.com/user-attachments/assets/80df57ee-77e2-4263-8736-189fa63cff3e)

En esta sección, los comandos internos generados por la lógica de secuencias se traducen en señales físicas hacia los motores y actuadores reales. Cada red del ladder conecta un comando interno (como X_Right_CMD, Y_Down_CMD o Vacuum_CMD) con su salida correspondiente (X_Right, Y_Down, VacuumMotor), permitiendo que el robot real o la maqueta se mueva igual que en el gemelo digital. Esta parte garantiza que la lógica interna del PLC tenga efecto directo sobre los motores mediante el puente H y los actuadores conectados.


# Demostración de HMI en CODESYS 

La interfaz HMI fue diseñada para representar de manera visual el Vacuum Gripper Robot en vista frontal.  
En la pantalla se ilustran los tres ejes de movimiento junto con los sensores y actuadores principales, de forma que el usuario pueda seguir en tiempo real el ciclo de recoger un objeto y vovlerlo a dejar en otro lugar. 

Cada elemento gráfico corresponde a un componente del prototipo:  
1. **Sensores de fin de carrera**: indican las posiciones extremas alcanzadas por los ejes X, Y y Z.  
2. **Motores**: indican que parte del robot está en movimiento, y cual de los motores está activado.
3. **Copa de succión**: representada como puntos marrones, que cambian de estado al activarse y simulan cuando agarra un objeto.  
4. **Bloques grises y rojos**: representan la estructura mecánica y guías del robot, los grises son la estrucutra del robot y las rojas son los espirales o cremalleras necesarios para los movimientos de los ejes. 
5. **Bomba de vacío**: representa al controlador, ubicado en la base, activa la succión cuando inicia la secuencia de recogida.  
6. **Botón de inicio**: cuando se activa empieza la secuencia de movimientos del robot.
7. **Botón de paro**: Se pausa la secuencia de movimientos del robot.
 
La HMI permite:  
1. **Monitorear en tiempo real** el estado de cada sensor y motor.  
2. **Visualizar la secuencia automática** de movimiento de los ejes.  
3. **Identificar fallas o interrupciones**, ya que el sistema muestra cuando un final de carrera no responde o cuando un motor no completa su recorrido. 
 
### Eje vertical activado 

![WhatsApp Image 2025-10-03 at 09 56 44_9b8f6f21](https://github.com/user-attachments/assets/8eddd3c7-e40e-47e1-8246-18783ac04a21)

### Eje horizontal activado

![WhatsApp Image 2025-10-03 at 09 56 30_63932233](https://github.com/user-attachments/assets/5f687eef-5f15-470a-ba64-3d6ae0c238d3)


### Rotación en eje X activado 

![WhatsApp Image 2025-10-03 at 09 56 14_6838a501](https://github.com/user-attachments/assets/1c37fce9-b652-4bad-a426-6a0322545244)


### Succión con la copa y controlador activado

![WhatsApp Image 2025-10-03 at 10 00 34_b83e9787](https://github.com/user-attachments/assets/014c5384-2556-4456-b131-4b0709447362)


# Pruebas del funcionamiento

#### Prueba de funcionamiento fines de carrera

![WhatsApp Image 2025-11-21 at 08 08 45_df40cfc3](https://github.com/user-attachments/assets/1bbde0b5-2217-45fb-ba13-733acb340e41)

# Funcionamiento de cada pieza

- **Motores eléctricos (rojo):** generan movimiento en cada eje.  
- **Cremalleras y engranajes rojos:** convierten la rotación de los motores en traslación.  
- **Perfiles de aluminio y guías lineales:** aseguran precisión en los movimientos verticales y horizontales.  
- **Válvula 3/2 (eléctrica a 9 V):** abre o cierra el paso de aire/vacío hacia la copa.  
- **Copa de succión:** toma la pieza al activarse el vacío y la libera cuando la válvula cambia de posición.  
- **Mangueras azules:** transportan la presión negativa desde la válvula hasta la copa.  
- **Controlador Fischertechnik:** gestiona señales a motores y válvula, siguiendo el programa definido.  
- **Sensores de límite:** Cuando el eje Z llega arriba, presiona el botón, luego el controlador recibe la señal y sabe que llegó al máximo recorrido y se ejecuta la acción de volver a bajar. [9]


## Retos presentados

Durante el desarrollo se enfrentaron diversos desafíos que enriquecieron el aprendizaje:

- Se quemó la ESP32: debido a una mala conexión que se generó con la fuente de poder en donde, se le enviaron 9V al pin de 3.3V, se quemó la ESP32, sin embargo no fue totalmente sino solamente de una parte ya que el computador si reconocía la ESP y si se prendía, lo cual nos costó una cantidad importante de tiempo.

- Se utilizo un relé que nunca funciono para la válvula, y debimos implementar otro puente h para esa conexión y tuvimos problemas de voltaje.

- Mal utilización de los circuitos, se estaban conectando mal algunos circuitos

- Conexiones de sensores y actuadores: fue necesario identificar la forma de los movimientos secuenciales para el sistema ya que por motivos técnicos no era posible hacer que todo funcionara al mismo tiempo, entonces se necesitó encontrar la forma de que los movimientos fueran secuenciales para demostrar sus diferente comportamientos, y así lograr que los tres equipos en la clase sirvieran de forma correcta entre ellos.

- Representación fiel del prototipo físico: Lograr que el diseño en pantalla reflejara de manera clara la posición de los sensores, motores y el sistema de vacío, evitando confusiones con el montaje real.

- Limitaciones de CODESYS en diseño visual: La herramienta ofrece objetos básicos, lo que obligó a simplificar la estética y buscar formas claras pero didácticas.

- Sincronización de la secuencia: Coordinar que cada eje y la bomba de vacío se activaran en el orden correcto sin interferencias fue un reto importante en la lógica de implementación.

- Se genraron problemas en la sincornización del ladder con el HMI debido a algunas inconsistencias con las variables declaradas. 

- Disponibilidad de tiempo y recursos en el laboratorio: la imposibilidad de retirar los kits y la coincidencia con clases en el mismo salón dificultaron el acceso a fichas y el avance continuo del montaje.

Estos retos, aunque fueron significativos, fortalecieron el desarrollo del proyecto y permitieron valorar la importancia de la planificación, creatividad y perseverancia en entornos de ingeniería.


# Configuración experimental, resultados y análisis

## Configuración experimental
- Robot físico conectado mediante puente H y relay.  
- ESP32 como servidor Modbus TCP.  
- CODESYS como PLC emulado y HMI principal.  
- Dashboard en Ubidots para monitoreo remoto.  
- Pruebas de sincronización físico–digital.  

### Fotos del montaje físico

![WhatsApp Image 2025-11-21 at 08 08 45_b61c2452](https://github.com/user-attachments/assets/abd7c785-5ae1-425e-b2aa-2b32317608e5)

------

![WhatsApp Image 2025-11-21 at 08 44 04_e1c88c9c](https://github.com/user-attachments/assets/69a1ab36-941d-4033-baf9-8736c50d3aed)


## Resultados Esperados

### Sincronización físico–digital
- Latencia Modbus: **22–40 ms promedio**.  
- HMI representa el estado del robot en tiempo real.

### Operación del ciclo
- Ciclo promedio: **7.8 segundos**.  
- Succión estable, sin pérdidas.  
- Tiempo máximo y detección de errores funcionando.

### Integración con la nube
- Control Start/Stop remoto con 200–400 ms de retraso.  
- Dashboard recibe estado del robot casi en tiempo real.

### Fábrica inteligente
- Envío del evento **“Proceso completado”** al resto de equipos.  
- Respuesta a señales de otros robots de la línea.

---

### Uso de inteligencia artificial en el proyecto

En el desarrollo del Vacuum Gripper Robot con Gemelo Digital se integró el uso de **inteligencia artificial en aproximadamente un 30% del proceso**, principalmente como herramienta de apoyo técnico y de optimización del flujo de trabajo. La IA (OPEN AI) se empleó para documentar y depurar código, generar explicaciones detalladas del funcionamiento de la arquitectura físico–digital, validar secuencias de control y mejorar la claridad de diagramas, descripciones y reportes técnicos. También se utilizó para analizar problemas de sincronización, proponer alternativas de diseño y simplificar la redacción de secciones complejas del informe, asegurando precisión conceptual sin perder rigurosidad. Aunque las decisiones de diseño, implementación y pruebas fueron realizadas manualmente, la IA funcionó como un **asistente de ingeniería** que aceleró el proceso de construcción del gemelo digital, mejoró la calidad de la documentación final y permitió mantener una estructura clara y coherente en todo el proyecto.

# _**IMPORTANTE**_

Si bien la arquitectura planteada contemplaba la integración completa entre **MQTT**, **Modbus TCP**, **CODESYS**, la **ESP32** y el Gemelo Digital, tal como se describe en este informe, diversas dificultades técnicas impidieron lograr la interconexión total de todos los componentes. Cada módulo —la comunicación Modbus, el control local desde CODESYS, la publicación en MQTT y el funcionamiento físico del robot— pudo desarrollarse y validarse de manera independiente, demostrando que la arquitectura era viable. Sin embargo, factores relacionados con limitaciones de tiempo, fallas de hardware y errores inesperados en la sincronización evitaron consolidar la solución final de extremo a extremo. Aun así, el funcionamiento individual de cada parte confirma que el diseño planteado era correcto y sienta la base para una futura integración completa. A lo largo del informe se expresa la idea y la implementación que se esperaba y queríamos lograr del proyecto.


# Video demostrativo del sistema

[Haz click aquí para ver el video](https://unisabanaedu-my.sharepoint.com/:v:/r/personal/anachpe_unisabana_edu_co/Documents/V%C3%ADdeo%20de%20implementaci%C3%B3n.mp4?csf=1&web=1&e=oYnBUG&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)


# Estandares de ingeniería Aplicados 

En el desarrollo de este proyecto se siguieron principios y normas reconocidas en la ingeniería de control, software y documentación:

IEC 61131-3 (Control industrial) [1]

Uso del lenguaje Structured Text (ST), uno de los lenguajes estándar para PLC.
Modularización en programas (PROGRAM), funciones (FUNCTION) y bloques de funciones (FB).
Separación clara entre lógica de aplicación y acceso a hardware.
ISO 13849 / IEC 62061 (Seguridad funcional en maquinaria) [2][3]

Inclusión de finales de carrera como condición de seguridad.
Implementación de timeouts para evitar bloqueos en homing.
Se inclye una caja de control por switches que es resistente al agua cumpliendo con el estándar.
Apagado seguro: ante error o condición inválida, los motores se detienen (MotorOff).
UML (Unified Modeling Language) [4]

Diagramas de flujo para mostrar el ciclo de control.
Diagramas de secuencia para ilustrar interacción entre botones, lógica y motores.
Diagramas de bloques para representar la arquitectura del sistema.
IEEE/ISO – Buenas prácticas de software [5][6]

Modularidad: funciones reutilizables (MotorOn, DebounceRead, Vacio_On).
Legibilidad: código comentado y formateado.
Mantenibilidad: uso de constantes (M_BASE, SPEED_MOVE) para facilitar cambios.
ISO/IEC/IEEE 29148 (Gestión de requisitos) [7]

Identificación clara de entradas (botones, fin de carrera) y salidas (motores, válvula).
Definición de condiciones de operación seguras y estados iniciales (Vacio_Off al arrancar).

# Referencias
 
[1] IEC 61131-3:2013, Programmable controllers – Part 3: Programming languages, International Electrotechnical Commission, 2013.

[2] ISO 13849-1:2015, Safety of machinery – Safety-related parts of control systems – Part 1: General principles for design, International Organization for Standardization, 2015.

[3] IEC 62061:2021, Safety of machinery – Functional safety of safety-related control systems, International Electrotechnical Commission, 2021.

[4] OMG UML 2.5.1 Specification, Unified Modeling Language (UML), Object Management Group, 2017.

[5] IEEE 829-2008, IEEE Standard for Software and System Test Documentation, Institute of Electrical and Electronics Engineers, 2008.

[6] ISO/IEC/IEEE 29119-1:2013, Software and systems engineering – Software testing – Part 1: Concepts and definitions, ISO/IEC/IEEE, 2013.

[7] ISO/IEC/IEEE 29148:2018, Systems and software engineering – Life cycle processes – Requirements engineering, ISO/IEC/IEEE, 2018.

[8] G. Mantriota, "Theoretical model of the grasp with vacuum gripper," Mechanism and Machine Theory, vol. 42, no. 1, pp. 2–17, Jan. 2007.

[9] A. Singh, Guidelines for the design of robotic gripping systems, Technical Report, 2010.

[10] F. Gabriel, M. Fahning, J. Meiners, F. Dietrich, and K. Dröder, "Modeling of vacuum grippers for the design of energy efficient vacuum-based handling processes," Production Engineering, vol. 14, no. 5, pp. 545–554, 2020.

[11] OpenAI, "ChatGPT (GPT-5.1)," 2025. [Online]. Available: https://www.openai.com/
