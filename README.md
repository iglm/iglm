<p align="center"><img src="assets/readme-hero.svg" alt="Lucas Mateo Tabares Franco — Lucas Mateo Tabares Franco" width="100%"></p>

<p align="center">[![115 libros con DOI](https://img.shields.io/badge/115%20libros-DOI%20verificado-16a34a?style=flat-square)](https://github.com/iglm/lucas-mateo-books-catalog) [![Agentes verificables](https://img.shields.io/badge/agentes-verificables-0f3d24?style=flat-square)](https://github.com/iglm/agent-ops-verification) [![Last commit](https://img.shields.io/github/last-commit/iglm/iglm?style=flat-square&color=f59e0b)](https://github.com/iglm/iglm/commits) [![Author](https://img.shields.io/badge/author-Lucas%20Mateo%20Tabares%20Franco-7c4a12?style=flat-square)](https://lucasmateo.cloud)</p>

<p align="center"><strong>Español</strong> · <a href="https://lucasmateo.cloud">lucasmateo.cloud</a> · <a href="https://github.com/iglm">Perfil de Lucas Mateo Tabares Franco</a></p>

# Lucas Mateo Tabares Franco

**Ingeniero Agrónomo** (Universidad de Caldas), autor y editor técnico, extensionista cafetero y constructor de sistemas multiagente que trabajan con evidencia: quien produce no se aprueba, lo no verificado se marca y ningún agente se estanca en silencio.

## Arquitectura en una mirada

```mermaid
flowchart LR
  A["🌱 Campo y extensión"] --> B["📚 115 libros con DOI"]
  A --> C["📱 Apps y herramientas"]
  D["🤖 Agentes de IA"] --> E["✅ Verificación y evidencia"]
  E --> F["🧩 Skills y MCP"]
  B --> G["🌐 lucasmateo.cloud"]
  C --> G
  F --> G
```

## Qué incluye

| Frente | Obra verificable | Entrada |
|---|---|---|
| 🧠 Método | Cerebro público: errores, éxitos y soluciones | [cerebro-muse-publico](https://github.com/iglm/cerebro-muse-publico) |
| 🤖 Agentes | Watchdogs, misiones, compuertas y cola restaurante | [agent-ops-verification](https://github.com/iglm/agent-ops-verification) |
| 🌉 MCP | Companion, adaptadores y contribuciones a GemBridge | [gembridge-companion](https://github.com/iglm/gembridge-companion) |
| 📚 Libros | 115 libros, 115 DOI Zenodo verificados | [Catálogo abierto](https://github.com/iglm/lucas-mateo-books-catalog) |
| ☕ Campo | Finca Cafetera y herramientas de campo | [finca-bean-ledger](https://github.com/iglm/finca-bean-ledger) |

## Lo nuevo

### 🤖 Agentes de IA que trabajan, no solo responden

- **[agent-ops-verification](https://github.com/iglm/agent-ops-verification)** — watchdogs, leases, veredictos firmados y patrones anti-estancamiento para sistemas multiagente (MIT). Núcleo abierto de una skill comercial en preparación para el marketplace Agensi: *Test Gap Review*, *Content Decay Triage* y *Agent Ops Verification*.
- **[gembridge-companion](https://github.com/iglm/gembridge-companion)** — servidor MCP compañero de flujo de trabajo: misiones, compuertas de entrega, evidencia y ahorro de cuota (MIT).
- **[cola-restaurante-misiones](https://github.com/iglm/cola-restaurante-misiones)** — cola FIFO tipo restaurante para personas y agentes: ticket al llegar, un pedido en el fogón, cierre solo con evidencia.
- **[gembridge-adapters](https://github.com/iglm/gembridge-adapters)** — adaptadores de configuración MCP por cliente (MIT).

### 🌉 GemBridge

Contribuidor de **[GemBridge](https://github.com/mingzi206-gh/GemBridge)** (puente MCP entre clientes IA en la nube y repositorios locales): 4 pull requests fusionados — compuerta de verificación en el tablero de colaboración, reportes estructurados, registro de esquemas por herramienta y lectura condicional con `known_etag` — y el diseño de refresco de herramientas en caché adoptado aguas arriba con coautoría. Mi fork con la integración de la casa: **[iglm/GemBridge](https://github.com/iglm/GemBridge)**.

Meta 2026–2027: **120 pull requests fusionados** en repositorios ajenos, con correcciones sustantivas, pruebas y verificación cruzada. Nada de spam: cada PR reproduce un problema real antes de corregirlo.

### 📚 Libros técnicos en acceso abierto

**[Catálogo abierto de libros](https://github.com/iglm/lucas-mateo-books-catalog)** — 115 libros con DOI de Zenodo verificado, en README, JSON y CSV: café, cacao, aguacate Hass, plátano, suelos, riego, microbiología, poscosecha y agricultura tropical, escritos desde la práctica de campo y la evidencia verificada. Ediciones actualizadas cada año, lectura libre en [lucasmateo.cloud](https://lucasmateo.cloud).

### 📱 Apps y herramientas de campo

- **[Finca Cafetera](https://github.com/iglm/finca-bean-ledger)** — libro digital de la finca cafetera: lotes, labores, recolección y liquidación, beneficio, ingresos, egresos e inventario, con costo por arroba y punto de equilibrio. App: [finca-bean-ledger.lovable.app](https://finca-bean-ledger.lovable.app)
- **[agro-field-tools](https://github.com/iglm/agro-field-tools)** — herramientas de campo verificables: calculadora de ácidos húmicos con fuente y DOI, biodigestor en caneca y sondeo de broca/roya (MIT).
- **[iglm.github.io](https://iglm.github.io)** — páginas públicas de proyectos y apps agrícolas.

## A qué me dedico

- ☕ **Caficultura y extensión rural:** monitoreo de broca y roya, planificación de labores, gestión de cosechas y administración de fincas cafeteras.
- 🧪 **Ácidos húmicos:** producción a partir de leonardita e hidróxido de potasio (KOH), investigación aplicada en café, aguacate y plátano/banano.
- 📚 **Edición técnica:** autor y editor de libros de agricultura tropical en acceso abierto, con DOI propio.
- 🤖 **Sistemas multiagente:** delegación con verificación, timbres de despertar, compuertas de evidencia y skills vendibles para agentes.

## 🔀 Flujos de trabajo

Tres miradas complementarias de cómo se organiza y se comprueba el trabajo que se enlaza desde este perfil: qué piezas hay, cómo se recorre una de ellas y cómo se decide si algo quedó bien hecho.

### 1. Arquitectura

```mermaid
flowchart TB
  A["Trabajo de campo y extensión"] --> B["Libros técnicos con DOI"]
  A --> C["Apps y herramientas de campo"]
  D["Método de delegación a agentes"] --> E["Mecanismos de verificación"]
  E --> F["Skills y servidores MCP"]
  B --> G["Vitrina pública: web y perfil"]
  C --> G
  F --> G
  G --> H["Lector que puede comprobar la fuente"]
```

### 2. Flujo de trabajo / uso paso a paso

```mermaid
flowchart LR
  A["1. Elegir un frente en la tabla"] --> B["2. Entrar al repositorio enlazado"]
  B --> C["3. Leer su README y su licencia"]
  C --> D["4. Probar la pieza o leer la obra"]
  D --> E["5. Contrastar la evidencia: DOI, CI o ejemplo"]
  E --> F["6. Reutilizar citando la fuente"]
```

### 3. Verificación y calidad

```mermaid
flowchart TB
  A["Productor entrega con evidencia"] --> B{"¿Revisa otra persona o agente distinto?"}
  B -->|No| C["No se aprueba: falta verificador"]
  C --> A
  B -->|Sí| D["Verificador contrasta contra la fuente"]
  D --> E{"¿La evidencia sostiene la afirmación?"}
  E -->|Sí| F["Se publica o se cierra con registro"]
  E -->|No| G["Corrección concreta y nueva entrega"]
  G --> A
```

## Principios de trabajo

Evidencia antes que afirmación · quien produce no se aprueba · lo no verificado se marca `[por verificar]` · código abierto con licencia clara · sin spam en contribuciones.

---

*Lucas Mateo Tabares Franco — Sevilla, Valle del Cauca, Colombia.*


## Estado, uso y privacidad (revisión 2026-12-13)

**Qué hace:** Perfil de Lucas Mateo Tabares Franco: libros con DOI, agentes de IA, GemBridge, Agensi y apps de campo

**Estado:** activo y en mantenimiento por la casa; revisión de documentación del 2026-12-13.

**Uso:** perfil público; los enlaces llevan a los repositorios y obras vigentes de cada frente.

**Privacidad:** sin claves, tokens, credenciales ni datos personales u operativos privados en este README; los secretos viven fuera del repositorio, en el almacén seguro.

**Autor:** Lucas Mateo Tabares Franco.
