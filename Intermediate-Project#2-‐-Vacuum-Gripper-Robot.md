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

La siguiente tabla presenta los requerimientos funcionales (RF) y no funcionales (RNF) del proyecto, considerando aspectos técnicos, económicos, regulatorios, espaciales, de escalabilidad y temporales:



## Diseño arquitectura Vacuum Gripper (9v) fischertechnik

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


# Diagramas de secuencia

## 🔹 Ciclo de recogida

## 🔹 Ciclo de depósito

# Variables y direccionamiento 

El control del robot de vacío se basa en un conjunto de **variables globales** que permiten controlar las entradas de sensores y pulsadores, las salidas hacia motores y actuadores, así como secuencias que coordinan el ciclo completo. Son las siguientes: 



## Entradas digitales
| Nombre       |  Location | Tipo  | Descripción                             |
|--------------|-----------|-------|-----------------------------------------|
| FC_X_RIGHT   | %IX0.0    | BOOL  | Fin de carrera eje X (derecha)          |
| FC_Y_TOP     | %IX0.2    | BOOL  | Fin de carrera eje Y (arriba)           |
| FC_Z_IN      | %IX0.3    | BOOL  | Fin de carrera eje Z (retraído)         |
| FC_Z_OUT     | %IX0.4    | BOOL  | Fin de carrera eje Z (extendido)        |
| StartButton  | %IX0.5    | BOOL  | Botón de arranque del ciclo             |
| StopButton   | %IX0.6    | BOOL  | Botón de paro normal                    |
| EStop        | %IX0.7    | BOOL  | Paro de emergencia                      |



## Salidas digitales
| Nombre      | Dirección | Tipo  | Descripción                                  |
|-------------|-----------|-------|----------------------------------------------|
| X_Right     | %QX0.0    | BOOL  | Motor X, sentido derecha                     |
| X_Left      | %QX0.1    | BOOL  | Motor X, sentido izquierda                   |
| Y_Up        | %QX0.2    | BOOL  | Motor Y sube                                 |
| Y_Down      | %QX0.3    | BOOL  | Motor Y baja (controlado por temporizador)   |
| Z_Out       | %QX0.4    | BOOL  | Motor Z expande                              |
| Z_In        | %QX0.5    | BOOL  | Motor Z retrae                               |
| VacuumMotor | %QX0.6    | BOOL  | Motor azul de vacío (succión)                |



## Banderas internas de secuencia
| Nombre | Tipo  | Descripción                                            |
|--------|-------|--------------------------------------------------------|
| SEQ1   | BOOL  | Mover eje X hacia derecha hasta fin de carrera         |
| SEQ2   | BOOL  | Expandir eje Z con temporizador                        |
| SEQ3   | BOOL  | Bajar eje Y con temporizador                           |
| SEQ4   | BOOL  | Encender vacío                                         |
| SEQ5   | BOOL  | Subir eje Y hasta fin de carrera superior              |
| SEQ6   | BOOL  | Giro cronometrado de eje X                             |
| SEQ7   | BOOL  | Bajar eje Y con temporizador                           |
| SEQ8   | BOOL  | Apagar vacío                                           |
| SEQ9   | BOOL  | Retraer eje Z hasta fin de carrera retraído            |
| FC_X_Right_DELAYED | BOOL | Fin de carrera X con retardo simulado       |
| FC_Y_UP_DELAYED    | BOOL | Fin de carrera Y con retardo simulado       |



## Temporizadores
| Nombre       | Tipo | Descripción                               |
|--------------|------|-------------------------------------------|
| T_Z_EXP      | TON  | Tiempo de expansión del eje Z             |
| T_Y_DOWN1    | TON  | Tiempo de bajada inicial del eje Y        |
| T_X_ROT      | TON  | Tiempo de giro del eje X                  |
| T_Y_DOWN2    | TON  | Tiempo de segunda bajada del eje Y        |
| T_FC_X_DELAY | TON  | Retardo de 3s para fin de carrera X       |
| T_FC_Y_DELAY | TON  | Retardo de 3s para fin de carrera Y       |
| T_FC_Z_DELAY | TON  | Retardo de 3s para fin de carrera Z       |


## Flags y estados internos
| Nombre     | Tipo | Descripción                              |
|------------|------|------------------------------------------|
| ERROR      | BOOL | Indica error interno (no hay alarma física) |
| CycleStart | BOOL | Flag de ciclo en marcha                  |
| ELAPSED_X  | TIME | Tiempo transcurrido eje X                |
| ELAPSED_Y  | TIME | Tiempo transcurrido eje Y                |
| ELAPSED_Z  | TIME | Tiempo transcurrido eje Z                |

# Diagrama Ladder (CODESYS)


# Demostración de HMI en CODESYS 

La interfaz HMI fue diseñada para representar de manera visual el **robot de vacío Fischertechnik** en vista superior.  
En la pantalla se ilustran los **tres ejes de movimiento** (rotación X, traslación Y y vertical Z) junto con los sensores y actuadores principales, de forma que el usuario pueda seguir en tiempo real el ciclo de recoger un objeto y vovlerlo a dejar en otro lugar. 

<img width="700" height="560" alt="image" src="https://github.com/user-attachments/assets/7ac93f5d-b0ae-486b-adf7-1c90903f2711" />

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

De esta manera, el operador puede comprender la relación entre la lógica del PLC y el movimiento físico del prototipo, facilitando la validación y el aprendizaje en entornos educativos.

### Eje vertical activado 

### Eje horizontal activado

### Rotación en eje Z activado 

### Succión con la copa y controlado activada

# Diagrama OpenPLC

# Diagrama eléctrico  

# Pruebas del funcionamiento



# Funcionamiento del sistema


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

- Conexiones de interruptores: se conectar los interruptores de manera que estaban haciendo corto circuito, generando diversos problemas, y no permitiendo un buen movimiento del robot.

- Conexiones de sensores y actuadores: fue necesario identificar la forma de los movimientos secuenciales para el sistema ya que por motivos técnicos no era posible hacer que todo funcionara al mismo tiempo, entonces se necesitó encontrar la forma de que los movimientos fueran secuenciales para demostrar sus diferente comportamientos.

- Limitaciones del controlador Fischertechnik ROBO TX: al ser una versión antigua, resultó complejo encontrar un programa compatible, además de no contar inicialmente con el software y el cable de conexión adecuados.

- Disponibilidad de tiempo y recursos en el laboratorio: la imposibilidad de retirar los kits y la coincidencia con clases en el mismo salón dificultaron el acceso a fichas y el avance continuo del montaje.

Estos retos, aunque fueron significativos, fortalecieron el desarrollo del proyecto y permitieron valorar la importancia de la planificación, creatividad y perseverancia en entornos de ingeniería.

# Video demostrativo 

# Estandares de ingeniería Aplicados 

# Referencias
 
