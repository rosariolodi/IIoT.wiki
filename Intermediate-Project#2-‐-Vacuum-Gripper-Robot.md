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

| Código | Tipo         | Nombre                   | Descripción                                                                 | Prioridad | Justificación                                                                 | Viabilidad técnica                             | Restricciones                        | Recursos requeridos                          | Impacto                                                                 |
|--------|--------------|--------------------------|-----------------------------------------------------------------------------|-----------|--------------------------------------------------------------------------------|-----------------------------------------------|-------------------------------------|---------------------------------------------|------------------------------------------------------------------------|
| RF-01  | Funcional    | Movimiento en 3 ejes     | El sistema debe controlar base rotativa, eje horizontal y eje vertical.     | Alta      | Es la base del proceso pick-and-place.                                         | Alta: motores Fischertechnik disponibles.      | Alimentación 9V DC.                 | Motores, guías, engranajes.                  | Sin este requisito no hay manipulación precisa. |
| RF-02  | Funcional    | Sujeción por vacío       | El sistema debe activar/desactivar vacío en la copa de succión.             | Alta      | Permite recoger y liberar piezas con precisión.                                | Alta: válvula 3/2 y bomba neumática disponibles.| Depende del sellado hermético.       | Válvula, bomba, copa de succión.             | Crítico: sin vacío no hay manipulación.       |
| RF-03  | Funcional    | Controlador programable  | El sistema debe operar con controlador TXT o Codesys.                       | Alta      | Asegura control centralizado y educativo.                                      | Alta: compatibilidad confirmada.               | Limitación de puertos I/O.           | PLC educativo / PC con Codesys.              | Garantiza usabilidad en entornos académicos.  |
| RNF-01 | No funcional | Seguridad de operación   | El sistema debe incluir finales de carrera y apagado por error.             | Alta      | Evita accidentes y daños mecánicos.                                            | Alta: sensores incluidos en kit.               | Espacio reducido para sensores.      | Sensores de límite, cableado.                | Impacto directo en seguridad del usuario.     |
| RNF-02 | No funcional | Costo reducido           | El sistema debe mantenerse dentro del presupuesto académico (<USD 500).     | Alta      | Viabilidad económica para instituciones educativas.                            | Alta: uso de módulos estándar Fischertechnik.   | Precio de kits en el mercado.        | Kit base + neumática.                        | Determina posibilidad de adopción en aulas.   |
| RNF-03 | No funcional | Escalabilidad            | El sistema debe permitir integrar sensores adicionales (visión, RFID).      | Media     | Extiende funcionalidad en proyectos de investigación.                          | Media: limitado por puertos disponibles.       | Restricción de espacio físico.       | Sensores extra, módulos I/O.                 | Fomenta investigación y personalización.      |
| RNF-04 | No funcional | Tiempo de ciclo          | El ciclo de recogida-transporte-depósito debe ser menor a 10 s.             | Media     | Simula realismo industrial frente a procesos productivos.                      | Media: depende de velocidad de motores 9V.     | Limitación de potencia en motores.   | Motores Fischertechnik.                      | Mejora la experiencia didáctica.              |
| RNF-05 | No funcional | Compatibilidad educativa | El diseño debe ser fácil de usar en entornos académicos.                    | Alta      | Facilita aprendizaje en control industrial y neumática.                        | Alta: estructura modular del kit.              | Limitaciones de software.            | Controlador TXT, Codesys, PC.                | Impacto positivo en adopción universitaria.   |
| RNF-06 | No funcional | Regulaciones de seguridad| Debe cumplir con principios básicos de ISO 13849 (seguridad en maquinaria). | Alta      | Garantiza prácticas seguras en ambientes educativos.                           | Alta: posible integrar paros de emergencia.    | Recursos limitados en kits estándar. | Botón de paro, protecciones mecánicas.       | Asegura cumplimiento de normas básicas.       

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


# Diagrama de secuencia

