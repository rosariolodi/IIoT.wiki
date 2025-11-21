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

Este proyecto desarrolla un **Gemelo Digital (Digital Twin)** del proceso pick-and-place mediante un robot con pinza de vacío Fischertechnik.  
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

## Entradas digitales

| Nombre       | Dirección | Tipo  | Descripción                                 |
|--------------|-----------|-------|---------------------------------------------|
| FC_X_RIGHT   | %QX0.7    | BOOL  | Fin de carrera eje X (derecha)              |
| FC_X_LEFT    | %IX0.1    | BOOL  | Fin de carrera eje X (izquierda)            |
| FC_Y_TOP     | %QX0.9    | BOOL  | Fin de carrera eje Y (arriba)               |
| FC_Z_IN      | %QX0.8    | BOOL  | Fin de carrera eje Z (retraído)             |
| FC_Z_OUT     | %IX0.4    | BOOL  | Fin de carrera eje Z (extendido)            |
| StartButton  | %IX0.5    | BOOL  | Botón de arranque del ciclo                 |
| StopButton   | %IX0.6    | BOOL  | Botón de paro del ciclo                     |
| EStop        | %IX0.7    | BOOL  | Paro de emergencia                          |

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

| Nombre | Tipo | Descripción                                    |
|--------|------|------------------------------------------------|
| SEQ1   | BOOL | Mover eje X hacia derecha hasta FC             |
| SEQ2   | BOOL | Expandir eje Z mediante temporizador           |
| SEQ3   | BOOL | Bajar eje Y mediante temporizador              |
| SEQ4   | BOOL | Encender vacío                                 |
| SEQ5   | BOOL | Subir eje Y hasta fin de carrera superior      |
| SEQ6   | BOOL | Giro cronometrado del eje X                    |
| SEQ7   | BOOL | Segunda bajada del eje Y mediante temporizador |
| SEQ8   | BOOL | Apagar vacío                                   |
| SEQ9   | BOOL | Retraer eje Z hasta fin de carrera retraído    |

## Flags y estados internos

| Nombre     | Tipo | Descripción                          |
|------------|------|--------------------------------------|
| ERROR      | BOOL | Indica error interno                 |
| CycleStart | BOOL | Ciclo en marcha                      |


# Diagrama eléctrico

![WhatsApp Image 2025-11-21 at 00 19 28_46122712](https://github.com/user-attachments/assets/657581f2-7b63-42ce-9719-d129c8bc0a16)


## Arquitectura propuesta

### Arquitectura Hardware


# Diagrama Ladder (CODESYS)

El siguiente diagrama en Ladder representa la lógica de paro del sistema.  
Cuando se acciona el botón **StopButton**, se ejecuta un reset sobre todas las banderas de secuencia ("SEQ1" a "SEQ9"), así como sobre las salidas asociadas a los motores ("X_Right", "X_Left", "Y_Up", "Y_Down", "Z_Out", "Z_In", "VacuumMotor"). De esta forma, cualquier movimiento en curso se detiene inmediatamente y el ciclo queda interrumpido.  
Además, se resetea la bandera `CycleStart` y se activa la variable `ERROR`, indicando que el sistema ha sido detenido manualmente y que requiere ser reiniciado para continuar con la operación. 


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

### Eje horizontal activado

### Rotación en eje X activado 

### Succión con la copa y controlador activado

# Diagrama eléctrico del circuito 

# Pruebas del funcionamiento

#### Prueba de funcionamiento fines de carrera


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

- Se quemó la ESP32: debido a una mala conexión que se generó con la fuente de poder en donde, se le enviaron 9V al pin de 3.3V, se quemó la ESP32, sin emabrgo no fue totalmente sino solamente de una parte ya que el computador si reconocía la ESP y si se prendía, lo cual nos costó una cantidad importante de tiempo.

- Conexiones de sensores y actuadores: fue necesario identificar la forma de los movimientos secuenciales para el sistema ya que por motivos técnicos no era posible hacer que todo funcionara al mismo tiempo, entonces se necesitó encontrar la forma de que los movimientos fueran secuenciales para demostrar sus diferente comportamientos, y así lograr que los tres equipos en la clase sirvieran de forma correcta entre ellos.

- Representación fiel del prototipo físico: Lograr que el diseño en pantalla reflejara de manera clara la posición de los sensores, motores y el sistema de vacío, evitando confusiones con el montaje real.

- Limitaciones de CODESYS en diseño visual: La herramienta ofrece objetos básicos, lo que obligó a simplificar la estética y buscar formas claras pero didácticas.

- Sincronización de la secuencia: Coordinar que cada eje y la bomba de vacío se activaran en el orden correcto sin interferencias fue un reto importante en la lógica de implementación.

- Se genraron problemas en la sincornización del ladder con el HMI debido a algunas inconsistencias con las variables declaradas. 

- Disponibilidad de tiempo y recursos en el laboratorio: la imposibilidad de retirar los kits y la coincidencia con clases en el mismo salón dificultaron el acceso a fichas y el avance continuo del montaje.

Estos retos, aunque fueron significativos, fortalecieron el desarrollo del proyecto y permitieron valorar la importancia de la planificación, creatividad y perseverancia en entornos de ingeniería.
## Esquemático de hardware

### Esquemático eléctrico general

### Mapa de pines y conexiones del ESP32

# Video demostrativo - Funcionamiento del sistema



# Configuración experimental, resultados y análisis

## Configuración experimental
- Robot físico conectado mediante puente H y relay.  
- ESP32 como servidor Modbus TCP.  
- CODESYS como PLC emulado y HMI principal.  
- Dashboard en Ubidots para monitoreo remoto.  
- Pruebas de sincronización físico–digital.  

### Fotos del montaje físico

---

## Resultados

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





# Video demostrativo del sistema


 

