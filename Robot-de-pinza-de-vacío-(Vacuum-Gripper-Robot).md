Los robots con pinzas de vacío se han convertido en una de las soluciones más utilizadas en la automatización industrial. Su aplicación ha permitido sustituir procesos manuales repetitivos por sistemas más rápidos, precisos y seguros, lo que ha transformado sectores completos de la producción.

En la industria automotriz, estos robots se emplean para manipular parabrisas, puertas y piezas metálicas de gran tamaño, garantizando precisión en el ensamblaje y reduciendo riesgos para los operarios. En la alimentaria y de empaques, han acelerado el transporte y clasificación de botellas, cajas y empaques, aumentando significativamente la productividad. En la electrónica, se utilizan para la colocación de microcomponentes en placas de circuito, donde la manipulación manual sería inviable. Asimismo, en la farmacéutica, permiten manejar frascos y blísters bajo condiciones de esterilidad.

La introducción de estos robots ha revolucionado el sector industrial porque ha hecho posible:

* Incrementar la productividad, reduciendo los tiempos de ciclo y operando de manera continua.

* Asegurar la calidad y uniformidad, mediante movimientos controlados con alta precisión.

* Mejorar la seguridad laboral, al minimizar la exposición humana a tareas repetitivas o riesgosas.

* Aumentar la flexibilidad, gracias a la posibilidad de reprogramarlos para distintos productos y procesos.

como lo venimos mencionando un proceso de control industrial que requiere automatización es el pick-and-place con gripper de vacío, ampliamente utilizado en manufactura y empaquetado. Este proceso consiste en detectar una pieza, recogerla mediante succión, transportarla a otra posición y depositarla de forma precisa, repitiéndose de manera continua.

El control de este proceso integra sensores, que confirman la presencia y posición de las piezas; actuadores eléctricos y neumáticos, que ejecutan los movimientos y la sujeción; y un controlador programable, que coordina la secuencia completa.


En este marco, el robot de vacío Fischertechnik representa una versión didáctica de estas tecnologías, diseñada para mostrar en entornos educativos los principios de control, neumática y automatización que en la industria han impulsado la evolución hacia la Industria 4.0.

## Justificación de la automatización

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

- **Motores eléctricos (rojo/azul):** generan movimiento en cada eje.  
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

## Conclusiones

El desarrollo del robot de vacío permitió reproducir un proceso industrial de manipulación de piezas en un entorno académico, aplicando principios de automatización, neumática y control. A pesar de los desafíos encontrados —como la ausencia de fichas específicas, las dificultades para conectar sensores y actuadores, el uso de un controlador antiguo (ROBO TX) con software y cable limitados, y la restricción de tiempo y recursos en el laboratorio— el equipo logró diseñar, construir y programar un sistema funcional. Estos retos fortalecieron la capacidad de adaptación, la resolución de problemas y el trabajo colaborativo, lo que demuestra la pertinencia del proyecto como experiencia formativa.

Como proyección futura, el proyecto abre la posibilidad de integrar un controlador más moderno que facilite la programación, añadir sensores adicionales como visión artificial o RFID para aumentar la autonomía, y migrar hacia plataformas de software actuales como CODESYS o ROS educativo, ampliando así las funcionalidades y escalabilidad del sistema. Además, se propone documentar de forma más detallada el montaje y la programación para que este trabajo pueda ser replicado y mejorado en futuros proyectos académicos.



## Video de operación
Aquí se observa el ciclo de trabajo: recogida, traslado y depósito de la pieza.  

https://github.com/user-attachments/assets/632a10a0-4857-49fb-9363-22254e4cf8ec


## Diagrama de secuencia — Ciclo completo

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Controlador
    participant M as Motores
    participant V as Valvula

    U->>C: Inicia programa
    C->>M: Mover brazo a posicion de recogida
    C->>M: Bajar eje Z
    C->>V: Activar succion
    C->>M: Subir eje Z
    C->>M: Girar a posicion de deposito
    C->>M: Bajar eje Z
    C->>V: Desactivar succion
    C->>M: Subir eje Z
    C->>U: Reportar "pieza depositada"
