# TESTIGO - Grupo 5

Sistema de monitoreo estructural para viviendas adyacentes a obras subterráneas.
Mide el estado de la casa **antes, durante y después** de la excavación y genera evidencia técnica inalterable.

## Contexto
Cerca de 300 viviendas en Solanda (sur de Quito) presentan hundimientos y fisuras desde 2017, atribuidos a la construcción del Metro de Quito.
Las aseguradoras rechazaron las indemnizaciones porque no existía un registro estructural previo. Sin un "antes" medido no se puede demostrar el "después".

## Objetivo
Una app móvil integrada con sensores IoT, IA, web scraping y blockchain que monitorea la vivienda en tiempo real, alerta con un **semáforo de riesgo** (verde / amarillo / rojo) y sella cada medición con hash y marca de tiempo.

## Módulos y carpetas
| Carpeta | Contenido | Tecnología |
|---|---|---|
| `app/` | App móvil: semáforo, historial, alertas, cámara de fisuras | React Native + Expo |
| `hardware/` | Nodo sensor: lecturas de fisura, inclinación y vibración | ESP32 + MPU-6050 |
| `backend/` | Ingesta MQTT, scraping (INAMHI, Instituto Geofísico), OpenCV, anomalías | Por definir |
| `blockchain/` | Contrato inteligente para sellar hashes y simular pago paramétrico | Solidity + Sepolia |
| `design/` | Prototipo Figma, identidad visual, Atomic Design | Figma |
| `docs/` | Documento del proyecto (`Testigo.docx`) y entregables | — |

## Identidad visual (resumen)
- Fondo `#16181A` · Tarjetas `#24272A` · Elevación `#32363A`
- Texto `#FFFFFF` / secundario `#A8ADB3`
- Crítico y marca `#FF4B2B` · Observación `#F5B700` · Estable `#2FBF71`
- Tipografías: Archivo Black (títulos), DM Sans (texto), IBM Plex Mono (datos técnicos)

## Equipo y ramas
| Integrante | Rama |
|---|---|
| Integrante 1 | `feature/nombre1` |
| Integrante 2 | `feature/nombre2` |
| Integrante 3 | `feature/nombre3` |
| Integrante 4 | `feature/nombre4` |

Ver [CONTRIBUTING.md](CONTRIBUTING.md) para el flujo de trabajo.

## Limitaciones
La app orienta; no reemplaza la inspección de un profesional. Ante una emergencia, llamar al 911.
