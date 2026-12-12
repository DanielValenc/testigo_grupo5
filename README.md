# Testigo

Sistema móvil de monitoreo estructural para viviendas adyacentes a las obras subterráneas del Metro de Quito.

> Proyecto de la asignatura Dispositivos Móviles · Sistemas de Información · Universidad Central del Ecuador · Grupo 5

## Enfoque actual

Desde 2017, cientos de viviendas del barrio Solanda (sur de Quito) presentan fisuras y hundimientos que sus moradores atribuyen a la construcción del Metro. Sin mediciones continuas y verificables, la causa del daño queda abierta a disputa durante años.

Testigo busca evitar que eso se repita en la extensión del Metro hacia La Ofelia, cuya construcción se prevé desde 2028. El sistema sigue tres etapas:

1. **Antes:** se registra la línea base de la vivienda antes de la excavación.
2. **Durante:** se monitorea de forma continua y se contrasta con lluvias y sismos.
3. **Después:** se conserva un historial con hashes verificables como evidencia.

La app traduce los datos en un semáforo de tres estados: 🟢 Estable, 🟡 En observación y 🔴 Crítico.

> **Alcance:** la validación se realiza sobre una maqueta física con sensores comerciales. Testigo orienta, pero no reemplaza la inspección de un profesional ni determina la causa de una fisura. Ante una emergencia, llamar al 911.

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Percepción | ESP32, MPU-6050 (vibración e inclinación), sensor de desplazamiento, MQTT sobre Wi-Fi |
| Procesamiento | Python, Scrapy (INAMHI e IG-EPN), OpenCV, scikit-learn, Solidity en Ethereum Sepolia <!-- PENDIENTE: confirmar framework del backend (FastAPI, Node, etc.) y base de datos --> |
| Presentación | React Native con Expo |
| Diseño | Figma, Atomic Design |

Detalle completo: [Stack tecnológico](<!-- PENDIENTE: URL de Confluence -->)

## Arquitectura de microservicios

<!-- PENDIENTE: ajustar a lo definido en TG-6 -->

| Servicio | Responsabilidad |
|---|---|
| Ingesta IoT | Recibe las lecturas del ESP32 por MQTT y las almacena |
| Contexto externo | Obtiene datos de lluvias (INAMHI) y sismos (IG-EPN) |
| Visión artificial | Mide fisuras en fotografías con OpenCV |
| Análisis | Compara con la línea base, detecta anomalías y calcula el estado del semáforo |
| Blockchain | Sella el hash y la fecha de cada medición en Sepolia |
| Notificaciones | Envía alertas push a la app |

Diagrama y decisiones de diseño: [Arquitectura de microservicios](<!-- PENDIENTE: URL de Confluence -->)

## Equipo (Grupo 5)

| Integrante | GitHub | Correo |
|---|---|---|
| Nicolás Caiza | [Wotklaus](https://github.com/Wotklaus) | nacaizag@uce.edu.ec |
| Karen García | [KarenGarciaDev](https://github.com/KarenGarciaDev) | kagarciab@uce.edu.ec |
| Daniel Valencia | [DanielValenc](https://github.com/DanielValenc) | devalenciat@uce.edu.ec |
| Jair Folleco | [Jettro12](https://github.com/Jettro12) | jffolleco@uce.edu.ec |

## Flujo de ramas

```
feature/*  →  dev  →  QA  →  main
```

| Rama | Uso |
|---|---|
| `feature/*` | Trabajo de cada tarea. Se crea desde `dev`, por ejemplo `feature/TG-13-readme` |
| `dev` | Integración de las funcionalidades terminadas |
| `QA` | Pruebas antes de liberar |
| `main` | Versión estable y presentable |

Reglas básicas:

- Nadie hace commit directo a `dev`, `QA` ni `main`; todo entra por Pull Request.
- Cada Pull Request enlaza su ticket de Jira (por ejemplo, `TG-13`).
- <!-- PENDIENTE: número de revisores requeridos, si aplica -->

## Enlaces

- Prototipo en Figma: https://www.figma.com/design/l0q4T3Rb9uiYpgOQpLtiEy
- Repositorio: https://github.com/DanielValenc/testigo_grupo5
- Documentación técnica en Confluence: <!-- PENDIENTE: URL -->
- Tablero en Jira: <!-- PENDIENTE: URL -->

## Estructura del repositorio

<!-- PENDIENTE: pegar el árbol real de carpetas -->

## Cómo ejecutar el proyecto

<!-- PENDIENTE: pasos reales para app y servidor, o enlace a Confluence -->