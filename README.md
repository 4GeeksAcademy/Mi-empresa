# TrackFlow Tech

[![4Geeks Academy](https://img.shields.io/badge/4Geeks-Academy-blue)](https://4geeksacademy.com)
[![AI Engineering](https://img.shields.io/badge/track-AI%20Engineering-green)](https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)](https://fastapi.tiangolo.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Next.js-3178C6?logo=typescript&logoColor=white)](https://nextjs.org/)

Monorepo de ingeniería de software e inteligencia artificial para **TrackFlow**, una empresa de logística y gestión de almacenes con operaciones en Estados Unidos y España.

El proyecto combina aplicaciones web, APIs, datos, agentes de IA, telemetría y automatización para centralizar operaciones y mejorar la experiencia de marcas y clientes finales.

## Índice

- [Sobre el proyecto](#sobre-el-proyecto)
- [Estado actual](#estado-actual)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Inicio rápido](#inicio-rápido)
- [Servicios principales](#servicios-principales)
- [Documentación](#documentación)
- [Principios de desarrollo](#principios-de-desarrollo)

## Sobre el proyecto

TrackFlow gestiona almacenaje, preparación de pedidos, transporte de última milla y devoluciones para marcas de comercio electrónico.

Sus operaciones están distribuidas entre Los Ángeles y Zaragoza, con sistemas independientes, transportistas locales e internacionales y procesos que actualmente dependen en gran medida de intervención manual.

Este monorepo desarrolla los componentes necesarios para evolucionar hacia una operación automatizada, observable y preparada para agentes de IA:

- Seguimiento unificado de pedidos e incidencias.
- Visibilidad operativa de inventario y transportistas.
- Asistencia automatizada a través de RAG y herramientas MCP.
- Telemetría y trazabilidad de agentes.
- Procesamiento asíncrono de flujos operativos.
- Informes y dashboards orientados a decisiones.

## Estado actual

El repositorio incluye implementaciones funcionales además de interfaces de demostración y componentes de automatización.

Las capacidades disponibles incluyen:

- Sitio corporativo y backoffice desarrollados con Next.js.
- API REST desarrollada con FastAPI.
- Agente de atención al cliente en primera línea.
- RAG con indexación semántica en Qdrant.
- Integración MCP con herramientas operativas.
- Chat en tiempo real mediante WebSocket.
- Aproximación humana a procesos de aprobación RFP.
- Procesamiento asíncrono con Celery y Redis.
- Telemetría, trazas de agentes y memoria persistente.
- Gestión de inventario, incidencias y proveedores.
- Ejecución local completa mediante Docker Compose.

> Este proyecto es una plataforma de desarrollo y demostración. No debe interpretarse como un despliegue completo listo para producción sin integrar infraestructura, seguridad operativa, proveedores externos y migraciones adicionales.

## Arquitectura

```mermaid
flowchart LR
    User[Usuario o cliente] --> UI[Website y backoffice]
    UI --> API[FastAPI]
    API --> Agent[Agente LangGraph]
    Agent --> RAG[RAG y Qdrant]
    Agent --> MCP[Herramientas MCP]
    MCP --> Operations[Inventario, incidencias y tracking]
    API --> Redis[Redis]
    Redis --> Worker[Celery worker]
    API --> Data[SQLite, PostgreSQL y Supabase]
    API --> Telemetry[Telemetría]
```

## Tecnologías

### Aplicaciones

- Next.js
- React
- TypeScript
- Tailwind CSS
- WebSocket y Server-Sent Events

### Backend e inteligencia artificial

- Python
- FastAPI
- LangGraph
- LangChain
- APIs compatibles con OpenAI
- Model Context Protocol
- RAG
- Qdrant
- SQLite y PostgreSQL

### Datos y ejecución

- Celery
- Redis
- Docker Compose
- Pydantic
- SQLModel
- Jest
- Pytest

## Estructura del repositorio

```text
.
├── agents/                   Agentes y herramientas de desarrollo
├── data/                     Datos raw, procesados y pipelines
├── docs/                     Arquitectura y documentación técnica
├── mcps/                     Servidores Model Context Protocol
├── memory-bank/              Contexto, decisiones y progreso
├── packages/shared/          Contratos y tipos compartidos
├── scripts/                  Exportaciones y automatizaciones
├── services/                 APIs, agentes y trabajadores asíncronos
├── shared/                   Recursos compartidos
├── skills/                   Skills reutilizables
├── src/                      Lógica de negocio compartida en TypeScript
├── uis/                      Aplicaciones web e interfaces internas
├── workflows/                Automatizaciones y orquestación
├── docker-compose.yml        Entorno local completo
├── CONTEXT.md                Contexto empresarial de TrackFlow
└── AGENTS.md                 Reglas operativas del monorepo
```

## Inicio rápido

### Requisitos

- Docker Desktop o Docker Engine
- Docker Compose
- Git
- Variables de entorno configuradas en un archivo `.env` en la raíz

### Ejecutar el entorno

```bash
docker compose up --build
```

### URLs locales

| Servicio | URL |
| --- | --- |
| Website | http://localhost:3000 |
| Backoffice | http://localhost:3001 |
| API | http://localhost:8000 |
| Estado de API | http://localhost:8000/health |
| Flower | http://localhost:5555 |
| Qdrant | http://localhost:6333/dashboard |

Los puertos pueden modificarse mediante las variables de entorno de `docker-compose.yml`.

## Servicios principales

### Website

Sitio público orientado a la captación B2B y la presentación de los servicios de TrackFlow.

Documento: [uis/README.md](./uis/README.md)

### Backoffice

Panel operativo para pedidos, devoluciones, incidencias, proveedores, telemetría y asistencia mediante chat.

### API

Backend central construido con FastAPI para:

- Inventario e incidencias.
- Gestión de proveedores.
- Telemetría.
- RFP y aprobaciones.
- Memoria persistente.
- Agentes y conversación en tiempo real.

Documento: [services/README.md](./services/README.md)

### Agente de atención al cliente

Agente de primera línea preparado para consultas sobre pedidos, tracking, devoluciones e incidencias. Integra RAG, memoria con consentimiento y herramientas MCP.

Documento: [services/support_agent/README.md](./services/support_agent/README.md)

### Procesamiento asíncrono

Workers Celery para tareas RFP, exportaciones y otros flujos que requieren ejecución en segundo plano.

### Telemetría

Esquemas, reglas y servicios para recopilar eventos y generar informes operativos.

Documento: [docs/telemetry/implementation.md](./docs/telemetry/implementation.md)

## Documentación

- [Contexto de TrackFlow](./CONTEXT.md)
- [Brief empresarial](./company-BRIEFING.md)
- [Elección de empresa](./company-choice.md)
- [Arquitectura propuesta](./docs/ARCHITECTURE_PROPOSAL.md)
- [Diseño de chat WebSocket](./docs/websocket-chat-design.md)
- [Diseño de RAG](./docs/rag/rag-design.md)
- [Guía de telemetría](./docs/telemetry/implementation.md)
- [Esquemas de telemetría](./docs/telemetry/event-schemas.json)
- [Estado del proyecto](./memory-bank/progress.md)
- [Brief técnico](./memory-bank/projectbrief.md)
- [Contexto técnico](./memory-bank/techContext.md)
- [Guía operativa del repositorio](./AGENTS.md)
- [Versión en español](./README.es.md)

## Principios de desarrollo

- Mantener las APIs dentro de `services/`.
- Reutilizar la lógica compartida de `src/`.
- Mantener las interfaces dentro de `uis/`.
- Documentar decisiones técnicas y estado del proyecto.
- Priorizar trazabilidad, seguridad y control de datos.
- Distinguir agentes, MCP y skills de producto.
- No incorporar secretos ni archivos de entorno al repositorio.
- Validar cambios focalizados antes de ampliar su alcance.

## Contexto académico

TrackFlow forma parte de un proyecto transversal del programa de **AI Engineering de 4Geeks Academy**.

El repositorio aplica conceptos de desarrollo web, programación, backend, telemetría, RAG, memoria, agentes de IA, automatización de workflows y sistemas en tiempo real dentro de una arquitectura de monorepo.
