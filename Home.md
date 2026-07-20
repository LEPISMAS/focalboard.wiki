# Wiki del Trabajo Final — Pruebas de Software

> **Proyecto:** Focalboard · **Equipo:** LEPISMAS · **Curso:** Pruebas de Software

Esta Wiki reúne la documentación de requisitos, arquitectura, diseño, ejecución y automatización de pruebas aplicada al proyecto Focalboard. Utiliza el menú lateral para navegar por nivel de prueba o el acceso rápido de esta portada.

## Acceso rápido

| Etapa | Documento | Propósito |
|---|---|---|
| Contexto | [Requisitos](02.-Requisitos-Funcionales-y-Requisitos-No-Funcionales) | Define los requisitos funcionales y no funcionales evaluados. |
| Contexto | [Arquitectura](03.-Arquitectura-de-Software) | Explica los componentes, interfaces y tecnologías del sistema. |
| Preparación | [Herramientas y entorno](04.-Herramientas-y-entorno-de-pruebas) | Describe el stack y el ambiente de ejecución. |
| Unitarias | [Plan](05.-Plan-de-Pruebas-Unitarias) · [Informe](06.-Pruebas-Unitarias) | Documenta la estrategia, inventario y resultados de pruebas Go y Jest. |
| Funcionales | [Plan](07.-Plan-de-Pruebas-Funcionales) · [Informe](08.-Informe-de-Pruebas-Funcionales) | Conserva el diseño de caja negra, casos y resultados de ejecución. |
| Integración | [Plan](09.-Plan-de-Pruebas-de-Integracion) · [Informe](10.-Informe-de-Pruebas-de-Integracion) | Detalla los 56 flujos críticos `TestINT` ejecutados desde `server/integrationtests/`. |
| Sistema | [Plan](11.-Plan-de-Pruebas-de-Sistema) · [Informe](12.-Informe-de-Pruebas-de-Sistema) | Documenta todos los escenarios Cypress E2E y su evidencia. |
| Calidad | [SonarQube y CI/CD](13.-Sonarqube) · [No funcionales](14.-Diseño-de-Pruebas-no-Funcionales) | Reúne el análisis continuo, concurrencia y desempeño. |
| Ejecución | [Guía de ejecución de pruebas](15.-Guia-de-Ejecucion-de-Pruebas) | Comandos Docker para ejecutar todas las suites. |

## Producto y alcance

**Focalboard** es una plataforma de gestión de proyectos y tareas basada en tableros colaborativos. El proyecto combina un backend en Go con una aplicación web React/TypeScript, una API REST, WebSocket y persistencia en distintos motores de base de datos.

La documentación cubre pruebas unitarias, funcionales, de integración, de sistema y no funcionales, junto con su ejecución automatizada mediante GitHub Actions y el análisis de calidad con SonarQube Cloud.

## Evidencias del Hito 3

- Pruebas unitarias Go y Jest con reportes de cobertura.
- Pruebas funcionales manuales diseñadas con técnicas de caja negra.
- 56 casos de integración de APIs críticas (`TestINT`).
- Dos escenarios E2E de sistema con Cypress: seguridad y usabilidad.
- Automatización mediante GitHub Actions y publicación de artefactos por ejecución.
- Pruebas opcionales de concurrencia/latencia con Playwright y de rendimiento con k6.
- Artículo técnico IEEE asociado a la estrategia de pruebas.

## Recursos del proyecto

- [Repositorio original de Focalboard](https://github.com/mattermost-community/focalboard)
- [Fork del equipo LEPISMAS](https://github.com/LEPISMAS/focalboard)
- [GitHub Actions](https://github.com/LEPISMAS/focalboard/actions)
- [GitHub Pages](https://lepismas.github.io/focalboard/)
- [Proyecto de GitHub](https://github.com/users/MarcoXMarquez/projects/1/views/2?groupedBy%5BcolumnId%5D=Status)
- [DeepWiki de apoyo](https://deepwiki.com/MarcoXMarquez/focalboard)

## Cómo usar esta Wiki

1. Empieza por requisitos, arquitectura y herramientas si necesitas entender el sistema.
2. Revisa el plan antes de su informe correspondiente: explica qué se diseñó antes de mostrar resultados.
3. Usa los índices plegables de las páginas extensas para ir directamente a una sección o caso.
4. Consulta GitHub Actions para las evidencias ejecutables y SonarQube Cloud para las métricas de calidad.