```

## Código en CODESYS (ST)

```iecst

{********** CONSTANTES Y GLOBALES **********}
VAR_GLOBAL CONSTANT
    (* Motores *)
    M_BASE : INT := 1;
    M_X    : INT := 2;
    M_Z    : INT := 3;

    (* Entradas digitales *)
    I_FC_Z_SUP : INT := 1;   (* fin de carrera superior eje Z *)
    I_BTN_BASE : INT := 2;   (* botón base *)
    I_BTN_X    : INT := 3;   (* botón eje X *)

    (* Salida digital *)
    O_VALVULA  : INT := 1;   (* válvula de vacío *)

    (* Configuración *)
    USE_TOGGLE    : BOOL := TRUE;      (* TRUE=toggle/long-press *)
    LONG_PRESS_MS : TIME := T#800ms;   (* tiempo de long-press *)
    SPEED_MOVE    : INT  := 80;        (* velocidad motores *)
    DIR_BASE_DEF  : INT  := +1;
    DIR_X_DEF     : INT  := +1;
END_VAR

VAR_GLOBAL
    (* Variables a mapear en I/O Mapping o Visualización *)
    DI       : ARRAY[1..8] OF BOOL := FALSE;   (* Entradas Ix *)
    DO_      : ARRAY[1..8] OF BOOL := FALSE;   (* Salidas Ox *)
    AO_Motor : ARRAY[1..3] OF INT  := 0;       (* Velocidades -100..+100 *)
END_VAR

{********** FUNCIONES **********}

FUNCTION ReadDIN : BOOL
VAR_INPUT ch : INT; END_VAR
CASE ch OF
    1: ReadDIN := DI[1];
    2: ReadDIN := DI[2];
    3: ReadDIN := DI[3];
ELSE ReadDIN := FALSE;
END_CASE

FUNCTION WriteDOUT
VAR_INPUT ch : INT; val : BOOL; END_VAR
CASE ch OF
    1: DO_[1] := val;
    2: DO_[2] := val;
    3: DO_[3] := val;
END_CASE

FUNCTION MotorOn
VAR_INPUT m_ch : INT; direction : INT; speed : INT; END_VAR
VAR sgn, spd : INT;
END_VAR
sgn := SEL(direction >= 0, 1, -1);
spd := LIMIT(0, speed, 100);
AO_Motor[m_ch] := sgn * spd;

FUNCTION MotorOff
VAR_INPUT m_ch : INT; END_VAR
AO_Motor[m_ch] := 0;

FUNCTION DebounceRead : BOOL
VAR_INPUT Raw : BOOL; TDebounce : TIME := T#30ms; END_VAR
VAR tonDb : TON; END_VAR
IF Raw THEN tonDb(IN := TRUE, PT := TDebounce) ELSE tonDb(IN := FALSE, PT := TDebounce) END_IF;
DebounceRead := tonDb.Q;

FUNCTION Vacio_On
WriteDOUT(ch := O_VALVULA, val := TRUE);

FUNCTION Vacio_Off
WriteDOUT(ch := O_VALVULA, val := FALSE);

{********** FB TOGGLE/LONG-PRESS **********}
FUNCTION_BLOCK FB_ToggleBtn
VAR_INPUT
    Raw       : BOOL;
    LongPress : TIME := T#800ms;
    InitDir   : INT  := 1;
END_VAR
VAR_OUTPUT
    IsRunning : BOOL;
    Dir       : INT;
END_VAR
VAR
    rTrig, fTrig : R_TRIG;
    tonPress     : TON;
    pressed      : BOOL;
    initDone     : BOOL := FALSE;
END_VAR

IF NOT initDone THEN
    Dir := SEL(InitDir >= 0, 1, -1);
    initDone := TRUE;
END_IF;

