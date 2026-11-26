---
layout: default
title: "06 Estado y trabajo futuro"
nav_order: 8
---

# Estado y trabajo futuro
{: .fs-9 }

Qué está validado, qué limitaciones tiene el prototipo y qué sigue
{: .fs-6 .fw-300 }

**Equipo:** JPM · JPB | Diseño de Moda · Ingeniería Mecatrónica

---

## Índice
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## 1. Estado de validación

| Elemento | Estado |
|---|---|
| Peltier + driver + ESP32-C3 con fuente de laboratorio | Probado (~1.8 A con la fuente a 7.4 V) |
| Prueba de concepto de un módulo con MX1508 en paralelo | Probado |
| PCB del pod v3 | Fabricada (JLCPCB) |
| Pecho e interfaz física | Concepto |

---

## 2. Limitaciones declaradas

- El objetivo es el confort, no la seguridad fisiológica. La [página 01]({{ '/01-planteamiento-del-problema-y-estado-del-arte/' | relative_url }}) advierte que el alivio sin reducir la carga térmica puede retrasar la decisión de detenerse.
- No hay protección térmica en hardware ni fusible ([05 · C4]({{ '/05-problemas-y-soluciones/' | relative_url }}#c4-se-quitaron-los-termostatos-ksd9700-y-el-fusible)).
- La entrada de batería no tiene protección contra polaridad invertida. El XT30 tiene polaridad mecánica.
- El límite de 41 °C en la placa viene de IEC 80601-2-35; el valor exacto falta verificarlo (**hipótesis**). No se encontró una norma para el límite de frío.

---

## 3. Trabajo futuro

- Volver a poner los termostatos y el fusible.
- PCB rev. 4 con la huella del ESP32 corregida y protección de polaridad.
- Módulo del pecho e interfaz física.
- Retomar el sensado cardiaco (oportunidad O2 de la [página 01]({{ '/01-planteamiento-del-problema-y-estado-del-arte/' | relative_url }})).