El diagrama SFC coordina el ciclo pick-and-place del robot de vacío a 9 V. Parte en S001 apagando todas las salidas; luego referencia Y y Z (S002–S003), posiciona X en el punto de toma (S004), baja Y por tiempo (S005) y extiende Z hasta su fin de carrera (S006). Activa el vacío y espera estabilización (S007), retrae Z (S008) y eleva Y hasta tope (S009). Después traslada en X al punto de depósito por tiempo (S010), vuelve a bajar Y (S011), apaga el vacío (S012) y finalmente sube Y a tope (S013). Cada paso usa SET/RESET de Output0_x para asegurar que solo un sentido de cada eje esté activo, y las transiciones Input0_x combinan fines de carrera y temporizadores para garantizar seguridad y repetibilidad del proceso.

<img width="381" height="783" alt="diagrama secuencial" src="https://github.com/user-attachments/assets/6c381f47-0384-48e1-821e-febffe454479" />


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

El siguiente diagrama en Ladder representa la lógica de paro del sistema.  
Cuando se acciona el botón **StopButton**, se ejecuta un reset sobre todas las banderas de secuencia ("SEQ1" a "SEQ9"), así como sobre las salidas asociadas a los motores ("X_Right", "X_Left", "Y_Up", "Y_Down", "Z_Out", "Z_In", "VacuumMotor"). De esta forma, cualquier movimiento en curso se detiene inmediatamente y el ciclo queda interrumpido.  
Además, se resetea la bandera `CycleStart` y se activa la variable `ERROR`, indicando que el sistema ha sido detenido manualmente y que requiere ser reiniciado para continuar con la operación. 

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/41832d78-3fa6-4c5b-822a-598c995d6e5e" />

Este segmento de ladder controla el inicio del ciclo y las dos primeras etapas de la secuencia. Al presionar Start, se activa la bandera CycleStart y comienza "SEQ1", que mueve el eje X hacia la derecha hasta que el temporizador "T_FC_X_DELAY" simula la llegada al final de carrera. Una vez cumplida esta condición, se desactiva "SEQ1" y se activa "SEQ2", encargada de la expansión del eje Z mediante el temporizador "T_Z_EXP", manteniendo el motor activo por el tiempo definido antes de pasar a la siguiente etapa.

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/e96b0431-a9fc-4475-a768-9ec84d8d34c1" />

Este bloque corresponde a las etapas "SEQ3", "SEQ4" y "SEQ5" del ciclo. En SEQ3 se activa el temporizador "T_Y_DOWN1", que hace descender el eje Y durante un tiempo definido; al cumplirse, se avanza a "SEQ4", donde se enciende el "VacuumMotor" para generar succión y sujetar la pieza. Luego la secuencia pasa a "SEQ5", donde mediante el temporizador "T_FC_Y_DELAY" se simula la llegada al final de carrera superior, activando el motor en sentido contrario (Y_Up) para elevar la pieza y dar paso a la siguiente etapa (SEQ6).

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/30be48df-f610-4e67-86ea-4e63bf15d7ce" />

En este bloque se completan las últimas etapas del ciclo. En SEQ6 se activa el temporizador "T_X_ROT", que controla el giro cronometrado del eje X antes de avanzar a "SEQ7". Luego, en "SEQ7", el eje Y desciende por un tiempo definido mediante "T_Y_DOWN2", permitiendo la colocación de la pieza. Posteriormente, "SEQ8" apaga el "VacuumMotor", liberando la pieza, y finalmente en "SEQ9" el eje Z se retrae hasta el final de carrera "FC_Z_IN". Al cumplirse esta condición, la secuencia resetea "CycleStart", dejando el sistema listo para un nuevo ciclo de operación.

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/e61e86f6-f31f-4a35-843d-be312dcbd9ca" />

# Demostración de HMI en CODESYS 

La interfaz HMI fue diseñada para representar de manera visual el Vacuum Gripper Robot en vista frontal.  
En la pantalla se ilustran los tres ejes de movimiento junto con los sensores y actuadores principales, de forma que el usuario pueda seguir en tiempo real el ciclo de recoger un objeto y vovlerlo a dejar en otro lugar. 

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

### Eje vertical activado 

