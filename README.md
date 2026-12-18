# Wi-Fi pública → VPN dinámica

**Aplicación móvil para la detección y mitigación de ataques en redes Wi-Fi públicas mediante el uso de una VPN dinámica**

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-orange) ![Android](https://img.shields.io/badge/Android-10%E2%80%9314-3DDC84) ![Kotlin](https://img.shields.io/badge/Kotlin-WireGuard-7F52FF)

Proyecto terminal de Ingeniería Telemática · UPIITA-IPN · Rafael Déciga García
Asesores: Dra. Cyntia Eugenia Enríquez Ortiz y Dr. Miguel Félix Mata Rivera

---

## Qué hace

En una cafetería o en la universidad, cualquiera en la misma red Wi-Fi puede hacerse pasar por el router y ver o cambiar el tráfico de los demás. Esta app vigila la red sin root y, **solo cuando hay evidencia de un ataque**, activa una VPN WireGuard que protege el tráfico. El resto del tiempo no interviene en la navegación.

| Detecta | Observa | Responde |
|---|---|---|
| ARP spoofing, DNS spoofing y man-in-the-middle | Latencia y jitter al gateway, pérdida de sondas, DNS frente a DoH y un canario TLS con SPKI fijado | Levanta el túnel WireGuard y bloquea el tráfico mientras se establece |

## Cómo funciona

```mermaid
flowchart LR
    V["Vigilancia<br/>sondeo activo sin root"] -->|evidencia acumulada| S["Sospecha"]
    S -->|evidencia suficiente| P["Protección<br/>túnel WireGuard"]
    S -->|la red se normaliza| V
    P -->|red estable y sin señales| V
```

1. **Vigilancia.** Sockets estándar enlazados a la red Wi-Fi miden la latencia al gateway, el jitter y la pérdida de sondas; comparan las respuestas DNS contra DNS over HTTPS y revisan un canario TLS.
2. **Motor de evidencia.** Un estimador de Jacobson–Karels, un acumulador CUSUM y una fusión noisy-OR convierten esas señales en un nivel de riesgo, con umbrales e histéresis para no activarse por ruido.
3. **Protección.** Con evidencia suficiente, el cliente WireGuard crea la única interfaz TUN, enruta todo el tráfico por el túnel y deja la app fuera de él para seguir midiendo la red.

**Los patrones que delatan un ataque:** latencia extra hacia el gateway, respuestas DNS que no coinciden con DoH y un certificado distinto al esperado.

## Estado al 18 de diciembre de 2026

Este repositorio presenta el proyecto. El código y los informes académicos se mantienen en el entorno local. En el segundo reporte documenté los casos de uso, las clases y las secuencias de la aplicación. La revisión estática del documento y su compilación no sustituyen las pruebas en dispositivos.

| Parte | Estado |
|---|---|
| Protocolo, requerimientos y casos de abuso | Hecho (reporte 1) |
| Simulación del motor de evidencia (E5) | Ejecutada localmente; no publicada en este repositorio |
| Pruebas de concepto en Android (E1–E4) | Código escrito, por compilar y correr |
| Modelo matemático, UML y diseño de la app | Segundo reporte compilado; pendientes los diagramas de componentes y flujo de datos |
| Validación en laboratorio | Planeada: 3 teléfonos, 30 ensayos por condición, intervalos de Wilson al 95 % |

## Cronograma original (fechas previstas, no constancia de entrega)

```mermaid
gantt
    title Del primer commit a la versión 1.0
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Repositorio
    Presentación del proyecto              :done,   2026-11-27, 2026-11-30
    Simulación del motor + diagrama        :        2026-12-01, 2026-12-03
    PoC-0 en Android (E1–E4)               :        2026-12-01, 2026-12-04
    Modelo, UML y mockups en docs/         :        2026-12-04, 2026-12-11
    Corte 2 · v0.1 diseño                  :milestone, 2026-12-11, 0d
    Laboratorio aislado: topología y guía  :        2026-12-14, 2026-12-23
    Pruebas de viabilidad                  :        2027-01-04, 2027-01-12
    Corte 3 y defensa · v0.2 PT1           :milestone, 2027-01-18, 0d
    section PT2 (estimado)
    App completa                           :        2027-02-01, 2027-04-15
    Experimentos y comparación de detectores :      2027-04-01, 2027-05-31
    v1.0 y documento final                 :milestone, 2027-06-20, 0d
```

## Estructura prevista para futuras publicaciones

```
README.md   qué es, estado y roadmap
docs/       arquitectura, modelo matemático, UML y diseño de la app
app/        código Android (Kotlin)
sim/        simulación del motor de evidencia (Python)
lab/        topología del laboratorio y resultados
```

## Uso responsable

Los ataques se reproducen solo en un laboratorio aislado y con equipos propios. Este repositorio documenta el laboratorio y los resultados; no incluye herramientas de ataque listas para usar.

---

## In English

**Mobile app for detecting and mitigating attacks on public Wi-Fi networks using a dynamic VPN.**
Capstone project, Telematics Engineering, UPIITA-IPN.

A non-root Android app that watches the network through active probing (gateway latency and jitter, DNS vs. DoH cross-checks, a pinned-SPKI TLS canary). A statistical engine (Jacobson–Karels, CUSUM, noisy-OR fusion) decides when an attack is likely, and only then starts a WireGuard tunnel that blocks traffic until it is up. **Status:** in development; the evidence-engine simulation is done and the Android proofs of concept are next. See the roadmap above.
