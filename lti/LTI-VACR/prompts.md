# User Stories
*Prompt 1*
Actúa como un Product Manager experto en sistemas ATS.

Basándote en este contexto de LTI ATS:
- Sistema de seguimiento de candidatos con IA, colaboración en 
  tiempo real y automatizaciones
- Usuarios principales: Reclutador, Hiring Manager, Candidato
- Funciones clave: gestión de vacantes, pipeline de candidatos, 
  screening con IA, entrevistas, evaluaciones colaborativas

Genera 6 User Stories usando esta plantilla para cada una:

## US-[número]: [Título]
**Como** [rol],
**Quiero** [acción],
**Para** [beneficio].

### Criterios de aceptación
- [ ] CA1: ...
- [ ] CA2: ...
- [ ] CA3: ...

### Notas técnicas
- ...

### Prioridad: [Alta/Media/Baja]
### Estimación: [pendiente]

Cubre estas áreas: publicar vacante, gestionar pipeline, 
screening IA, colaboración reclutador-manager, 
entrevistas y analítica.

Responde solo en Markdown.

# Backlog

*Prompt 1* (Simple)
Genera un backlog priorizado con las siguientes User Stories 
de un ATS: US-01 Publicar vacante, US-02 Pipeline candidatos, 
US-03 Screening IA, US-04 Colaboración, US-05 Entrevistas, 
US-06 Analítica. Usa metodología MoSCoW.

*Prompt 2* (Más contexto y estructura)
Actúa como un Product Manager senior experto en metodologías 
ágiles.

Tengo estas 6 User Stories para un ATS con IA llamado LTI:
- US-01: Publicar vacante (Alta prioridad)
- US-02: Pipeline de candidatos (Alta prioridad)
- US-03: Screening automatizado con IA (Alta prioridad)
- US-04: Colaboración Reclutador-Manager (Media prioridad)
- US-05: Gestión de entrevistas (Alta prioridad)
- US-06: Analítica y métricas (Media prioridad)

Genera un backlog priorizado usando el método WSJF 
(Weighted Shortest Job First) que incluya:
1. Tabla con columnas: US, Valor de negocio (1-10), 
   Urgencia (1-10), Reducción de riesgo (1-10), 
   Tamaño estimado (1-10), WSJF score
2. Orden final de implementación justificado
3. Sprints sugeridos (sprints de 2 semanas)

Responde solo en Markdown.

*Prompt 3* (Orientado a negocio y valor)
Actúa como un Product Manager de una startup SaaS B2B.

El producto es LTI, un ATS con IA para empresas medianas y grandes.
Nuestro objetivo principal es conseguir los primeros clientes 
de pago en 3 meses.

Con estas User Stories:
US-01: Publicar vacante
US-02: Pipeline de candidatos  
US-03: Screening con IA
US-04: Colaboración Reclutador-Manager
US-05: Gestión de entrevistas
US-06: Analítica y métricas

Genera un backlog priorizado pensando en:
1. Qué necesitamos para tener un MVP vendible en 6 semanas
2. Qué nos diferencia de competidores como Workday o Greenhouse
3. Qué podemos dejar para una segunda versión

Formato: tabla Markdown con columnas: US, Fase 
(MVP/V2/Diferenciador), Justificación de negocio, 
Orden de implementación. 

Responde solo en Markdown.

# Tickets
*Prompt 1* 
Actúa como un Tech Lead experto en sistemas ATS.

Tengo esta User Story:
## US-02: Gestión de Pipeline de Candidatos
Como Reclutador, quiero mover candidatos a través de un pipeline 
visual, para gestionar su progreso en el proceso de selección.

Criterios de aceptación:
- UI tipo Kanban con drag & drop
- Auditoría de cambios (log de eventos)
- WebSockets para actualización en tiempo real

Stack tecnológico: React + TypeScript (frontend), 
Node.js + Express + TypeScript (backend), PostgreSQL + Prisma (BD)

Genera los tickets técnicos necesarios para implementar esta 
User Story. Para cada ticket incluye:

## TICKET-[número]: [Título]
**Tipo:** [Backend/Frontend/Base de datos/DevOps]
**US relacionada:** US-02
**Descripción:** explicación técnica detallada
**Tareas:**
- [ ] Tarea concreta 1
- [ ] Tarea concreta 2
**Criterios de aceptación técnicos:**
- [ ] ...
**Dependencias:** [tickets previos necesarios]
**Estimación:** pendiente

Responde solo en Markdown.

# Estimación de esfuerzo
*Prompt 1* 
Actúa como un equipo de desarrollo ágil haciendo Planning Poker.

Estima el esfuerzo de estos tickets usando Fibonacci 
(1, 2, 3, 5, 8, 13, 21) en puntos de historia:

- TICKET-01: Diseño modelo de datos para pipeline
- TICKET-02: Migraciones con Prisma
- TICKET-03: API gestión de pipeline (CRUD)
- TICKET-04: Auditoría de cambios
- TICKET-05: WebSockets backend
- TICKET-06: UI Kanban base
- TICKET-07: Drag & Drop Kanban
- TICKET-08: Integración WebSocket frontend
- TICKET-09: Control de concurrencia
- TICKET-10: Tests e2e

Genera una tabla Markdown con: Ticket, Estimación (puntos), 
Justificación breve, Total de puntos del sprint.

Responde solo en Markdown.