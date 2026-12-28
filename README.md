# Vanfull — Plataforma de gestión de viajes en micro

Monorepo del proyecto académico **Vanfull** (Trabajo de Campo, Ing. en Informática, 2º cuatrimestre 2026).
Plataforma Web + Mobile para centralizar reservas, pagos, notificaciones, seguimiento GPS y un agente
conversacional de IA para una empresa real de charters.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | Flutter (Web + Mobile) |
| Backend | Python + FastAPI (REST / OpenAPI) |
| Base de datos | PostgreSQL |
| IA (AG-01) | OpenRouter → Nemotron 3 Ultra (principal) / Nemotron 3.5 Lightning (fallback) |
| Mapas | Google Maps Platform (Routes API) |
| Pagos | Mercado Pago (entorno de pruebas) |
| Mensajería | WhatsApp |
| Deploy (costo 0) | Neon (base) · Render (backend) · GitHub Pages (web) |

**Demo web:** [martiherenu1.github.io/ProyectoVanFull](https://martiherenu1.github.io/ProyectoVanFull/)

## Equipo

Martiniano Hereñú, Facundo Barrientos y Martín Defez. Desde el 13/10/2026 los tres desarrollan, repartidos por
tipo de usuario (frontend y backend de cada parte). Detalle en
[`REPARTO-PC2.md`](Documentos/Sesiones/PC2/REPARTO-PC2.md).

| Integrante | Área |
|---|---|
| Martiniano Hereñú | Pasajero: autenticación y roles, perfil, servicios y disponibilidad, tarifas, reservas y lista de espera, y el agente de IA AG-01 (`/chat`). También la CI, los datos de prueba y el despliegue de la demo |
| Martín Defez | Chofer y viaje en curso: inicio y fin del viaje, posiciones GPS, abordajes y ausencias. Hasta el PC1, el análisis, los casos de uso, UML/C4 y el DER |
| Facundo Barrientos | Administración: viajes y asignaciones, cuenta corriente, deuda, pagos, comprobantes y Mercado Pago |

**Principio de arquitectura:** la IA no accede a la base de datos; sólo llama *tools* de FastAPI, que
gobierna auth, permisos, cupos, reglas de negocio y pagos.

## Estructura

```
ProyectoVanFull/
├── backend/          # API FastAPI (app/core, models, schemas, routers, services, agent)
├── frontend/         # App Flutter Web + Mobile
├── docker-compose.yml
└── Documentos/       # TODA la documentación que no es código
    ├── Documentacion/    # Análisis, requisitos, DER, cronograma
    ├── Recursos/         # Referencias técnicas
    ├── Sesiones/         # Contexto de trabajo (CONTEXTO.md)
    ├── HITOS.md          # Hitos profesionales
    └── *.docx            # Fuentes originales (entrevista, cronograma, PC1)
```

## Puesta en marcha (backend + base de datos)

Con Docker abierto, desde la raíz del repo:

```bash
cp backend/.env.example backend/.env                      # una vez; sin este archivo ningún comando del backend arranca
docker compose up -d --build                              # PostgreSQL y la API
docker compose run --rm backend alembic upgrade head      # crea las 35 tablas: la API no migra sola
docker compose run --rm backend python -m db.seed.cargar  # cuentas de prueba (pasajero, chofer, administrador)
```

- API: http://localhost:8000  ·  Docs OpenAPI: http://localhost:8000/docs
- Salud: http://localhost:8000/api/health
- Pruebas: `docker compose run --rm backend pytest -q`
- Cuentas de prueba y qué datos hay: [`backend/db/seed/README.md`](backend/db/seed/README.md)

Despliegue de la demo (Neon + Render + GitHub Pages), variables y ensayo: [`DESPLIEGUE.md`](DESPLIEGUE.md).

## Documentación clave

- Contexto rápido del proyecto: [`Documentos/Sesiones/CONTEXTO.md`](Documentos/Sesiones/CONTEXTO.md)
- Cómo se escribe un servicio y un endpoint: [`backend/CONVENCIONES.md`](backend/CONVENCIONES.md)
- Quién es dueño de qué: [`Documentos/Sesiones/PC2/REPARTO-PC2.md`](Documentos/Sesiones/PC2/REPARTO-PC2.md)
- Modelo de datos (DER): [`Documentos/Documentacion/03-Modelo-de-Datos-DER-v0.1.md`](Documentos/Documentacion/03-Modelo-de-Datos-DER-v0.1.md)
- Cronograma: [`Documentos/Documentacion/02-Cronograma.md`](Documentos/Documentacion/02-Cronograma.md)

## Equipo

3 integrantes. Flujo de trabajo: Issue → Branch → PR → CI en verde → Merge (la revisión es opcional).
