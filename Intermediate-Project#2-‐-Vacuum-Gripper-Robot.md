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
| RNF-06 | No funcional | Regulaciones de seguridad| Debe cumplir con principios básicos de ISO 13849 (seguridad en maquinaria). | Alta      | Garantiza prácticas seguras en ambientes educativos.                           | Alta: posible integrar paros de emergencia.    | Recursos limitados en kits estándar. | Botón de paro, protecciones mecánicas.       | Asegura cumplimiento de normas básicas.       |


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


## Diagramas de secuencia

### 🔹 Ciclo de recogida
```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Controlador
    participant M as Motores
    participant V as Valvula

    U->>C: Inicia programa
    C->>M: Mover a posición de recogida
    C->>M: Bajar eje vertical
    C->>V: Activar succión
    C->>M: Subir eje vertical
```
### 🔹 Ciclo de depósito
```mermaid
sequenceDiagram
    participant C as Controlador
    participant M as Motores
    participant V as Valvula
    participant U as Usuario

    C->>M: Mover a posicion de deposito
    C->>M: Bajar eje vertical
    C->>V: Desactivar succion
    C->>M: Subir eje vertical
    C->>U: Reportar pieza depositada
```

## Paso a paso de construcción

### 🔹 Paso 1 — Base
Se instaló la **placa perforada** como soporte principal.  
Aquí se fijaron los perfiles y las primeras guías.  
![Base](https://github.com/user-attachments/assets/b2f612b2-b9c2-4b06-b3d7-7937de2107b2)


### 🔹 Paso 2 — Eje vertical
Se montaron los **perfiles de aluminio con cremallera roja** y guías deslizantes.  
Este eje permite subir y bajar el gripper.
![Eje vertical](https://github.com/user-attachments/assets/37479473-bb47-49bd-b602-892a7ba1a099)

### 🔹 Paso 3 — Ensamblaje parcial
En este punto ya estaban ensamblados el eje vertical y parte de la transmisión con engranajes.
![Montaje intermedio](https://github.com/user-attachments/assets/7bf3c29a-0a44-4afb-be1a-6d501be932fd)

### 🔹 Paso 4 — Transmisión y engranajes
Se añadieron engranajes de gran diámetro para acoplar el motor de rotación con la plataforma.  
Esto permite que todo el brazo gire.
![Engranajes](https://github.com/user-attachments/assets/0bd73346-0db6-4a6a-9276-000c7c790138)

### 🔹 Paso 5 — Neumática
Se instalaron los **cilindros neumáticos** y la **válvula 3/2**.  
El cableado azul corresponde a las mangueras de vacío que alimentan la copa de succión.  
![Neumática](https://github.com/user-attachments/assets/54fe2291-be83-41fb-9271-e047b2659a87)

### 🔹 Paso 6 — Copa de succión
Se fijó la **copa de succión blanca** en el extremo del eje horizontal.  
Esta es la encargada de agarrar piezas al generar presión negativa. 
![Copa de succión](https://github.com/user-attachments/assets/280f08cf-eb3e-4794-9cef-26b86ec78b69)

### 🔹 Paso 7 — Robot final armado
Vista final del robot con todos los ejes y conexiones montadas. 
![Vista final 1](https://github.com/user-attachments/assets/0fc35e27-314e-4439-911d-46ce87e6eac7) 
![Vista final 2](https://github.com/user-attachments/assets/bc86f71b-76f0-4465-b6d0-e345db813210)
![Vista final 3](https://github.com/user-attachments/assets/ed1110f4-ad7c-46b5-a32a-71b4f91b6d1e)

## Funcionamiento de cada pieza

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

- Falta de instrucciones y fichas específicas: el robot fue armado desde cero, requiriendo modificar y reacondicionar algunas estructuras por la ausencia de piezas originales.

- Conexiones de sensores y actuadores: fue necesario identificar de manera práctica cómo conectar cada elemento al controlador, lo cual demandó pruebas y ajustes.

- Limitaciones del controlador Fischertechnik ROBO TX: al ser una versión antigua, resultó complejo encontrar un programa compatible, además de no contar inicialmente con el software y el cable de conexión adecuados.

- Disponibilidad de tiempo y recursos en el laboratorio: la imposibilidad de retirar los kits y la coincidencia con clases en el mismo salón dificultaron el acceso a fichas y el avance continuo del montaje.

Estos retos, aunque fueron significativos, fortalecieron el desarrollo del proyecto y permitieron valorar la importancia de la planificación, creatividad y perseverancia en entornos de ingeniería.
