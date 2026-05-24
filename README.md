# GH-600: Agentic AI Developer Certification

Repositorio de estudio para la certificación **GH-600** de GitHub, enfocada en operar, integrar, supervisar y gobernar IA dentro de workflows de SDLC y entornos de desarrollo, asegurando fiabilidad, seguridad y velocidad con GitHub como sistema de registro y plano de control.

## Responsabilidades del examen

- Operar agentes
- Supervisar comportamientos autónomos con los controles de GitHub
- Evaluar y tunear las salidas de los agentes utilizando escaneos y artefactos
- Configurar agentes customizados
- Coordinar ejecuciones multi-agénticas de forma segura

## Conocimientos requeridos

- Ciclo de vida de desarrollo de software (SDLC)
- Workflows y controles de GitHub
- Código de calidad, seguridad y buenas prácticas
- Agentes como GitHub Copilot
- Servidores MCP
- Customización de agentes: instrucciones custom, agentes custom y setup de Copilot

## Dominios del examen

| Dominio | Tema | Peso |
|---------|------|------|
| 1 | [Preparar la arquitectura agéntica y los procesos de SDLC](./notas/Dominio-1.md) | 15–20% |
| 2 | [Implementar el uso de herramientas e interacción con el entorno](./notas/Dominio-2.md) | 20–25% |
| 3 | [Manejo de memoria, estado y ejecución](./notas/Dominio-3.md) | 10–15% |
| 4 | [Realizar evaluación, análisis de errores y tuning](./notas/Dominio-4.md) | 15–20% |
| 5 | [Orquestar la coordinación multi-agente](./notas/Dominio-5.md) | 15–20% |
| 6 | [Implementar Guardrails y responsabilidades](./notas/Dominio-6.md) | 10–15% |

## Recursos de estudio

- [Fundamentos de IA agéntica](https://learn.microsoft.com/en-us/training/modules/foundations-agentic-ai/) — Cómo los agentes de código están transformando el desarrollo de software
- [Arquitectura agéntica con GitHub](https://learn.microsoft.com/en-us/training/modules/design-agent-architecture-integration/) — Cómo los sistemas agénticos usan workflows de GitHub para construir software de forma segura
- [Herramientas, MCP y entornos de ejecución](https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/) — Cómo los agentes de GitHub utilizan herramientas, MCP y workflows para ejecutar tareas de forma segura
- [Configurar agentes custom](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents)
- [Uso del Copilot SDK para agentes custom](https://docs.github.com/en/copilot/how-tos/copilot-sdk/use-copilot-sdk/custom-agents) — Definir agentes especializados con herramientas y prompts restrictivos, orquestados como subagentes en una sesión
- [Memoria de Copilot](https://docs.github.com/en/copilot/concepts/agents/copilot-memory) — Datos a nivel de repositorio y preferencias a nivel de usuario
- [Ejemplo: Implementation Planner](https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/implementation-planner)
- [Ejemplo: Bug Fix Teammate](https://docs.github.com/en/copilot/tutorials/customization-library/custom-agents/bug-fix-teammate)
- [Agentes en entornos cloud con guardrails](https://docs.github.com/en/copilot/tutorials/cloud-agent/build-guardrails)
- [Mitigación de riesgos de seguridad en Copilot cloud](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/risks-and-mitigations)
