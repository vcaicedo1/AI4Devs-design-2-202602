# US-01: Publicación de Vacante

Como Reclutador,
Quiero crear y publicar vacantes con información estructurada,
Para atraer candidatos adecuados de forma eficiente.

## Criterios de aceptación
- **CA1:** Dado que el reclutador completa el formulario, cuando publica la vacante, entonces esta queda visible en el portal de empleo.
- **CA2:** Dado que existen campos obligatorios, cuando faltan datos, entonces el sistema muestra validaciones claras.
- **CA3:** Dado que la vacante es publicada, cuando accedo al listado, entonces puedo verla con estado "activa".

## Notas técnicas
- Formulario dinámico configurable (título, descripción, salario, ubicación, skills).
- Integración con portal de empleo y API externa.
- Persistencia en base de datos con estados (draft, active, closed).

**Prioridad:** Alta
**Estimación:** pendiente

---

# US-02: Gestión de Pipeline de Candidatos

Como Reclutador,
Quiero mover candidatos a través de un pipeline visual,
Para gestionar su progreso en el proceso de selección.

## Criterios de aceptación
- **CA1:** Dado un candidato, cuando lo arrastro a otra etapa, entonces el sistema actualiza su estado.
- **CA2:** Dado múltiples candidatos, cuando visualizo el pipeline, entonces veo su distribución por etapas.
- **CA3:** Dado un cambio de estado, cuando ocurre, entonces queda registrado en el historial.

## Notas técnicas
- UI tipo Kanban con drag & drop.
- Auditoría de cambios (log de eventos).
- WebSockets para actualización en tiempo real.

**Prioridad:** Alta
**Estimación:** pendiente

---

# US-03: Screening Automatizado con IA

Como Reclutador,
Quiero que el sistema evalúe automáticamente los CVs con IA,
Para priorizar candidatos según su ajuste al perfil.

## Criterios de aceptación
- **CA1:** Dado un CV cargado, cuando se procesa, entonces se genera un score de match.
- **CA2:** Dado múltiples candidatos, cuando se listan, entonces se ordenan por score.
- **CA3:** Dado un resultado de IA, cuando lo consulto, entonces veo explicación del puntaje.

## Notas técnicas
- Integración con servicio de IA (NLP para parsing de CVs).
- Modelo de scoring configurable por vacante.
- Almacenamiento de resultados y features evaluadas.

**Prioridad:** Alta
**Estimación:** pendiente

---

# US-04: Colaboración Reclutador - Hiring Manager

Como Hiring Manager,
Quiero comentar y evaluar candidatos dentro del sistema,
Para tomar decisiones colaborativas con el reclutador.

## Criterios de aceptación
- **CA1:** Dado un candidato, cuando agrego un comentario, entonces este queda visible para el equipo.
- **CA2:** Dado múltiples evaluadores, cuando califican, entonces se consolida un score promedio.
- **CA3:** Dado una interacción, cuando ocurre, entonces se notifica a los involucrados.

## Notas técnicas
- Sistema de comentarios tipo thread.
- Notificaciones en tiempo real y por email.
- Control de permisos por rol.

**Prioridad:** Media
**Estimación:** pendiente

---

# US-05: Gestión de Entrevistas

Como Reclutador,
Quiero programar y gestionar entrevistas,
Para coordinar eficientemente con candidatos y entrevistadores.

## Criterios de aceptación
- **CA1:** Dado disponibilidad, cuando agendo una entrevista, entonces se envían invitaciones.
- **CA2:** Dado una entrevista programada, cuando accedo, entonces veo fecha, hora y participantes.
- **CA3:** Dado un cambio, cuando reprogramo, entonces se notifican los cambios.

## Notas técnicas
- Integración con calendarios (Google/Outlook).
- Gestión de slots de disponibilidad.
- Envío de correos automáticos.

**Prioridad:** Alta
**Estimación:** pendiente

---

# US-06: Analítica y Métricas del Proceso

Como Reclutador,
Quiero visualizar métricas del proceso de selección,
Para optimizar la eficiencia del reclutamiento.

## Criterios de aceptación
- **CA1:** Dado datos históricos, cuando accedo al dashboard, entonces veo métricas clave (time-to-hire, conversiones).
- **CA2:** Dado filtros, cuando los aplico, entonces los datos se actualizan dinámicamente.
- **CA3:** Dado un reporte, cuando lo descargo, entonces se genera en formato exportable.

