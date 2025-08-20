# Robot de vacío Fischertechnik (9 V)

## Descripción general
El robot de vacío de Fischertechnik es un manipulador educativo que integra **tres ejes de movimiento** (rotativo, lineal horizontal y lineal vertical) junto con un **gripper neumático de vacío**.  
Su objetivo es **recoger, transportar y depositar** piezas utilizando componentes modulares de Fischertechnik con una alimentación de **9 V DC**, ideal para entornos académicos y de investigación.


## Componentes principales

### 🔹 Estructura y movimiento
- Plataforma giratoria (eje rotativo).  
- Eje lineal horizontal (carro deslizante).  
- Eje lineal vertical (guía con motor).  
- Motores con encoder (M1, M2, M3).  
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
5. **Retorno:** vuelve a la posición inicial o espera la siguiente orden.  


## 📊 Diagramas de secuencia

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
![Base](images/IMG_0220.JPEG)

### 🔹 Paso 2 — Eje vertical
Se montaron los **perfiles de aluminio con cremallera roja** y guías deslizantes.  
Este eje permite subir y bajar el gripper.  
![Eje vertical](images/IMG_0218.JPEG)

### 🔹 Paso 3 — Ensamblaje parcial
En este punto ya estaban ensamblados el eje vertical y parte de la transmisión con engranajes.  
![Montaje intermedio](images/IMG_0219.JPEG)

### 🔹 Paso 4 — Transmisión y engranajes
Se añadieron engranajes de gran diámetro para acoplar el motor de rotación con la plataforma.  
Esto permite que todo el brazo gire.  
![Engranajes](images/IMG_0230.JPEG)

### 🔹 Paso 5 — Neumática
Se instalaron los **cilindros neumáticos** y la **válvula 3/2**.  
El cableado azul corresponde a las mangueras de vacío que alimentan la copa de succión.  
![Neumática](images/IMG_0236.JPEG)

### 🔹 Paso 6 — Copa de succión
Se fijó la **copa de succión blanca** en el extremo del eje horizontal.  
Esta es la encargada de agarrar piezas al generar presión negativa.  
![Copa de succión](images/IMG_0238.JPEG)

### 🔹 Paso 7 — Robot final armado
Vista final del robot con todos los ejes y conexiones montadas.  
![Vista final 1](images/IMG_0237.JPEG)  
![Vista final 2](images/IMG_0239.JPEG)  
![Vista final 3](images/IMG_0240.JPEG)

## Funcionamiento de cada pieza

- **Motores eléctricos (rojo/azul):** generan movimiento en cada eje.  
- **Cremalleras y engranajes rojos:** convierten la rotación de los motores en traslación.  
- **Perfiles de aluminio y guías lineales:** aseguran precisión en los movimientos verticales y horizontales.  
- **Válvula 3/2 (eléctrica a 9 V):** abre o cierra el paso de aire/vacío hacia la copa.  
- **Copa de succión:** toma la pieza al activarse el vacío y la libera cuando la válvula cambia de posición.  
- **Mangueras azules:** transportan la presión negativa desde la válvula hasta la copa.  
- **Controlador Fischertechnik:** gestiona señales a motores y válvula, siguiendo el programa definido.  

## Video de operación
Aquí se observa el ciclo de trabajo: recogida, traslado y depósito de la pieza.  

![Video demostración](videos/IMG_0228.MP4)

## 📊 Diagrama de secuencia — Ciclo completo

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