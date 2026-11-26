---
layout: default
title: "04 Prototipado e integración"
nav_order: 6
---

# Prototipado e integración
{: .fs-9 }

Diseño final del chaleco térmico (v3): requisitos, arquitectura, firmware y carcasa
{: .fs-6 .fw-300 }

**Equipo:** JPM · JPB | Diseño de Moda · Ingeniería Mecatrónica
**Alcance:** versión final del sistema (v3), que es la que se fabricó. El diseño v1 de la [página 03]({{ '/03-diseno-digital-tecnica-electronica/' | relative_url }}) se probó en banco y luego se simplificó por tiempo, disponibilidad de piezas y resultados de las pruebas. Los motivos de cada cambio están en [05 · Problemas y soluciones]({{ '/05-problemas-y-soluciones/' | relative_url }}).

---

## Índice
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Requisitos del producto

| Requisito | Valor objetivo | Prioridad |
|---|---|---|
| Peso máximo | 500–800 g | 1 |
| Lavabilidad | Electrónica desmontable | 2 |
| Autonomía de enfriamiento | ~60 min (un 10K) | 3 |
| Potencia de enfriamiento | Confort percibido | 4 |

{: .note }
El objetivo declarado es el **confort percibido**, no bajar la temperatura central. Esto es coherente con el análisis de la [página 01]({{ '/01-planteamiento-del-problema-y-estado-del-arte/' | relative_url }}).

Además:

- **Uso:** principalmente durante la carrera; también antes y después.
- **Función principal:** enfriar. El calor es secundario.
- **Control:** manual, con límites automáticos de seguridad.

---

## 2. Línea de tiempo

![Línea de tiempo con siete hitos entre septiembre y noviembre de 2026: entrevistas y especificación, BOM en tres etapas y compra en UNIT Electronics, prueba de banco con L298N, publicación del diseño v1, prueba de concepto con MX1508, integración final v3 y llegada de las PCB de JLCPCB.]({{ '/assets/img/05-prototipado/linea-tiempo.svg' | relative_url }})

Figura 1. Hitos del proyecto. [Abrir en tamaño completo]({{ '/assets/img/05-prototipado/linea-tiempo.svg' | relative_url }}).
{: .fs-2 .text-grey-dk-000 }

| Fecha | Hito |
|---|---|
| Sep 2026 | Entrevistas, insights y especificación del chaleco. |
| Sep–Oct | BOM dividido en tres etapas (Banco / Ambas / Wearable) y compra de la etapa de banco en UNIT Electronics. |
| Oct | Prueba de banco de una Peltier con ESP32-C3 SuperMini, L298N y fuente de laboratorio: **~1.8 A con la fuente a 7.4 V** (verificado). El L298N pierde voltaje en cada puente, así que la Peltier recibe menos de 7.4 V. |
| 20 Oct | Diseño v1 publicado ([página 03]({{ '/03-diseno-digital-tecnica-electronica/' | relative_url }})). |
| Oct–Nov | Prueba de concepto de un módulo con MX1508 y batería. |
| Nov | Integración final v3: MX1508, sin termostatos ni fusible, PCB del pod y carcasa impresa en 3D. |
| Nov | Llegan las PCB v3 fabricadas por JLCPCB. |

---

## 3. Arquitectura final v3

![Diagrama de bloques en tres columnas: paquete de batería (2S 18650, BMS 2S 10 A, cargador USB-C a P+/P−, interruptor y XT30), pod de control (bus VBAT, MP1584 a 5 V, ESP32-C3 SuperMini, dos MX1508, dos IRLZ44N y conectores XT30 y XH de 5 hilos por módulo) y módulos térmicos A y B en la nuca; el pecho y la interfaz física aparecen como concepto.]({{ '/assets/img/05-prototipado/arquitectura-v3.svg' | relative_url }})

Figura 2. Arquitectura del sistema v3. [Abrir en tamaño completo]({{ '/assets/img/05-prototipado/arquitectura-v3.svg' | relative_url }}).
{: .fs-2 .text-grey-dk-000 }

### Paquete de batería (espalda baja)

- 2× 18650 en serie (2S): 7.4 V nominal, de 6.0 a 8.4 V.
- BMS 2S de 10 A.
- Cargador USB-C 2S DDTCCRUB conectado a P+/P− del BMS, no directo a las celdas.
- Interruptor y XT30 en el cable.

