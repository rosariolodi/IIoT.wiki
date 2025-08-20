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