## Notas técnicas
- Dashboard con gráficos interactivos.
- ETL de datos del sistema transaccional.
- Exportación en CSV/PDF.

**Prioridad:** Media
**Estimación:** pendiente

## Backlog de Producto

### Prompt 1 — Simple (MoSCoW)
# Backlog Priorizado (MoSCoW) — ATS

## 🔴 MUST HAVE (Imprescindible)

Estas funcionalidades son críticas para que el ATS funcione como producto base.

### US-01: Publicar vacante
Permite crear la oferta inicial y activar el flujo de reclutamiento. Sin esto, no hay entrada de candidatos.

### US-02: Pipeline de candidatos
Núcleo operativo del ATS. Gestiona el avance de candidatos en el proceso.

### US-05: Gestión de entrevistas
Habilita la ejecución real del proceso de selección (coordinación con candidatos).

---

## 🟠 SHOULD HAVE (Debería tener)

Aportan alto valor, pero el sistema puede operar sin ellas en una primera versión.

### US-03: Screening automatizado con IA
Optimiza el proceso, pero puede ser reemplazado inicialmente por revisión manual.

### US-04: Colaboración Reclutador - Hiring Manager
Mejora la toma de decisiones, aunque puede suplirse temporalmente con herramientas externas (email, chat).

---

## 🟡 COULD HAVE (Podría tener)

Funcionalidades complementarias que mejoran la eficiencia y la toma de decisiones.

### US-06: Analítica y métricas
Importante para optimización, pero no bloquea la operación inicial del sistema.

---

## ⚪ WON'T HAVE (Por ahora no)

Ninguna de las historias actuales se descarta; todas aportan valor dentro del roadmap.

---

## 📊 Resumen estratégico

- **MVP funcional:** US-01 + US-02 + US-05
- **Ventaja competitiva (IA + colaboración):** US-03 + US-04
- **Optimización y escalabilidad:** US-06

### Prompt 2 — WSJF con estructura
# 📊 Backlog Priorizado con WSJF — LTI ATS

## 1. Tabla WSJF

| US | Valor de negocio (1-10) | Urgencia (1-10) | Reducción de riesgo (1-10) | Tamaño estimado (1-10) | WSJF Score |
|---|---|---|---|---|---|
| US-01 | 10 | 9 | 8 | 5 | **5.4** |
| US-02 | 10 | 9 | 7 | 6 | **4.3** |
| US-03 | 9 | 8 | 9 | 8 | **3.25** |
| US-05 | 9 | 8 | 6 | 6 | **3.83** |
| US-04 | 7 | 6 | 5 | 5 | **3.6** |
| US-06 | 6 | 5 | 6 | 5 | **3.4** |

**Fórmula WSJF = (Valor de negocio + Urgencia + Reducción de riesgo) / Tamaño**

---

## 2. Orden final de implementación (de mayor a menor WSJF)

| Orden | US | WSJF | Justificación |
|---|---|---|---|
| 1 | US-01 | 5.4 | Es el punto de entrada del sistema. Sin vacantes no existe flujo de candidatos. |
| 2 | US-02 | 4.3 | Core operativo del ATS. Permite gestionar el proceso end-to-end. |
| 3 | US-05 | 3.83 | Habilita la ejecución real del proceso de selección. |
| 4 | US-04 | 3.6 | Mejora la toma de decisiones y reduce fricción operativa. |
| 5 | US-06 | 3.4 | Aporta visibilidad y optimización, pero no bloquea operación inicial. |
| 6 | US-03 | 3.25 | Aunque estratégico, su tamaño y complejidad lo hacen ideal después del core funcional. |

---

## 3. Sprints sugeridos (2 semanas c/u)

### 🟢 Sprint 1 (MVP base)
- **US-01:** Publicar vacante
- **US-02:** Pipeline de candidatos

> **Objetivo:** Tener un flujo básico funcional de reclutamiento.

---

### 🟢 Sprint 2 (Ejecución del proceso)
- **US-05:** Gestión de entrevistas

> **Objetivo:** Completar el ciclo operativo del ATS (de vacante a entrevista).

---

### 🟢 Sprint 3 (Colaboración y eficiencia)
- **US-04:** Colaboración Reclutador-Manager

> **Objetivo:** Mejorar toma de decisiones y trabajo en equipo.