### Pod de control (espalda media)

- PCB de 92 × 62 mm, 2 capas, todos los componentes THT, plano de tierra en ambas caras. Revisión de reglas (DRC): 0 pistas sin conectar, 0 cortos y 0 errores de holgura.
- ESP32-C3 SuperMini, soldado por la cara inferior (ver [05 · B2]({{ '/05-problemas-y-soluciones/' | relative_url }}#b2-huella-del-esp32-c3-supermini-espejeada)).
- MP1584 ajustado a 5.00 V.
- 2× MX1508, uno por Peltier, con sus dos canales en paralelo desde la placa.
- 2× IRLZ44N low-side para los ventiladores, con diodos flyback 1N5819.
- Diodo 1N5819 entre +5V y el pin 5V del ESP32, para que no alimente la laptop por USB.
- Divisor de batería 100k/33k a GPIO0.
- Bus 1-Wire en GPIO2.
- Salida de calor (HEAT) en GPIO10, reservada en la PCB para el módulo del pecho; en esta versión no tiene carga conectada.

### Módulos térmicos A y B (nuca, uno a cada lado)

- Peltier de 40 × 40 mm sobre placa de aluminio que toca la piel.
- Disipador y ventilador de 5 V y 40 mm.
- 2× DS18B20: uno en la placa y otro en el disipador.
- Sin PCB. La Peltier va a un XT30; el ventilador y los sensores, a un cable JST-XH de 5 hilos (5V, FAN−, 3V3, DQ, GND).

**Concepto, fuera de esta versión:** módulo del pecho (solo calor) e interfaz física (botón y LED).

### Diferencias con el diseño v1

| Elemento | v1 (página 03) | v3 (final) |
|---|---|---|
| Driver Peltier | L298N | MX1508, canales en paralelo |
| Protección térmica de hardware | KSD9700 en serie | Ninguna; solo firmware |
| Fusible | 5 A | No |
| Sensores | 5× DS18B20 en un bus 1-Wire | 4× DS18B20 en un bus 1-Wire |
| Pin 1-Wire | GPIO10 | GPIO2 |
| Salida de calor (HEAT) | GPIO2 | GPIO10, reservada sin carga |
| Divisor de batería | 100k / 31.5k | 100k / 33k |
| PCB | Pod y módulos | Solo pod |
| Fabricante | PCBWay | JLCPCB |
| Pecho e interfaz física | Propuestos | Concepto |

---

## 4. Firmware

- **Control:** el ESP32 crea su propia red WiFi y sirve una página en 192.168.4.1 con modo, setpoint y potencia máxima. También acepta comandos por el monitor serie.
- **Comando `SCAN`:** las Peltier no encienden hasta asignar qué dirección de sensor es la placa y cuál es el disipador. Esto evita usar el sensor del disipador como si fuera el de la piel.
- **Protecciones:** arranque suave, watchdog, límites de temperatura en el disipador y en la placa, y el ventilador sigue 30 s después de apagar la Peltier.
- **Batería:** máquina de estados (activo → enfriamiento → reposo → bloqueado). Si el voltaje baja, el sistema se apaga. Si el promedio sin carga se recupera, reintenta solo, sin reinicio manual.

![Máquina de estados de la batería con cuatro estados en secuencia (activo, enfriamiento, reposo y bloqueado) y una flecha de regreso a activo cuando el promedio de voltaje sin carga se recupera.]({{ '/assets/img/05-prototipado/estados-bateria.svg' | relative_url }})

Figura 3. Estados de la batería. El diagrama no incluye umbrales numéricos porque el firmware no está en este repositorio. [Abrir en tamaño completo]({{ '/assets/img/05-prototipado/estados-bateria.svg' | relative_url }}).
{: .fs-2 .text-grey-dk-000 }

---

## 5. Carcasa y bolsa

- **Carcasa:** impresa en 3D (PLA), de **146 × 80 × 30 mm**, para la PCB y los módulos sueltos.
- **Bolsa:** textil, en la espalda del chaleco, fabricada por el equipo. La carcasa va dentro.
- **Arnés:** corre entre el forro y la tela, como en la Figura 2 de la [página 03]({{ '/03-diseno-digital-tecnica-electronica/' | relative_url }}).