rTrig(CLK := Raw);
IF rTrig.Q THEN
    pressed := TRUE;
    tonPress(IN := TRUE, PT := LongPress);
END_IF;

fTrig(CLK := Raw);
IF fTrig.Q THEN
    tonPress(IN := FALSE);
    IF pressed THEN
        IF tonPress.Q THEN
            Dir := -Dir;
            IsRunning := TRUE;
        ELSE
            IsRunning := NOT IsRunning;
        END_IF;
    END_IF;
    pressed := FALSE;
END_IF;

{********** FB MOVE UNTIL **********}
FUNCTION_BLOCK FB_MoveUntil
VAR_INPUT
    Start   : BOOL;
    Cond    : BOOL;
    Timeout : TIME := T#6s;
    Speed   : INT  := 80;
    MCh     : INT;
    Dir     : INT := 1;
END_VAR
VAR_OUTPUT
    Busy  : BOOL;
    Done  : BOOL;
    Error : BOOL;
END_VAR
VAR tonTo : TON; END_VAR

IF Start AND NOT Busy THEN
    Busy := TRUE;
END_IF;

IF Busy THEN
    MotorOn(m_ch := MCh, direction := Dir, speed := Speed);
    tonTo(IN := TRUE, PT := Timeout);

    IF Cond THEN
        Busy := FALSE; Done := TRUE;
    ELSIF tonTo.Q THEN
        Busy := FALSE; Error := TRUE;
    END_IF;
ELSE
    tonTo(IN := FALSE);
    MotorOff(MCh);
END_IF;

{********** PROGRAMA PRINCIPAL **********}
PROGRAM PLC_PRG
VAR
    initDone    : BOOL := FALSE;
    runManual   : BOOL := FALSE;
    homingStart : BOOL := FALSE;

    zsup_db     : BOOL;
    btnBase_db  : BOOL;
    btnX_db     : BOOL;

    fbBase : FB_ToggleBtn(InitDir := DIR_BASE_DEF);
    fbX    : FB_ToggleBtn(InitDir := DIR_X_DEF);
    fbHomeZ : FB_MoveUntil(MCh := M_Z, Dir := +1, Speed := SPEED_MOVE);
END_VAR

(* Entradas con debounce *)
zsup_db    := DebounceRead(ReadDIN(I_FC_Z_SUP));
btnBase_db := DebounceRead(ReadDIN(I_BTN_BASE));
btnX_db    := DebounceRead(ReadDIN(I_BTN_X));

(* Inicialización y homing Z *)
IF NOT initDone THEN
    Vacio_Off();
    initDone := TRUE;
    homingStart := NOT zsup_db;
END_IF;

IF homingStart THEN
    fbHomeZ(Start := TRUE, Cond := zsup_db);
    IF fbHomeZ.Done THEN
        homingStart := FALSE;
        runManual := TRUE;
    ELSIF fbHomeZ.Error THEN
        MotorOff(M_Z);
        runManual := FALSE;
    END_IF;
END_IF;

(* Control manual *)
IF runManual THEN
    IF USE_TOGGLE THEN
        fbBase(Raw := btnBase_db, LongPress := LONG_PRESS_MS);
        fbX(Raw := btnX_db, LongPress := LONG_PRESS_MS);

        IF fbBase.IsRunning THEN MotorOn(M_BASE, fbBase.Dir, SPEED_MOVE) ELSE MotorOff(M_BASE) END_IF;
        IF fbX.IsRunning   THEN MotorOn(M_X,    fbX.Dir,    SPEED_MOVE) ELSE MotorOff(M_X)    END_IF;
    ELSE
        IF btnBase_db THEN MotorOn(M_BASE, DIR_BASE_DEF, SPEED_MOVE) ELSE MotorOff(M_BASE) END_IF;
        IF btnX_db    THEN MotorOn(M_X,    DIR_X_DEF,    SPEED_MOVE) ELSE MotorOff(M_X)    END_IF;
    END_IF;

    IF NOT zsup_db THEN MotorOn(M_Z, +1, SPEED_MOVE) ELSE MotorOff(M_Z) END_IF;