---

### 🟢 Sprint 4 (Optimización y data)
- **US-06:** Analítica y métricas

> **Objetivo:** Introducir visibilidad y mejora continua basada en datos.

---

### 🟢 Sprint 5 (Diferenciación con IA)
- **US-03:** Screening automatizado con IA

> **Objetivo:** Agregar ventaja competitiva y escalabilidad al proceso.

---

## 🧠 Insight de PM

Este orden sigue una lógica clara:

1. **Primero el flujo core** (operar)
2. **Luego colaboración** (mejorar decisiones)
3. **Después analítica** (optimizar)
4. **Finalmente IA** (escalar y diferenciar)

### Prompt 3 — Orientado a negocio startup
# 📦 Backlog Priorizado — LTI ATS (Enfoque: MVP vendible en 6 semanas)

| US | Fase | Justificación de negocio | Orden de implementación |
|---|---|---|---|
| US-01 | MVP | Sin vacantes no hay producto. Es el punto de entrada para captar clientes rápidamente. | 1 |
| US-02 | MVP | Core del ATS. Permite demostrar valor inmediato gestionando candidatos. | 2 |
| US-05 | MVP | Completa el flujo básico de reclutamiento (de vacante a entrevista). | 3 |
| US-03 | Diferenciador | Clave para competir contra ATS tradicionales como Workday o Greenhouse. Aporta valor único con IA. | 4 |
| US-04 | MVP | Necesaria para equipos medianos/grandes. Sin colaboración, el producto pierde adopción. | 5 |
| US-06 | V2 | Valor estratégico, pero no crítico para cerrar primeras ventas. Puede esperar. | 6 |

---

## 🚀 Estrategia de Producto

### 🎯 MVP vendible en 6 semanas

**Incluye:**

- US-01 (Publicar vacante)
- US-02 (Pipeline)
- US-05 (Entrevistas)
- US-04 (Colaboración básica)

> **👉 Con esto puedes vender:** Un ATS funcional end-to-end que resuelve el problema principal de reclutamiento.

---

### ⚡ Diferenciación clave

**US-03 (Screening con IA)**

> **👉 Este es el hook comercial:** *"Reducimos el tiempo de screening en 70%"*

Ideal para demos y cierre de ventas.

> **💡 Recomendación:** Incluir una versión básica de IA en el MVP (aunque sea simple) para no parecer "uno más".

---

### 🧱 V2 (Post-venta / expansión)

**US-06 (Analítica y métricas)**

> **👉 Se usa para:**
> - Upselling
> - Retención (mostrar ROI)
> - Decisiones estratégicas del cliente

---

## 🧠 Insight de PM (mentalidad startup)

> No necesitas competir en features → necesitas ganar rápido

**MVP debe ser:**
- **Vendible** (resuelve problema real)
- **Demo-friendly** (fácil de explicar)
- **Diferenciable** (aunque sea parcialmente con IA)

### Comparación de prompts

| Prompt | Metodología | Resultado |
|--------|------------|-----------|
| Prompt 1 | MoSCoW | Simple y rápido |
| Prompt 2 | WSJF | Más cuantitativo |
| Prompt 3 | Negocio startup | Más estratégico |

### Prompt más efectivo
**Prompt 3** 
Desde mi punto de vista, me quedo con el MVP, porque está orientado a generar un producto mínimo viable en un tiempo definido. Esto permite alcanzar el objetivo y tener una versión funcional en muy poco tiempo, que incluso podría ser probada y validada por los usuarios.

Eso sí, cuando priorizamos también hay enfoques con puntos fuertes, como WSJF, que nos ayuda a obtener resultados arrancando rápido. Sin embargo, siento que tiene cierta complejidad, especialmente en casos donde hay requerimientos que podrían hacerse rápidos, pero que dependen de otros más grandes. Por eso no lo veo tan realista en la práctica.

En cambio, MoSCoW sí lo siento muy simple, aunque útil para un primer filtro

### Conclusiones sobre los prompts

El **Prompt 3** fue el más efectivo porque está orientado a un 
objetivo de negocio concreto: tener un MVP vendible en 6 semanas. 
Esto obliga a la IA a priorizar con criterio de startup, no solo 
de funcionalidad, lo que produce un resultado más accionable y 
realista para un equipo pequeño que necesita llegar al mercado rápido.

