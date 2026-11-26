---
layout: default
title: "05 Problemas y soluciones"
nav_order: 7
---

# Problemas y soluciones
{: .fs-9 }

Registro de los problemas que cambiaron el diseño entre v1 y v3
{: .fs-6 .fw-300 }

**Equipo:** JPM · JPB | Diseño de Moda · Ingeniería Mecatrónica
**Formato:** cada problema lleva **Problema → Solución → Lección**. El diseño v1 está en la [página 03]({{ '/03-diseno-digital-tecnica-electronica/' | relative_url }}) y el diseño final en la [página 04]({{ '/04-prototipado-e-integracion/' | relative_url }}).

---

## Índice
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Resumen

| ID | Problema | Tipo | Solución |
|---|---|---|---|
| A1 | El L298N pierde voltaje, se calienta y abulta | Hardware | MX1508 con canales en paralelo |
| A2 | Un pin por sensor no cabía en un solo cable | Hardware | Bus 1-Wire compartido y comando `SCAN` |
| A3 | Cambio de fabricante de PCB | Hardware | JLCPCB, acabado HASL, sin ensamble |
| B1 | GPIO2 es pin de strapping | PCB | DQ a GPIO2 y salida de calor a GPIO10 |
| B2 | Huella del ESP32 espejeada | PCB | ESP32 soldado por la cara inferior |
| C1 | El plan empezaba por calentar | Alcance | Prioridad a enfriar |
| C2 | Sensado cardiaco y ECG textil | Alcance | Se quitaron; trabajo futuro |
| C3 | Control automático | Alcance | Manual con límites automáticos |
| C4 | Termostatos y fusible | Alcance | Se quitaron; solo protección por firmware |
| C5 | Pecho e interfaz física | Alcance | Quedan como concepto |

![Tabla visual de diferencias entre el diseño v1 y el v3: driver, protección térmica, fusible, sensores, pin 1-Wire, salida de calor, divisor de batería, PCB, fabricante, y pecho e interfaz física, con color según si el elemento cambió, se quitó o pasó a concepto.]({{ '/assets/img/05-prototipado/v1-vs-v3.svg' | relative_url }})

Figura 1. Diferencias entre v1 y v3. [Abrir en tamaño completo]({{ '/assets/img/05-prototipado/v1-vs-v3.svg' | relative_url }}).
{: .fs-2 .text-grey-dk-000 }

---

## A. Cambios de hardware

### A1. L298N → MX1508

- **Problema:** el L298N pierde entre ~1.8 y 3.2 V por puente a 1 A. Esa energía se vuelve calor dentro del pod y le quita autonomía. Además, el módulo es voluminoso para llevarlo puesto.
- **Solución:** usar el MX1508, de perfil más bajo, con los dos canales en paralelo por cada Peltier. Funcionó en la prueba de concepto. El driver se calienta, pero el equipo lo consideró aceptable.
- **Lección:** antes de conectar la Peltier, hay que confirmar que en el módulo cada entrada controla la salida correcta. Si no, los dos canales en paralelo se pelean y se produce un corto interno.

### A2. Un pin por sensor → un bus 1-Wire compartido

- **Problema:** en la prueba de concepto cada DS18B20 tenía su propio pin. Ese esquema no cabía en un solo cable por módulo y gastaba pines.
- **Solución:** los 4 sensores comparten un bus de 3 hilos y se identifican por dirección con el comando `SCAN`. Así cada módulo usa un solo cable XH de 5 hilos.
- **Lección:** el cambio no se marcó con claridad al pasar de la prueba de concepto al diagrama v3, y el equipo lo tomó por un error. Desde entonces, cada diagrama nuevo incluye una tabla de diferencias con el anterior.

### A3. PCBWay → JLCPCB

- La PCB final se fabricó en JLCPCB.
- Acabado HASL en lugar de OSP, porque aguanta mejor la soldadura a mano.
- Sin servicio de ensamble, porque todos los componentes son THT y el equipo los solda.

---

## B. Errores de PCB

### B1. GPIO2 es pin de strapping

- **Problema:** en la asignación de pines v1, GPIO2 manejaba el gate de un MOSFET con pull-down. El ESP32-C3 necesita GPIO2 en alto al arrancar, así que podía fallar el arranque o el flasheo.
- **Solución:** el bus 1-Wire (DQ) pasó a GPIO2, donde su pull-up también cumple la condición de arranque, y la salida de calor pasó a GPIO10, reservada en la PCB. Se corrigió en el diseño antes de fabricar.
- **Lección:** revisar los pines de strapping (2, 8 y 9 en el C3) antes de asignarles cargas.

### B2. Huella del ESP32-C3 SuperMini espejeada

- **Problema:** en la PCB v3 que llegó, la huella del ESP32 quedó espejeada respecto al módulo real.
- **Solución:** soldar el ESP32 por la cara inferior, donde los pines sí coinciden. Se comprobó en los Gerbers que con esa orientación las conexiones son correctas.
- **Lección:** antes de mandar a fabricar una huella nueva, imprimirla a escala 1:1 y poner el módulo físico encima.

---

## C. Cambios de alcance

### C1. Calor primero → frío primero

El plan de la [página 02]({{ '/02-analisis-entrevistas-e-insights/' | relative_url }}) empezaba por calentar. La prioridad pasó a enfriar durante la carrera, que es el problema planteado en la [página 01]({{ '/01-planteamiento-del-problema-y-estado-del-arte/' | relative_url }}).

### C2. Se quitaron el sensado cardiaco y el ECG textil

También se quitó la regla de reducir el enfriamiento cuando sube el esfuerzo. Se quitaron para simplificar el producto y quedan como trabajo futuro.

### C3. Control automático → manual con límites automáticos

El usuario decide cuánto enfriar, y el firmware impone los límites de seguridad.

### C4. Se quitaron los termostatos KSD9700 y el fusible

{: .warning }
El circuito se simplificó por tiempo, con autorización. Consecuencia: **el firmware es la única protección térmica.** El watchdog reduce el riesgo de que se cuelgue, pero no lo elimina.

### C5. Pecho e interfaz física

Quedan como concepto, sin PCB.