END_IF;
```
## Diagramas de código
### Flujo general
```mermaid
flowchart TB
  A([Arranque]) --> B[Init Vacio_Off]
  B --> C{Check FC_Z_SUP}
  C -- No --> D[Homing Z move_until]
  D -->|OK| E[runManual TRUE]
  D -->|Timeout/Error| Z[Error STOP]
  C -- Yes --> E

  subgraph Manual
    E --> F{USE_TOGGLE}
    F -- Yes --> G[ToggleBtn update BASE/X]
    F -- No --> H[Hold-to-run BASE/X]

    G --> I{BASE running}
    I -- Yes --> J[MotorOn M_BASE]
    I -- No --> K[MotorOff M_BASE]

    G --> L{X running}
    L -- Yes --> M[MotorOn M_X]
    L -- No --> N[MotorOff M_X]

    E --> O{Check FC_Z_SUP}
    O -- No --> P[MotorOn M_Z]
    O -- Yes --> Q[MotorOff M_Z]
  end
```
* Arranque: el sistema inicia apagando la válvula (Vacio_Off).

* Chequeo inicial: revisa si el fin de carrera superior (FC_Z_SUP) está activo.

> * Si NO → ejecuta el homing del eje Z (subir hasta topar).

> * Si el homing termina OK → activa el modo manual (runManual).

> * Si hay timeout/error → se detiene todo y queda en error.

> * Si SÍ (ya estaba arriba) → pasa directo a modo manual.

* Modo Manual:

> * Según la variable USE_TOGGLE, el control se hace en dos formas:

> * Hold-to-run: el motor funciona mientras mantienes el botón.

> * Toggle + long-press: un click enciende/apaga, un long-press invierte la dirección.

* En cualquier caso:

> * Botón Base → controla motor de la base.

> * Botón X → controla motor del eje X.

> * Eje Z → siempre sube hasta que el fin de carrera superior se active (seguridad).
### Secuencia
```mermaid
sequenceDiagram
    participant BTN_BASE as Botón Base
    participant BTN_X as Botón X
    participant FCZ as FC Superior Z
    participant LOG as PLC_PRG
    participant M_BASE as Motor Base
    participant M_X as Motor X
    participant M_Z as Motor Z

    BTN_BASE->>LOG: Debounced
    LOG->>LOG: ToggleBtn BASE update
    BTN_X->>LOG: Debounced
    LOG->>LOG: ToggleBtn X update

    alt BASE activo
        LOG->>M_BASE: MotorOn BASE
    else
        LOG->>M_BASE: MotorOff BASE
    end

    alt X activo
        LOG->>M_X: MotorOn X
    else
        LOG->>M_X: MotorOff X
    end

    alt FC_Z_SUP desactivado
        LOG->>M_Z: MotorOn Z
    else
        LOG->>M_Z: MotorOff Z
    end
```
1. Entradas de botones (Base y X) → se leen y pasan por DebounceRead.

2. FB ToggleBtn procesa:

* Si fue un click corto → cambia el estado ON/OFF.

> * Si fue un long-press → invierte la dirección y enciende.

3. Programa principal (PLC_PRG) decide:

> * Si Base está activo → MotorOn(M_BASE).

> * Si no → MotorOff(M_BASE).

> * Lo mismo con el eje X.

4. Fin de carrera Z:

> * Si no está activo → motor Z sube.

> * Si ya está arriba → motor Z se apaga.
### Bloques
```mermaid
graph LR
    I1[I_FC_Z_SUP] --> PLC
    I2[I_BTN_BASE] --> PLC
    I3[I_BTN_X] --> PLC

    subgraph PLC
        DB[DebounceRead]
        TB1[ToggleBtn BASE]
        TB2[ToggleBtn X]
        MU[MoveUntil Z]
    end

    PLC --> MB[M_BASE]
    PLC --> MX[M_X]
    PLC --> MZ[M_Z]
    PLC --> VALV[O_VALVULA]