El **Prompt 2 (WSJF)** tiene valor cuando los requerimientos son 
independientes entre sí, pero en la práctica muchas User Stories 
tienen dependencias — no puedes hacer screening con IA sin tener 
primero el pipeline. Eso hace que el score numérico pierda realismo.

El **Prompt 1 (MoSCoW)** es demasiado simple. Clasifica bien pero 
no da orientación sobre cuándo ni en qué orden implementar, lo que 
lo hace insuficiente para planificar sprints reales.

**Conclusión:** Un prompt efectivo no solo pide una lista priorizada 
— define el contexto de negocio, las restricciones de tiempo y el 
objetivo estratégico. Cuanto más contexto le das a la IA, más 
útil y accionable es su respuesta.

# TICKET-01: Diseño de modelo de datos para pipeline

**Tipo:** Base de datos
**US relacionada:** US-02

## Descripción
Definir el esquema de base de datos para soportar pipelines de candidatos por vacante. Incluye entidades como Candidate, Job, Stage, Application (relación candidato-vacante) y StageHistory para auditoría.

## Tareas
- Diseñar modelo entidad-relación
- Definir enums/tabla para etapas del pipeline (e.g. Applied, Screening, Interview, Offer)
- Crear modelo Application con referencia a currentStage
- Crear modelo StageHistory para tracking de cambios
- Versionar esquema con Prisma

## Criterios de aceptación técnicos
- Existe relación consistente entre candidato, vacante y etapa
- Se puede consultar el estado actual del candidato
- Se puede consultar el historial de cambios por candidato

## Dependencias
Ninguna

## Estimación
pendiente

---

# TICKET-02: Implementación de migraciones con Prisma

**Tipo:** Base de datos
**US relacionada:** US-02

## Descripción
Crear y ejecutar migraciones en PostgreSQL utilizando Prisma para los modelos definidos.

## Tareas
- Definir schema.prisma
- Ejecutar prisma migrate dev
- Validar estructura en base de datos
- Crear seeds iniciales para etapas del pipeline

## Criterios de aceptación técnicos
- Tablas creadas correctamente en PostgreSQL
- Migraciones reproducibles en distintos entornos
- Seeds funcionales

## Dependencias
TICKET-01

## Estimación
pendiente

---

# TICKET-03: API para gestión de pipeline (CRUD)

**Tipo:** Backend
**US relacionada:** US-02

## Descripción
Desarrollar endpoints REST para consultar pipeline por vacante y actualizar el estado de un candidato.

## Tareas
- Endpoint GET /pipelines/:jobId
- Endpoint PATCH /applications/:id/stage
- Validaciones de estado permitido
- Manejo de errores y responses estándar

## Criterios de aceptación técnicos
- API retorna candidatos agrupados por etapa
- Se puede actualizar la etapa de un candidato
- Validación evita estados inválidos

## Dependencias
TICKET-02

## Estimación
pendiente

---

# TICKET-04: Auditoría de cambios (event logging)

**Tipo:** Backend
**US relacionada:** US-02

## Descripción
Implementar registro automático de cambios de estado en la tabla StageHistory.

## Tareas
- Hook o lógica en cambio de etapa
- Guardar estado anterior y nuevo
- Registrar timestamp y usuario
- Endpoint GET /applications/:id/history

## Criterios de aceptación técnicos
- Cada cambio de etapa genera un registro
- Historial consultable por candidato
- Datos consistentes y ordenados por tiempo

## Dependencias
TICKET-03

## Estimación
pendiente

---

# TICKET-05: Implementación WebSockets (real-time updates)

**Tipo:** Backend
**US relacionada:** US-02

## Descripción
Configurar comunicación en tiempo real usando WebSockets (Socket.IO o WS) para sincronizar cambios en el pipeline.

## Tareas
- Configurar servidor WebSocket en Node.js
- Emitir evento stage_updated
- Manejar rooms por jobId
- Integrar con endpoint de actualización

## Criterios de aceptación técnicos
- Eventos se emiten al cambiar estado
- Clientes suscritos reciben actualización en tiempo real
- Escalable para múltiples conexiones

## Dependencias
TICKET-03

## Estimación
pendiente

---

# TICKET-06: UI Kanban base

**Tipo:** Frontend
**US relacionada:** US-02

## Descripción
Construir la interfaz base tipo Kanban para visualizar candidatos por etapa.

