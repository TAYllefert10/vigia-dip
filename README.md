# VIGÍA · Gestión de auditorías de hacking ético

> «Cada prueba, dentro de lo firmado»

**VIGÍA** es una aplicación web multiplataforma para que las consultoras pequeñas y los auditores independientes de hacking ético gestionen sus encargos de principio a fin: el cliente, la autorización firmada (Rules of Engagement), el alcance, los hallazgos con sus evidencias y el informe final.

Su rasgo diferencial es el **guardarraíl de alcance**: la aplicación impide registrar actividad o hallazgos sobre activos que no figuran en el contrato o fuera de la ventana horaria autorizada (art. 197 bis del Código Penal).

Este repositorio contiene el **Documento de Inicio de Proyecto (DIP)**, es decir, el Kick-Off del proyecto, y su historial de versiones.

---

## Datos académicos

| | |
|---|---|
| **Autor** | José Ángel Aquino Tayllefert (trabajo individual) |
| **Centro** | IES La Marisma |
| **Curso** | GS Ciberseguridad |
| **Módulo** | Hacking Ético |
| **Profesor** | Carlos Basulto Pardo |
| **Actividad** | RA 1.3 · Proyecto · Kick-Off |
| **Versión actual** | v1.0 · 06/12/2026 |

---

## Contenido del repositorio

```
vigia-dip/
├── README.md
├── docs/
│   ├── VIGIA_DIP_v1.0.pdf     # Documento entregado
│   └── VIGIA_DIP_v1.0.docx    # Fuente editable del documento
└── diagramas/
    ├── arquitectura.png       # Diagrama de arquitectura por capas
    └── gantt.png              # Diagrama de Gantt del proyecto
```

## Estructura del DIP

1. Resumen ejecutivo
2. Público objetivo y perfiles de usuario (segmentación, User Personas y mapas de empatía)
3. Objetivos del proyecto (general, específicos SMART, restricciones y supuestos)
4. Requisitos funcionales (18)
5. Requisitos no funcionales (12)
6. Arquitectura y stack tecnológico propuesto
7. Diagrama de planificación (Gantt y WBS)
8. Análisis de riesgos
9. Criterios de éxito del proyecto
10. Glosario de términos
11. Referencias y bibliografía (APA 7.ª ed.)

---

## Funcionalidades principales previstas

- Inicio de sesión con doble factor (TOTP) y control de acceso por roles: jefe de auditoría, auditor y cliente.
- Gestión de clientes y encargos de auditoría (caja negra, gris o blanca).
- Registro de la autorización (RoE) obligatorio para activar un encargo.
- Definición del alcance: activos incluidos, exclusiones y ventana horaria.
- **Guardarraíl de alcance** que bloquea y notifica cualquier registro fuera de lo autorizado.
- Hallazgos con puntuación CVSS 4.0 y consulta automática de CVE en la API de NVD.
- Evidencias cifradas con huella SHA-256 (cadena de custodia).
- Generación del informe en PDF y exportación en CSV/JSON.
- Portal de solo lectura para el cliente, con seguimiento de la remediación.
- Registro de auditoría inmutable.

## Stack tecnológico propuesto

| Capa | Tecnología |
|---|---|
| Frontend | React 19 + TypeScript, Vite, Tailwind CSS |
| Backend / API | Python 3.12 + FastAPI, Pydantic, SQLAlchemy |
| Base de datos | PostgreSQL 16 |
| Autenticación | JWT de corta duración + MFA TOTP + Argon2id |
| Informes | Jinja2 + WeasyPrint |
| Integración externa | API de NVD 2.0 (NIST) |
| Despliegue | Docker Compose en VPS (UE), Nginx, Let's Encrypt |
| Calidad y seguridad | Pytest, Vitest, Bandit, Semgrep, Trivy, OWASP ZAP |
| Gestión | Git + GitHub, GitHub Projects, GanttProject |

---

## Planificación

| Fase | Descripción | Fechas | Estado |
|---|---|---|---|
| F1 | Kick-Off y definición de requisitos | 23/11/2026 – 06/12/2026 | ✅ En entrega |
| F2 | Diseño de la arquitectura y prototipado UI | 07/12/2026 – 24/01/2027 | ⏳ Pendiente |
| F3 | Desarrollo del backend y base de datos | 25/01/2027 – 07/03/2027 | ⏳ Pendiente |
| F4 | Desarrollo del frontend y lógica de negocio | 08/03/2027 – 18/04/2027 | ⏳ Pendiente |
| F5 | Integración, pruebas y corrección de errores | 19/04/2027 – 16/05/2027 | ⏳ Pendiente |
| F6 | Despliegue, documentación técnica y presentación final | 17/05/2027 – 06/06/2027 | ⏳ Pendiente |

Esfuerzo total estimado: **262 horas**.

---

## Historial de versiones del documento

| Versión | Fecha | Cambios |
|---|---|---|
| v0.1 | 28/11/2026 | Elección de la idea y estructura inicial del documento |
| v0.5 | 02/12/2026 | Requisitos funcionales y no funcionales, arquitectura y stack |
| v1.0 | 06/12/2026 | Planificación, riesgos, glosario y revisión final. Versión entregada |

---

## Aviso ético y legal

VIGÍA es una **herramienta de gestión**: no incluye ni integra herramientas de explotación o ataque. Está pensada para auditorías **autorizadas expresamente por escrito** por el titular de los sistemas, conforme al Código Penal (arts. 197 bis, 197 ter y 264), al RGPD y a la Directiva NIS2. Durante el desarrollo solo se utilizan datos ficticios.

## Uso de IA generativa

En la elaboración del documento se ha utilizado IA generativa (Claude, de Anthropic) como apoyo para la estructura, la redacción y los diagramas. El detalle figura en el Anexo I del DIP.