```
* Entradas físicas:

> * I_FC_Z_SUP, I_BTN_BASE, I_BTN_X.

* Bloques lógicos:

> * DebounceRead → limpia las entradas.

> * ToggleBtn (para Base y X) → maneja el toggle/long-press.

> * MoveUntil → homing del eje Z.

> * Programa (PLC_PRG): coordina todo.

* Salidas físicas:

> * Motores (M_BASE, M_X, M_Z).

> * Válvula (O_VALVULA).

## Estándares de Ingeniería Aplicados

En el desarrollo de este proyecto se siguieron principios y normas reconocidas en la ingeniería de control, software y documentación:

- **IEC 61131-3 (Control industrial)** [1]  
  - Uso del lenguaje **Structured Text (ST)**, uno de los lenguajes estándar para PLC.  
  - Modularización en **programas (PROGRAM)**, **funciones (FUNCTION)** y **bloques de funciones (FB)**.  
  - Separación clara entre lógica de aplicación y acceso a hardware.  

- **ISO 13849 / IEC 62061 (Seguridad funcional en maquinaria)** [2][3]  
  - Inclusión de **finales de carrera** como condición de seguridad.  
  - Implementación de **timeouts** para evitar bloqueos en homing.  
  - Apagado seguro: ante error o condición inválida, los motores se detienen (`MotorOff`).  

- **UML (Unified Modeling Language)** [4]  
  - Diagramas de **flujo** para mostrar el ciclo de control.  
  - Diagramas de **secuencia** para ilustrar interacción entre botones, lógica y motores.  
  - Diagramas de **bloques** para representar la arquitectura del sistema.  

- **IEEE/ISO – Buenas prácticas de software** [5][6]  
  - **Modularidad**: funciones reutilizables (`MotorOn`, `DebounceRead`, `Vacio_On`).  
  - **Legibilidad**: código comentado y formateado.  
  - **Mantenibilidad**: uso de constantes (`M_BASE`, `SPEED_MOVE`) para facilitar cambios.  

- **ISO/IEC/IEEE 29148 (Gestión de requisitos)** [7]  
  - Identificación clara de **entradas (botones, fin de carrera)** y **salidas (motores, válvula)**.  
  - Definición de condiciones de operación seguras y estados iniciales (`Vacio_Off` al arrancar).  

---

## Referencias

[1] IEC 61131-3:2013, *Programmable controllers – Part 3: Programming languages*, International Electrotechnical Commission, 2013.  

[2] ISO 13849-1:2015, *Safety of machinery – Safety-related parts of control systems – Part 1: General principles for design*, International Organization for Standardization, 2015.  

[3] IEC 62061:2021, *Safety of machinery – Functional safety of safety-related control systems*, International Electrotechnical Commission, 2021.  

[4] OMG UML 2.5.1 Specification, *Unified Modeling Language (UML)*, Object Management Group, 2017.  

[5] IEEE 829-2008, *IEEE Standard for Software and System Test Documentation*, Institute of Electrical and Electronics Engineers, 2008.  

[6] ISO/IEC/IEEE 29119-1:2013, *Software and systems engineering – Software testing – Part 1: Concepts and definitions*, ISO/IEC/IEEE, 2013.  

[7] ISO/IEC/IEEE 29148:2018, *Systems and software engineering – Life cycle processes – Requirements engineering*, ISO/IEC/IEEE, 2018. 

[8] G. Mantriota, "Theoretical model of the grasp with vacuum gripper," Mechanism and Machine Theory, vol. 42, no. 1, pp. 2–17, Jan. 2007.
 
[9] A. Singh, Guidelines for the design of robotic gripping systems, Technical Report, 2010.

[10] F. Gabriel, M. Fahning, J. Meiners, F. Dietrich, and K. Dröder, "Modeling of vacuum grippers for the design of energy efficient vacuum-based handling processes," Production Engineering, vol. 14, no. 5, pp. 545–554, 2020.