## Tareas
- Crear columnas dinámicas por etapas
- Renderizar tarjetas de candidatos
- Consumir API de pipeline
- Manejo de estados de carga y error

## Criterios de aceptación técnicos
- Pipeline visible por etapas
- Datos correctamente renderizados
- UI responsive

## Dependencias
TICKET-03

## Estimación
pendiente

---

# TICKET-07: Drag & Drop en Kanban

**Tipo:** Frontend
**US relacionada:** US-02

## Descripción
Implementar funcionalidad de arrastrar y soltar candidatos entre etapas.

## Tareas
- Integrar librería (e.g. react-beautiful-dnd o dnd-kit)
- Detectar cambio de columna
- Llamar API de actualización
- Manejo de estados optimistas

## Criterios de aceptación técnicos
- Usuario puede mover tarjetas entre columnas
- Cambio persiste en backend
- UI responde sin recargar

## Dependencias
TICKET-06, TICKET-03

## Estimación
pendiente

---

# TICKET-08: Integración WebSocket en frontend

**Tipo:** Frontend
**US relacionada:** US-02

## Descripción
Suscribirse a eventos en tiempo real para actualizar el pipeline automáticamente.

## Tareas
- Configurar cliente WebSocket
- Suscribirse a stage_updated
- Actualizar estado global (Redux/Context)
- Manejar reconexión

## Criterios de aceptación técnicos
- Cambios reflejados en tiempo real
- Sin duplicación de eventos
- UI consistente entre múltiples usuarios

## Dependencias
TICKET-05, TICKET-06

## Estimación
pendiente

---

# TICKET-09: Control de concurrencia y consistencia

**Tipo:** Backend
**US relacionada:** US-02

## Descripción
Evitar conflictos cuando múltiples usuarios actualizan el mismo candidato simultáneamente.

## Tareas
- Implementar control optimista (versionado o updatedAt)
- Manejar conflictos en API
- Tests de concurrencia

## Criterios de aceptación técnicos
- No se sobrescriben cambios sin control
- Usuario recibe feedback en caso de conflicto
- Datos consistentes

## Dependencias
TICKET-03

## Estimación
pendiente

---

# TICKET-10: Tests e integración end-to-end

**Tipo:** Backend/Frontend
**US relacionada:** US-02

## Descripción
Implementar pruebas para validar el flujo completo del pipeline.

## Tareas
- Tests unitarios backend (Jest)
- Tests de integración API
- Tests frontend (React Testing Library)
- Test E2E (Playwright/Cypress)

## Criterios de aceptación técnicos
- Cobertura mínima aceptable (>70%)
- Flujo drag & drop probado
- Eventos en tiempo real validados

## Dependencias
Todos los anteriores

## Estimación
pendiente

## Estimación de esfuerzo — Planning Poker (Fibonacci)

# 🃏 Estimación Planning Poker (Fibonacci)

| Ticket | Estimación (puntos) | Justificación breve |
|--------|---------------------|----------------------|
| TICKET-01 | 5 | Diseño con varias entidades y relaciones + decisiones de modelado. |
| TICKET-02 | 2 | Migraciones con Prisma son directas una vez definido el modelo. |
| TICKET-03 | 8 | CRUD + validaciones + estructura por etapas implica lógica de negocio relevante. |
| TICKET-04 | 5 | Auditoría requiere hooks + consistencia en registro de eventos. |
| TICKET-05 | 8 | Configuración de WebSockets + rooms + integración con backend. |
| TICKET-06 | 8 | UI Kanban base con render dinámico y consumo de API. |
| TICKET-07 | 5 | Drag & Drop con librería, pero requiere integración y estado optimista. |
| TICKET-08 | 5 | Suscripción a eventos + manejo de estado en tiempo real. |
| TICKET-09 | 8 | Concurrencia implica lógica compleja y manejo de conflictos. |
| TICKET-10 | 13 | Tests E2E + integración completa + setup de entorno de testing. |

---

## 🔢 Total de puntos del sprint

**67 puntos**

---

## 🧠 Insight del equipo

- Alto peso en frontend + tiempo real, típico en ATS modernos.
- Tests (13 pts) reflejan esfuerzo real en calidad end-to-end.
- Probablemente esto no cabe en un solo sprint → requiere 2–3 sprints o recorte de alcance para MVP.