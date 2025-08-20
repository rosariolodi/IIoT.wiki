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
- **Sensores de límite:** Cuando el eje Z llega arriba, presiona el botón, luego el controlador recibe la señal y sabe que llegó al máximo recorrido y se ejecuta la acción de volver a bajar.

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