![WhatsApp Image 2025-10-03 at 09 56 44_9b8f6f21](https://github.com/user-attachments/assets/8eddd3c7-e40e-47e1-8246-18783ac04a21)

### Eje horizontal activado

![WhatsApp Image 2025-10-03 at 09 56 30_63932233](https://github.com/user-attachments/assets/5f687eef-5f15-470a-ba64-3d6ae0c238d3)


### Rotación en eje X activado 

![WhatsApp Image 2025-10-03 at 09 56 14_6838a501](https://github.com/user-attachments/assets/1c37fce9-b652-4bad-a426-6a0322545244)


### Succión con la copa y controlador activado

![WhatsApp Image 2025-10-03 at 10 00 34_b83e9787](https://github.com/user-attachments/assets/014c5384-2556-4456-b131-4b0709447362)

# Diagrama eléctrico del circuito 

El diagrama eléctrico mostrado corresponde a la validación física del robot de vacío con una alimentación de **9 V DC**.  
En él se observa la conexión de los **pulsadores Start y Stop**, que permiten el control manual del ciclo, así como la distribución de la energía hacia los diferentes **motores de giro, eje Y, eje X y eje Z, la bomba de vacío**. Cada motor está protegido y gobernado mediante interruptores que simulan la lógica secuencial del PLC, permitiendo comprobar el funcionamiento de los actuadores sin necesidad del controlador programable.  
De esta manera, el circuito asegura que los movimientos puedan ejecutarse en orden, validando la secuencia de trabajo y la respuesta de los componentes antes de implementar el programa definitivo en CODESYS.

<img width="500" height="600" alt="image" src="https://github.com/user-attachments/assets/fc7d194f-d3b9-4e59-a939-e0b5c32fe6c1" />
 
# Pruebas del funcionamiento

#### Prueba de funcionamiento fines de carrera

https://github.com/user-attachments/assets/78f2728f-54da-4e7d-b6ca-815f7ce55162

#### Prueba de funcionamiento eje horizontal

https://github.com/user-attachments/assets/de0e50aa-2315-46dd-bb1a-0183578c3dff

#### Prueba de funcionamiento eje Vertical

https://github.com/user-attachments/assets/cc9dc9b0-3699-46c7-9e80-3ecf01fddbae

#### Prueba de funcionamiento Rotación Robot

https://github.com/user-attachments/assets/b34deb65-6425-4d56-b4ee-008d93870471

#### Prueba de Succión con el controlador

https://github.com/user-attachments/assets/c2313c27-b92d-412e-ae6b-152734e5bce8

#### Prueba de funcionamiento del circuito 

https://github.com/user-attachments/assets/a066d0f1-7eb5-4876-af0c-8c2c26dacedc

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

- Conexiones de interruptores: se conectaron los interruptores de manera que estaban haciendo corto circuito, generando diversos problemas, y no permitiendo un buen movimiento del robot.

- Conexiones de sensores y actuadores: fue necesario identificar la forma de los movimientos secuenciales para el sistema ya que por motivos técnicos no era posible hacer que todo funcionara al mismo tiempo, entonces se necesitó encontrar la forma de que los movimientos fueran secuenciales para demostrar sus diferente comportamientos.

- Representación fiel del prototipo físico: Lograr que el diseño en pantalla reflejara de manera clara la posición de los sensores, motores y el sistema de vacío, evitando confusiones con el montaje real.

- Limitaciones de CODESYS en diseño visual: La herramienta ofrece objetos básicos, lo que obligó a simplificar la estética y buscar formas claras pero didácticas.

- Sincronización de la secuencia: Coordinar que cada eje y la bomba de vacío se activaran en el orden correcto sin interferencias fue un reto importante en la lógica de implementación.

- Disponibilidad de tiempo y recursos en el laboratorio: la imposibilidad de retirar los kits y la coincidencia con clases en el mismo salón dificultaron el acceso a fichas y el avance continuo del montaje.

Estos retos, aunque fueron significativos, fortalecieron el desarrollo del proyecto y permitieron valorar la importancia de la planificación, creatividad y perseverancia en entornos de ingeniería.

# Video demostrativo - Funcionamiento del sistema

[Haz Click aquí para ver el video demostrativo](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/anachpe_unisabana_edu_co/EeDWI3k82zNLoYW82Uhj95EBQBXbMxaPw3AihtPLJNu2vg?e=WgOoHW&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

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

