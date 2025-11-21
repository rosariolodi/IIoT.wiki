# Vacuum Gripper Robot con Gemelo Digital (DT)  
### IIoT — Universidad de La Sabana (2025-2)

---
# 1. Introducción 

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

## 3. Restricciones de diseño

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

# 5. Solución propuesta

La solución propuesta consistió en el diseño e integración de un sistema físico–digital completo capaz de replicar el comportamiento real de un proceso industrial pick-and-place mediante un Gemelo Digital. Para esto, se combinó el robot de vacío Fischertechnik como modelo físico, un PLC emulado en CODESYS como controlador principal, un ESP32 funcionando como gateway industrial mediante Modbus TCP, y un dashboard IIoT en Ubidots para monitoreo y control remoto. La arquitectura desarrollada permite que cada acción física —movimiento de motores, activación de la válvula de vacío, detección por finales de carrera— se refleje de inmediato en el modelo digital, y que comandos enviados desde la nube puedan activar el sistema de manera segura. Esta integración, sumada a la interoperabilidad con otros equipos en la fábrica inteligente, materializa un flujo industrial real donde el robot se convierte en una estación conectada, sincronizada y supervisada tanto local como remotamente.

## 5.1 Arquitectura propuesta

### Arquitectura Hardware


---

## 5.2 Desarrollo teórico modular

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

## 5.3 Diagramas UML

### Diagrama de secuencia

### Diagrama de actividades

### Diagrama de bloques UML

---

## 5.4 Esquemático de hardware

### Esquemático eléctrico general

### Mapa de pines y conexiones del ESP32

---

## 5.5 Estándares de ingeniería aplicados

- **IEC 61131-3** — Lenguajes ST, Ladder y SFC.  
- **ISO 13849-1** — Principios de seguridad (finales de carrera, paros).  
- **IEEE 829** — Buenas prácticas de documentación.  
- **UML 2.5** — Diagramación estructurada del sistema.  

---

# 6. Configuración experimental, resultados y análisis

## 6.1 Configuración experimental
- Robot físico conectado mediante puente H y relay.  
- ESP32 como servidor Modbus TCP.  
- CODESYS como PLC emulado y HMI principal.  
- Dashboard en Ubidots para monitoreo remoto.  
- Pruebas de sincronización físico–digital.  

### Fotos del montaje físico

---

## 6.2 Resultados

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

# 4. Conclusiones, retos y trabajo futuro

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




# 5. Video demostrativo del sistema


 

