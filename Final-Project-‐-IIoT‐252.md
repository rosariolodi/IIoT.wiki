# Proyecto Final – Vacuum Gripper Robot con Gemelo Digital (DT)  
### IIoT — Universidad de La Sabana (2025-2)

---

# 1. Resumen general, motivación y justificación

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

# 2. Solución propuesta

La solución propuesta consistió en el diseño e integración de un sistema físico–digital completo capaz de replicar el comportamiento real de un proceso industrial pick-and-place mediante un Gemelo Digital. Para esto, se combinó el robot de vacío Fischertechnik como modelo físico, un PLC emulado en CODESYS como controlador principal, un ESP32 funcionando como gateway industrial mediante Modbus TCP, y un dashboard IIoT en Ubidots para monitoreo y control remoto. La arquitectura desarrollada permite que cada acción física —movimiento de motores, activación de la válvula de vacío, detección por finales de carrera— se refleje de inmediato en el modelo digital, y que comandos enviados desde la nube puedan activar el sistema de manera segura. Esta integración, sumada a la interoperabilidad con otros equipos en la fábrica inteligente, materializa un flujo industrial real donde el robot se convierte en una estación conectada, sincronizada y supervisada tanto local como remotamente.

## 2.1 Restricciones de diseño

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
- El robot ocupa una base reducida, por lo que la electrónica se distribuyó debajo para evitar interferencias mecánicas.

### Escalabilidad
- La arquitectura permite agregar sensores adicionales, visión artificial, más actuadores y otros protocolos (MQTT, OPC UA).

### Temporales
- El ciclo pick-and-place debía ser estable y reproducible en menos de 10 segundos.  
- Todo el sistema físico–digital se construyó en menos de un mes.

---

## 2.2 Arquitectura propuesta

### Arquitectura Hardware


---

## 2.3 Desarrollo teórico modular

### Módulo 1 — Control Secuencial en CODESYS  
Basado en un SFC industrial con etapas de:  
Homing → Pick → Levante → Transporte → Depósito → Retorno.

### Módulo 2 — Servidor Modbus TCP en ESP32  
- Mapas de coils y registros para motores, válvula y finales de carrera.  
- Lectura/escritura sincronizada con el PLC emulado.

### Módulo 3 — Circuito de potencia  
- L298N para motores X, Y y Z.  
- Relay de 5V para la válvula de vacío.  
- Separación lógica/potencia y GND común.

### Módulo 4 — Dashboard IIoT  
Variables enviadas a Ubidots:  
- Estado de motores  
- Estado de válvula  
- Estado de finales de carrera  
- Comandos Start/Stop remotos  
- Flags de ciclo y alarmas  

### Módulo 5 — Integración en la Fábrica Inteligente  
- El robot envía un flag de “ciclo completado” a la nube.  
- Otros equipos consumen el dato para activar su proceso.  
- El robot también responde a señales externas.

---

## 2.4 Diagramas UML

### Diagrama de secuencia (Título para insertar imagen)
**_(Aquí insertar imagen del diagrama de secuencia)_**

### Diagrama de actividades (Título para insertar imagen)
**_(Aquí insertar imagen del diagrama de actividades)_**

### Diagrama de bloques UML (Título para insertar imagen)
**_(Aquí insertar imagen del diagrama de bloques)_**

---

## 2.5 Esquemático de hardware

### Esquemático eléctrico general (Título para insertar imagen)
**_(Aquí insertar el esquemático completo con ESP32, puente H y relays)_**

### Mapa de pines y conexiones del ESP32 (Título para insertar imagen)
**_(Aquí insertar tabla o diagrama de pines)_**

---

## 2.6 Estándares de ingeniería aplicados

- **IEC 61131-3** — Lenguajes ST, Ladder y SFC.  
- **ISO 13849-1** — Principios de seguridad (finales de carrera, paros).  
- **IEEE 829** — Buenas prácticas de documentación.  
- **UML 2.5** — Diagramación estructurada del sistema.  

---

# 3. Configuración experimental, resultados y análisis

## 3.1 Configuración experimental
- Robot físico conectado mediante puente H y relay.  
- ESP32 como servidor Modbus TCP.  
- CODESYS como PLC emulado y HMI principal.  
- Dashboard en Ubidots para monitoreo remoto.  
- Pruebas de sincronización físico–digital.  

### Fotos del montaje físico (Título para insertar imágenes)
**_(Aquí insertar fotos del robot completo y las conexiones)_**

---

## 3.2 Resultados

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

# 4. Autoevaluación del protocolo de pruebas

| Prueba | Resultado | Comentario |
|--------|-----------|------------|
| Movimiento eje X | ✔ | Detención segura por fin de carrera |
| Movimiento eje Y | ✔ | Dos movimientos controlados por temporizadores |
| Movimiento eje Z | ✔ | Timeout operativo implementado |
| Activación de vacío | ✔ | Relay estable |
| Comunicación Modbus | ✔ | Sin pérdidas de paquetes |
| HMI | ✔ | Muestra estados coherentes |
| Ubidots | ✔ | Control remoto confiable |
| Integración con otros robots | ✔ | Sin interferencias ni mensajes duplicados |


# 5. Conclusiones, retos y trabajo futuro

## Conclusiones
- Se implementó un **Gemelo Digital real**, conectando hardware físico, PLC virtual, gateway ESP32 y la nube.  
- La arquitectura permitió control estable del robot y visualización instantánea.  
- La integración con otros equipos demostró interoperabilidad tipo Industria 4.0.

## Retos
- Ruido eléctrico afectando sensores en etapas tempranas.  
- Ajustes de temporización para evitar choques mecánicos.  
- Gestión de voltajes 3.3V ↔ 9V.  
- Latencias iniciales por WiFi.

## Trabajo futuro
- Migración a **OPC UA** o **MQTT industrial**.  
- Integración de visión artificial.  
- Optimización energética del sistema de vacío.  
- Expansión a más estaciones tipo SCADA.

## Referencias
_(Agregar luego las referencias utilizadas por el equipo.)_

---

# 6. Anexos

### Código CODESYS

### Código ESP32

### Diagramas UML

### Esquemático eléctrico


# 7. Video demostrativo del sistema



# Roles y contribuciones del equipo

| Integrante | Contribuciones |
|------------|----------------|
| Integrante 1 | Ensamble físico, puente H, cableado, válvula |
| Integrante 2 | Programación CODESYS, SFC, HMI |
| Integrante 3 | Programación ESP32, Modbus TCP |
| Integrante 4 | Dashboard Ubidots, integración en nube |
| Todos | Pruebas, integración, documentación y video |


 

